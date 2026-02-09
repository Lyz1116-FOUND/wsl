<<<<<<< HEAD
# 09 - Jupyter 与 ipynb 讲解

这一节用「人话」讲清楚：ipynb 是什么、和 .py 的区别、Kernel 是什么，以及如何把 Conda 环境注册为 Jupyter Kernel，方便在 VSCode 里用。

---

## 一、这一步在干什么

- 理解 **ipynb** 是什么、和 **.py** 的区别。
- 理解 **Kernel** 是什么、和「用哪个 Python 跑代码」的关系。
- 学会**把 Conda 环境注册为 Jupyter Kernel**（若在 08 节已做过，这里会再解释一遍原理）。
- 为在 VSCode 里正确选择 Kernel、跑 ipynb 打基础。

---

## 二、ipynb 是什么？和 .py 的区别

### ipynb 是什么

**ipynb** 是 **Jupyter Notebook** 的文件后缀（例如 `demo.ipynb`），全称是 **I**nteractive **Py**thon **N**ote**b**ook。

可以把它想成「**带格子的笔记本**」：

- 每一格（**单元格 / cell**）里可以写：
  - **代码**：一段 Python 代码，可以单独运行，结果直接显示在下面。
  - **文字**：用 Markdown 写说明、公式、标题，方便做笔记和报告。
- 你可以**从上到下**一段段运行，也可以**乱序**运行某几段，适合做实验、调试、写教程。

所以：**ipynb = 代码 + 说明混在一起、可以一段段运行的「笔记本」文件。**

### 和 .py 的区别

| 对比项 | .py 文件 | .ipynb 文件 |
|--------|----------|-------------|
| 内容 | 纯代码，一般从头执行到尾 | 代码 + Markdown 说明，可分段执行 |
| 运行方式 | 整份文件一起跑（或自己写 `if __name__ == '__main__'` 等） | 可以只跑某几格，反复改某格再跑 |
| 结果 | 结果在终端或打印出来 | 结果直接显示在对应格子下面（图、表、文字） |
| 适合 | 正式脚本、项目主程序、要复用的代码 | 学习、实验、写报告、做演示 |

**总结**：
- 学语法、试想法、写报告、跟教程一步步跑 → 用 **ipynb** 更顺手。
- 写要复用的程序、命令行工具、项目主入口 → 用 **.py** 更合适。
两者可以并存：在 ipynb 里试好的代码，再复制到 .py 里整理成脚本。

---

## 三、Kernel 是什么？和「用哪个 Python」的关系

### Kernel 是什么

**Kernel（内核）** 在 Jupyter 里指的是：**真正执行你写的代码的那个「引擎」**。

- 你在一格子里写了 `import torch`，点击运行，**不是** Jupyter 界面自己算的，而是把这段代码发给一个 **Python 进程**去执行，那个进程就是「当前选中的 Kernel」。
- 所以：**Kernel = 一个正在运行的、带特定 Python 环境的解释器进程。**
  选哪个 Kernel，就等于选「用哪里的 Python、装了什么包」来跑这段代码。

### 和 Conda 环境的关系

- 你用 Conda 建了一个环境（例如 `dl`），里面装了 Python、PyTorch、numpy 等。
- 若**没有**把这个环境注册成 Jupyter Kernel，Jupyter（或 VSCode）就「看不到」这个环境，你选 Kernel 时可能只有「系统 Python」或别的环境。
- **注册成 Kernel** 之后，Jupyter 里会多出一个选项（例如「Python (dl)」），选它就等于用「dl 这个 Conda 环境里的 Python」来跑代码。

所以：**在 Jupyter / VSCode 里选对 Kernel = 选对你装 PyTorch 和常用库的那个 Conda 环境。**

---

## 四、如何把 Conda 环境注册为 Jupyter Kernel

在 **08-深度学习常见库安装** 里已经给过命令，这里再写一遍并解释含义。

### 第一步：激活要注册的那个环境

```bash
conda activate dl
```

把 `dl` 换成你的环境名。

### 第二步：确认已安装 ipykernel

若按 08 节装过，一般已经有了。若没有：

```bash
conda install -y ipykernel
```

或：

```bash
pip install ipykernel
```

### 第三步：注册为 Kernel

```bash
python -m ipykernel install --user --name dl --display-name "Python (dl)"
```

**人话解释**：

- `python -m ipykernel install`：用**当前环境**的 Python 执行 ipykernel 的「安装内核」功能。
- `--user`：把内核信息写在你用户目录下（`~/.local/share/jupyter/kernels/`），不需要 root 权限。
- `--name dl`：内核的**内部 ID** 叫 `dl`（建议和 conda 环境名一致，方便记）。
- `--display-name "Python (dl)"`：在 Jupyter、VSCode 的「选择 Kernel」列表里显示的名字，写成「Python (dl)」一眼能看出是哪个环境。

注册成功后，在 Jupyter 或 VSCode 里选 Kernel 时，就能看到「Python (dl)」并选中它。

### 第四步：查看已注册的 Kernel（可选）

```bash
jupyter kernelspec list
```

会列出所有已注册的内核名称和路径，确认 `dl` 在里边即可。

---

## 五、命令小结

| 目的 | 命令 |
|------|------|
| 激活环境 | `conda activate dl` |
| 装 ipykernel（若未装） | `conda install -y ipykernel` 或 `pip install ipykernel` |
| 注册为 Jupyter Kernel | `python -m ipykernel install --user --name dl --display-name "Python (dl)"` |
| 查看已注册 Kernel | `jupyter kernelspec list` |

---

## 六、常见错误与解决

### 1. 在 VSCode 里打开 ipynb，没有「Python (dl)」可选

- 确认是用 **「在 WSL 中打开」** 的方式打开的项目（VSCode 连的是 WSL），这样 Kernel 列表才会出现 WSL 里注册的 `dl`。
- 确认已经在 WSL 里执行过 `python -m ipykernel install --user --name dl --display-name "Python (dl)"`。
- 在 VSCode 里：点「选择内核」→「Jupyter Kernel」→ 看是否有「Python (dl)」；若没有，试「选择其他内核」→「Jupyter Kernel」或「Python 环境」里选对应 conda 环境。

### 2. 选了「Python (dl)」但 import torch 报错

- 说明当前 Kernel 对应的并不是你装 PyTorch 的那个环境。
- 在 WSL 终端里 `conda activate dl` 后执行 `which python` 和 `python -c "import torch; print(torch.__version__)"`，确认环境没问题；再在 VSCode 里重新选一次 Kernel，选名字里带 `dl` 或路径指向该环境的那一个。

### 3. 想删掉某个已注册的 Kernel

```bash
jupyter kernelspec uninstall dl
```

把 `dl` 换成要删的内核名（`jupyter kernelspec list` 里显示的名字）。删掉后还可以重新用上面的 `python -m ipykernel install ...` 再注册。

---

## 七、下一步

理解 ipynb、Kernel 和「把 Conda 环境注册为 Kernel」之后，继续 **10-VSCode连接WSL** 和 **11-VSCode-Python与ipynb配置**：在 VSCode 里连上 WSL、选对 Python 解释器和 Jupyter Kernel，就能顺利跑 `.py` 和 `.ipynb` 了。
=======
# 09 - Jupyter 与 ipynb 讲解

这一节用「人话」讲清楚：ipynb 是什么、和 .py 的区别、Kernel 是什么，以及如何把 Conda 环境注册为 Jupyter Kernel，方便在 VSCode 里用。

---

## 一、这一步在干什么

- 理解 **ipynb** 是什么、和 **.py** 的区别。
- 理解 **Kernel** 是什么、和「用哪个 Python 跑代码」的关系。
- 学会**把 Conda 环境注册为 Jupyter Kernel**（若在 08 节已做过，这里会再解释一遍原理）。
- 为在 VSCode 里正确选择 Kernel、跑 ipynb 打基础。

---

## 二、ipynb 是什么？和 .py 的区别

### ipynb 是什么

**ipynb** 是 **Jupyter Notebook** 的文件后缀（例如 `demo.ipynb`），全称是 **I**nteractive **Py**thon **N**ote**b**ook。

可以把它想成「**带格子的笔记本**」：

- 每一格（**单元格 / cell**）里可以写：
  - **代码**：一段 Python 代码，可以单独运行，结果直接显示在下面。
  - **文字**：用 Markdown 写说明、公式、标题，方便做笔记和报告。
- 你可以**从上到下**一段段运行，也可以**乱序**运行某几段，适合做实验、调试、写教程。

所以：**ipynb = 代码 + 说明混在一起、可以一段段运行的「笔记本」文件。**

### 和 .py 的区别

| 对比项 | .py 文件 | .ipynb 文件 |
|--------|----------|-------------|
| 内容 | 纯代码，一般从头执行到尾 | 代码 + Markdown 说明，可分段执行 |
| 运行方式 | 整份文件一起跑（或自己写 `if __name__ == '__main__'` 等） | 可以只跑某几格，反复改某格再跑 |
| 结果 | 结果在终端或打印出来 | 结果直接显示在对应格子下面（图、表、文字） |
| 适合 | 正式脚本、项目主程序、要复用的代码 | 学习、实验、写报告、做演示 |

**总结**：
- 学语法、试想法、写报告、跟教程一步步跑 → 用 **ipynb** 更顺手。
- 写要复用的程序、命令行工具、项目主入口 → 用 **.py** 更合适。
两者可以并存：在 ipynb 里试好的代码，再复制到 .py 里整理成脚本。

---

## 三、Kernel 是什么？和「用哪个 Python」的关系

### Kernel 是什么

**Kernel（内核）** 在 Jupyter 里指的是：**真正执行你写的代码的那个「引擎」**。

- 你在一格子里写了 `import torch`，点击运行，**不是** Jupyter 界面自己算的，而是把这段代码发给一个 **Python 进程**去执行，那个进程就是「当前选中的 Kernel」。
- 所以：**Kernel = 一个正在运行的、带特定 Python 环境的解释器进程。**
  选哪个 Kernel，就等于选「用哪里的 Python、装了什么包」来跑这段代码。

### 和 Conda 环境的关系

- 你用 Conda 建了一个环境（例如 `dl`），里面装了 Python、PyTorch、numpy 等。
- 若**没有**把这个环境注册成 Jupyter Kernel，Jupyter（或 VSCode）就「看不到」这个环境，你选 Kernel 时可能只有「系统 Python」或别的环境。
- **注册成 Kernel** 之后，Jupyter 里会多出一个选项（例如「Python (dl)」），选它就等于用「dl 这个 Conda 环境里的 Python」来跑代码。

所以：**在 Jupyter / VSCode 里选对 Kernel = 选对你装 PyTorch 和常用库的那个 Conda 环境。**

---

## 四、如何把 Conda 环境注册为 Jupyter Kernel

在 **08-深度学习常见库安装** 里已经给过命令，这里再写一遍并解释含义。

### 第一步：激活要注册的那个环境

```bash
conda activate dl
```

把 `dl` 换成你的环境名。

### 第二步：确认已安装 ipykernel

若按 08 节装过，一般已经有了。若没有：

```bash
conda install -y ipykernel
```

或：

```bash
pip install ipykernel
```

### 第三步：注册为 Kernel

```bash
python -m ipykernel install --user --name dl --display-name "Python (dl)"
```

**人话解释**：

- `python -m ipykernel install`：用**当前环境**的 Python 执行 ipykernel 的「安装内核」功能。
- `--user`：把内核信息写在你用户目录下（`~/.local/share/jupyter/kernels/`），不需要 root 权限。
- `--name dl`：内核的**内部 ID** 叫 `dl`（建议和 conda 环境名一致，方便记）。
- `--display-name "Python (dl)"`：在 Jupyter、VSCode 的「选择 Kernel」列表里显示的名字，写成「Python (dl)」一眼能看出是哪个环境。

注册成功后，在 Jupyter 或 VSCode 里选 Kernel 时，就能看到「Python (dl)」并选中它。

### 第四步：查看已注册的 Kernel（可选）

```bash
jupyter kernelspec list
```

会列出所有已注册的内核名称和路径，确认 `dl` 在里边即可。

---

## 五、命令小结

| 目的 | 命令 |
|------|------|
| 激活环境 | `conda activate dl` |
| 装 ipykernel（若未装） | `conda install -y ipykernel` 或 `pip install ipykernel` |
| 注册为 Jupyter Kernel | `python -m ipykernel install --user --name dl --display-name "Python (dl)"` |
| 查看已注册 Kernel | `jupyter kernelspec list` |

---

## 六、常见错误与解决

### 1. 在 VSCode 里打开 ipynb，没有「Python (dl)」可选

- 确认是用 **「在 WSL 中打开」** 的方式打开的项目（VSCode 连的是 WSL），这样 Kernel 列表才会出现 WSL 里注册的 `dl`。
- 确认已经在 WSL 里执行过 `python -m ipykernel install --user --name dl --display-name "Python (dl)"`。
- 在 VSCode 里：点「选择内核」→「Jupyter Kernel」→ 看是否有「Python (dl)」；若没有，试「选择其他内核」→「Jupyter Kernel」或「Python 环境」里选对应 conda 环境。

### 2. 选了「Python (dl)」但 import torch 报错

- 说明当前 Kernel 对应的并不是你装 PyTorch 的那个环境。
- 在 WSL 终端里 `conda activate dl` 后执行 `which python` 和 `python -c "import torch; print(torch.__version__)"`，确认环境没问题；再在 VSCode 里重新选一次 Kernel，选名字里带 `dl` 或路径指向该环境的那一个。

### 3. 想删掉某个已注册的 Kernel

```bash
jupyter kernelspec uninstall dl
```

把 `dl` 换成要删的内核名（`jupyter kernelspec list` 里显示的名字）。删掉后还可以重新用上面的 `python -m ipykernel install ...` 再注册。

---

## 七、下一步

理解 ipynb、Kernel 和「把 Conda 环境注册为 Kernel」之后，继续 **10-VSCode连接WSL** 和 **11-VSCode-Python与ipynb配置**：在 VSCode 里连上 WSL、选对 Python 解释器和 Jupyter Kernel，就能顺利跑 `.py` 和 `.ipynb` 了。
>>>>>>> ff3889da58936b63dc7f655f20a2ea32f3421ecd
