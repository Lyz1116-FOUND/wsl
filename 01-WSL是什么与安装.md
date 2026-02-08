# 01 - WSL 是什么与安装

这一节会先解释 WSL 是什么、和虚拟机的区别、WSL1 和 WSL2 选哪个，然后给出在 Windows 上安装 WSL 的完整步骤和常见错误处理。

---

## 一、这一步在干什么

- 让你理解：**WSL** 是什么、为什么要用 WSL 做深度学习。
- 在 **Windows** 里用一条命令完成 WSL 安装（并默认装上 Ubuntu）。
- 知道 **WSL1 和 WSL2** 的区别，以及为什么推荐用 WSL2。
- 遇到「版本不对」「没启用虚拟化」等常见问题时，知道怎么排查。

---

## 二、什么是 WSL（和虚拟机的区别）

### WSL 是什么

**WSL** = **W**indows **S**ubsystem for **L**inux，即「Windows 里的 Linux 子系统」。

用人话说：微软在 Windows 里开了一个「通道」，让你可以直接在 Windows 上跑 Linux 的程序，而不用单独装一个完整的 Linux 系统或虚拟机。

- **你看到的**：在「Windows 终端」或「命令提示符」里输入 `wsl` 或点开「Ubuntu」，就出现一个黑窗口，里面是 Linux 的命令行。
- **实际发生的**：Windows 里跑了一个轻量级的 Linux 内核（WSL2）或兼容层（WSL1），你的 Ubuntu 就运行在这上面。

### 和虚拟机的区别（简单类比）

| 对比项 | 虚拟机（如 VMware、VirtualBox） | WSL |
|--------|----------------------------------|-----|
| 重量 | 要单独装一个「虚拟电脑」，占内存和磁盘多 | 和 Windows 深度集成，更轻 |
| 开机 | 要「启动虚拟机」再进系统 | 随时在终端输入 `wsl` 就进 Linux |
| 文件 | 本机文件和虚拟机文件通常要「共享文件夹」 | Windows 盘符在 WSL 里直接可见（如 `/mnt/c/`） |
| 性能 | 有虚拟化损耗 | WSL2 下跑 Linux 程序性能接近原生 |
| 适用 | 需要完整「另一台电脑」时 | 日常开发、跑 Python/Conda/PyTorch 等 |

做深度学习和 Python 开发，用 WSL 就够用，而且更省资源、更方便。

---

## 三、WSL1 和 WSL2 选哪个？为什么做深度学习要用 WSL2

- **WSL1**：不跑真正的 Linux 内核，是把 Linux 的系统调用「翻译」成 Windows 的，兼容性好，但部分功能（如 GPU、某些文件系统操作）支持有限。
- **WSL2**：用微软定制的真实 Linux 内核跑在轻量虚拟机上，**支持 GPU（CUDA）**、Docker、性能更好，更接近真实 Linux。

**结论**：做深度学习、要用 PyTorch + GPU 或以后可能用 GPU，一律用 **WSL2**。本教程默认使用 WSL2。

---

## 四、直接复制粘贴的安装步骤

### 第一步：用管理员身份打开 PowerShell

1. 按键盘 **Win** 键，输入 **PowerShell**。
2. 在「Windows PowerShell」上**右键**，选 **以管理员身份运行**。
3. 弹出窗口点「是」。

> 下面所有带 `wsl` 的命令都在**这个** PowerShell 里执行，不是在 Ubuntu 里。

### 第二步：安装 WSL（默认会装 Ubuntu）

在 PowerShell 里**复制粘贴**下面这一行，回车：

```powershell
wsl --install
```

**人话解释**：

- `wsl`：调用 Windows 的「WSL 管理程序」。
- `--install`：自动打开 WSL 功能、下载并安装默认的 Linux 发行版（一般是 Ubuntu）。
- 执行后可能会提示你**重启电脑**，按提示重启即可。

### 第三步：（可选）指定装 Ubuntu 24.04 或确保用 WSL2

若你希望明确用 **Ubuntu 24.04**，可以先看有哪些发行版，再安装：

```powershell
wsl --list --online
```

会列出例如：`Ubuntu`、`Ubuntu-24.04`、`Ubuntu-22.04` 等。然后安装 24.04：

```powershell
wsl --install -d Ubuntu-24.04
```

如果列表里没有 `Ubuntu-24.04`，可以只装 `Ubuntu`（新装的一般会是比较新的 LTS），再在下一节里用 `apt` 确认/升级。

**默认用 WSL2**（推荐）：

```powershell
wsl --set-default-version 2
```

**人话**：以后新装的 Linux 都用 WSL2。若已经装过 Ubuntu，可以再执行：

```powershell
wsl --set-version Ubuntu 2
```

把已有的 Ubuntu 设为 WSL2（把 `Ubuntu` 换成你列表里显示的名字，如 `Ubuntu-24.04`）。

### 第四步：重启后第一次进入 Ubuntu

重启完成后：

1. 按 **Win** 键，输入 **Ubuntu** 或 **WSL**。
2. 点开 **Ubuntu**（或 Ubuntu 24.04）。
3. 第一次会提示你「创建用户」：输入一个 **用户名**（小写英文+数字即可）和**密码**（输入时不会显示，正常输入后回车）。
4. 出现类似 `你的名字@电脑名:~$` 的提示符，就说明已经进入 WSL 里的 Ubuntu 了。

之后所有「在 WSL 里」「在 Ubuntu 里」的操作，都是在这个窗口（或 VSCode 连到 WSL 后的终端）里进行。

---

## 五、命令逐行小结

| 你在哪里执行 | 命令 | 作用 |
|--------------|------|------|
| Windows PowerShell（管理员） | `wsl --install` | 安装 WSL + 默认 Ubuntu |
| Windows PowerShell（管理员） | `wsl --install -d Ubuntu-24.04` | 指定安装 Ubuntu 24.04 |
| Windows PowerShell（管理员） | `wsl --set-default-version 2` | 默认使用 WSL2 |
| Windows PowerShell（管理员） | `wsl --set-version Ubuntu 2` | 把已装的 Ubuntu 设为 WSL2 |

---

## 六、常见错误与解决

### 1. 「wsl 不是内部或外部命令」或「无法识别 wsl」

- **原因**：系统太旧或未开启 WSL 功能。
- **解决**：
  - 确认是 **Windows 10 版本 2004 及以上** 或 **Windows 11**（`Win + R` → `winver` 查看）。
  - 以管理员打开 PowerShell，先开启功能再安装：
    ```powershell
    dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
    dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
    ```
    然后**重启**，再执行 `wsl --install`。

### 2. 安装或启动时报错：虚拟化、Hyper-V、虚拟机平台相关

- **原因**：电脑没开「虚拟化」或 Windows 的「虚拟机平台」未启用。
- **解决**：
  - **开 BIOS 虚拟化**：重启进 BIOS/UEFI，找到 Virtualization Technology、VT-x、AMD-V 等，设为 **Enabled**，保存退出。
  - **开 Windows 功能**：
    - `Win + R` → 输入 `optionalfeatures` 回车。
    - 勾选 **「虚拟机平台」** 和 **「适用于 Linux 的 Windows 子系统」**（如果有），确定后重启。

### 3. 已经装了 WSL1，想换成 WSL2

在**管理员 PowerShell** 里：

```powershell
wsl --set-default-version 2
wsl --set-version Ubuntu 2
```

（把 `Ubuntu` 换成你的发行版名字。）转换可能需要几分钟。

### 4. 下载 Ubuntu 很慢或失败

- 多试几次，或换一个网络环境。
- 若公司/学校有代理，可能需要在 Windows 网络设置里配置代理，WSL 会沿用系统代理。

---

## 七、下一步

WSL 和 Ubuntu 装好并能正常进入后，继续看 **02-Ubuntu24.04初始化**：第一次进入 Ubuntu 要做哪些基本设置（用户、密码、系统更新等）。
