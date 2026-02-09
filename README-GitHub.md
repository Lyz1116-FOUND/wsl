# WSL + Ubuntu + PyTorch 深度学习完整教程

> 🎯 从零开始搭建深度学习环境，到掌握组合优化神经求解器
>
> 💻 针对 RTX 5060 Laptop 8GB 优化
>
> 📚 完全中文，零基础友好

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0+-ee4c2c.svg)](https://pytorch.org/)

---

## 📖 教程简介

这是一套**完整的深度学习学习路径**，从 WSL 环境配置到组合优化神经求解器，特别适合：

- ✅ **科研项目参与者**：为"腾飞计划"等科研项目提供完整的技术准备
- ✅ **完全零基础**：没碰过 Linux、Python、深度学习
- ✅ **Windows 用户**：在 Windows 上使用 WSL2 搭建环境
- ✅ **有 NVIDIA 显卡**：充分利用 GPU 加速（特别优化 RTX 5060 8GB）
- ✅ **想系统学习**：从基础到前沿，循序渐进

## 🔬 科研项目背景

本教程内容与**"面向动态组合优化任务的持续学习神经求解器研究与实现"**项目紧密结合：

### 核心研究问题
神经求解器（Neural Solver）在面对异构的优化任务序列时，能否在不重新训练的前提下，通过持续学习机制保持对"旧问题类型"的求解质量，同时快速适应"新问题规模"？

### 研究内容
- 🎯 **实验对象**：TSP（旅行商问题）、Knapsack（背包问题）、Bin Packing（装箱问题）
- 📊 **研究方向**：
  - 跨规模持续学习（Cross-Scale CL）
  - 跨约束持续学习（Cross-Constraint CL）
  - 泛化性与性能边界分析
- 🎓 **预期产出**：研究论文 + 可持续学习求解器应用程序

### 项目要求
- ⏰ **时间投入**：每周至少 4 小时
- 💻 **技能要求**：
  - ✅ Linux 基本使用
  - ✅ Python 开发
  - ✅ PyTorch 深度学习框架
  
**本教程将帮助您满足所有技能要求！**

---

## 🌟 教程特色

### 1. 零基础友好
- 所有命令都可以直接复制粘贴
- 先给命令，再用"人话"解释
- 详细的错误排查和解决方案

### 2. 硬件优化
- 针对 RTX 5060 Laptop 8GB 显存优化
- 混合精度训练、显存管理技巧
- 梯度累积、模型压缩等实用方法

### 3. 完整学习路径
- 8周系统学习计划
- 从 Linux 基础到神经求解器
- 包含 4 个完整实践项目

### 4. 资源丰富
- 精选高质量学习资源
- 课程、书籍、论文汇总
- 快速参考指南和代码模板

---

## 📚 教程结构

### 第一部分：环境配置（1-2周）

| 章节 | 内容 | 时间 |
|------|------|------|
| [00-整体介绍](00-整体介绍.md) | 学习路线图 | 30分钟 |
| [01-WSL安装](01-WSL是什么与安装.md) | WSL2 安装与配置 | 1小时 |
| [02-Ubuntu初始化](02-Ubuntu24.04初始化.md) | Ubuntu 24.04 设置 | 30分钟 |
| [03-Linux基础](03-Linux基础指令速查.md) | 常用命令速查 | 2小时 |
| [04-Miniconda安装](04-Miniconda安装与原理.md) | Conda 环境管理 | 1小时 |
| [05-Conda环境管理](05-Conda环境创建与管理.md) | 创建和管理环境 | 1小时 |
| [06-Python虚拟环境](06-Python与虚拟环境讲解.md) | Python 环境理解 | 1小时 |
| [07-PyTorch安装](07-PyTorch-Nightly安装.md) | PyTorch + CUDA 安装 | 1小时 |
| [08-常见库安装](08-深度学习常见库安装.md) | NumPy、Pandas 等 | 30分钟 |
| [09-Jupyter配置](09-Jupyter与ipynb讲解.md) | Jupyter Notebook | 1小时 |
| [10-VSCode连接](10-VSCode连接WSL.md) | VSCode + WSL | 1小时 |
| [11-VSCode配置](11-VSCode-Python与ipynb配置.md) | Python 开发环境 | 1小时 |
| [12-Settings配置](12-VSCode-settings.json示例.md) | VSCode 设置 | 30分钟 |
| [13-错误排查](13-常见错误与排查.md) | 常见问题解决 | - |

### 第二部分：深度学习学习路径（8周）

#### 📌 主索引
**[14-深度学习完整学习路径](14-深度学习完整学习路径.md)** - 8周学习计划总览

#### Part 1: 基础编程能力（2-3周）
- [15-Linux基础操作进阶](15-Linux基础操作进阶.md)
- [16-Python编程基础强化](16-Python编程基础强化.md)
- [17-PyTorch框架深入](17-PyTorch框架深入.md)

#### Part 2: 深度学习基础（2-3周）
- [18-神经网络基本原理](18-神经网络基本原理.md)
- [19-CNN卷积神经网络](19-CNN卷积神经网络.md)
- [20-RNN循环神经网络](20-RNN循环神经网络.md)

#### Part 3: 组合优化与神经求解器（2周）
- [23-组合优化问题简介](23-组合优化问题简介.md)
- [26-神经求解器入门](26-神经求解器入门.md)

#### Part 4: 持续学习（1-2周）
- [28-持续学习基础](28-持续学习基础.md)
- [30-动态组合优化](30-动态组合优化.md)

#### Part 5: 实践项目
- [31-项目1：MNIST手写数字识别](31-项目1-MNIST手写数字识别.md)

#### Part 6: 硬件优化
- [35-RTX5060优化指南](35-RTX5060优化指南.md)
- [36-8GB显存管理技巧](36-8GB显存管理技巧.md)
- [37-混合精度训练](37-混合精度训练.md)

### 辅助资源

- **[学习资源大全](学习资源大全.md)** - 📚 精选课程、书籍、论文
- **[快速参考指南](快速参考指南.md)** - 📋 常用命令和代码片段
- **[常见问题FAQ](appendix-常见问题FAQ.md)** - ❓ 问题解答

---

## 🚀 快速开始

### 1. 环境要求

- **操作系统**：Windows 10/11（支持 WSL2）
- **硬件**：
  - CPU：任意
  - 内存：建议 16GB+
  - 显卡：NVIDIA GPU（可选，推荐 RTX 系列）
  - 硬盘：至少 50GB 空闲空间

### 2. 安装步骤

```bash
# 1. 安装 WSL2（在 Windows PowerShell 管理员模式）
wsl --install -d Ubuntu-24.04

# 2. 进入 Ubuntu，更新系统
sudo apt update && sudo apt upgrade -y

# 3. 安装 Miniconda
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh

# 4. 创建深度学习环境
conda create -n dl python=3.11 -y
conda activate dl

# 5. 安装 PyTorch（CUDA 12.1）
conda install pytorch torchvision torchaudio pytorch-cuda=12.1 -c pytorch -c nvidia -y

# 6. 验证安装
python -c "import torch; print(torch.__version__); print(torch.cuda.is_available())"
```

详细步骤请查看 [00-整体介绍](00-整体介绍.md)。

---

## 📊 学习路径（科研项目导向）

### 阶段一：基础准备（1-4周，满足项目基本要求）

```
第1-2周：环境配置 + 基础编程
  ├── WSL + Ubuntu 配置
  ├── Linux 命令行（项目要求）✓
  ├── Python 基础（项目要求）✓
  └── PyTorch 入门（项目要求）✓

第3-4周：深度学习基础
  ├── 神经网络原理
  ├── CNN 卷积网络
  ├── RNN 循环网络
  └── 项目：MNIST 分类

检验标准：✅ 满足科研项目的技能要求
```

### 阶段二：核心技术（5-8周，掌握研究方法）

```
第5-6周：组合优化
  ├── TSP、背包、装箱问题（项目实验对象）
  ├── 图神经网络
  └── 神经求解器

第7-8周：持续学习
  ├── 灾难性遗忘
  ├── 跨规模持续学习（项目核心）
  ├── 跨约束持续学习（项目核心）
  └── EWC、经验回放等方法

检验标准：✅ 能够实现基础的持续学习求解器
```

### 阶段三：科研实施（9-16周，完成研究内容）

```
第9-12周：实验研究
  ├── 跨规模实验设计与实施
  ├── 跨约束实验设计与实施
  └── 性能分析与优化

第13-16周：论文撰写
  ├── 理论分析
  ├── 实验整理
  ├── 论文撰写
  └── 代码开源

预期产出：✅ 研究论文 + 可持续学习求解器应用程序
```

---

## 💻 硬件优化建议

### RTX 5060 8GB 用户

本教程特别针对 RTX 5060 Laptop 8GB 显存进行了优化：

```python
# 推荐配置
config = {
    'batch_size': 32,           # 适中的 batch size
    'use_amp': True,            # 启用混合精度（节省 50% 显存）
    'gradient_accumulation': 2, # 梯度累积
    'num_workers': 4,           # 数据加载进程
}

# 显存监控
def print_gpu_memory():
    allocated = torch.cuda.memory_allocated() / 1024**3
    print(f"已分配显存: {allocated:.2f} GB / 8.00 GB")
```

详见 [35-RTX5060优化指南](35-RTX5060优化指南.md)。

---

## 🎓 学习资源

### 推荐课程
- 🎥 [吴恩达深度学习专项课程](https://www.coursera.org/specializations/deep-learning)
- 🎥 [李宏毅机器学习课程](https://speech.ee.ntu.edu.tw/~hylee/ml/)
- 📖 [动手学深度学习（PyTorch版）](https://zh.d2l.ai/)

### 推荐书籍
- 📚 《深度学习》- Ian Goodfellow（花书）
- 📚 《动手学深度学习》- 李沐
- 📚 《Python深度学习》- François Chollet

### 科研相关论文
- 📄 **Pointer Networks** (Vinyals et al., 2015) - 神经求解器基础
- 📄 **Attention, Learn to Solve Routing Problems!** (Kool et al., 2019) - TSP 求解
- 📄 **Overcoming catastrophic forgetting** (Kirkpatrick et al., 2017) - EWC 方法
- 📄 **Progressive Neural Networks** (Rusu et al., 2016) - 持续学习

完整资源列表：[学习资源大全](学习资源大全.md)

---

## 🤝 贡献指南

欢迎贡献！如果您发现错误或有改进建议：

1. Fork 本仓库
2. 创建您的特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交您的更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启一个 Pull Request

---

## 📝 更新日志

### v1.0.0 (2026-02-08)
- ✅ 完成基础环境配置教程（01-13章）
- ✅ 完成深度学习学习路径（14-38章）
- ✅ 添加学习资源大全
- ✅ 添加快速参考指南
- ✅ 针对 RTX 5060 8GB 优化

---

## 📄 许可证

本项目采用 MIT 许可证 - 详见 [LICENSE](LICENSE) 文件

---

## 🙏 致谢

感谢以下资源和项目的启发：
- [PyTorch 官方教程](https://pytorch.org/tutorials/)
- [动手学深度学习](https://zh.d2l.ai/)
- [微软 WSL 文档](https://learn.microsoft.com/zh-cn/windows/wsl/)

---

## 📞 联系方式

- GitHub Issues: [提交问题](https://github.com/Lyz1116-FOUND/wsl/issues)
- 讨论区: [GitHub Discussions](https://github.com/Lyz1116-FOUND/wsl/discussions)

---

## ⭐ Star History

如果这个项目对您有帮助，请给个 Star ⭐️

[![Star History Chart](https://api.star-history.com/svg?repos=Lyz1116-FOUND/wsl&type=Date)](https://star-history.com/#Lyz1116-FOUND/wsl&Date)

---

**开始您的深度学习之旅吧！** 🚀

[📖 查看完整教程](00-整体介绍.md) | [🎯 学习路径](14-深度学习完整学习路径.md) | [📚 学习资源](学习资源大全.md)
