# 实验报告一 · 基于 MindSpore 搭建 LeNet 网络实现 CIFAR-10 图像分类（填表草稿）

> **使用说明**：请先复制两份 [实验实习报告册模板.doc](实验实习报告册模板.doc)，重命名为 `实验1_物体识别_LeNet.doc` 和 `实验2_图像分割_FCN8s.doc`。用 **WPS Office** 打开（**切勿删除“教师评阅记录表”这一页，也不要修改原模板页眉页脚和表格框线格式**），按下面对应栏目直接复制粘贴即可。

---

## 封面与基本信息（对照模板填写）

- **学年学期**：`2026-2027-1`
- **课程名称**：`数字图像处理C`
- **课程编号**：`A2041650`
- **开课学院**：`人工智能学院`
- **指导教师**：`冉智勇`
- **实验实习地点**：`综合实验大楼B513/B514`
- **学生姓名**：`纪祥`
- **学生学号**：`2024211804`
- **学生学院 / 学院专业**：`人工智能学院` / `数据科学与大数据技术`
- **专业班级 / 所在班级**：`04082402`
- **联系电话**：`（选填）`

---

## 一、实验目的

1. 理解卷积神经网络（CNN）在计算机视觉图像分类任务中的基本原理，掌握卷积层、池化层、激活函数与全连接层的作用及特征图尺寸计算方法。
2. 熟悉基于 MindSpore 深度学习框架构建图像分类模型的完整工作流，包括数据集加载与预处理、网络结构定义、损失函数与优化器配置、模型训练、Checkpoint 参数保存及测试集评估。
3. 掌握 LeNet-5 经典卷积网络结构及其在多通道彩色图像数据集 CIFAR-10 上的迁移与实现，分析模型在当前超参数配置下的拟合状态与改进思路。

---

## 二、实验内容与要求

### 1. 实验环境
- **开发框架**：Python 3.11 + MindSpore 2.7.1（在云端 Notebook 环境中采用静态图模式 `GRAPH_MODE` 运行）。
- **实验数据集**：CIFAR-10 数据集（共 60,000 张 `32×32` 彩色 RGB 图像，涵盖 `airplane`、`automobile`、`bird`、`cat`、`deer`、`dog`、`frog`、`horse`、`ship`、`truck` 共 10 个互斥类别；其中训练集 50,000 张，测试集 10,000 张，使用二进制格式 `10-batches-bin` 与 `10-verify-bin`）。

### 2. 实验要求
1. 完成 CIFAR-10 数据集的下载、解压及样本可视化检查；
2. 设计数据预处理流水线，对训练集做随机裁剪（RandomCrop）、随机水平翻转（RandomHorizontalFlip）、归一化与通道转换（HWC→CHW），对测试集做尺寸规范与归一化；
3. 基于 `mindspore.nn.Cell` 搭建适配 3 通道输入、10 分类输出的 LeNet-5 网络；
4. 使用 `SoftmaxCrossEntropyWithLogits` 损失函数和 `Adam` 优化器训练 10 个 epoch，记录训练 Loss、每个 epoch 的精度变化及保存 Checkpoint 模型文件；
5. 在测试集上评估模型准确率，结合实际输出分析模型效果并回答实验思考题。

---

## 三、实验过程与结果展示分析

### 1. 数据集获取与可视化

通过终端命令下载 `cifar10_mindspore.zip` 并解压，得到训练集 `data/10-batches-bin` 和测试集 `data/10-verify-bin`。利用 `Cifar10Dataset` 读取验证集前 9 张图像并绘制 `3×3` 样本网格图，核对图像像素与类别标签对应关系正常。

> **[【待补充截图 1】在此插入自己运行 Step 3 代码后生成的 `3×3` CIFAR-10 样本展示图]**

### 2. 数据预处理流水线设计

定义 `process_dataset` 函数对图像和标签进行标准化处理：
- 将标签类型转换为 `int32`；
- 在训练阶段加入 `RandomCrop([32, 32], [4, 4, 4, 4])` 和 `RandomHorizontalFlip()` 进行数据增强，提升模型泛化能力；
- 统一使用 `Rescale(1.0 / 255.0, 0.0)` 将像素值缩放到 `[0, 1]`，再按 CIFAR-10 三通道均值 `(0.4914, 0.4822, 0.4465)` 与标准差 `(0.2023, 0.1994, 0.2010)` 做标准化；
- 通过 `HWC2CHW()` 将图像维度由 `(H, W, C)` 转换为 MindSpore 卷积要求的 `(C, H, W)`，打乱后按 `batch_size = 32` 打包。

核心预处理代码：

```python
def process_dataset(cifar_ds, batch_size=32, status="train"):
    rescale = 1.0 / 255.0
    shift = 0.0
    resize_op = vision.Resize((32, 32))
    rescale_op = vision.Rescale(rescale, shift)
    normalize_op = vision.Normalize((0.4914, 0.4822, 0.4465), (0.2023, 0.1994, 0.2010))
    if status == "train":
        random_crop_op = vision.RandomCrop([32, 32], [4, 4, 4, 4])
        random_horizontal_op = vision.RandomHorizontalFlip()
    channel_swap_op = vision.HWC2CHW()
    typecast_op = transforms.TypeCast(mstype.int32)

    cifar_ds = cifar_ds.map(input_columns="label", operations=typecast_op)
    if status == "train":
        cifar_ds = cifar_ds.map(input_columns="image", operations=random_crop_op)
        cifar_ds = cifar_ds.map(input_columns="image", operations=random_horizontal_op)
    cifar_ds = cifar_ds.map(input_columns="image", operations=resize_op)
    cifar_ds = cifar_ds.map(input_columns="image", operations=rescale_op)
    cifar_ds = cifar_ds.map(input_columns="image", operations=normalize_op)
    cifar_ds = cifar_ds.map(input_columns="image", operations=channel_swap_op)

    cifar_ds = cifar_ds.shuffle(buffer_size=1000)
    cifar_ds = cifar_ds.batch(batch_size, drop_remainder=True)
    return cifar_ds
```

### 3. LeNet-5 网络结构搭建

结合 CIFAR-10 输入尺寸 `3×32×32`，采用 `pad_mode="same"` 卷积搭配 `2×2` 最大池化，各层维度变化如下：
- `conv1`（3 → 6 通道，`5×5` 卷积，`same` 填充）+ ReLU + `MaxPool2d(2, 2)`：输出 `6×16×16`；
- `conv2`（6 → 16 通道，`5×5` 卷积，`same` 填充）+ ReLU + `MaxPool2d(2, 2)`：输出 `16×8×8`；
- `Flatten` 展平为 `16×8×8 = 1024` 维向量；
- 依次经过三层全连接层 `fc1(1024→120)`、`fc2(120→84)`、`fc3(84→10)` 得到 10 类输出 logits。

核心网络定义代码：

```python
def conv(in_channels, out_channels, kernel_size, stride=1, padding=0):
    weight = TruncatedNormal(0.02)
    return nn.Conv2d(in_channels, out_channels, kernel_size=kernel_size,
                     stride=stride, padding=padding, weight_init=weight,
                     has_bias=False, pad_mode="same")

def fc_with_initialize(input_channels, out_channels):
    return nn.Dense(input_channels, out_channels, TruncatedNormal(0.02), TruncatedNormal(0.02))

class LeNet5(nn.Cell):
    def __init__(self, num_class=10, channel=3):
        super(LeNet5, self).__init__()
        self.conv1 = conv(channel, 6, 5)
        self.conv2 = conv(6, 16, 5)
        self.fc1 = fc_with_initialize(16 * 8 * 8, 120)
        self.fc2 = fc_with_initialize(120, 84)
        self.fc3 = fc_with_initialize(84, num_class)
        self.relu = nn.ReLU()
        self.max_pool2d = nn.MaxPool2d(kernel_size=2, stride=2)
        self.flatten = nn.Flatten()

    def construct(self, x):
        x = self.max_pool2d(self.relu(self.conv1(x)))
        x = self.max_pool2d(self.relu(self.conv2(x)))
        x = self.flatten(x)
        x = self.relu(self.fc1(x))
        x = self.relu(self.fc2(x))
        x = self.fc3(x)
        return x
```

### 4. 模型训练与测试集评估

设置 `GRAPH_MODE`，选用 `SoftmaxCrossEntropyWithLogits(sparse=True, reduction="mean")` 作为损失函数、`Adam(learning_rate=0.001)` 作为优化器，配合 `CheckpointConfig`、`LossMonitor` 与自定义 `EvalCallBack` 训练 10 个 epoch，并在 `10-verify-bin` 测试集上调用 `model.eval()` 验证准确率：

```python
mindspore.set_context(mode=mindspore.GRAPH_MODE)
net_loss = nn.SoftmaxCrossEntropyWithLogits(sparse=True, reduction="mean")
net_opt = nn.Adam(params=network.trainable_params(), learning_rate=0.001)

config_ck = CheckpointConfig(save_checkpoint_steps=1562, keep_checkpoint_max=10)
ckpoint_cb = ModelCheckpoint(prefix="checkpoint_lenet_original", directory='./results', config=config_ck)
model = Model(network=network, loss_fn=net_loss, optimizer=net_opt, metrics={"Accuracy": Accuracy()})
eval_cb = EvalCallBack(model, ds_train, 1, {"epoch": [], "acc": []})

model.train(10, ds_train, callbacks=[ckpoint_cb, LossMonitor(per_print_times=ds_train.get_dataset_size()), eval_cb], dataset_sink_mode=False)

ds_eval = process_dataset(Cifar10Dataset(test_path), batch_size=32, status="test")
res = model.eval(ds_eval, dataset_sink_mode=False)
print('test results:', res)
```

> **[【待补充截图 2】在此插入自己运行后 10 个 epoch 的训练 Loss / Accuracy 日志截图]**
>
> **[【待补充截图 3】在此插入 `./results` 保存的 `.ckpt` 文件列表及 `test results` 测试准确率输出截图]**

### 5. 结果分析与思考题

1. **实验结果分析**：（*运行后根据你自己的真实输出数值改写这一句*）训练 10 个 epoch 后，训练集与测试集准确率约为 `xx%`（参考预期约 70% 左右）。由于 LeNet-5 只有 2 层卷积、参数量较少，而 CIFAR-10 为复杂自然场景彩色图像，模型整体仍处于**欠拟合状态**。后续若想进一步提升准确率，可以加深卷积网络结构（如改用 VGG、ResNet 等残差网络）、加入 BatchNorm 层或增加训练轮数。
2. **思考题整理**：
   - **彩色图像颜色通道及常见颜色空间**：一般有 RGB 3 个通道；常见颜色空间有 RGB、HSV/HSI、Lab、CMYK、YCbCr 等。
   - **随机裁剪与水平翻转的作用**：做数据增强以扩充样本多样性，防止模型死记硬背训练图像位置，提高泛化能力。
   - **图像归一化的好处**：把像素缩放到统一的小区间并零均值化，可加快梯度下降收敛速度，并缓解梯度消失或梯度爆炸。
   - **常见优化器与 epoch 概念**：除 Adam 外还有 SGD、BGD、MBGD、Momentum、NAG、Adagrad、RMSprop 等；一个 epoch 指训练集全部样本完成一次前向计算和反向传播更新。
   - **过拟合常见处理方法**：L1/L2 正则化、Dropout、Early Stopping（早停）、数据增强等。

---

## 实验总结

### （情况 A：在云平台顺利跑通后使用这段）
本次实验基于 MindSpore 框架完成了 CIFAR-10 数据集上的 LeNet-5 图像分类任务，亲手走通了“数据读取与增强 → 卷积与池化网络定义 → 损失函数与 Adam 优化器训练 → Checkpoint 保存与测试评估”的深度学习标准流程。在实验中直观体会到经典浅层网络（LeNet）在处理复杂自然彩色图像时容易出现欠拟合，也理解了通道转换（HWC→CHW）、归一化及数据增强在图像分类流程中的必要性。实验结束后已及时关闭云端内核以释放计算资源。

### （情况 B：若提交前仍因客观条件未完整跑通，按课程要求如实填写）
本次实验完成了 LeNet-5 实现 CIFAR-10 图像分类的理论原理梳理、数据预处理流水线编写、网络结构设计与训练/评估代码搭建，并整理完成了实验思考题分析。由于【如实填写原因，例如：云端实验代金券尚未下发 / 环境部署受阻，当前停留在云端运行与结果截图环节】，未能取得完整云端训练结果截图。后续待环境与算力资源到位后，将第一时间运行脚本补齐各轮次训练曲线与测试集准确率验证，并进一步尝试更深层网络结构以改善欠拟合问题。
