# PyTorch 框架深入

> 📅 **预计学习时间**：5-7天
> 🎯 **学习目标**：掌握 PyTorch 核心概念和实践技巧
> 💻 **硬件**：RTX 5060 Laptop 8GB

---

## 📚 目录

1. [张量操作](#张量操作)
2. [自动微分](#自动微分)
3. [神经网络模块](#神经网络模块)
4. [数据加载](#数据加载)
5. [训练循环](#训练循环)
6. [模型保存与加载](#模型保存与加载)
7. [GPU 优化](#gpu-优化)

---

## 张量操作

```python
import torch

# 创建张量
x = torch.tensor([1, 2, 3, 4, 5])
y = torch.zeros(3, 4)
z = torch.ones(2, 3)
w = torch.randn(3, 3)  # 正态分布

# 查看属性
print(x.shape)      # torch.Size([5])
print(x.dtype)      # torch.int64
print(x.device)     # cpu

# 转移到 GPU
if torch.cuda.is_available():
    x_gpu = x.cuda()
    # 或者
    x_gpu = x.to('cuda')
    print(x_gpu.device)  # cuda:0

# 张量运算
a = torch.tensor([1.0, 2.0, 3.0])
b = torch.tensor([4.0, 5.0, 6.0])

print(a + b)           # 加法
print(a * b)           # 元素乘法
print(torch.dot(a, b)) # 点积

# 矩阵运算
A = torch.randn(3, 4)
B = torch.randn(4, 5)
C = torch.mm(A, B)     # 矩阵乘法
print(C.shape)         # torch.Size([3, 5])

# 索引和切片
x = torch.randn(4, 5)
print(x[0])            # 第一行
print(x[:, 0])         # 第一列
print(x[1:3, 2:4])     # 子矩阵

# 改变形状
x = torch.randn(12)
y = x.view(3, 4)       # 重塑为 3x4
z = x.view(-1, 2)      # 自动计算维度
```

---

## 自动微分

```python
import torch

# 创建需要梯度的张量
x = torch.tensor([2.0], requires_grad=True)
y = torch.tensor([3.0], requires_grad=True)

# 前向传播
z = x**2 + y**3
print(z)  # tensor([35.], grad_fn=<AddBackward0>)

# 反向传播
z.backward()

# 查看梯度
print(x.grad)  # dz/dx = 2x = 4
print(y.grad)  # dz/dy = 3y^2 = 27

# 梯度清零
x.grad.zero_()
y.grad.zero_()

# 禁用梯度计算（推理时）
with torch.no_grad():
    z = x**2 + y**3
    print(z.requires_grad)  # False
```

---

## 神经网络模块

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

# 定义简单网络
class SimpleNet(nn.Module):
    def __init__(self, input_size, hidden_size, output_size):
        super(SimpleNet, self).__init__()
        self.fc1 = nn.Linear(input_size, hidden_size)
        self.fc2 = nn.Linear(hidden_size, output_size)

    def forward(self, x):
        x = F.relu(self.fc1(x))
        x = self.fc2(x)
        return x

# 创建模型
model = SimpleNet(784, 128, 10)
print(model)

# 查看参数
for name, param in model.named_parameters():
    print(f"{name}: {param.shape}")

# 前向传播
x = torch.randn(32, 784)  # batch_size=32
output = model(x)
print(output.shape)  # torch.Size([32, 10])

# 常用层
conv = nn.Conv2d(3, 64, kernel_size=3, padding=1)
pool = nn.MaxPool2d(2, 2)
bn = nn.BatchNorm2d(64)
dropout = nn.Dropout(0.5)
```

---

## 数据加载

```python
import torch
from torch.utils.data import Dataset, DataLoader
from torchvision import datasets, transforms

# 自定义数据集
class CustomDataset(Dataset):
    def __init__(self, data, labels):
        self.data = data
        self.labels = labels

    def __len__(self):
        return len(self.data)

    def __getitem__(self, idx):
        return self.data[idx], self.labels[idx]

# 使用内置数据集
transform = transforms.Compose([
    transforms.ToTensor(),
    transforms.Normalize((0.5,), (0.5,))
])

train_dataset = datasets.MNIST(
    root='./data',
    train=True,
    download=True,
    transform=transform
)

# 创建 DataLoader
train_loader = DataLoader(
    train_dataset,
    batch_size=32,
    shuffle=True,
    num_workers=2
)

# 迭代数据
for batch_idx, (data, target) in enumerate(train_loader):
    print(f"Batch {batch_idx}: {data.shape}, {target.shape}")
    break
```

---

## 训练循环

```python
import torch
import torch.nn as nn
import torch.optim as optim

# 定义模型
model = SimpleNet(784, 128, 10)
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
model = model.to(device)

# 定义损失函数和优化器
criterion = nn.CrossEntropyLoss()
optimizer = optim.Adam(model.parameters(), lr=0.001)

# 训练函数
def train(model, train_loader, criterion, optimizer, device):
    model.train()
    running_loss = 0.0
    correct = 0
    total = 0

    for batch_idx, (data, target) in enumerate(train_loader):
        # 转移到 GPU
        data, target = data.to(device), target.to(device)

        # 前向传播
        optimizer.zero_grad()
        output = model(data)
        loss = criterion(output, target)

        # 反向传播
        loss.backward()
        optimizer.step()

        # 统计
        running_loss += loss.item()
        _, predicted = output.max(1)
        total += target.size(0)
        correct += predicted.eq(target).sum().item()

        if batch_idx % 100 == 0:
            print(f'Batch {batch_idx}, Loss: {loss.item():.4f}')

    accuracy = 100. * correct / total
    avg_loss = running_loss / len(train_loader)
    return avg_loss, accuracy

# 验证函数
def validate(model, val_loader, criterion, device):
    model.eval()
    running_loss = 0.0
    correct = 0
    total = 0

    with torch.no_grad():
        for data, target in val_loader:
            data, target = data.to(device), target.to(device)
            output = model(data)
            loss = criterion(output, target)

            running_loss += loss.item()
            _, predicted = output.max(1)
            total += target.size(0)
            correct += predicted.eq(target).sum().item()

    accuracy = 100. * correct / total
    avg_loss = running_loss / len(val_loader)
    return avg_loss, accuracy

# 完整训练循环
num_epochs = 10
for epoch in range(num_epochs):
    train_loss, train_acc = train(model, train_loader, criterion, optimizer, device)
    val_loss, val_acc = validate(model, val_loader, criterion, device)

    print(f'Epoch {epoch+1}/{num_epochs}')
    print(f'Train Loss: {train_loss:.4f}, Train Acc: {train_acc:.2f}%')
    print(f'Val Loss: {val_loss:.4f}, Val Acc: {val_acc:.2f}%')
```

---

## 模型保存与加载

```python
import torch

# 保存整个模型
torch.save(model, 'model.pth')
model = torch.load('model.pth')

# 只保存参数（推荐）
torch.save(model.state_dict(), 'model_weights.pth')
model.load_state_dict(torch.load('model_weights.pth'))

# 保存训练状态
checkpoint = {
    'epoch': epoch,
    'model_state_dict': model.state_dict(),
    'optimizer_state_dict': optimizer.state_dict(),
    'loss': loss,
}
torch.save(checkpoint, 'checkpoint.pth')

# 加载训练状态
checkpoint = torch.load('checkpoint.pth')
model.load_state_dict(checkpoint['model_state_dict'])
optimizer.load_state_dict(checkpoint['optimizer_state_dict'])
epoch = checkpoint['epoch']
loss = checkpoint['loss']
```

---

## GPU 优化（针对 RTX 5060 8GB）

```python
import torch

# 1. 检查 CUDA
print(f"CUDA Available: {torch.cuda.is_available()}")
print(f"CUDA Version: {torch.version.cuda}")
print(f"GPU: {torch.cuda.get_device_name(0)}")
print(f"Memory: {torch.cuda.get_device_properties(0).total_memory / 1024**3:.2f} GB")

# 2. 混合精度训练（节省显存）
from torch.cuda.amp import autocast, GradScaler

scaler = GradScaler()

for data, target in train_loader:
    data, target = data.to(device), target.to(device)

    optimizer.zero_grad()

    # 自动混合精度
    with autocast():
        output = model(data)
        loss = criterion(output, target)

    # 缩放梯度
    scaler.scale(loss).backward()
    scaler.step(optimizer)
    scaler.update()

# 3. 梯度累积（模拟大 batch）
accumulation_steps = 4

for i, (data, target) in enumerate(train_loader):
    data, target = data.to(device), target.to(device)

    output = model(data)
    loss = criterion(output, target)
    loss = loss / accumulation_steps
    loss.backward()

    if (i + 1) % accumulation_steps == 0:
        optimizer.step()
        optimizer.zero_grad()

# 4. 显存管理
torch.cuda.empty_cache()  # 清理缓存

# 5. 数据预加载
train_loader = DataLoader(
    dataset,
    batch_size=32,
    shuffle=True,
    num_workers=4,
    pin_memory=True  # 加速数据传输
)

# 6. 监控显存
print(f"Allocated: {torch.cuda.memory_allocated() / 1024**3:.2f} GB")
print(f"Cached: {torch.cuda.memory_reserved() / 1024**3:.2f} GB")
```

---

## 实践项目：MNIST 分类器

```python
import torch
import torch.nn as nn
import torch.optim as optim
from torchvision import datasets, transforms
from torch.utils.data import DataLoader

# 1. 定义模型
class MNISTNet(nn.Module):
    def __init__(self):
        super(MNISTNet, self).__init__()
        self.conv1 = nn.Conv2d(1, 32, 3, 1)
        self.conv2 = nn.Conv2d(32, 64, 3, 1)
        self.dropout1 = nn.Dropout(0.25)
        self.dropout2 = nn.Dropout(0.5)
        self.fc1 = nn.Linear(9216, 128)
        self.fc2 = nn.Linear(128, 10)

    def forward(self, x):
        x = self.conv1(x)
        x = F.relu(x)
        x = self.conv2(x)
        x = F.relu(x)
        x = F.max_pool2d(x, 2)
        x = self.dropout1(x)
        x = torch.flatten(x, 1)
        x = self.fc1(x)
        x = F.relu(x)
        x = self.dropout2(x)
        x = self.fc2(x)
        return F.log_softmax(x, dim=1)

# 2. 准备数据
transform = transforms.Compose([
    transforms.ToTensor(),
    transforms.Normalize((0.1307,), (0.3081,))
])

train_dataset = datasets.MNIST('./data', train=True, download=True, transform=transform)
test_dataset = datasets.MNIST('./data', train=False, transform=transform)

train_loader = DataLoader(train_dataset, batch_size=64, shuffle=True)
test_loader = DataLoader(test_dataset, batch_size=1000, shuffle=False)

# 3. 训练
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
model = MNISTNet().to(device)
optimizer = optim.Adam(model.parameters(), lr=0.001)
criterion = nn.CrossEntropyLoss()

for epoch in range(10):
    model.train()
    for batch_idx, (data, target) in enumerate(train_loader):
        data, target = data.to(device), target.to(device)
        optimizer.zero_grad()
        output = model(data)
        loss = criterion(output, target)
        loss.backward()
        optimizer.step()

        if batch_idx % 100 == 0:
            print(f'Epoch {epoch}, Batch {batch_idx}, Loss: {loss.item():.4f}')

    # 测试
    model.eval()
    correct = 0
    with torch.no_grad():
        for data, target in test_loader:
            data, target = data.to(device), target.to(device)
            output = model(data)
            pred = output.argmax(dim=1)
            correct += pred.eq(target).sum().item()

    accuracy = 100. * correct / len(test_loader.dataset)
    print(f'Epoch {epoch}, Test Accuracy: {accuracy:.2f}%')

# 4. 保存模型
torch.save(model.state_dict(), 'mnist_model.pth')
```

---

## 🎯 检验标准

完成本章后，您应该能够：

- ✅ 熟练使用 PyTorch 张量操作
- ✅ 理解自动微分机制
- ✅ 构建和训练神经网络
- ✅ 使用 DataLoader 加载数据
- ✅ 实现完整的训练和验证循环
- ✅ 针对 8GB 显存优化训练

---

## 📚 参考资源

1. [PyTorch 官方教程](https://pytorch.org/tutorials/)
2. [PyTorch 文档](https://pytorch.org/docs/stable/index.html)
3. 《深度学习框架 PyTorch 入门与实践》

---

## ⏭️ 下一步

[18-神经网络基本原理](./18-神经网络基本原理.md)
