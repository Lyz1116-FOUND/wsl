# 07 - PyTorch Nightly 安装

这一节说明 PyTorch Nightly 是什么、什么时候该用 Nightly、CPU 和 CUDA 怎么选，然后给出用 conda / pip 的官方安装方式，以及安装后如何验证 `torch` 是否可用。

---

## 一、这一步在干什么

- 理解 **PyTorch** 和 **PyTorch Nightly** 是什么、**什么时候该用 Nightly**。
- 分清 **CPU 版** 和 **CUDA（GPU）版**，并按自己的电脑选一个。
- 在**已激活的 Conda 环境**里，用 **conda 或 pip** 按官方方式安装 PyTorch Nightly。
- 安装后用几行代码**验证** `import torch` 是否成功、CUDA 是否可用（若装了 GPU 版）。

---

## 二、PyTorch 和 PyTorch Nightly 是什么？什么时候该用 Nightly？

### PyTorch 是什么

**PyTorch** 是一个做**深度学习**的 Python 库：写神经网络、训练模型、做推理，很多教程和论文代码都用它。

### Nightly 是什么

- **稳定版（Stable）**：官方定期发布，版本号如 2.0、2.1，相对稳定，适合大多数人。
- **Nightly（每日构建）**：每天从最新代码打包出来的版本，版本号里带 `dev`，例如 `2.6.0.dev20241112`。
  **特点**：能用到**最新特性**和修复，但可能有不稳定或兼容性问题。

### 什么时候该用 Nightly

- 你需要**论文/教程里用到的**最新 API 或 bug 修复。
- 你在**跟进最新功能**做实验。
- 若你只是入门、跟普通教程学，用**稳定版**也可以；本教程按「Nightly」写，你若想用稳定版，只要把下面的安装命令里的 `pytorch-nightly` 换成官方稳定版页面的命令即可（见 [pytorch.org](https://pytorch.org)）。

---

## 三、CPU 和 CUDA（GPU）怎么选

- **CPU 版**：只用电脑的 CPU 算，不占用显卡。
  **适合**：没有 NVIDIA 显卡、或先学语法不跑大模型、或 WSL 里暂时不配置 GPU。
- **CUDA 版**：用 NVIDIA 显卡（GPU）算，需要电脑有 **NVIDIA 显卡** 且驱动、WSL2、CUDA 环境配好。
  **适合**：有 NVIDIA 显卡、且打算在 WSL 里用 GPU 跑训练。

**建议**：
- 不确定或没有 NVIDIA 显卡：先装 **CPU 版**，能跑通再考虑 GPU。
- 有 NVIDIA 显卡并打算用 GPU：装 **CUDA 版**（需先确认 WSL2 里能识别到 GPU，并安装对应 CUDA 版本驱动）。

本小节下面给出：**先 CPU 版**（复制即用），再 **CUDA 版**（可选）。

---

## 四、直接复制粘贴的安装命令

下面所有命令都在 **WSL 的 Ubuntu 终端**里执行，且**已经激活**你的 Conda 环境（例如 `conda activate dl`）。
把下面命令里的 **`dl`** 换成你自己起的**环境名**。

### 方式一：用 Conda 安装（推荐）

**1. 只装 CPU 版（无显卡或先练手）**

```bash
conda activate dl
conda install pytorch torchvision torchaudio cpuonly -c pytorch-nightly -y
```

**人话解释**：

- `conda activate dl`：激活名为 `dl` 的环境（换成你的环境名）。
- `conda install pytorch torchvision torchaudio cpuonly`：安装 PyTorch、TorchVision、TorchAudio，且为 **CPU 版**（不装 CUDA）。
- `-c pytorch-nightly`：从 PyTorch 的 **Nightly** 频道安装（每日构建）。
- `-y`：遇到提示直接选是。

**2. 装 CUDA 版（有 NVIDIA 显卡且 WSL2 已能识别 GPU）**

若你确定要用 GPU，且 WSL2 里已能识别到 NVIDIA 显卡（例如已装好 NVIDIA 驱动、`nvidia-smi` 能跑），可装 CUDA 12.1 版（按你显卡驱动支持的 CUDA 版本选）：

```bash
conda activate dl
conda install pytorch torchvision torchaudio pytorch-cuda=12.1 -c pytorch-nightly -c nvidia -y
```

**人话解释**：

- `pytorch-cuda=12.1`：安装带 **CUDA 12.1** 的 PyTorch（若你驱动是 CUDA 11.8，可改成 `pytorch-cuda=11.8`，具体看 NVIDIA 驱动支持的版本）。
- `-c nvidia`：从 NVIDIA 的 conda 频道拉 CUDA 相关依赖。

### 方式二：用 pip 安装（备选）

若你更习惯用 pip，或 conda 安装很慢，可以用 pip 从 Nightly 索引安装：

**1. CPU 版**

```bash
conda activate dl
pip install --pre torch torchvision torchaudio --index-url https://download.pytorch.org/whl/nightly/cpu
```

**2. CUDA 12.1 版**

```bash
conda activate dl
pip install --pre torch torchvision torchaudio --index-url https://download.pytorch.org/whl/nightly/cu121
```

**人话解释**：

- `--pre`：允许安装预发布/开发版（Nightly 属于这类）。
- `--index-url ...`：指定从 PyTorch 官方的 Nightly 地址下载（cpu 或 cu121 表示 CPU 或 CUDA 12.1）。

---

## 五、安装后验证：torch 是否可用

安装完成后，在**同一环境**里打开 Python，执行下面几行，确认没有报错、输出符合预期。

### 第一步：进入 Python

```bash
python
```

### 第二步：在 Python 里执行（可整段复制粘贴）

```python
import torch
print(torch.__version__)
print("CUDA available:", torch.cuda.is_available())
if torch.cuda.is_available():
    print("CUDA device:", torch.cuda.get_device_name(0))
```

**人话解释**：

- `import torch`：若能成功，说明 PyTorch 装上了。
- `print(torch.__version__)`：打印版本，应带 `dev`（Nightly）。
- `torch.cuda.is_available()`：装的是 CPU 版则为 `False`，CUDA 版且驱动正常则为 `True`。
- `torch.cuda.get_device_name(0)`：若有 GPU，会打印显卡型号。

### 第三步：退出 Python

```python
exit()
```

若上面没有报错、且 CUDA 版时 `torch.cuda.is_available()` 为 `True`，就说明 PyTorch Nightly 安装并验证成功。

---

## 六、命令小结

| 目的 | 命令（在已激活的环境里） |
|------|---------------------------|
| Conda 装 CPU 版 Nightly | `conda install pytorch torchvision torchaudio cpuonly -c pytorch-nightly -y` |
| Conda 装 CUDA 12.1 版 Nightly | `conda install pytorch torchvision torchaudio pytorch-cuda=12.1 -c pytorch-nightly -c nvidia -y` |
| pip 装 CPU 版 Nightly | `pip install --pre torch torchvision torchaudio --index-url https://download.pytorch.org/whl/nightly/cpu` |
| pip 装 CUDA 12.1 版 Nightly | `pip install --pre torch torchvision torchaudio --index-url https://download.pytorch.org/whl/nightly/cu121` |
| 验证 | `python` 里执行 `import torch` 和 `print(torch.cuda.is_available())` |

---

## 七、常见错误与解决

### 1. `import torch` 报错：No module named 'torch'

- **原因**：没在装 PyTorch 的那个环境里运行 Python。
- **解决**：先 `conda activate 你的环境名`，再 `python`，再 `import torch`。或在 VSCode 里把 Python 解释器/Jupyter Kernel 选成这个环境。

### 2. 装了 CUDA 版但 `torch.cuda.is_available()` 为 False

- **原因**：WSL2 里没有正确装 NVIDIA 驱动，或驱动版本与 PyTorch 用的 CUDA 不匹配。
- **解决**：在 Windows 上装好**支持 WSL2 的 NVIDIA 驱动**（去 NVIDIA 官网下 WSL 驱动），在 WSL 里运行 `nvidia-smi` 能出结果再装 CUDA 版 PyTorch。若暂时不需要 GPU，可先装 CPU 版用着。

### 3. conda 安装卡在 "Solving environment"

- 正常，依赖多时算得久，多等一会儿。若一直卡住，可尝试换网络或用 pip 方式安装。

### 4. pip 安装时报 SSL、超时或找不到版本

- 检查网络；若在国内可尝试换 pip 源或使用代理。
- 确认 `--index-url` 没有打错（nightly 的 cpu/cu121 地址要写对）。

---

## 八、下一步

PyTorch 装好并能成功 `import torch` 后，继续 **08-深度学习常见库安装**：在**同一个环境**里安装 numpy、pandas、matplotlib、jupyter、ipykernel 等常用库（全部给命令）。
