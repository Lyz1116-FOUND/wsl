# Python 编程基础强化

> 📅 **预计学习时间**：5-7天
> 🎯 **学习目标**：掌握深度学习所需的 Python 核心技能

---

## 📚 学习内容

### 1. Python 基础回顾
- 数据类型、控制结构、函数
- 面向对象编程
- 异常处理

### 2. NumPy 数组操作
- 数组创建和索引
- 广播机制
- 数学运算

### 3. 数据处理库
- Pandas 数据分析
- Matplotlib 可视化

### 4. 实用技巧
- 列表推导式
- 生成器和迭代器
- 装饰器

---

## NumPy 核心操作

```python
import numpy as np

# 创建数组
a = np.array([1, 2, 3, 4, 5])
b = np.zeros((3, 4))
c = np.ones((2, 3))
d = np.random.randn(3, 3)

# 索引和切片
print(a[0])        # 第一个元素
print(a[1:4])      # 切片
print(d[0, :])     # 第一行

# 数组运算
x = np.array([1, 2, 3])
y = np.array([4, 5, 6])
print(x + y)       # 元素相加
print(x * y)       # 元素相乘
print(x.dot(y))    # 点积

# 广播机制
a = np.array([[1, 2, 3], [4, 5, 6]])
b = np.array([10, 20, 30])
print(a + b)       # 广播相加

# 常用函数
print(np.mean(a))  # 平均值
print(np.std(a))   # 标准差
print(np.max(a))   # 最大值
print(np.argmax(a))# 最大值索引
```

---

## 数据可视化

```python
import matplotlib.pyplot as plt

# 基础绘图
x = np.linspace(0, 10, 100)
y = np.sin(x)

plt.figure(figsize=(10, 6))
plt.plot(x, y, label='sin(x)')
plt.xlabel('x')
plt.ylabel('y')
plt.title('Sine Wave')
plt.legend()
plt.grid(True)
plt.savefig('sine.png')
plt.show()

# 多子图
fig, axes = plt.subplots(2, 2, figsize=(12, 8))
axes[0, 0].plot(x, np.sin(x))
axes[0, 1].plot(x, np.cos(x))
axes[1, 0].scatter(x, np.random.randn(100))
axes[1, 1].hist(np.random.randn(1000), bins=30)
plt.tight_layout()
plt.show()
```

---

## 实践项目

### 项目 1：图像处理

```python
import numpy as np
from PIL import Image
import matplotlib.pyplot as plt

# 读取图像
img = Image.open('image.jpg')
img_array = np.array(img)

# 灰度化
gray = np.mean(img_array, axis=2)

# 显示
plt.figure(figsize=(12, 6))
plt.subplot(1, 2, 1)
plt.imshow(img)
plt.title('Original')
plt.subplot(1, 2, 2)
plt.imshow(gray, cmap='gray')
plt.title('Grayscale')
plt.show()
```

### 项目 2：数据分析

```python
import pandas as pd
import numpy as np

# 创建数据
data = {
    'epoch': range(1, 11),
    'train_loss': np.random.rand(10),
    'val_loss': np.random.rand(10),
    'accuracy': np.random.rand(10) * 100
}

df = pd.DataFrame(data)

# 分析
print(df.describe())
print(df[df['accuracy'] > 50])

# 可视化
df.plot(x='epoch', y=['train_loss', 'val_loss'])
plt.show()
```

---

## 🎯 检验标准

- ✅ 熟练使用 NumPy 进行数组操作
- ✅ 能够使用 Matplotlib 绘制图表
- ✅ 理解 Python 面向对象编程
- ✅ 掌握文件读写和数据处理

---

## ⏭️ 下一步

[17-PyTorch框架深入](./17-PyTorch框架深入.md)
