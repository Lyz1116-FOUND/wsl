<<<<<<< HEAD
# 10 - VSCode 连接 WSL

这一节说明为什么要用 VSCode、需要安装哪些插件（WSL、Python、Jupyter），以及如何从 Windows 打开 VSCode 并「连接」到 WSL，让编辑和运行都在 WSL 里进行。

---

## 一、这一步在干什么

- 理解**为什么要用 VSCode** 来写 Python 和 Jupyter（而不是只用记事本或网页版 Jupyter）。
- 在 Windows 上安装/打开 **VSCode**，并安装 **WSL**、**Python**、**Jupyter** 三个插件。
- 学会**从 Windows 连接 WSL**：在 WSL 里打开一个文件夹，让 VSCode 的终端、运行、调试都在 WSL 的 Ubuntu 里执行。

---

## 二、为什么要用 VSCode

- **一个编辑器搞定**：既能写 `.py` 脚本，又能写 `.ipynb` 笔记本，还能写 Markdown、配置等。
- **和 WSL 无缝配合**：通过「连接 WSL」，VSCode 的终端、Python 解释器、Jupyter Kernel 都用的是 WSL 里的环境，不用在 Windows 上再装一套 Python。
- **体验好**：代码补全、跳转、调试、Git 集成、扩展丰富，对新手和进阶都友好。
- **免费**：微软官方维护，免费使用。

所以本教程用 **VSCode + WSL 扩展** 作为「在 Windows 上写代码、在 WSL 里跑代码」的标准方式。

---

## 三、需要安装的插件

在 VSCode 里按 **Ctrl+Shift+X**（或左侧边栏点「扩展」图标），搜索并安装下面三个：

### 1. WSL（必装）

- **名称**：**WSL**（发布者一般是 Microsoft）。
- **作用**：让 VSCode 能「连到」WSL，在 WSL 里打开文件夹、开终端、运行代码，都用 WSL 里的环境。
- **安装后**：可以在「远程」里选择「连接到 WSL」，或从 WSL 终端里用 `code .` 打开当前目录。

### 2. Python（必装）

- **名称**：**Python**（发布者一般是 Microsoft）。
- **作用**：语法高亮、运行/调试 .py 文件、选择 Python 解释器、集成 Jupyter（在 VSCode 里跑 ipynb）。
- **安装后**：打开 .py 或 .ipynb 时，会提示你选择 Python 解释器或 Jupyter Kernel。

### 3. Jupyter（必装，若要用 ipynb）

- **名称**：**Jupyter**（发布者一般是 Microsoft）。
- **作用**：在 VSCode 里直接打开、编辑、运行 .ipynb 文件，选择 Kernel、显示输出和图表。
- **安装后**：双击 .ipynb 即可在 VSCode 里以笔记本形式编辑和运行，无需单独开浏览器。

**小结**：装好 **WSL**、**Python**、**Jupyter** 这三个，就够我们「连 WSL + 跑 .py + 跑 .ipynb」用了。

---

## 四、如何从 Windows 连接 WSL

目标：让 VSCode 的「当前工作区」在 **WSL 的 Ubuntu** 里，这样终端、Python、Jupyter 都用 WSL 里的 Conda 环境。

### 方法一：从 WSL 终端里打开 VSCode（推荐）

1. 在 Windows 里打开 **Ubuntu**（或 WSL）终端。
2. 进入你想用 VSCode 打开的目录，例如家目录或项目目录：
   ```bash
   cd ~
   ```
   或：
   ```bash
   cd /home/你的用户名/项目目录
   ```
3. 输入下面命令并回车：
   ```bash
   code .
   ```
   **人话**：`code` 是 VSCode 的命令行工具，`.` 表示「当前目录」。执行后会在 Windows 上打开 VSCode，并且**当前工作区就是 WSL 里的这个目录**。

4. 第一次用可能会提示「安装 VSCode Server」或「正在连接 WSL」，等它完成即可。之后左下角会显示 **「WSL: Ubuntu」** 之类，表示已经连到 WSL。

这样，你在 VSCode 里开的**终端**（Ctrl+`）就是 WSL 的 bash，装的 **Python / Conda / Jupyter** 都是 WSL 里的，不会用到 Windows 上的 Python。

### 方法二：从 VSCode 里主动连到 WSL

1. 在 Windows 上打开 **VSCode**（不要求先开 WSL 终端）。
2. 按 **Ctrl+Shift+P** 打开命令面板，输入 **WSL**。
3. 选择 **「WSL: 连接到 WSL」** 或 **「WSL: 在新窗口中连接 WSL」**。
4. 选择你的 Linux 发行版（例如 **Ubuntu** 或 **Ubuntu-24.04**）。
5. 新窗口会连到 WSL，此时再通过 **文件 → 打开文件夹** 选择 WSL 里的目录（例如 `/home/你的用户名`）。

这样也能达到「当前工作区在 WSL 里」的效果。

---

## 五、怎么确认已经连上 WSL

- **左下角**：会显示 **「WSL: Ubuntu」** 或 **「WSL: Ubuntu-24.04」**，表示当前窗口连的是 WSL。
- **终端**：按 **Ctrl+`** 打开终端，提示符应是 `用户名@电脑名` 且路径像 `/home/用户名/...`，输入 `pwd`、`ls` 能看到 WSL 里的目录。
- **选择 Python 时**：点「选择解释器」应能看到 WSL 里 Conda 环境的路径（如 `/home/用户名/miniconda3/envs/dl/bin/python`）。

若以上都符合，说明已经正确连到 WSL，下一步就是在 **11-VSCode-Python与ipynb配置** 里选对 Python 解释器和 Jupyter Kernel。

---

## 六、常见错误与解决

### 1. 在 Windows 终端里输入 `code .` 没反应或报错

- **原因**：VSCode 没有加入系统 PATH，或还没装 WSL 扩展。
- **解决**：
  - 在 VSCode 里按 Ctrl+Shift+P，输入 **「Shell 命令: 在 PATH 中安装 'code' 命令」**，执行一次。
  - 然后**在 WSL 的 Ubuntu 终端里**再试 `code .`（不要只在 Windows 的 CMD/PowerShell 里试）。

### 2. 点了「连接 WSL」后一直卡在「正在连接」

- 确认 WSL 和 Ubuntu 能正常启动（在「开始」里点开 Ubuntu 能进终端）。
- 关掉 VSCode 再开一次，或重启 WSL：在 Windows PowerShell 里 `wsl --shutdown`，再重新打开 Ubuntu 和 VSCode。

### 3. 左下角没有显示「WSL: Ubuntu」

- 说明当前窗口**没有**连到 WSL，可能打开的是 Windows 上的某个文件夹。
- 用「方法一」在 WSL 终端里 `cd` 到目标目录后执行 `code .`，或用「方法二」先「连接到 WSL」再打开 WSL 里的文件夹。

### 4. 终端里没有 conda、python 或路径是 Windows 的

- 确认左下角是「WSL: Ubuntu」。
- 确认终端是 **WSL 的 bash**（不是 PowerShell 或 CMD）。
- 若刚装完 conda，在终端里执行一次 `source ~/.bashrc` 或新开一个终端标签页。

---

## 七、下一步

VSCode 已经连上 WSL、并能用 WSL 终端后，继续 **11-VSCode-Python与ipynb配置**：选择正确的 Python 解释器和 Jupyter Kernel，让 .py 和 .ipynb 都在你的 Conda 环境里运行。
=======
# 10 - VSCode 连接 WSL

这一节说明为什么要用 VSCode、需要安装哪些插件（WSL、Python、Jupyter），以及如何从 Windows 打开 VSCode 并「连接」到 WSL，让编辑和运行都在 WSL 里进行。

---

## 一、这一步在干什么

- 理解**为什么要用 VSCode** 来写 Python 和 Jupyter（而不是只用记事本或网页版 Jupyter）。
- 在 Windows 上安装/打开 **VSCode**，并安装 **WSL**、**Python**、**Jupyter** 三个插件。
- 学会**从 Windows 连接 WSL**：在 WSL 里打开一个文件夹，让 VSCode 的终端、运行、调试都在 WSL 的 Ubuntu 里执行。

---

## 二、为什么要用 VSCode

- **一个编辑器搞定**：既能写 `.py` 脚本，又能写 `.ipynb` 笔记本，还能写 Markdown、配置等。
- **和 WSL 无缝配合**：通过「连接 WSL」，VSCode 的终端、Python 解释器、Jupyter Kernel 都用的是 WSL 里的环境，不用在 Windows 上再装一套 Python。
- **体验好**：代码补全、跳转、调试、Git 集成、扩展丰富，对新手和进阶都友好。
- **免费**：微软官方维护，免费使用。

所以本教程用 **VSCode + WSL 扩展** 作为「在 Windows 上写代码、在 WSL 里跑代码」的标准方式。

---

## 三、需要安装的插件

在 VSCode 里按 **Ctrl+Shift+X**（或左侧边栏点「扩展」图标），搜索并安装下面三个：

### 1. WSL（必装）

- **名称**：**WSL**（发布者一般是 Microsoft）。
- **作用**：让 VSCode 能「连到」WSL，在 WSL 里打开文件夹、开终端、运行代码，都用 WSL 里的环境。
- **安装后**：可以在「远程」里选择「连接到 WSL」，或从 WSL 终端里用 `code .` 打开当前目录。

### 2. Python（必装）

- **名称**：**Python**（发布者一般是 Microsoft）。
- **作用**：语法高亮、运行/调试 .py 文件、选择 Python 解释器、集成 Jupyter（在 VSCode 里跑 ipynb）。
- **安装后**：打开 .py 或 .ipynb 时，会提示你选择 Python 解释器或 Jupyter Kernel。

### 3. Jupyter（必装，若要用 ipynb）

- **名称**：**Jupyter**（发布者一般是 Microsoft）。
- **作用**：在 VSCode 里直接打开、编辑、运行 .ipynb 文件，选择 Kernel、显示输出和图表。
- **安装后**：双击 .ipynb 即可在 VSCode 里以笔记本形式编辑和运行，无需单独开浏览器。

**小结**：装好 **WSL**、**Python**、**Jupyter** 这三个，就够我们「连 WSL + 跑 .py + 跑 .ipynb」用了。

---

## 四、如何从 Windows 连接 WSL

目标：让 VSCode 的「当前工作区」在 **WSL 的 Ubuntu** 里，这样终端、Python、Jupyter 都用 WSL 里的 Conda 环境。

### 方法一：从 WSL 终端里打开 VSCode（推荐）

1. 在 Windows 里打开 **Ubuntu**（或 WSL）终端。
2. 进入你想用 VSCode 打开的目录，例如家目录或项目目录：
   ```bash
   cd ~
   ```
   或：
   ```bash
   cd /home/你的用户名/项目目录
   ```
3. 输入下面命令并回车：
   ```bash
   code .
   ```
   **人话**：`code` 是 VSCode 的命令行工具，`.` 表示「当前目录」。执行后会在 Windows 上打开 VSCode，并且**当前工作区就是 WSL 里的这个目录**。

4. 第一次用可能会提示「安装 VSCode Server」或「正在连接 WSL」，等它完成即可。之后左下角会显示 **「WSL: Ubuntu」** 之类，表示已经连到 WSL。

这样，你在 VSCode 里开的**终端**（Ctrl+`）就是 WSL 的 bash，装的 **Python / Conda / Jupyter** 都是 WSL 里的，不会用到 Windows 上的 Python。

### 方法二：从 VSCode 里主动连到 WSL

1. 在 Windows 上打开 **VSCode**（不要求先开 WSL 终端）。
2. 按 **Ctrl+Shift+P** 打开命令面板，输入 **WSL**。
3. 选择 **「WSL: 连接到 WSL」** 或 **「WSL: 在新窗口中连接 WSL」**。
4. 选择你的 Linux 发行版（例如 **Ubuntu** 或 **Ubuntu-24.04**）。
5. 新窗口会连到 WSL，此时再通过 **文件 → 打开文件夹** 选择 WSL 里的目录（例如 `/home/你的用户名`）。

这样也能达到「当前工作区在 WSL 里」的效果。

---

## 五、怎么确认已经连上 WSL

- **左下角**：会显示 **「WSL: Ubuntu」** 或 **「WSL: Ubuntu-24.04」**，表示当前窗口连的是 WSL。
- **终端**：按 **Ctrl+`** 打开终端，提示符应是 `用户名@电脑名` 且路径像 `/home/用户名/...`，输入 `pwd`、`ls` 能看到 WSL 里的目录。
- **选择 Python 时**：点「选择解释器」应能看到 WSL 里 Conda 环境的路径（如 `/home/用户名/miniconda3/envs/dl/bin/python`）。

若以上都符合，说明已经正确连到 WSL，下一步就是在 **11-VSCode-Python与ipynb配置** 里选对 Python 解释器和 Jupyter Kernel。

---

## 六、常见错误与解决

### 1. 在 Windows 终端里输入 `code .` 没反应或报错

- **原因**：VSCode 没有加入系统 PATH，或还没装 WSL 扩展。
- **解决**：
  - 在 VSCode 里按 Ctrl+Shift+P，输入 **「Shell 命令: 在 PATH 中安装 'code' 命令」**，执行一次。
  - 然后**在 WSL 的 Ubuntu 终端里**再试 `code .`（不要只在 Windows 的 CMD/PowerShell 里试）。

### 2. 点了「连接 WSL」后一直卡在「正在连接」

- 确认 WSL 和 Ubuntu 能正常启动（在「开始」里点开 Ubuntu 能进终端）。
- 关掉 VSCode 再开一次，或重启 WSL：在 Windows PowerShell 里 `wsl --shutdown`，再重新打开 Ubuntu 和 VSCode。

### 3. 左下角没有显示「WSL: Ubuntu」

- 说明当前窗口**没有**连到 WSL，可能打开的是 Windows 上的某个文件夹。
- 用「方法一」在 WSL 终端里 `cd` 到目标目录后执行 `code .`，或用「方法二」先「连接到 WSL」再打开 WSL 里的文件夹。

### 4. 终端里没有 conda、python 或路径是 Windows 的

- 确认左下角是「WSL: Ubuntu」。
- 确认终端是 **WSL 的 bash**（不是 PowerShell 或 CMD）。
- 若刚装完 conda，在终端里执行一次 `source ~/.bashrc` 或新开一个终端标签页。

---

## 七、下一步

VSCode 已经连上 WSL、并能用 WSL 终端后，继续 **11-VSCode-Python与ipynb配置**：选择正确的 Python 解释器和 Jupyter Kernel，让 .py 和 .ipynb 都在你的 Conda 环境里运行。
>>>>>>> ff3889da58936b63dc7f655f20a2ea32f3421ecd
