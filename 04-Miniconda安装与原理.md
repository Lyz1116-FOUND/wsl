# 04 - Miniconda 安装与原理

这一节说明 Conda 是什么、Miniconda 和 Anaconda 的区别、为什么不用系统自带的 Python，然后给出在 Ubuntu 里安装 Miniconda 和初始化（conda init）的完整步骤。

---

## 一、这一步在干什么

- 搞清楚 **Conda** 是什么、**Miniconda** 和 **Anaconda** 的区别。
- 理解**为什么不用系统自带的 Python** 来做深度学习。
- 在 WSL 的 Ubuntu 里用 **wget + bash** 安装 Miniconda。
- 安装完成后执行 **conda init**，让终端一打开就能用 conda。

---

## 二、Conda 是什么？Miniconda vs Anaconda

### Conda 是什么

**Conda** 是一个「**包管理器 + 环境管理器**」：

- **包管理器**：帮你下载、安装、卸载 Python 库（如 numpy、pandas、PyTorch），并解决依赖关系。
- **环境管理器**：帮你创建多个「隔离的小房间」（环境），每个房间里有自己的 Python 版本和库，互不干扰。

可以把它想象成：一个既能「装软件」又能「建多个独立工作间」的工具箱。

### Miniconda vs Anaconda

| 对比项 | Anaconda | Miniconda |
|--------|----------|-----------|
| 大小 | 几个 GB，自带几百个科学计算包 | 几十 MB，只带 conda 和 Python 基础 |
| 适合 | 想「开箱即用」、不介意占空间 | 想自己按需装包、省空间、更干净 |
| 我们选 | — | ✓（本教程用 Miniconda） |

本教程用 **Miniconda**：轻量、干净，需要什么库自己装，避免和系统 Python 混在一起。

### 为什么不用系统 Python

- **系统 Python**：Ubuntu 自带的 `python3`，主要给系统工具用（如 apt、系统脚本）。随便乱装库可能影响系统稳定性，且版本往往偏旧。
- **用 Conda 建环境**：在「自己的小房间」里装 Python 和库，和系统完全隔离，出问题只影响这个环境，不伤系统。
- **做深度学习**：需要特定版本的 PyTorch、CUDA 等，用 Conda 环境更容易管理。

所以：**不要用系统自带的 Python 装 PyTorch**，用 Conda 建一个环境，在环境里装。

---

## 三、直接复制粘贴的安装步骤

下面所有命令都在 **WSL 的 Ubuntu 终端**里执行（不是 Windows PowerShell）。

### 第一步：进入家目录并下载 Miniconda 安装脚本

```bash
cd ~
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O Miniconda3-latest-Linux-x86_64.sh
```

**人话解释**：

- `cd ~`：进入你的家目录（例如 `/home/你的用户名`）。
- `wget`：从网上下载文件的命令。
- `https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh`：Miniconda 官方提供的 Linux 64 位安装脚本地址。
- `-O Miniconda3-latest-Linux-x86_64.sh`：把下载下来的文件保存为当前目录下的 `Miniconda3-latest-Linux-x86_64.sh`。

若下载很慢，可以多试几次，或换网络；若你有代理，可在 Windows 里配置好系统代理，WSL 会沿用。

### 第二步：运行安装脚本

```bash
bash Miniconda3-latest-Linux-x86_64.sh
```

**人话解释**：

- `bash`：用 bash 解释器执行后面的脚本文件。
- 脚本会问你是否同意协议、安装路径等，按提示操作即可。

安装过程中常见提示：

- **"In order to continue the installation process, please review the license agreement."**
  输入 `yes` 回车继续。
- **"Miniconda3 will now be installed into this location:"**
  一般直接回车即可（默认装在你家目录下的 `miniconda3`）。
- **"Do you wish the installer to initialize Miniconda3 by running conda init?"**
  输入 **yes** 回车（这样终端一打开就会自动「激活」conda，不用每次手动 source）。

### 第三步：让当前终端生效（若刚装完还没生效）

若安装时选了 `conda init`，新开的终端会自动生效。若你**当前这个终端**里输入 `conda` 还提示找不到，先执行一次：

```bash
source ~/.bashrc
```

**人话解释**：

- `source`：在当前 shell 里执行某个脚本，不新开一个 shell。
- `~/.bashrc`：你家目录下的 bash 配置文件，`conda init` 会在里面加几行，让每次打开终端时自动加载 conda。
- 执行后，当前终端就能用 `conda` 了。

### 第四步：验证是否安装成功

```bash
conda --version
```

若输出类似 `conda 24.x.x`，就说明安装成功。

---

## 四、命令小结

| 命令 | 作用 |
|------|------|
| `cd ~` | 进入家目录 |
| `wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O Miniconda3-latest-Linux-x86_64.sh` | 下载 Miniconda 安装脚本 |
| `bash Miniconda3-latest-Linux-x86_64.sh` | 运行安装脚本（按提示选 yes，最后问 conda init 时选 yes） |
| `source ~/.bashrc` | 让当前终端加载 conda（新终端一般自动加载） |
| `conda --version` | 检查 conda 是否可用 |

---

## 五、常见错误与解决

### 1. `wget: command not found`

说明系统没装 wget，先装一下：

```bash
sudo apt update
sudo apt install -y wget
```

然后再执行上面的 wget 和 bash 命令。

### 2. `conda: command not found`

- **原因**：安装时没选「conda init」，或当前终端还没加载配置。
- **解决**：
  - 先执行 `source ~/.bashrc`，再试 `conda --version`。
  - 若仍不行，手动执行一次 conda 的初始化（把下面的路径换成你实际安装路径，一般是 `~/miniconda3`）：
    ```bash
    ~/miniconda3/bin/conda init bash
    ```
    然后 `source ~/.bashrc`。

### 3. 下载 Miniconda 很慢或超时

多试几次，或换网络；若公司/学校有代理，在 Windows 里配置好系统代理后再试。

### 4. 安装时路径写错或想重装

可以删掉整个安装目录（例如 `rm -rf ~/miniconda3`），然后重新执行 wget 和 bash 安装。若你改过 `~/.bashrc`，记得把之前 conda 加进去的那几行也删掉，再重新安装并执行 `conda init`。

---

## 六、下一步

Conda 装好并能用 `conda --version` 后，继续 **05-Conda环境创建与管理**：我们会教你怎么「自己起环境名」、创建环境、激活环境、安装 Python，以及列表/删除环境。
