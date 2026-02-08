# 项目1: MNIST 手写数字识别

> 📅 **预计时间**：2-3天
> 🎯 **目标**：完成第一个深度学习项目，掌握完整训练流程
> 💻 **硬件**：RTX 5060 Laptop 8GB

---

## 📚 项目概述

MNIST 是深度学习的"Hello World"，包含 60,000 个训练样本和 10,000 个测试样本的手写数字（0-9）。

### 项目目标

1. 实现一个 CNN 模型识别手写数字
2. 达到 99%+ 的测试准确率
3. 学习完整的训练和评估流程
4. 掌握模型保存和加载

---

## 步骤 1: 环境准备

```python
import torch
import torch.nn as nn
import torch.optim as optim
from torchvision import datasets, transforms
from torch.utils.data import DataLoader
import matplotlib.pyplot as plt
import numpy as np

# 检查设备
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
print(f'使用设备: {device}')
if torch.cuda.is_available():
    print(f'GPU: {torch.cuda.get_device_name(0)}')
    print(f'显存: {torch.cuda.get_device_properties(0).total_memory / 1024**3:.2f} GB')
```

---

## 步骤 2: 数据加载

```python
# 数据预处理
transform = transforms.Compose([
    transforms.ToTensor(),
    transforms.Normalize((0.1307,), (0.3081,))  # MNIST 的均值和标准差
])

# 加载数据集
train_dataset = datasets.MNIST(
    root='./data',
    train=True,
    download=True,
    transform=transform
)

test_dataset = datasets.MNIST(
    root='./data',
    train=False,
    download=True,
    transform=transform
)

# 创建 DataLoader
train_loader = DataLoader(
    train_dataset,
    batch_size=128,
    shuffle=True,
    num_workers=2,
    pin_memory=True
)

test_loader = DataLoader(
    test_dataset,
    batch_size=1000,
    shuffle=False,
    num_workers=2,
    pin_memory=True
)

print(f'训练样本数: {len(train_dataset)}')
print(f'测试样本数: {len(test_dataset)}')
```

### 可视化数据

```python
def visualize_samples(dataset, num_samples=8):
    """可视化样本"""
    fig, axes = plt.subplots(2, 4, figsize=(12, 6))
    indices = np.random.choice(len(dataset), num_samples, replace=False)

    for i, idx in enumerate(indices):
        image, label = dataset[idx]
        row, col = i // 4, i % 4
        axes[row, col].imshow(image.squeeze().numpy(), cmap='gray')
        axes[row, col].set_title(f'Label: {label}')
        axes[row, col].axis('off')

    plt.tight_layout()
    plt.savefig('mnist_samples.png')
    plt.show()

visualize_samples(train_dataset)
```

---

## 步骤 3: 定义模型

```python
class MNISTNet(nn.Module):
    def __init__(self):
        super(MNISTNet, self).__init__()

        # 特征提取
        self.features = nn.Sequential(
            # 第一层
            nn.Conv2d(1, 32, kernel_size=3, padding=1),
            nn.BatchNorm2d(32),
            nn.ReLU(inplace=True),
            nn.Conv2d(32, 32, kernel_size=3, padding=1),
            nn.BatchNorm2d(32),
            nn.ReLU(inplace=True),
            nn.MaxPool2d(2, 2),
            nn.Dropout2d(0.25),

            # 第二层
            nn.Conv2d(32, 64, kernel_size=3, padding=1),
            nn.BatchNorm2d(64),
            nn.ReLU(inplace=True),
            nn.Conv2d(64, 64, kernel_size=3, padding=1),
            nn.BatchNorm2d(64),
            nn.ReLU(inplace=True),
            nn.MaxPool2d(2, 2),
            nn.Dropout2d(0.25),
        )

        # 分类器
        self.classifier = nn.Sequential(
            nn.Linear(64 * 7 * 7, 512),
            nn.ReLU(inplace=True),
            nn.Dropout(0.5),
            nn.Linear(512, 10)
        )

    def forward(self, x):
        x = self.features(x)
        x = x.view(x.size(0), -1)
        x = self.classifier(x)
        return x

# 创建模型
model = MNISTNet().to(device)
print(model)

# 计算参数量
total_params = sum(p.numel() for p in model.parameters())
trainable_params = sum(p.numel() for p in model.parameters() if p.requires_grad)
print(f'总参数量: {total_params:,}')
print(f'可训练参数: {trainable_params:,}')
```

---

## 步骤 4: 训练函数

```python
from torch.cuda.amp import autocast, GradScaler

def train_epoch(model, train_loader, criterion, optimizer, device, scaler):
    """训练一个 epoch"""
    model.train()
    running_loss = 0.0
    correct = 0
    total = 0

    for batch_idx, (data, target) in enumerate(train_loader):
        data, target = data.to(device), target.to(device)

        optimizer.zero_grad()

        # 混合精度训练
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

        if batch_idx % 100 == 0:
            print(f'  Batch {batch_idx}/{len(train_loader)}, '
                  f'Loss: {loss.item():.4f}, '
                  f'Acc: {100.*correct/total:.2f}%')

    epoch_loss = running_loss / len(train_loader)
    epoch_acc = 100. * correct / total

    return epoch_loss, epoch_acc

def validate(model, test_loader, criterion, device):
    """验证模型"""
    model.eval()
    test_loss = 0.0
    correct = 0
    total = 0

    with torch.no_grad():
        for data, target in test_loader:
            data, target = data.to(device), target.to(device)

            output = model(data)
            loss = criterion(output, target)

            test_loss += loss.item()
            _, predicted = output.max(1)
            total += target.size(0)
            correct += predicted.eq(target).sum().item()

    test_loss /= len(test_loader)
    test_acc = 100. * correct / total

    return test_loss, test_acc
```

---

## 步骤 5: 完整训练循环

```python
def train_model(model, train_loader, test_loader, num_epochs=20):
    """完整训练流程"""
    # 损失函数和优化器
    criterion = nn.CrossEntropyLoss()
    optimizer = optim.Adam(model.parameters(), lr=0.001)
    scheduler = optim.lr_scheduler.StepLR(optimizer, step_size=10, gamma=0.1)
    scaler = GradScaler()

    # 记录历史
    history = {
        'train_loss': [],
        'train_acc': [],
        'test_loss': [],
        'test_acc': []
    }

    best_acc = 0.0

    for epoch in range(num_epochs):
        print(f'\nEpoch {epoch+1}/{num_epochs}')
        print('-' * 50)

        # 训练
        train_loss, train_acc = train_epoch(
            model, train_loader, criterion, optimizer, device, scaler
        )

        # 验证
        test_loss, test_acc = validate(model, test_loader, criterion, device)

        # 更新学习率
        scheduler.step()

        # 记录
        history['train_loss'].append(train_loss)
        history['train_acc'].append(train_acc)
        history['test_loss'].append(test_loss)
        history['test_acc'].append(test_acc)

        print(f'Train Loss: {train_loss:.4f}, Train Acc: {train_acc:.2f}%')
        print(f'Test Loss: {test_loss:.4f}, Test Acc: {test_acc:.2f}%')

        # 保存最佳模型
        if test_acc > best_acc:
            best_acc = test_acc
            torch.save({
                'epoch': epoch,
                'model_state_dict': model.state_dict(),
                'optimizer_state_dict': optimizer.state_dict(),
                'test_acc': test_acc,
            }, 'best_mnist_model.pth')
            print(f'✓ 保存最佳模型 (Acc: {best_acc:.2f}%)')

    return history

# 开始训练
history = train_model(model, train_loader, test_loader, num_epochs=20)
```

---

## 步骤 6: 可视化结果

```python
def plot_training_history(history):
    """绘制训练曲线"""
    fig, axes = plt.subplots(1, 2, figsize=(14, 5))

    # 损失曲线
    axes[0].plot(history['train_loss'], label='Train Loss')
    axes[0].plot(history['test_loss'], label='Test Loss')
    axes[0].set_xlabel('Epoch')
    axes[0].set_ylabel('Loss')
    axes[0].set_title('Training and Test Loss')
    axes[0].legend()
    axes[0].grid(True)

    # 准确率曲线
    axes[1].plot(history['train_acc'], label='Train Acc')
    axes[1].plot(history['test_acc'], label='Test Acc')
    axes[1].set_xlabel('Epoch')
    axes[1].set_ylabel('Accuracy (%)')
    axes[1].set_title('Training and Test Accuracy')
    axes[1].legend()
    axes[1].grid(True)

    plt.tight_layout()
    plt.savefig('training_history.png', dpi=300)
    plt.show()

plot_training_history(history)
```

### 可视化预测结果

```python
def visualize_predictions(model, test_loader, num_samples=16):
    """可视化预测结果"""
    model.eval()

    # 获取一批数据
    data_iter = iter(test_loader)
    images, labels = next(data_iter)
    images, labels = images.to(device), labels.to(device)

    # 预测
    with torch.no_grad():
        outputs = model(images)
        _, predicted = outputs.max(1)

    # 可视化
    fig, axes = plt.subplots(4, 4, figsize=(12, 12))
    indices = np.random.choice(len(images), num_samples, replace=False)

    for i, idx in enumerate(indices):
        row, col = i // 4, i % 4
        image = images[idx].cpu().squeeze().numpy()
        true_label = labels[idx].item()
        pred_label = predicted[idx].item()

        axes[row, col].imshow(image, cmap='gray')
        color = 'green' if true_label == pred_label else 'red'
        axes[row, col].set_title(f'True: {true_label}, Pred: {pred_label}',
                                color=color, fontsize=12)
        axes[row, col].axis('off')

    plt.tight_layout()
    plt.savefig('predictions.png', dpi=300)
    plt.show()

# 加载最佳模型
checkpoint = torch.load('best_mnist_model.pth')
model.load_state_dict(checkpoint['model_state_dict'])
print(f"加载模型，测试准确率: {checkpoint['test_acc']:.2f}%")

visualize_predictions(model, test_loader)
```

### 混淆矩阵

```python
from sklearn.metrics import confusion_matrix
import seaborn as sns

def plot_confusion_matrix(model, test_loader):
    """绘制混淆矩阵"""
    model.eval()
    all_preds = []
    all_labels = []

    with torch.no_grad():
        for data, target in test_loader:
            data, target = data.to(device), target.to(device)
            output = model(data)
            _, predicted = output.max(1)

            all_preds.extend(predicted.cpu().numpy())
            all_labels.extend(target.cpu().numpy())

    cm = confusion_matrix(all_labels, all_preds)

    plt.figure(figsize=(10, 8))
    sns.heatmap(cm, annot=True, fmt='d', cmap='Blues',
                xticklabels=range(10), yticklabels=range(10))
    plt.xlabel('Predicted')
    plt.ylabel('True')
    plt.title('Confusion Matrix')
    plt.savefig('confusion_matrix.png', dpi=300)
    plt.show()

plot_confusion_matrix(model, test_loader)
```

---

## 步骤 7: 模型推理

```python
def predict_single_image(model, image_path):
    """预测单张图像"""
    from PIL import Image

    # 加载和预处理图像
    image = Image.open(image_path).convert('L')
    transform = transforms.Compose([
        transforms.Resize((28, 28)),
        transforms.ToTensor(),
        transforms.Normalize((0.1307,), (0.3081,))
    ])
    image_tensor = transform(image).unsqueeze(0).to(device)

    # 预测
    model.eval()
    with torch.no_grad():
        output = model(image_tensor)
        probs = torch.softmax(output, dim=1)
        pred = output.argmax(dim=1).item()
        confidence = probs[0][pred].item()

    return pred, confidence

# 使用示例
# pred, conf = predict_single_image(model, 'my_digit.png')
# print(f'预测: {pred}, 置信度: {conf:.2%}')
```

---

## 项目总结

### 完成的任务

- ✅ 实现了 CNN 模型
- ✅ 完成了数据加载和预处理
- ✅ 实现了完整的训练和验证流程
- ✅ 达到了 99%+ 的测试准确率
- ✅ 保存和加载模型
- ✅ 可视化了训练过程和结果

### 学到的技能

1. **PyTorch 基础**：模型定义、训练循环、数据加载
2. **CNN 架构**：卷积层、池化层、批归一化
3. **训练技巧**：学习率调度、混合精度训练
4. **模型评估**：准确率、混淆矩阵
5. **可视化**：训练曲线、预测结果

### 下一步改进

1. **数据增强**：添加旋转、缩放等
2. **模型优化**：尝试不同的架构
3. **超参数调优**：学习率、batch size 等
4. **集成学习**：多个模型投票

---

## 🎯 检验标准

- ✅ 测试准确率 > 99%
- ✅ 代码结构清晰，有注释
- ✅ 包含完整的训练和评估流程
- ✅ 有可视化和分析结果

---

## ⏭️ 下一步

[32-项目2-TSP神经求解器](./32-项目2-TSP神经求解器.md)
