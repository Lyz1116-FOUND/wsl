<<<<<<< HEAD
# 附录 - 常见问题 FAQ

这一节用「一问一答」的形式，把教程里和日常使用中最常被问到的问题集中回答一遍。遇到类似问题可以先在这里查。

---

## 一、WSL 与 Ubuntu

### Q1：WSL 和虚拟机有什么区别？为什么推荐用 WSL？

**答**：WSL 是 Windows 自带的「Linux 子系统」，和虚拟机相比更轻、和 Windows 集成更好：不用单独「开机」一台虚拟电脑，直接在终端里进 Linux；Windows 的盘在 WSL 里直接当 `/mnt/c/` 等用。做深度学习和 Python 开发，用 WSL 就够用，而且省资源、配置简单。详见 **01-WSL是什么与安装**。

### Q2：我已经装了 WSL1，要不要换成 WSL2？怎么换？

**答**：做深度学习、要用 GPU 或 Docker，建议用 WSL2。在 **Windows PowerShell（管理员）** 里执行：

```powershell
wsl --set-default-version 2
wsl --set-version Ubuntu 2
```

把 `Ubuntu` 换成你实际的发行版名。转换可能需要几分钟。详见 01 节「常见错误与解决」。

### Q3：第一次进 Ubuntu 要设用户名和密码，和 Windows 的登录一样吗？

**答**：不一样。那是 **WSL 里 Linux 的用户**，只在 WSL/Ubuntu 里用（例如执行 `sudo`、登录 WSL 终端时用）。可以设成和 Windows 用户名一样方便记，也可以不一样；密码建议记住，后面 `sudo` 会用到。

### Q4：Ubuntu 里 `apt update` 和 `apt upgrade` 有什么区别？

**答**：`apt update` 只**刷新**本机记录的「有哪些软件、各自什么版本」的列表，不装也不升级任何包。`apt upgrade` 才是根据这个列表**升级**本机已安装的包。所以一般是先 `update` 再 `upgrade`。详见 **02-Ubuntu24.04初始化**。

---

## 二、Conda 与环境

### Q5：Miniconda 和 Anaconda 选哪个？

**答**：本教程推荐 **Miniconda**：体积小、只带 conda 和 Python 基础，需要什么库自己装，环境更干净、好控制。Anaconda 自带几百个科学计算包，开箱即用但占空间大；若你确定要用 Miniconda 按教程一步步装，选 Miniconda 即可。详见 **04-Miniconda安装与原理**。

### Q6：为什么要新建一个 Conda 环境，不用 base？

**答**：base 是 Conda 自带的默认环境，在里面乱装包可能影响 conda 自己的依赖。新建一个环境（例如 `dl`）专门做深度学习，所有 PyTorch、Jupyter 都装在这个环境里，出问题只影响这个环境，不伤 base，也方便以后删掉重建。详见 **05-Conda环境创建与管理**。

### Q7：环境名可以自己起吗？有什么限制？

**答**：可以自己起。建议用小写英文、数字，不要空格；例如 `dl`、`pytorch`、`project1` 都可以。教程里用 `dl` 只是举例，你换成自己喜欢的名字即可，后面所有命令里的 `dl` 都换成你的环境名。

### Q8：conda 和 pip 装包有什么区别？可以混用吗？

**答**：conda 既能装包又能建环境、装 Python 本身；pip 只管装 Python 包。同一环境里**尽量以 conda 为主**，只有 conda 没有的包（如很多 Hugging Face 的库）再用 pip 装；同一个包不要既 conda 装又 pip 装，容易依赖乱。详见 **06-Python与虚拟环境讲解**。

---

## 三、PyTorch 与库

### Q9：PyTorch 稳定版和 Nightly 选哪个？

**答**：**稳定版**适合大多数人，更稳；**Nightly** 是每日构建，能用到最新特性和修复，但可能有不稳定。若你只是入门、跟普通教程学，用稳定版即可；若教程或论文要求用最新 API，再用 Nightly。本教程按 Nightly 写，若想用稳定版，只要把安装命令里的 `pytorch-nightly` 换成 [pytorch.org](https://pytorch.org) 上稳定版的命令即可。详见 **07-PyTorch-Nightly安装**。

### Q10：没有 NVIDIA 显卡，可以装 PyTorch 吗？

**答**：可以。装 **CPU 版**即可（命令里带 `cpuonly` 或 pip 用 `nightly/cpu` 的索引）。CPU 版能学语法、跑小模型、调试代码；只是训练大模型会慢。等有显卡或配好 WSL2 GPU 再装 CUDA 版。详见 07 节。

### Q11：深度学习常用库除了 numpy、pandas、PyTorch，还要装哪些？

**答**：本教程在 **08-深度学习常见库安装** 里给了一整套：numpy、scipy、pandas、matplotlib、seaborn、scikit-learn、tqdm、jupyterlab、ipykernel；可选的还有 transformers、datasets。按 08 节命令在**同一个 Conda 环境**里装齐即可。

---

## 四、Jupyter 与 ipynb

### Q12：.ipynb 和 .py 有什么区别？什么时候用哪个？

**答**：**.ipynb** 是 Jupyter Notebook，可以「代码 + 说明」混在一起、一段段运行，适合学习、实验、写报告。**.py** 是纯代码脚本，一般整份运行，适合正式程序、要复用的代码。两者可以并存：在 ipynb 里试好的代码再整理到 .py。详见 **09-Jupyter与ipynb讲解**。

### Q13：什么是 Jupyter 的 Kernel？和 Conda 环境什么关系？

**答**：Kernel 就是「执行 ipynb 里代码的引擎」，对应一个正在运行的 Python 进程。把 Conda 环境「注册为 Jupyter Kernel」后，在 Jupyter/VSCode 里选这个 Kernel，就等于用这个 Conda 环境里的 Python 和已装的包来跑代码。详见 09 节。

### Q14：在 VSCode 里打开 ipynb，没有「Python (dl)」可选怎么办？

**答**：先确认两件事：① VSCode 是否**连到 WSL**（左下角「WSL: Ubuntu」）；② 是否在 WSL 里执行过「把环境注册为 Kernel」：`python -m ipykernel install --user --name dl --display-name "Python (dl)"`（把 `dl` 换成你的环境名）。若都做了仍没有，在「选择内核」里试「选择其他内核」→「Jupyter Kernel」或「Python 环境」→ 选 WSL 下对应 Conda 环境。详见 **11-VSCode-Python与ipynb配置** 和 **13-常见错误与排查**。

---

## 五、VSCode

### Q15：为什么要用 VSCode 连接 WSL，而不是在 Windows 上直接装 Python？

**答**：在 WSL 里装 Python、Conda、PyTorch，可以保证环境和很多教程、论文代码一致（Linux 环境）；用 VSCode「连接 WSL」后，你在 Windows 上像平时一样写代码、点运行，但代码实际在 WSL 里执行，不用在 Windows 上再装一套 Python，也避免「在 Windows 上跑出问题、在 Linux 上才对」的差异。详见 **10-VSCode连接WSL**。

### Q16：VSCode 里「选择 Python 解释器」和「选择 Jupyter Kernel」有什么区别？

**答**：「选择 Python 解释器」决定：运行 .py 文件、调试、终端里默认的 `python` 用哪个环境。「选择 Jupyter Kernel」决定：运行 .ipynb 里每个单元格时用哪个环境。两者**最好选同一个 Conda 环境**（例如都是 `dl`），这样 .py 和 .ipynb 用的包一致。详见 **11-VSCode-Python与ipynb配置**。

### Q17：settings.json 放在哪里？用户级和工作区有什么区别？

**答**：**用户级**对你这台电脑上所有项目生效（Windows 上一般在 `%APPDATA%\Code\User\settings.json`；WSL 里可能在 `~/.config/Code/User/settings.json`）。**工作区**只对当前打开的文件夹生效，放在项目里的 `.vscode/settings.json`。本教程建议把 Python、Jupyter、终端相关配置放在项目的 `.vscode/settings.json`，这样只在这个项目里生效。详见 **12-VSCode-settings.json示例**。

---

## 六、报错与排查

### Q18：终端里输入 conda 提示 command not found，怎么办？

**答**：先执行 `source ~/.bashrc`，再试 `conda --version`。若仍不行，手动执行一次 conda 初始化（把路径换成你的）：`~/miniconda3/bin/conda init bash`，然后 `source ~/.bashrc`。若你用的是 zsh，把 `bash` 换成 `zsh`，`~/.bashrc` 换成 `~/.zshrc`。详见 **13-常见错误与排查**「conda: command not found」。

### Q19：import torch 报错 No module named 'torch'，怎么办？

**答**：说明当前用的 Python **不是**装 PyTorch 的那个环境。在 WSL 终端里先 `conda activate 你的环境名`，再 `python -c "import torch"` 确认环境没问题；在 VSCode 里把「Python 解释器」和「Jupyter Kernel」都选成这个环境。若终端里也报错，说明该环境里没装 PyTorch，回到 **07-PyTorch-Nightly安装** 在该环境里重装。详见 13 节「torch import 报错」。

### Q20：VSCode 里选不到 WSL 的 Conda 环境，只有 Windows 的 Python？

**答**：说明当前 VSCode 窗口**没有连到 WSL**（可能打开的是 Windows 下的文件夹）。正确方式：在 **WSL 的 Ubuntu 终端**里 `cd` 到项目目录，执行 `code .`，在**这个**打开的窗口里再选解释器/Kernel。详见 13 节「VSCode 选不到环境」。

---

## 七、其它

### Q21：教程里说的「人话解释」是什么意思？

**答**：就是不用太多术语，用日常说法解释「这条命令在干什么、为什么要这么做」，方便零基础读者理解。

### Q22：所有命令都要在 WSL 的 Ubuntu 终端里执行吗？

**答**：**装 WSL 本身**的那几条命令（如 `wsl --install`、`wsl --set-default-version 2`）要在 **Windows 的 PowerShell（管理员）** 里执行。除此之外，本教程里涉及 Conda、Python、apt、bash 等的命令，都在 **WSL 的 Ubuntu 终端**里执行（或 VSCode 连到 WSL 后打开的终端）。

### Q23：可以跳过某几节吗？

**答**：建议**按顺序**从 00 做到 13，尤其是 01～05 不要跳，否则后面容易「找不到 conda」「选错环境」。若你已经有 WSL 和 Ubuntu，可以从 03 或 04 开始；若已有 Conda 和环境，可以从 07 或 08 开始，但前提是你确认当前环境、路径和教程假设一致。

---

若你的问题不在上面，可以把**完整报错信息**、**你执行过的命令**、**当前环境**（如 WSL 版本、是否连 WSL、环境名等）记下来，便于进一步排查；也可以再翻一遍 **13-常见错误与排查** 和各节末尾的「常见错误与解决」。
=======
# 附录 - 常见问题 FAQ

这一节用「一问一答」的形式，把教程里和日常使用中最常被问到的问题集中回答一遍。遇到类似问题可以先在这里查。

---

## 一、WSL 与 Ubuntu

### Q1：WSL 和虚拟机有什么区别？为什么推荐用 WSL？

**答**：WSL 是 Windows 自带的「Linux 子系统」，和虚拟机相比更轻、和 Windows 集成更好：不用单独「开机」一台虚拟电脑，直接在终端里进 Linux；Windows 的盘在 WSL 里直接当 `/mnt/c/` 等用。做深度学习和 Python 开发，用 WSL 就够用，而且省资源、配置简单。详见 **01-WSL是什么与安装**。

### Q2：我已经装了 WSL1，要不要换成 WSL2？怎么换？

**答**：做深度学习、要用 GPU 或 Docker，建议用 WSL2。在 **Windows PowerShell（管理员）** 里执行：

```powershell
wsl --set-default-version 2
wsl --set-version Ubuntu 2
```

把 `Ubuntu` 换成你实际的发行版名。转换可能需要几分钟。详见 01 节「常见错误与解决」。

### Q3：第一次进 Ubuntu 要设用户名和密码，和 Windows 的登录一样吗？

**答**：不一样。那是 **WSL 里 Linux 的用户**，只在 WSL/Ubuntu 里用（例如执行 `sudo`、登录 WSL 终端时用）。可以设成和 Windows 用户名一样方便记，也可以不一样；密码建议记住，后面 `sudo` 会用到。

### Q4：Ubuntu 里 `apt update` 和 `apt upgrade` 有什么区别？

**答**：`apt update` 只**刷新**本机记录的「有哪些软件、各自什么版本」的列表，不装也不升级任何包。`apt upgrade` 才是根据这个列表**升级**本机已安装的包。所以一般是先 `update` 再 `upgrade`。详见 **02-Ubuntu24.04初始化**。

---

## 二、Conda 与环境

### Q5：Miniconda 和 Anaconda 选哪个？

**答**：本教程推荐 **Miniconda**：体积小、只带 conda 和 Python 基础，需要什么库自己装，环境更干净、好控制。Anaconda 自带几百个科学计算包，开箱即用但占空间大；若你确定要用 Miniconda 按教程一步步装，选 Miniconda 即可。详见 **04-Miniconda安装与原理**。

### Q6：为什么要新建一个 Conda 环境，不用 base？

**答**：base 是 Conda 自带的默认环境，在里面乱装包可能影响 conda 自己的依赖。新建一个环境（例如 `dl`）专门做深度学习，所有 PyTorch、Jupyter 都装在这个环境里，出问题只影响这个环境，不伤 base，也方便以后删掉重建。详见 **05-Conda环境创建与管理**。

### Q7：环境名可以自己起吗？有什么限制？

**答**：可以自己起。建议用小写英文、数字，不要空格；例如 `dl`、`pytorch`、`project1` 都可以。教程里用 `dl` 只是举例，你换成自己喜欢的名字即可，后面所有命令里的 `dl` 都换成你的环境名。

### Q8：conda 和 pip 装包有什么区别？可以混用吗？

**答**：conda 既能装包又能建环境、装 Python 本身；pip 只管装 Python 包。同一环境里**尽量以 conda 为主**，只有 conda 没有的包（如很多 Hugging Face 的库）再用 pip 装；同一个包不要既 conda 装又 pip 装，容易依赖乱。详见 **06-Python与虚拟环境讲解**。

---

## 三、PyTorch 与库

### Q9：PyTorch 稳定版和 Nightly 选哪个？

**答**：**稳定版**适合大多数人，更稳；**Nightly** 是每日构建，能用到最新特性和修复，但可能有不稳定。若你只是入门、跟普通教程学，用稳定版即可；若教程或论文要求用最新 API，再用 Nightly。本教程按 Nightly 写，若想用稳定版，只要把安装命令里的 `pytorch-nightly` 换成 [pytorch.org](https://pytorch.org) 上稳定版的命令即可。详见 **07-PyTorch-Nightly安装**。

### Q10：没有 NVIDIA 显卡，可以装 PyTorch 吗？

**答**：可以。装 **CPU 版**即可（命令里带 `cpuonly` 或 pip 用 `nightly/cpu` 的索引）。CPU 版能学语法、跑小模型、调试代码；只是训练大模型会慢。等有显卡或配好 WSL2 GPU 再装 CUDA 版。详见 07 节。

### Q11：深度学习常用库除了 numpy、pandas、PyTorch，还要装哪些？

**答**：本教程在 **08-深度学习常见库安装** 里给了一整套：numpy、scipy、pandas、matplotlib、seaborn、scikit-learn、tqdm、jupyterlab、ipykernel；可选的还有 transformers、datasets。按 08 节命令在**同一个 Conda 环境**里装齐即可。

---

## 四、Jupyter 与 ipynb

### Q12：.ipynb 和 .py 有什么区别？什么时候用哪个？

**答**：**.ipynb** 是 Jupyter Notebook，可以「代码 + 说明」混在一起、一段段运行，适合学习、实验、写报告。**.py** 是纯代码脚本，一般整份运行，适合正式程序、要复用的代码。两者可以并存：在 ipynb 里试好的代码再整理到 .py。详见 **09-Jupyter与ipynb讲解**。

### Q13：什么是 Jupyter 的 Kernel？和 Conda 环境什么关系？

**答**：Kernel 就是「执行 ipynb 里代码的引擎」，对应一个正在运行的 Python 进程。把 Conda 环境「注册为 Jupyter Kernel」后，在 Jupyter/VSCode 里选这个 Kernel，就等于用这个 Conda 环境里的 Python 和已装的包来跑代码。详见 09 节。

### Q14：在 VSCode 里打开 ipynb，没有「Python (dl)」可选怎么办？

**答**：先确认两件事：① VSCode 是否**连到 WSL**（左下角「WSL: Ubuntu」）；② 是否在 WSL 里执行过「把环境注册为 Kernel」：`python -m ipykernel install --user --name dl --display-name "Python (dl)"`（把 `dl` 换成你的环境名）。若都做了仍没有，在「选择内核」里试「选择其他内核」→「Jupyter Kernel」或「Python 环境」→ 选 WSL 下对应 Conda 环境。详见 **11-VSCode-Python与ipynb配置** 和 **13-常见错误与排查**。

---

## 五、VSCode

### Q15：为什么要用 VSCode 连接 WSL，而不是在 Windows 上直接装 Python？

**答**：在 WSL 里装 Python、Conda、PyTorch，可以保证环境和很多教程、论文代码一致（Linux 环境）；用 VSCode「连接 WSL」后，你在 Windows 上像平时一样写代码、点运行，但代码实际在 WSL 里执行，不用在 Windows 上再装一套 Python，也避免「在 Windows 上跑出问题、在 Linux 上才对」的差异。详见 **10-VSCode连接WSL**。

### Q16：VSCode 里「选择 Python 解释器」和「选择 Jupyter Kernel」有什么区别？

**答**：「选择 Python 解释器」决定：运行 .py 文件、调试、终端里默认的 `python` 用哪个环境。「选择 Jupyter Kernel」决定：运行 .ipynb 里每个单元格时用哪个环境。两者**最好选同一个 Conda 环境**（例如都是 `dl`），这样 .py 和 .ipynb 用的包一致。详见 **11-VSCode-Python与ipynb配置**。

### Q17：settings.json 放在哪里？用户级和工作区有什么区别？

**答**：**用户级**对你这台电脑上所有项目生效（Windows 上一般在 `%APPDATA%\Code\User\settings.json`；WSL 里可能在 `~/.config/Code/User/settings.json`）。**工作区**只对当前打开的文件夹生效，放在项目里的 `.vscode/settings.json`。本教程建议把 Python、Jupyter、终端相关配置放在项目的 `.vscode/settings.json`，这样只在这个项目里生效。详见 **12-VSCode-settings.json示例**。

---

## 六、报错与排查

### Q18：终端里输入 conda 提示 command not found，怎么办？

**答**：先执行 `source ~/.bashrc`，再试 `conda --version`。若仍不行，手动执行一次 conda 初始化（把路径换成你的）：`~/miniconda3/bin/conda init bash`，然后 `source ~/.bashrc`。若你用的是 zsh，把 `bash` 换成 `zsh`，`~/.bashrc` 换成 `~/.zshrc`。详见 **13-常见错误与排查**「conda: command not found」。

### Q19：import torch 报错 No module named 'torch'，怎么办？

**答**：说明当前用的 Python **不是**装 PyTorch 的那个环境。在 WSL 终端里先 `conda activate 你的环境名`，再 `python -c "import torch"` 确认环境没问题；在 VSCode 里把「Python 解释器」和「Jupyter Kernel」都选成这个环境。若终端里也报错，说明该环境里没装 PyTorch，回到 **07-PyTorch-Nightly安装** 在该环境里重装。详见 13 节「torch import 报错」。

### Q20：VSCode 里选不到 WSL 的 Conda 环境，只有 Windows 的 Python？

**答**：说明当前 VSCode 窗口**没有连到 WSL**（可能打开的是 Windows 下的文件夹）。正确方式：在 **WSL 的 Ubuntu 终端**里 `cd` 到项目目录，执行 `code .`，在**这个**打开的窗口里再选解释器/Kernel。详见 13 节「VSCode 选不到环境」。

---

## 七、其它

### Q21：教程里说的「人话解释」是什么意思？

**答**：就是不用太多术语，用日常说法解释「这条命令在干什么、为什么要这么做」，方便零基础读者理解。

### Q22：所有命令都要在 WSL 的 Ubuntu 终端里执行吗？

**答**：**装 WSL 本身**的那几条命令（如 `wsl --install`、`wsl --set-default-version 2`）要在 **Windows 的 PowerShell（管理员）** 里执行。除此之外，本教程里涉及 Conda、Python、apt、bash 等的命令，都在 **WSL 的 Ubuntu 终端**里执行（或 VSCode 连到 WSL 后打开的终端）。

### Q23：可以跳过某几节吗？

**答**：建议**按顺序**从 00 做到 13，尤其是 01～05 不要跳，否则后面容易「找不到 conda」「选错环境」。若你已经有 WSL 和 Ubuntu，可以从 03 或 04 开始；若已有 Conda 和环境，可以从 07 或 08 开始，但前提是你确认当前环境、路径和教程假设一致。

---

若你的问题不在上面，可以把**完整报错信息**、**你执行过的命令**、**当前环境**（如 WSL 版本、是否连 WSL、环境名等）记下来，便于进一步排查；也可以再翻一遍 **13-常见错误与排查** 和各节末尾的「常见错误与解决」。
>>>>>>> ff3889da58936b63dc7f655f20a2ea32f3421ecd
