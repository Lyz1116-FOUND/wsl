# WSL + Ubuntu 24.04 + Miniconda + PyTorch + VSCode + Jupyter 新手教程

> 写给**完全没有 Linux / WSL / Python / 深度学习经验**的纯小白。
> 所有命令都可以直接复制粘贴，先给命令，再给人话解释。

---

## 这个教程能帮你做什么？

学完本教程后，你将能够：

1. **理解**：WSL、Ubuntu、Linux、Miniconda、Python、PyTorch、Jupyter 分别是什么，以及为什么要用它们。
2. **动手**：在 Windows 上安装并配置好一整套「深度学习友好」的开发环境。
3. **使用**：在 WSL 里用 Conda 创建自己的 Python 环境，安装 PyTorch 和常用库，并在 VSCode 里顺利运行 `.py` 和 `.ipynb` 文件。

---

## 适用对象

- **操作系统**：Windows 10 或 Windows 11
- **读者**：零基础，没碰过 Linux、没写过 Python、没做过深度学习，但愿意一步一步跟着做。

---

<<<<<<< HEAD
## 教程结构

### 第一部分：环境配置（01-13章）

建议按顺序阅读，完成基础环境搭建：
=======
## 教程结构（建议按顺序阅读）
>>>>>>> ff3889da58936b63dc7f655f20a2ea32f3421ecd

| 序号 | 文件名 | 内容简介 |
|------|--------|----------|
| 00 | [00-整体介绍.md](00-整体介绍.md) | 整条学习路线图、需要准备什么 |
| 01 | [01-WSL是什么与安装.md](01-WSL是什么与安装.md) | 什么是 WSL、和虚拟机区别、WSL1/WSL2、安装与常见错误 |
| 02 | [02-Ubuntu24.04初始化.md](02-Ubuntu24.04初始化.md) | Ubuntu 是什么、第一次进入要做什么、apt update/upgrade |
| 03 | [03-Linux基础指令速查.md](03-Linux基础指令速查.md) | pwd/ls/cd/mkdir/rm/cp/mv、路径、sudo、Tab 补全 |
| 04 | [04-Miniconda安装与原理.md](04-Miniconda安装与原理.md) | Conda 是什么、Miniconda vs Anaconda、安装与 conda init |
| 05 | [05-Conda环境创建与管理.md](05-Conda环境创建与管理.md) | 什么是环境、创建/激活/删除、自己起环境名 |
| 06 | [06-Python与虚拟环境讲解.md](06-Python与虚拟环境讲解.md) | Python/解释器、python vs python3、pip vs conda |
<<<<<<< HEAD
| 07 | [07-PyTorch-Nightly安装.md](07-PyTorch-Nightly安装.md) | PyTorch 安装、CPU/CUDA、RTX 5060 优化建议 |
=======
| 07 | [07-PyTorch-Nightly安装.md](07-PyTorch-Nightly安装.md) | Nightly 是什么、CPU/CUDA、安装与验证 |
>>>>>>> ff3889da58936b63dc7f655f20a2ea32f3421ecd
| 08 | [08-深度学习常见库安装.md](08-深度学习常见库安装.md) | numpy/pandas/matplotlib/jupyter 等一整套命令 |
| 09 | [09-Jupyter与ipynb讲解.md](09-Jupyter与ipynb讲解.md) | ipynb 是什么、和 .py 区别、kernel、注册 conda 环境为 kernel |
| 10 | [10-VSCode连接WSL.md](10-VSCode连接WSL.md) | 为什么要用 VSCode、装哪些插件、如何连接 WSL |
| 11 | [11-VSCode-Python与ipynb配置.md](11-VSCode-Python与ipynb配置.md) | 选择 Python 解释器、选择 Jupyter Kernel |
| 12 | [12-VSCode-settings.json示例.md](12-VSCode-settings.json示例.md) | settings.json 说明 + 完整可用示例 |
| 13 | [13-常见错误与排查.md](13-常见错误与排查.md) | conda 找不到、VSCode 选不到环境、torch 报错等 |
| — | [appendix-常见问题FAQ.md](appendix-常见问题FAQ.md) | 常见问题集中问答 |

<<<<<<< HEAD
### 第二部分：深度学习完整学习路径（14-38章）

完成环境配置后，开始系统学习深度学习：

| 序号 | 文件名 | 内容简介 |
|------|--------|----------|
| 14 | **[14-深度学习完整学习路径.md](14-深度学习完整学习路径.md)** | **🎯 主索引：8周学习计划，从入门到组合优化神经求解器** |
| 15-17 | Part 1: 基础编程能力 | Linux、Python、PyTorch 深入学习 |
| 18-22 | Part 2: 深度学习基础 | 神经网络、CNN、RNN、Transformer |
| 23-27 | Part 3: 组合优化与神经求解器 | TSP、背包问题、图神经网络 |
| 28-30 | Part 4: 持续学习 | 灾难性遗忘、动态优化 |
| 31-34 | Part 5: 实践项目 | MNIST、TSP 求解器、综合项目 |
| 35-38 | Part 6: 硬件优化 | RTX 5060 优化、显存管理、混合精度 |

### 辅助资源

| 文件名 | 内容简介 |
|--------|----------|
| **[学习资源大全.md](学习资源大全.md)** | 📚 精选的课程、书籍、论文和工具链接 |
| **[快速参考指南.md](快速参考指南.md)** | 📋 常用命令和代码片段速查表 |

=======
>>>>>>> ff3889da58936b63dc7f655f20a2ea32f3421ecd
---

## 使用说明

<<<<<<< HEAD
### 快速开始

**新手用户**：
1. **从哪里开始**：从 `00-整体介绍.md` 开始，按 01 → 02 → … → 13 的顺序完成环境配置
2. **完成配置后**：进入 `14-深度学习完整学习路径.md` 开始系统学习

**已有环境用户**：
- 如果已经配置好 WSL + PyTorch 环境，可以直接从 `14-深度学习完整学习路径.md` 开始

### 学习建议

1. **命令怎么用**：教程里会先给出「可直接复制粘贴」的命令，再在下面用「人话」解释每一行在干什么。
2. **遇到报错**：先看当前章节的「常见错误与解决」，再查 [13-常见错误与排查.md](13-常见错误与排查.md) 和 [appendix-常见问题FAQ.md](appendix-常见问题FAQ.md)。
3. **终端**：默认使用 bash 或 zsh，不用 fish；所有命令都在 WSL 里的 Ubuntu 终端执行，除非特别说明「在 Windows 里做」。
4. **实践为主**：每学一个概念就动手实现，通过项目巩固知识。
=======
1. **从哪里开始**：从 `00-整体介绍.md` 开始，按 01 → 02 → … → 13 的顺序一篇一篇做。
2. **命令怎么用**：教程里会先给出「可直接复制粘贴」的命令，再在下面用「人话」解释每一行在干什么。
3. **遇到报错**：先看当前章节的「常见错误与解决」，再查 [13-常见错误与排查.md](13-常见错误与排查.md) 和 [appendix-常见问题FAQ.md](appendix-常见问题FAQ.md)。
4. **终端**：默认使用 bash 或 zsh，不用 fish；所有命令都在 WSL 里的 Ubuntu 终端执行，除非特别说明「在 Windows 里做」。
>>>>>>> ff3889da58936b63dc7f655f20a2ea32f3421ecd

---

## 环境概览

<<<<<<< HEAD
### 基础环境
- **WSL**：Windows Subsystem for Linux，在 Windows 里跑 Linux
- **发行版**：Ubuntu 24.04 LTS
- **Python 管理**：Miniconda（Conda 的轻量版）
- **深度学习**：PyTorch + 常用库（numpy、pandas、matplotlib、jupyter 等）
- **编辑器**：VSCode + WSL 扩展，在 WSL 里写 Python 和 Jupyter Notebook

### 硬件支持
- **GPU**：NVIDIA GeForce RTX 5060 Laptop (8GB VRAM)
- **CUDA**：12.8（驱动版本）
- **优化**：混合精度训练、显存管理、梯度累积等

---

## 学习路径亮点

✅ **零基础友好**：从 Linux 命令开始，逐步深入
✅ **硬件优化**：针对 RTX 5060 8GB 显存优化
✅ **项目驱动**：包含 MNIST、TSP 求解器等完整项目
✅ **前沿技术**：组合优化、神经求解器、持续学习
✅ **中文文档**：所有内容都是中文，注释详细

---

祝你一路顺利，有问题就翻对应章节和 FAQ。开始你的深度学习之旅吧！🚀
=======
- **WSL**：Windows Subsystem for Linux，在 Windows 里跑 Linux。
- **发行版**：Ubuntu 24.04 LTS。
- **Python 管理**：Miniconda（Conda 的轻量版）。
- **深度学习**：PyTorch Nightly + 常用库（numpy、pandas、matplotlib、jupyter 等）。
- **编辑器**：VSCode + WSL 扩展，在 WSL 里写 Python 和 Jupyter Notebook。

祝你一路顺利，有问题就翻对应章节和 FAQ。
>>>>>>> ff3889da58936b63dc7f655f20a2ea32f3421ecd
