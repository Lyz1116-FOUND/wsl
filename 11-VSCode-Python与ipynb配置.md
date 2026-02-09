<<<<<<< HEAD
# 11 - VSCode Python 与 ipynb 配置

这一节在「VSCode 已经连上 WSL」的前提下，教你怎么**选择正确的 Python 解释器**、**选择正确的 Jupyter Kernel**，让 .py 和 .ipynb 都在你的 Conda 环境里顺利运行。

---

## 一、这一步在干什么

- 在 VSCode（已连 WSL）里**选择 Python 解释器**：选你装 PyTorch 和常用库的那个 Conda 环境。
- 在 VSCode 里打开 .ipynb 时**选择 Jupyter Kernel**：选对应同一个 Conda 环境的 Kernel（例如「Python (dl)」）。
- 确认运行 .py 和运行 .ipynb 时，用的都是**同一个环境**，避免「选错环境导致 import 报错」。

---

## 二、前提条件

- 已经完成 **10-VSCode连接WSL**：VSCode 左下角显示「WSL: Ubuntu」，终端是 WSL 的 bash。
- 已经在 WSL 里建好 Conda 环境（例如 `dl`），并装好了 PyTorch、jupyterlab、ipykernel，且执行过 **「把环境注册为 Jupyter Kernel」**（08 或 09 节里的 `python -m ipykernel install --user --name dl --display-name "Python (dl)"`）。

---

## 三、如何选择正确的 Python 解释器

**目的**：让 VSCode 运行 .py 文件、调试、终端里默认的 `python` 都指向你的 Conda 环境（例如 `dl`）。

### 方法一：通过状态栏选择（推荐）

1. 在 VSCode 里打开**任意一个 .py 文件**（没有就新建一个 `test.py`）。
2. 看**右下角状态栏**，一般会显示当前选的 Python 版本，例如「Python 3.11.x」或「Python (dl)」。
   若显示的是「未选择」或 Windows 下的 Python，需要改掉。
3. **点击**状态栏里这个 Python 版本（或「未选择」），会弹出「选择解释器」列表。
4. 在列表里找到 **WSL 里你的 Conda 环境**，例如：
   - **Python 3.11.x ('dl')** 或
   - 路径类似 **`/home/你的用户名/miniconda3/envs/dl/bin/python`**
   点选它。
5. 选完后，状态栏会更新为刚选的环境，之后运行 .py、开终端时的默认 Python 就是这个环境。

### 方法二：通过命令面板选择

1. 按 **Ctrl+Shift+P** 打开命令面板。
2. 输入 **「Python: 选择解释器」**（英文是 Python: Select Interpreter）。
3. 在列表里选 **WSL 下**的 Conda 环境（路径里带 `miniconda3/envs/你的环境名` 或显示为「Python (dl)」等）。

### 怎么确认选对了

- 在 VSCode 里打开**终端**（Ctrl+`），输入：
  ```bash
  which python
  python -c "import torch; print(torch.__version__)"
  ```
  若路径是 `.../miniconda3/envs/dl/bin/python`，且能打印出 PyTorch 版本，说明解释器选对了。

---

## 四、如何选择正确的 Jupyter Kernel

**目的**：在 VSCode 里打开 .ipynb 时，运行每个单元格用的「引擎」是你装 PyTorch 的那个 Conda 环境。

### 方法一：打开 ipynb 时选 Kernel

1. 在 VSCode 里**打开一个 .ipynb 文件**（没有就新建：新建文件 → 选「Jupyter Notebook」或保存为 .ipynb）。
2. 右上角会显示当前选的 **Kernel**，例如「选择内核」或「Python (dl)」。
   若还没选或选错了，点一下那里。
3. 在弹出选项里选 **「Jupyter Kernel」**，然后选 **「Python (dl)」**（或你注册时用的 display-name）。
   若没有，可选 **「Python 环境」**，再选 WSL 里对应的 Conda 环境（例如 `dl`）。
4. 选好后，在某个单元格里写 `import torch` 点运行，能正常执行、无报错，说明 Kernel 选对了。

### 方法二：已经打开 ipynb 后换 Kernel

1. 点右上角 **「选择内核」**（或当前 Kernel 名字）。
2. 选 **「Jupyter Kernel」** → **「Python (dl)」**，或 **「Python 环境」** → 选 WSL 下的 `dl` 环境。

### 怎么确认选对了

- 在 ipynb 里新建一个单元格，写：
  ```python
  import torch
  print(torch.__version__)
  ```
  点运行（或 Shift+Enter）。若没有报错且能打印版本号，说明 Kernel 选对了。

---

## 五、选择解释器 vs 选择 Kernel 的区别（小结）

| 用途 | 选什么 | 在哪里选 |
|------|--------|----------|
| 运行 .py、调试、终端里 `python` | **Python 解释器** | 状态栏点 Python 版本，或 Ctrl+Shift+P →「Python: 选择解释器」 |
| 运行 .ipynb 里每个单元格 | **Jupyter Kernel** | ipynb 右上角「选择内核」→ Jupyter Kernel →「Python (dl)」等 |

两者**最好选同一个 Conda 环境**（例如都是 `dl`），这样 .py 和 .ipynb 用的包一致，不会出现「在 .py 里能 import、在 ipynb 里不能」的问题。

---

## 六、常见错误与解决

### 1. 列表里没有 WSL 下的 Conda 环境 / 只有 Windows 的 Python

- **原因**：当前 VSCode 窗口没有连到 WSL，打开的是 Windows 下的文件夹。
- **解决**：在 **WSL 终端**里 `cd` 到项目目录，执行 `code .`，在**这个** VSCode 窗口里再选解释器/Kernel，就能看到 WSL 里的环境了。

### 2. 选了「Python (dl)」但 import torch 报错

- **原因**：Kernel 对应的可能不是真的 `dl` 环境（例如路径指错了）。
- **解决**：在 WSL 终端里 `conda activate dl`，执行 `which python` 和 `python -c "import torch"` 确认环境没问题；回到 VSCode，重新选 Kernel，选「Python 环境」里路径指向 `.../envs/dl/bin/python` 的那一项。

### 3. ipynb 右上角没有「选择内核」或 Kernel 列表是空的

- 确认已安装 **Jupyter** 和 **Python** 扩展；确认已在 WSL 里执行过 `python -m ipykernel install --user --name dl --display-name "Python (dl)"`。
- 在 VSCode 里点「选择内核」→「选择其他内核」→「Jupyter Kernel」或「Python 环境」，看是否出现 `dl`。

### 4. 运行 .py 时用的不是刚选的解释器

- 运行前再看一眼**右下角**状态栏的 Python，确认是你选的环境；若不对，再点一次状态栏重新选。
- 若用「运行按钮」或 F5 调试，确认 launch 配置里没有写死别的 Python 路径（见 12 节 settings.json 和调试配置）。

---

## 七、下一步

选好 Python 解释器和 Jupyter Kernel 后，可以在 12 节里给出一份 **settings.json 示例**，把 Python 路径、默认 Kernel、终端等写进配置，避免每次都要手动选；遇到问题再查 **13-常见错误与排查** 和 **appendix-常见问题FAQ**。
=======
# 11 - VSCode Python 与 ipynb 配置

这一节在「VSCode 已经连上 WSL」的前提下，教你怎么**选择正确的 Python 解释器**、**选择正确的 Jupyter Kernel**，让 .py 和 .ipynb 都在你的 Conda 环境里顺利运行。

---

## 一、这一步在干什么

- 在 VSCode（已连 WSL）里**选择 Python 解释器**：选你装 PyTorch 和常用库的那个 Conda 环境。
- 在 VSCode 里打开 .ipynb 时**选择 Jupyter Kernel**：选对应同一个 Conda 环境的 Kernel（例如「Python (dl)」）。
- 确认运行 .py 和运行 .ipynb 时，用的都是**同一个环境**，避免「选错环境导致 import 报错」。

---

## 二、前提条件

- 已经完成 **10-VSCode连接WSL**：VSCode 左下角显示「WSL: Ubuntu」，终端是 WSL 的 bash。
- 已经在 WSL 里建好 Conda 环境（例如 `dl`），并装好了 PyTorch、jupyterlab、ipykernel，且执行过 **「把环境注册为 Jupyter Kernel」**（08 或 09 节里的 `python -m ipykernel install --user --name dl --display-name "Python (dl)"`）。

---

## 三、如何选择正确的 Python 解释器

**目的**：让 VSCode 运行 .py 文件、调试、终端里默认的 `python` 都指向你的 Conda 环境（例如 `dl`）。

### 方法一：通过状态栏选择（推荐）

1. 在 VSCode 里打开**任意一个 .py 文件**（没有就新建一个 `test.py`）。
2. 看**右下角状态栏**，一般会显示当前选的 Python 版本，例如「Python 3.11.x」或「Python (dl)」。
   若显示的是「未选择」或 Windows 下的 Python，需要改掉。
3. **点击**状态栏里这个 Python 版本（或「未选择」），会弹出「选择解释器」列表。
4. 在列表里找到 **WSL 里你的 Conda 环境**，例如：
   - **Python 3.11.x ('dl')** 或
   - 路径类似 **`/home/你的用户名/miniconda3/envs/dl/bin/python`**
   点选它。
5. 选完后，状态栏会更新为刚选的环境，之后运行 .py、开终端时的默认 Python 就是这个环境。

### 方法二：通过命令面板选择

1. 按 **Ctrl+Shift+P** 打开命令面板。
2. 输入 **「Python: 选择解释器」**（英文是 Python: Select Interpreter）。
3. 在列表里选 **WSL 下**的 Conda 环境（路径里带 `miniconda3/envs/你的环境名` 或显示为「Python (dl)」等）。

### 怎么确认选对了

- 在 VSCode 里打开**终端**（Ctrl+`），输入：
  ```bash
  which python
  python -c "import torch; print(torch.__version__)"
  ```
  若路径是 `.../miniconda3/envs/dl/bin/python`，且能打印出 PyTorch 版本，说明解释器选对了。

---

## 四、如何选择正确的 Jupyter Kernel

**目的**：在 VSCode 里打开 .ipynb 时，运行每个单元格用的「引擎」是你装 PyTorch 的那个 Conda 环境。

### 方法一：打开 ipynb 时选 Kernel

1. 在 VSCode 里**打开一个 .ipynb 文件**（没有就新建：新建文件 → 选「Jupyter Notebook」或保存为 .ipynb）。
2. 右上角会显示当前选的 **Kernel**，例如「选择内核」或「Python (dl)」。
   若还没选或选错了，点一下那里。
3. 在弹出选项里选 **「Jupyter Kernel」**，然后选 **「Python (dl)」**（或你注册时用的 display-name）。
   若没有，可选 **「Python 环境」**，再选 WSL 里对应的 Conda 环境（例如 `dl`）。
4. 选好后，在某个单元格里写 `import torch` 点运行，能正常执行、无报错，说明 Kernel 选对了。

### 方法二：已经打开 ipynb 后换 Kernel

1. 点右上角 **「选择内核」**（或当前 Kernel 名字）。
2. 选 **「Jupyter Kernel」** → **「Python (dl)」**，或 **「Python 环境」** → 选 WSL 下的 `dl` 环境。

### 怎么确认选对了

- 在 ipynb 里新建一个单元格，写：
  ```python
  import torch
  print(torch.__version__)
  ```
  点运行（或 Shift+Enter）。若没有报错且能打印版本号，说明 Kernel 选对了。

---

## 五、选择解释器 vs 选择 Kernel 的区别（小结）

| 用途 | 选什么 | 在哪里选 |
|------|--------|----------|
| 运行 .py、调试、终端里 `python` | **Python 解释器** | 状态栏点 Python 版本，或 Ctrl+Shift+P →「Python: 选择解释器」 |
| 运行 .ipynb 里每个单元格 | **Jupyter Kernel** | ipynb 右上角「选择内核」→ Jupyter Kernel →「Python (dl)」等 |

两者**最好选同一个 Conda 环境**（例如都是 `dl`），这样 .py 和 .ipynb 用的包一致，不会出现「在 .py 里能 import、在 ipynb 里不能」的问题。

---

## 六、常见错误与解决

### 1. 列表里没有 WSL 下的 Conda 环境 / 只有 Windows 的 Python

- **原因**：当前 VSCode 窗口没有连到 WSL，打开的是 Windows 下的文件夹。
- **解决**：在 **WSL 终端**里 `cd` 到项目目录，执行 `code .`，在**这个** VSCode 窗口里再选解释器/Kernel，就能看到 WSL 里的环境了。

### 2. 选了「Python (dl)」但 import torch 报错

- **原因**：Kernel 对应的可能不是真的 `dl` 环境（例如路径指错了）。
- **解决**：在 WSL 终端里 `conda activate dl`，执行 `which python` 和 `python -c "import torch"` 确认环境没问题；回到 VSCode，重新选 Kernel，选「Python 环境」里路径指向 `.../envs/dl/bin/python` 的那一项。

### 3. ipynb 右上角没有「选择内核」或 Kernel 列表是空的

- 确认已安装 **Jupyter** 和 **Python** 扩展；确认已在 WSL 里执行过 `python -m ipykernel install --user --name dl --display-name "Python (dl)"`。
- 在 VSCode 里点「选择内核」→「选择其他内核」→「Jupyter Kernel」或「Python 环境」，看是否出现 `dl`。

### 4. 运行 .py 时用的不是刚选的解释器

- 运行前再看一眼**右下角**状态栏的 Python，确认是你选的环境；若不对，再点一次状态栏重新选。
- 若用「运行按钮」或 F5 调试，确认 launch 配置里没有写死别的 Python 路径（见 12 节 settings.json 和调试配置）。

---

## 七、下一步

选好 Python 解释器和 Jupyter Kernel 后，可以在 12 节里给出一份 **settings.json 示例**，把 Python 路径、默认 Kernel、终端等写进配置，避免每次都要手动选；遇到问题再查 **13-常见错误与排查** 和 **appendix-常见问题FAQ**。
>>>>>>> ff3889da58936b63dc7f655f20a2ea32f3421ecd
