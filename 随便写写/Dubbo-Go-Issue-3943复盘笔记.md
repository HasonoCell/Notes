# Apache Dubbo-Go #3943 实战复盘：排除 Health/Watch 长流的活跃流指标污染

- **关联 Issue**：[apache/dubbo-go#3943](https://github.com/apache/dubbo-go/issues/3943)（Part of [#3898](https://github.com/apache/dubbo-go/issues/3898)）
- **关联 PR**：[apache/dubbo-go#3954](https://github.com/apache/dubbo-go/pull/3954)
- **记录日期**：2026-12-11

---

## 1. 问题背景

在 `dubbo-go` 的 Triple 协议实现中，为了支持服务端（Provider）优雅停机（例如 Kubernetes 缩容、滚动发布时让客户端秒级切流，而不必苦等注册中心推送延迟），每个客户端（Consumer）在创建 `TripleInvoker` 时，都会在后台自动开启一条长驻的流式 RPC：`/grpc.health.v1.Health/Watch`（`protocol/triple/triple_invoker.go` 中的 `TripleInvoker.startHealthWatch`）。只要 invoker 存活，这条流就一直保持打开，等待服务端推送 `NOT_SERVING`。

由此引发了监控指标失真问题：

- **RPC 业务层指标 `dubbo_provider_requests_processing_total`**：在旧的 `main` 分支上，这条后台 `Health/Watch` 流会经过 `metrics` filter，导致 0 业务流量时也永久报 1/invoker（在 `develop` 分支上，先前的 PR `#3877` 已通过 `server/action.go` 的 `withoutApplicationOnlyFilters` 将内部框架服务排除出 `metrics` filter，该层已修复）。
- **Triple 传输层指标 `dubbo_provider_triple_streams_active`（以及客户端 `dubbo_consumer_triple_streams_active`）**：在 `develop` 上**仍把这条后台长流算作活跃流**。

**实际影响：**
1. 哪怕服务端完全空载（0 业务调用），只要连着 N 个 Consumer invoker，活跃流数就永远等于 N；
2. 传输层指标不带 `interface` 标签，监控大盘和依赖在途请求数的 Kubernetes HPA 自动扩缩容无法在查询侧过滤，容易把“连接数”误判为“业务高负载”；
3. Dubbo Java 客户端不维持这种后台 Watch 流，导致同一套 Provider 对 Go 和 Java 客户端暴露的监控口径不一致。

---

## 2. 使用到的知识

### 2.1 网络协议演进：TCP 连接与 HTTP/1.1 → HTTP/2 → HTTP/3

| 协议 / 层级 | 核心机制 | 与本 Issue 的关系 |
| --- | --- | --- |
| **TCP（L4 传输层）** | 面向连接（三次握手 + TLS 握手开销大），对应系统 FD / Socket，后端通过连接池长期复用 | 对应 `dubbo_*_triple_connections_active`（“修好的路”），应如实统计共享连接数 |
| **HTTP/1.1（L7 应用层）** | 虽有 Keep-Alive 长连接，但同一连接上请求串行处理，存在应用层**队头阻塞（HOL）** | 若在 HTTP/1.1 上挂一条永不结束的 `Health/Watch`，整条连接会被彻底堵死 |
| **HTTP/2（Triple / gRPC 默认）** | **二进制分帧 + 多路复用**：1 条 TCP 连接可同时交错跑多条独立的 **Stream（流）** | `Health/Watch` 与业务 RPC 共享同一条 TCP 连接互不阻塞，但也使 **Connection（连接）与 Stream（请求流）彻底解耦**，必须分开统计 |
| **HTTP/3（UDP + QUIC）** | 为消除 TCP 丢包导致的传输层队头阻塞，放弃 TCP 改用 UDP/QUIC | `dubbo-go` 的 `http3Srv` 不走 TCP 的 `transportstat.Handler`，服务端排除逻辑必须保证不会误伤 HTTP/3 导致计数减成 `-1` |

### 2.2 微服务架构与可观测性分层

- **控制面流 vs 数据面业务流**：`Health/Watch` 是框架后台控制面信令流，不应混入衡量业务并发负载的在途指标；而 `Health/Check` 是 K8s 瞬时探针请求，跑完即释放，可保留正常瞬时统计。
- **监控指标的双层结构**：
  - **外门（传输层 `transportstat`）**：挂在 HTTP 入口/出口，统计物理 TCP 连接数和 HTTP/2 活跃流总数（无服务名标签）；
  - **内门（RPC Filter 层 `filter/metrics`）**：挂在调用链内部，按 `interface`/`method` 统计业务 RPC 指标。
- **L4 vs L7 负载均衡延伸**：正因 HTTP/2 在单条 TCP 连接上多路复用，K8s 默认 `ClusterIP`（L4 按连接转发）会导致扩容后新 Pod 分不到老连接上的请求，因此 Triple / gRPC 通常配合客户端负载均衡或 L7 网关使用。

### 2.3 Go 工程与性能优化技巧

- **`http.Client` 与 `Transport` 分离复用连接池**：多个 `http.Client` 只要指向同一个底层 `*http2.Transport`，就会共享同一份 TCP 连接池——这让客户端可以做到“业务请求套统计包装，健康检查绕过统计包装，但底层共用同一条 TCP 连接”。
- **分层解耦（单一职责）**：底层通用计数器（`transportstat`）不应感知或硬编码上层健康检查路由（`/grpc.health.v1.Health/Watch`），决定权应归还给知道语义的上层模块。
- **热路径零分配 + `http.Server.BaseContext`**：`transportstat.Handler` 是全站所有业务 RPC 的必经热路径，不能为了少数冷路径（建立 `Health/Watch`）让每次普通请求都多分配闭包或 `context.WithValue`。Go 的 `http.Server.BaseContext` **只在服务启动时调用 1 次**，生成的根 Context 自动成为该 Server 所有请求 `r.Context()` 的父节点，实现零每请求开销的上下文传递（仓库现有的停机信号 `ServerStopping(ctx)` 也是同类设计）。
- **`defer f()()` 与 `sync.Once` 幂等性**：`defer tri.PauseStream(ctx)()` 在函数入口立即求值外层调用（完成 `-1`），同时将返回的恢复函数登记到 `defer`（函数退出时完成 `+1`），内部用 `sync.Once` 保证最多恢复一次、绝不重复加减。

### 2.4 测试工程：变异测试（Mutation Testing）

- 全量单测通过不等于分支真的受保护。通过人为破坏/删除某行关键代码（如删除 `CallHTTP2AndHTTP3` 分支里 `healthTransport = dt.rawHTTP2Transport`）观察测试是否立即失败，可以验证测试是否真正覆盖该路径。

---

## 3. 我们如何 Solve 的

### 3.1 方案演进（三轮 Review 迭代）

- **第 1 版**：直接在 `transportstat` 的 `Handler`/`RoundTripper` 中硬编码跳过 `/grpc.health.v1.Health/Watch` → 能解决问题，但底层计数器耦合了业务路径规则，且端到端测试过重（356 行）。
- **第 2 版**：Consumer 侧绕过 `RoundTripper`；Provider 侧在 `Handler` 中每请求往 `ctx` 注入一次性释放闭包 → 完成了解耦，但给所有正常 Provider RPC 增加了每请求内存分配开销，且漏测了 `CallHTTP2AndHTTP3` 分支。
- **第 3 版（最终版）**：采纳 `@AsperforMias` 的 `-1 / +1` 思路并结合 `BaseContext` 消除热路径开销与 HTTP/3 边界坑，同时补齐 `@AlexStocks` 指出的 `CallHTTP2AndHTTP3` 回归测试。

### 3.2 最终代码实现

#### Consumer 侧：共享底层 `*http2.Transport`，绕过 `RoundTripper` 包装

涉及文件：`protocol/triple/client.go`、`protocol/triple/dual_transport.go`

```text
triClient    ──► httpClient       ──► transportstat.RoundTripper (+1/-1) ──┐
                                                                            ├──► 同一个 *http2.Transport（共享 TCP 连接池）
healthClient ──► healthHTTPClient ─────────────────────────────────────────┘
```

- `transportstat.RoundTripper` 保持完全不改；
- 在套 `transportstat.RoundTripper` 前保存原始 `healthTransport`（对于开启 HTTP/3 的 `dualTransport`，取其内部未包装的 `rawHTTP2Transport`），专供 `healthClient` 使用；
- 结果：共用同一条 TCP 连接（`ConsumerConnections = 1`），`healthClient` 发出的 `Health/Watch` 天然不计入 `ConsumerStreams`。

#### Provider 侧：`BaseContext` 启动期绑定 1 次 + `Watch` 内 `-1 / +1` 暂停恢复

涉及文件：`protocol/triple/internal/transportstat/transportstat.go`、`protocol/triple/triple_protocol/server.go`、`protocol/triple/health/healthServer.go`

1. `transportstat.Handler` 保持原版 3 行（`+1` / `defer -1`），普通业务 RPC **零额外开销**；
2. 仅在 TCP `http.Server` 的 `BaseContext` 中通过 `transportstat.WithGauge(ctx, &transportstat.ProviderStreams)` 启动时绑定 1 次（HTTP/3 的 `http3Srv` 使用 `connContext` 不绑定）；
3. 协议层暴露 `tri.PauseStream(ctx) func()`，在 `HealthTripleServer.Watch` 第一行写入 `defer tri.PauseStream(ctx)()`：
   - **TCP/HTTP2 请求**：`0 → Handler(+1) → Watch入口(-1)=0（长驻期间）→ Watch退出(+1) → Handler退出(-1)=0`；
   - **HTTP/3 或直调请求**：`ctx` 未绑定 gauge，返回空函数，绝不减成 `-1`；
   - **`HealthTripleServer.Check`**：不调用，保留正常瞬时计数。

### 3.3 测试验证

- **底层机制单测**（`protocol/triple/internal/transportstat/transportstat_test.go`）：验证 `WithGauge` + `PauseRequest` 的 `-1/+1` 抵消、重复恢复幂等、未绑定时安全空操作。
- **健康服务单测**（`protocol/triple/health/health_test.go`）：验证真实 `HealthTripleServer.Watch` 在绑定 TCP gauge 时归 0、未绑定时不变 `-1`，且 `Check` 保持计数 1。
- **双端传输层测试**（`protocol/triple/transport_metrics_test.go`）：
  - `TestTripleTransportCountsConnectionsAndStreams`：使用真实 `NewTripleInvoker`（自动触发后台 `startHealthWatch`），验证客户端发出大写 `/grpc.health.v1.Health/Watch`，连接数为 1、双端活跃流为 0，同一连接上的业务流准确 `0 → 1 → 0`，销毁 invoker 不欠减；
  - `TestTripleDualTransportHealthWatchNotCounted`：使用临时自签 TLS 证书 + `Http3.Enable = true` 覆盖 `CallHTTP2AndHTTP3` 分支，并通过变异测试验证删除 `client.go` 中 `rawHTTP2Transport` 切换后该测试立刻报错（`consumerStreams` 期望 0 实测 1）。
