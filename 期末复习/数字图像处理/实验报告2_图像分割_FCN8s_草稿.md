# 实验报告二 · 基于 MindSpore 的 FCN-8s 图像语义分割（填表草稿）

> **使用说明**：请复制第二份 [实验实习报告册模板.doc](实验实习报告册模板.doc)，重命名为 `实验2_图像分割_FCN8s.doc`。用 **WPS Office** 打开（**保留“教师评阅记录表”及原模板格式不变**），对照下列栏目粘贴，并注意运行完官网 `fcn8s.ipynb` 后把占位符替换成你自己的运行截图（**截图及正文均不要保留品牌 Logo**）。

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

1. 理解图像语义分割（Semantic Segmentation）与图像分类的区别，掌握像素级分类的核心思想。
2. 理解全卷积网络（FCN，Fully Convolutional Networks）如何把传统分类网络中的全连接层转换为卷积层，从而实现对任意输入尺寸图像的像素级预测。
3. 掌握 FCN-8s 跳跃连接（Skip Layer）融合多尺度特征（`pool3`、`pool4` 与深层语义特征）及反卷积上采样的实现方法，熟悉在 MindSpore 框架下完成数据集读取、训练评估与推理可视化的完整流程。

---

## 二、实验内容与要求

### 1. 实验环境与数据集
- **开发框架**：Python + MindSpore（参照 MindSpore 官方 FCN 图像语义分割教程 `fcn8s` 实现）。
- **实验数据集**：PASCAL VOC 2012 语义分割数据集（共 21 个类别：20 个前景物体类别 + 1 个背景类，已转换打包为 MindRecord 格式以便高效读取）。

### 2. 实验要求
1. 读取并预处理 PASCAL VOC 语义分割图像及其对应的分割掩码（Mask），完成归一化、尺寸裁剪与批处理；
2. 理解并构建以 VGG-16 为骨干网络（Backbone）的 `FCN8s` 语义分割模型；
3. 加载预训练权重文件（如 `FCN8s.ckpt`），配置多分类像素级交叉熵损失函数与优化器完成训练/微调；
4. 使用像素准确率（Pixel Accuracy）、平均交并比（Mean IoU）等指标在验证集上评估分割效果；
5. 对单张或多张测试图像进行推理，将预测结果与原图、真实标签掩码进行对比可视化分析。

---

## 三、实验过程与结果展示分析

### 1. 网络结构原理：从 VGG-16 到 FCN-8s

传统卷积分类网络末尾使用全连接层，会丢失像素的空间二维位置信息。FCN 采用两项核心改动实现端到端像素级语义分割：
1. **全卷积化**：将 VGG-16 后半部分的全连接层替换为卷积层，使网络能够输出带有空间坐标的二维热力图（Heatmap）。
2. **跳跃结构（Skip Connection）与 8 倍上采样（FCN-8s）**：若只从网络最深层直接做 32 倍上采样（FCN-32s），边缘轮廓会非常粗糙。FCN-8s 将深层强语义特征上采样后，依次与较浅层的 `pool4`（含中层轮廓信息）和 `pool3`（含精细边缘信息）特征相加融合，最后再做 8 倍上采样恢复到原图尺寸，显著提升物体边缘分割精度。

### 2. 数据加载与预处理

通过自定义 `SegDataset` 与 `mindspore.dataset` 读取 PASCAL VOC 图像和灰度掩码标签，减去图像均值并除以标准差完成归一化，统一裁剪至网络输入大小：

```python
import numpy as np
import cv2
import mindspore.dataset as ds

class SegDataset:
    def __init__(self, image_mean, image_std, data_file='', batch_size=32, crop_size=512):
        self.image_mean = image_mean
        self.image_std = image_std
        self.batch_size = batch_size
        self.crop_size = crop_size
        # 初始化读取图像路径与掩码路径列表

    def __getitem__(self, index):
        image = cv2.imread(self.image_list[index])
        mask = cv2.imread(self.mask_list[index], cv2.IMREAD_GRAYSCALE)
        image = (image - self.image_mean) / self.image_std
        return image.astype(np.float32), mask.astype(np.int32)

    def __len__(self):
        return len(self.image_list)
```

> **提示**：上机运行时建议直接获取 MindSpore 官方 FCN 教程完整 Notebook（含 `dataset_fcn8s` 数据下载链接与完整 `VGG16Backbone` / `FCN8s` 定义）：`https://www.mindspore.cn/tutorials/zh-CN/stable/cv/fcn8s.html`。
>
> **[【待补充截图 1】在此插入数据集加载完成及样本数量/样例展示运行截图]**

### 3. 模型定义、权重加载与训练

实例化 `FCN8s(n_class=21)` 后，载入预训练权重 `FCN8s.ckpt` 并配置 `CrossEntropyLoss(ignore_index=255)` 与 `SGD` 优化器进行训练：

```python
from mindspore import load_checkpoint, load_param_into_net, Model, nn
from mindspore.train.callback import LossMonitor, TimeMonitor

num_classes = 21  # PASCAL VOC 20 类目标 + 背景
net = FCN8s(n_class=num_classes)

param_dict = load_checkpoint("FCN8s.ckpt")
load_param_into_net(net, param_dict)

loss_fn = nn.CrossEntropyLoss(ignore_index=255)
optimizer = nn.SGD(net.get_parameters(), learning_rate=0.001, momentum=0.9, weight_decay=0.0001)
model = Model(net, loss_fn=loss_fn, optimizer=optimizer)
# model.train(epoch=num_epochs, train_dataset=dataset, callbacks=[LossMonitor(), TimeMonitor()])
```

> **[【待补充截图 2】在此插入模型训练或加载预训练权重后的 Loss / 训练日志截图]**

### 4. 模型评估与推理可视化

使用 Pixel Accuracy（像素准确率）、Mean Pixel Accuracy（平均像素准确率）、Mean IoU（平均交并比）和 Frequency Weighted IoU 四个标准语义分割指标在验证集上评测：

```python
from mindspore.nn import PixelAccuracy, PixelAccuracyClass, MeanIntersectionOverUnion, FrequencyWeightedIntersectionOverUnion

metrics = {
    "pixel accuracy": PixelAccuracy(),
    "mean pixel accuracy": PixelAccuracyClass(),
    "mean IoU": MeanIntersectionOverUnion(),
    "frequency weighted IoU": FrequencyWeightedIntersectionOverUnion()
}
```

随后将模型设为推理模式 `net.set_train(False)`，输入预处理后的测试图像，对输出概率图沿类别维取 `argmax` 得到每个像素的预测类别索引，并着色映射为分割掩码图像，与原始图像进行对比展示。

> **[【待补充截图 3】在此插入验证集评估指标输出（Pixel Accuracy / Mean IoU 等）截图]**
>
> **[【待补充截图 4】在此插入测试图像“原图 vs 预测语义分割结果”对比可视化截图]**

### 5. 实验结果分析

（*运行后结合你的截图数值补充完整*）从推理可视化对比图可以看出，FCN-8s 能够准确识别出图片中的主体目标区域并划分前景与背景。得益于 `pool3` 与 `pool4` 的跳跃融合结构，目标的轮廓边缘贴合较好；但在细小物体或遮挡边界处仍可能出现轻微过平滑，这与上采样倍率及卷积特征感受野局限有关。

---

## 实验总结

### （情况 A：在云平台顺利跑通后使用这段）
本次实验在 MindSpore 框架下完成了基于 FCN-8s 的图像语义分割任务，深入理解了全卷积网络摆脱全连接层限制、实现像素级端到端预测的设计思路，以及多尺度跳跃特征融合对改善分割边界精细度的作用。在实操过程中掌握了语义分割数据集与灰度标签掩码的同步预处理方式，并学会使用 Pixel Accuracy 与 Mean IoU 等指标定量评价分割性能。

### （情况 B：若提交前仍因客观条件未完整跑通，按课程要求如实填写）
本次实验完成了 FCN-8s 语义分割算法原理推导、VGG-16 全卷积化及跳跃连接结构分析，并整理了基于 MindSpore 的数据读取、评估指标定义与推理可视化代码流程。由于【如实填写当前卡点，例如：云端算力代金券尚未领完 / PASCAL VOC 数据集及依赖环境尚未部署完成】，目前停留在代码与流程整理阶段，尚缺实际运行输出的评估指标与分割对比图。待算力环境就绪后，将重点补充加载 `FCN8s.ckpt` 权重后的验证集 Mean IoU 评测与推理可视化结果。
