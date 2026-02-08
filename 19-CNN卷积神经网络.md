# CNN 卷积神经网络

> 📅 **预计学习时间**：4-5天
> 🎯 **学习目标**：掌握卷积神经网络的原理和实践
> 💻 **硬件**：RTX 5060 Laptop 8GB

---

## 📚 目录

1. [卷积操作基础](#卷积操作基础)
2. [CNN 架构](#cnn-架构)
3. [经典 CNN 模型](#经典-cnn-模型)
4. [PyTorch 实现](#pytorch-实现)
5. [图像分类实战](#图像分类实战)

---

## 卷积操作基础

### 什么是卷积

卷积是一种数学运算，在图像处理中用于**特征提取**。

### 卷积核（Kernel/Filter）

```python
import torch
import torch.nn as nn
import matplotlib.pyplot as plt
import numpy as np

# 简单的卷积核示例
# 边缘检测核
edge_kernel = torch.tensor([
    [-1, -1, -1],
    [-1,  8, -1],
    [-1, -1, -1]
], dtype=torch.float32)

# 模糊核
blur_kernel = torch.tensor([
    [1/9, 1/9, 1/9],
    [1/9, 1/9, 1/9],
    [1/9, 1/9, 1/9]
], dtype=torch.float32)
```

### 卷积操作

```python
# 手动实现卷积
def conv2d_manual(input, kernel, stride=1, padding=0):
    """
    手动实现 2D 卷积
    """
    batch_size, in_channels, in_h, in_w = input.shape
    out_channels, _, k_h, k_w = kernel.shape

    # 计算输出尺寸
    out_h = (in_h + 2 * padding - k_h) // stride + 1
    out_w = (in_w + 2 * padding - k_w) // stride + 1

    # 添加 padding
    if padding > 0:
        input = torch.nn.functional.pad(input, (padding, padding, padding, padding))

    output = torch.zeros(batch_size, out_channels, out_h, out_w)

    for b in range(batch_size):
        for oc in range(out_channels):
            for oh in range(out_h):
                for ow in range(out_w):
                    h_start = oh * stride
                    w_start = ow * stride
                    h_end = h_start + k_h
                    w_end = w_start + k_w

                    # 卷积运算
                    output[b, oc, oh, ow] = torch.sum(
                        input[b, :, h_start:h_end, w_start:w_end] * kernel[oc]
                    )

    return output

# 使用 PyTorch 的卷积
conv = nn.Conv2d(in_channels=1, out_channels=1, kernel_size=3, stride=1, padding=1)
```

---

## CNN 架构

### 基本组件

#### 1. 卷积层（Convolutional Layer）

```python
# 卷积层参数
conv = nn.Conv2d(
    in_channels=3,      # 输入通道数（RGB 图像为 3）
    out_channels=64,    # 输出通道数（卷积核数量）
    kernel_size=3,      # 卷积核大小
    stride=1,          # 步长
    padding=1           # 填充
)

# 输出尺寸计算
# output_size = (input_size + 2*padding - kernel_size) / stride + 1
```

#### 2. 池化层（Pooling Layer）

```python
# 最大池化
max_pool = nn.MaxPool2d(kernel_size=2, stride=2)

# 平均池化
avg_pool = nn.AvgPool2d(kernel_size=2, stride=2)

# 自适应池化
adaptive_pool = nn.AdaptiveAvgPool2d((1, 1))
```

#### 3. 激活函数

```python
# ReLU（最常用）
relu = nn.ReLU(inplace=True)

# Leaky ReLU
leaky_relu = nn.LeakyReLU(0.1)

# GELU（Transformer 常用）
gelu = nn.GELU()
```

#### 4. 批归一化（Batch Normalization）

```python
bn = nn.BatchNorm2d(num_features=64)
```

#### 5. Dropout

```python
dropout = nn.Dropout2d(p=0.5)
```

### 完整 CNN 示例

```python
class SimpleCNN(nn.Module):
    def __init__(self, num_classes=10):
        super(SimpleCNN, self).__init__()

        # 特征提取层
        self.features = nn.Sequential(
            # 第一层
            nn.Conv2d(3, 32, kernel_size=3, padding=1),
            nn.BatchNorm2d(32),
            nn.ReLU(inplace=True),
            nn.MaxPool2d(2, 2),

            # 第二层
            nn.Conv2d(32, 64, kernel_size=3, padding=1),
            nn.BatchNorm2d(64),
            nn.ReLU(inplace=True),
            nn.MaxPool2d(2, 2),

            # 第三层
            nn.Conv2d(64, 128, kernel_size=3, padding=1),
            nn.BatchNorm2d(128),
            nn.ReLU(inplace=True),
            nn.MaxPool2d(2, 2),
        )

        # 分类层
        self.classifier = nn.Sequential(
            nn.AdaptiveAvgPool2d((1, 1)),
            nn.Flatten(),
            nn.Linear(128, 64),
            nn.ReLU(inplace=True),
            nn.Dropout(0.5),
            nn.Linear(64, num_classes)
        )

    def forward(self, x):
        x = self.features(x)
        x = self.classifier(x)
        return x

# 测试
model = SimpleCNN(num_classes=10)
x = torch.randn(32, 3, 32, 32)  # batch_size=32, CIFAR-10
output = model(x)
print(f"输出形状: {output.shape}")  # (32, 10)
```

---

## 经典 CNN 模型

### 1. LeNet-5（1998）

```python
class LeNet5(nn.Module):
    def __init__(self, num_classes=10):
        super(LeNet5, self).__init__()
        self.conv1 = nn.Conv2d(1, 6, kernel_size=5)
        self.pool1 = nn.MaxPool2d(2, 2)
        self.conv2 = nn.Conv2d(6, 16, kernel_size=5)
        self.pool2 = nn.MaxPool2d(2, 2)
        self.fc1 = nn.Linear(16 * 5 * 5, 120)
        self.fc2 = nn.Linear(120, 84)
        self.fc3 = nn.Linear(84, num_classes)

    def forward(self, x):
        x = self.pool1(torch.relu(self.conv1(x)))
        x = self.pool2(torch.relu(self.conv2(x)))
        x = x.view(x.size(0), -1)
        x = torch.relu(self.fc1(x))
        x = torch.relu(self.fc2(x))
        x = self.fc3(x)
        return x
```

### 2. ResNet（残差网络）

```python
class BasicBlock(nn.Module):
    """ResNet 基础块"""
    expansion = 1

    def __init__(self, in_channels, out_channels, stride=1):
        super(BasicBlock, self).__init__()
        self.conv1 = nn.Conv2d(in_channels, out_channels, 3, stride, 1, bias=False)
        self.bn1 = nn.BatchNorm2d(out_channels)
        self.conv2 = nn.Conv2d(out_channels, out_channels, 3, 1, 1, bias=False)
        self.bn2 = nn.BatchNorm2d(out_channels)

        # 残差连接
        self.shortcut = nn.Sequential()
        if stride != 1 or in_channels != out_channels:
            self.shortcut = nn.Sequential(
                nn.Conv2d(in_channels, out_channels, 1, stride, bias=False),
                nn.BatchNorm2d(out_channels)
            )

    def forward(self, x):
        out = torch.relu(self.bn1(self.conv1(x)))
        out = self.bn2(self.conv2(out))
        out += self.shortcut(x)  # 残差连接
        out = torch.relu(out)
        return out

class ResNet(nn.Module):
    def __init__(self, block, num_blocks, num_classes=10):
        super(ResNet, self).__init__()
        self.in_channels = 64

        self.conv1 = nn.Conv2d(3, 64, 7, 2, 3, bias=False)
        self.bn1 = nn.BatchNorm2d(64)
        self.maxpool = nn.MaxPool2d(3, 2, 1)

        self.layer1 = self._make_layer(block, 64, num_blocks[0], stride=1)
        self.layer2 = self._make_layer(block, 128, num_blocks[1], stride=2)
        self.layer3 = self._make_layer(block, 256, num_blocks[2], stride=2)
        self.layer4 = self._make_layer(block, 512, num_blocks[3], stride=2)

        self.avgpool = nn.AdaptiveAvgPool2d((1, 1))
        self.fc = nn.Linear(512 * block.expansion, num_classes)

    def _make_layer(self, block, out_channels, num_blocks, stride):
        layers = []
        layers.append(block(self.in_channels, out_channels, stride))
        self.in_channels = out_channels * block.expansion
        for _ in range(1, num_blocks):
            layers.append(block(self.in_channels, out_channels))
        return nn.Sequential(*layers)

    def forward(self, x):
        x = torch.relu(self.bn1(self.conv1(x)))
        x = self.maxpool(x)
        x = self.layer1(x)
        x = self.layer2(x)
        x = self.layer3(x)
        x = self.layer4(x)
        x = self.avgpool(x)
        x = x.view(x.size(0), -1)
        x = self.fc(x)
        return x

def ResNet18():
    return ResNet(BasicBlock, [2, 2, 2, 2])
```

### 3. 使用预训练模型

```python
import torchvision.models as models

# 加载预训练 ResNet
resnet18 = models.resnet18(pretrained=True)

# 修改最后一层（适应新的类别数）
num_classes = 10
resnet18.fc = nn.Linear(resnet18.fc.in_features, num_classes)

# 冻结部分层（只训练最后几层）
for param in resnet18.parameters():
    param.requires_grad = False

for param in resnet18.layer4.parameters():
    param.requires_grad = True

for param in resnet18.fc.parameters():
    param.requires_grad = True
```

---

## PyTorch 实现

### 完整的训练脚本

```python
import torch
import torch.nn as nn
import torch.optim as optim
from torchvision import datasets, transforms
from torch.utils.data import DataLoader
from torch.cuda.amp import autocast, GradScaler

def train_cnn(model, train_loader, val_loader, num_epochs=50, device='cuda'):
    """训练 CNN 模型"""
    model = model.to(device)
    criterion = nn.CrossEntropyLoss()
    optimizer = optim.Adam(model.parameters(), lr=0.001)
    scheduler = optim.lr_scheduler.StepLR(optimizer, step_size=20, gamma=0.1)
    scaler = GradScaler()

    best_acc = 0.0
    history = {'train_loss': [], 'train_acc': [], 'val_acc': []}

    for epoch in range(num_epochs):
        # 训练阶段
        model.train()
        running_loss = 0.0
        correct = 0
        total = 0

        for batch_idx, (data, target) in enumerate(train_loader):
            data, target = data.to(device), target.to(device)

            optimizer.zero_grad()

            with autocast():
                output = model(data)
                loss = criterion(output, target)

            scaler.scale(loss).backward()
            scaler.step(optimizer)
            scaler.update()

            running_loss += loss.item()
            _, predicted = output.max(1)
            total += target.size(0)
            correct += predicted.eq(target).sum().item()

        train_loss = running_loss / len(train_loader)
        train_acc = 100. * correct / total

        # 验证阶段
        val_acc = validate(model, val_loader, device)

        scheduler.step()

        history['train_loss'].append(train_loss)
        history['train_acc'].append(train_acc)
        history['val_acc'].append(val_acc)

        print(f'Epoch {epoch+1}/{num_epochs}')
        print(f'  Train Loss: {train_loss:.4f}, Train Acc: {train_acc:.2f}%')
        print(f'  Val Acc: {val_acc:.2f}%')

        # 保存最佳模型
        if val_acc > best_acc:
            best_acc = val_acc
            torch.save(model.state_dict(), 'best_model.pth')
            print(f'  ✓ 保存最佳模型 (Acc: {best_acc:.2f}%)')

    return history

def validate(model, val_loader, device):
    """验证模型"""
    model.eval()
    correct = 0
    total = 0

    with torch.no_grad():
        for data, target in val_loader:
            data, target = data.to(device), target.to(device)
            output = model(data)
            _, predicted = output.max(1)
            total += target.size(0)
            correct += predicted.eq(target).sum().item()

    return 100. * correct / total
```

---

## 图像分类实战

### CIFAR-10 分类

```python
# 数据准备
transform_train = transforms.Compose([
    transforms.RandomCrop(32, padding=4),
    transforms.RandomHorizontalFlip(),
    transforms.ToTensor(),
    transforms.Normalize((0.4914, 0.4822, 0.4465), (0.2023, 0.1994, 0.2010))
])

transform_test = transforms.Compose([
    transforms.ToTensor(),
    transforms.Normalize((0.4914, 0.4822, 0.4465), (0.2023, 0.1994, 0.2010))
])

train_dataset = datasets.CIFAR10('./data', train=True, download=True, transform=transform_train)
test_dataset = datasets.CIFAR10('./data', train=False, transform=transform_test)

train_loader = DataLoader(train_dataset, batch_size=128, shuffle=True, num_workers=4, pin_memory=True)
test_loader = DataLoader(test_dataset, batch_size=1000, shuffle=False, num_workers=4, pin_memory=True)

# 创建模型
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
model = ResNet18().to(device)

# 训练
history = train_cnn(model, train_loader, test_loader, num_epochs=50, device=device)

# 可视化训练曲线
import matplotlib.pyplot as plt

plt.figure(figsize=(12, 4))
plt.subplot(1, 2, 1)
plt.plot(history['train_loss'])
plt.title('Training Loss')
plt.xlabel('Epoch')
plt.ylabel('Loss')

plt.subplot(1, 2, 2)
plt.plot(history['train_acc'], label='Train')
plt.plot(history['val_acc'], label='Val')
plt.title('Accuracy')
plt.xlabel('Epoch')
plt.ylabel('Accuracy (%)')
plt.legend()
plt.tight_layout()
plt.savefig('training_history.png')
plt.show()
```

### 可视化特征图

```python
def visualize_features(model, image, layer_name='conv1'):
    """可视化卷积层的特征图"""
    model.eval()

    # 注册钩子
    activations = {}
    def hook(name):
        def fn(module, input, output):
            activations[name] = output.detach()
        return fn

    # 为指定层注册钩子
    for name, module in model.named_modules():
        if name == layer_name:
            module.register_forward_hook(hook(name))

    # 前向传播
    with torch.no_grad():
        _ = model(image.unsqueeze(0))

    # 可视化
    if layer_name in activations:
        features = activations[layer_name][0]  # 取第一个样本
        n_features = features.size(0)

        fig, axes = plt.subplots(4, 8, figsize=(16, 8))
        for i in range(min(n_features, 32)):
            row, col = i // 8, i % 8
            axes[row, col].imshow(features[i].cpu().numpy(), cmap='viridis')
            axes[row, col].axis('off')

        plt.tight_layout()
        plt.savefig(f'features_{layer_name}.png')
        plt.show()

# 使用
sample_image, _ = train_dataset[0]
visualize_features(model, sample_image, 'conv1')
```

---

## 针对 8GB 显存的优化

```python
# 1. 使用较小的模型
model = ResNet18()  # 而不是 ResNet50

# 2. 减小 batch size
batch_size = 64  # 而不是 128

# 3. 使用混合精度
scaler = GradScaler()
with autocast():
    output = model(data)
    loss = criterion(output, target)

# 4. 梯度累积
accumulation_steps = 2
for i, (data, target) in enumerate(train_loader):
    loss = criterion(model(data), target) / accumulation_steps
    loss.backward()

    if (i + 1) % accumulation_steps == 0:
        optimizer.step()
        optimizer.zero_grad()

# 5. 使用更小的图像尺寸
transform = transforms.Compose([
    transforms.Resize(224),  # 而不是 256
    transforms.ToTensor(),
])
```

---

## 🎯 检验标准

- ✅ 理解卷积操作和 CNN 架构
- ✅ 能实现基本的 CNN 模型
- ✅ 掌握 ResNet 等经典架构
- ✅ 完成 CIFAR-10 图像分类项目
- ✅ 针对 8GB 显存优化训练

---

## 📚 参考资源

1. **LeNet-5** - LeCun et al., 1998
2. **AlexNet** - Krizhevsky et al., 2012
3. **ResNet** - He et al., 2016
4. **PyTorch 官方教程**

---

## ⏭️ 下一步

[20-RNN循环神经网络](./20-RNN循环神经网络.md)
