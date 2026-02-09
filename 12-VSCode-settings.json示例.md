<<<<<<< HEAD
# 12 - VSCode settings.json 示例

这一节说明 **settings.json** 是什么、常见字段的含义，并给出一份**完整可用的示例**：指定 Python 路径、Jupyter 默认内核、终端使用 bash、避免 Windows Python 干扰等。

---

## 一、这一步在干什么

- 理解 **settings.json** 是什么、放在哪里。
- 看懂常见配置项：Python 解释器、Jupyter Kernel、终端、禁用 Windows Python 干扰等。
- 给出一份**可直接复制使用的示例**，减少每次手动选解释器/Kernel 的麻烦。

---

## 二、settings.json 是什么？放在哪里？

**settings.json** 是 VSCode（以及 Cursor 等基于 VSCode 的编辑器）的**用户或工作区配置文件**，用 JSON 格式写「键值对」，用来控制编辑器行为、扩展行为等。

- **用户级**：对你这台电脑上所有项目生效。
  - Windows 路径一般在：`C:\Users\你的用户名\AppData\Roaming\Code\User\settings.json`
  - 在 WSL 里用 VSCode 时，有时会用到 **WSL 远程** 自己的用户设置（在 WSL 的 `~/.config/Code/User/settings.json`，具体因版本可能略有不同）。
- **工作区级**：只对当前打开的文件夹生效，存在项目里的 `.vscode/settings.json`。
  - 本教程建议把和「Python / Jupyter / 终端」相关的配置放在 **.vscode/settings.json**，这样只有在这个项目里才生效，不影响别的项目。

**打开方式**：
- 按 **Ctrl+Shift+P**，输入 **「首选项: 打开用户设置(JSON)」** 或 **「Preferences: Open User Settings (JSON)」** → 打开的是用户级。
- 若要在项目里配：在项目根目录建 `.vscode` 文件夹，在里面建 `settings.json`，把下面示例复制进去（或合并进已有内容）。

---

## 三、常见字段解释

下面只解释本教程用到的几类，其它可查 VSCode 官方文档。

| 字段（键） | 含义 |
|------------|------|
| `python.defaultInterpreterPath` | 默认使用的 Python 解释器**完整路径**。设为 WSL 里 Conda 环境的 python，这样打开项目会优先用这个环境。 |
| `python.terminal.activateEnvironment` | 为 `true` 时，在 VSCode 里打开终端会自动激活该 Python 对应的 Conda 环境（若可检测到）。 |
| `jupyter.kernels.filter` | 过滤显示的 Jupyter Kernel，可避免列表里出现一堆无关内核。 |
| `jupyter.jupyterServerType` | 用哪种 Jupyter 服务（如 `remote` 在远程/WSL 用）。 |
| `terminal.integrated.defaultProfile.linux` | 在 Linux（含 WSL）下，终端默认用哪个 Shell，如 `bash`。 |
| `python.condaPath` | Conda 可执行文件路径，方便扩展自动发现 Conda 环境。 |

---

## 四、完整可用示例（复制即用）

下面是一份**完整可用的示例**，适合「项目在 WSL 里、用 Conda 环境 `dl`、希望终端用 bash、避免 Windows Python 干扰」的场景。

**注意**：
- 把 **`/home/你的用户名/miniconda3/envs/dl`** 换成你**实际**的路径。
  - 在 WSL 终端里执行 `conda activate dl` 然后 `which python`，得到的是类似 `/home/xxx/miniconda3/envs/dl/bin/python`，那么「Python 路径」就是 `/home/xxx/miniconda3/envs/dl/bin/python`，「Conda 路径」里的 `dl` 和前面的用户名、miniconda3 路径保持一致即可。
- 若你的环境名不是 `dl`，把 `dl` 全部替换成你的环境名。

把以下内容保存到项目根目录的 **`.vscode/settings.json`**（没有 `.vscode` 就新建一个）：

```json
{
  "python.defaultInterpreterPath": "/home/你的用户名/miniconda3/envs/dl/bin/python",
  "python.terminal.activateEnvironment": true,
  "jupyter.kernels.filter": [
    {
      "path": "/home/你的用户名/miniconda3/envs/dl/bin/python",
      "type": "pythonEnvironment"
    }
  ],
  "jupyter.jupyterServerType": "remote",
  "terminal.integrated.defaultProfile.linux": "bash",
  "python.condaPath": "/home/你的用户名/miniconda3/bin/conda"
}
```

**人话解释**：

- **`python.defaultInterpreterPath`**
  指定默认 Python 解释器为 WSL 里 `dl` 环境的 `python`。这样打开 .py 或选解释器时会优先用这个，避免用到 Windows 的 Python。

- **`python.terminal.activateEnvironment`**
  为 `true` 时，在 VSCode 里新开终端会自动尝试激活该解释器对应的 Conda 环境（若检测到是 Conda 环境），省得你每次手动 `conda activate dl`。

- **`jupyter.kernels.filter`**
  这里用「只保留指定 Python 环境」的方式，让 Jupyter Kernel 列表里优先/只显示你这个环境，减少选错。
  （若你希望看到所有 Kernel，可以删掉这一段或改成空数组 `[]`。）

- **`jupyter.jupyterServerType`**
  设为 `"remote"` 表示使用「当前远程」（WSL）上的 Jupyter 服务，这样 Kernel 和 Python 都在 WSL 里，不会用 Windows 上的。

- **`terminal.integrated.defaultProfile.linux`**
  在 Linux（含 WSL）下，默认终端用 **bash**，符合本教程「使用 bash/zsh，不用 fish」的约定。

- **`python.condaPath`**
  告诉 VSCode Conda 的路径，方便自动发现所有 Conda 环境并在「选择解释器」里列出。

---

## 五、如何替换成你的路径

1. 在 WSL 终端里执行：
   ```bash
   conda activate dl
   which python
   which conda
   ```
2. 记下两行输出，例如：
   - `python` → `/home/zhangsan/miniconda3/envs/dl/bin/python`
   - `conda` → `/home/zhangsan/miniconda3/bin/conda`
3. 在 `settings.json` 里：
   - 把所有 **`/home/你的用户名/miniconda3`** 换成你实际路径里的 **`/home/zhangsan/miniconda3`**（同样，若环境名不是 `dl`，把 `dl` 换成你的环境名）。

---

## 六、常见错误与解决

### 1. 改完 settings.json 后仍然用错了 Python

- 确认当前窗口是 **「连到 WSL」** 的（左下角「WSL: Ubuntu」），且打开的是 **WSL 里的项目文件夹**。
- 用户级设置里若也配了 `python.defaultInterpreterPath`，可能覆盖工作区；若希望这个项目专用，就只保留 `.vscode/settings.json` 里的配置，或把用户级里相关项删掉/改成不冲突的值。

### 2. 终端没有自动激活 conda 环境

- 确认 `python.terminal.activateEnvironment` 为 `true`，且 `python.defaultInterpreterPath` 指向的是 **Conda 环境**里的 python（路径里一般有 `envs/环境名`）。
- 若仍不激活，在终端里手动执行一次 `conda activate dl` 即可。

### 3. Jupyter Kernel 列表为空或没有「Python (dl)」

- 确认在 WSL 里已经执行过：
  `python -m ipykernel install --user --name dl --display-name "Python (dl)"`。
- 若 `jupyter.kernels.filter` 写得太严导致看不到内核，可暂时删掉该段或改为 `[]`，再在「选择内核」里选一次。

---

## 七、下一步

配置好 settings.json 后，日常就是「打开项目 → 写 .py / .ipynb → 运行」；若遇到报错，先看 **13-常见错误与排查** 和 **appendix-常见问题FAQ**。
=======
# 12 - VSCode settings.json 示例

这一节说明 **settings.json** 是什么、常见字段的含义，并给出一份**完整可用的示例**：指定 Python 路径、Jupyter 默认内核、终端使用 bash、避免 Windows Python 干扰等。

---

## 一、这一步在干什么

- 理解 **settings.json** 是什么、放在哪里。
- 看懂常见配置项：Python 解释器、Jupyter Kernel、终端、禁用 Windows Python 干扰等。
- 给出一份**可直接复制使用的示例**，减少每次手动选解释器/Kernel 的麻烦。

---

## 二、settings.json 是什么？放在哪里？

**settings.json** 是 VSCode（以及 Cursor 等基于 VSCode 的编辑器）的**用户或工作区配置文件**，用 JSON 格式写「键值对」，用来控制编辑器行为、扩展行为等。

- **用户级**：对你这台电脑上所有项目生效。
  - Windows 路径一般在：`C:\Users\你的用户名\AppData\Roaming\Code\User\settings.json`
  - 在 WSL 里用 VSCode 时，有时会用到 **WSL 远程** 自己的用户设置（在 WSL 的 `~/.config/Code/User/settings.json`，具体因版本可能略有不同）。
- **工作区级**：只对当前打开的文件夹生效，存在项目里的 `.vscode/settings.json`。
  - 本教程建议把和「Python / Jupyter / 终端」相关的配置放在 **.vscode/settings.json**，这样只有在这个项目里才生效，不影响别的项目。

**打开方式**：
- 按 **Ctrl+Shift+P**，输入 **「首选项: 打开用户设置(JSON)」** 或 **「Preferences: Open User Settings (JSON)」** → 打开的是用户级。
- 若要在项目里配：在项目根目录建 `.vscode` 文件夹，在里面建 `settings.json`，把下面示例复制进去（或合并进已有内容）。

---

## 三、常见字段解释

下面只解释本教程用到的几类，其它可查 VSCode 官方文档。

| 字段（键） | 含义 |
|------------|------|
| `python.defaultInterpreterPath` | 默认使用的 Python 解释器**完整路径**。设为 WSL 里 Conda 环境的 python，这样打开项目会优先用这个环境。 |
| `python.terminal.activateEnvironment` | 为 `true` 时，在 VSCode 里打开终端会自动激活该 Python 对应的 Conda 环境（若可检测到）。 |
| `jupyter.kernels.filter` | 过滤显示的 Jupyter Kernel，可避免列表里出现一堆无关内核。 |
| `jupyter.jupyterServerType` | 用哪种 Jupyter 服务（如 `remote` 在远程/WSL 用）。 |
| `terminal.integrated.defaultProfile.linux` | 在 Linux（含 WSL）下，终端默认用哪个 Shell，如 `bash`。 |
| `python.condaPath` | Conda 可执行文件路径，方便扩展自动发现 Conda 环境。 |

---

## 四、完整可用示例（复制即用）

下面是一份**完整可用的示例**，适合「项目在 WSL 里、用 Conda 环境 `dl`、希望终端用 bash、避免 Windows Python 干扰」的场景。

**注意**：
- 把 **`/home/你的用户名/miniconda3/envs/dl`** 换成你**实际**的路径。
  - 在 WSL 终端里执行 `conda activate dl` 然后 `which python`，得到的是类似 `/home/xxx/miniconda3/envs/dl/bin/python`，那么「Python 路径」就是 `/home/xxx/miniconda3/envs/dl/bin/python`，「Conda 路径」里的 `dl` 和前面的用户名、miniconda3 路径保持一致即可。
- 若你的环境名不是 `dl`，把 `dl` 全部替换成你的环境名。

把以下内容保存到项目根目录的 **`.vscode/settings.json`**（没有 `.vscode` 就新建一个）：

```json
{
  "python.defaultInterpreterPath": "/home/你的用户名/miniconda3/envs/dl/bin/python",
  "python.terminal.activateEnvironment": true,
  "jupyter.kernels.filter": [
    {
      "path": "/home/你的用户名/miniconda3/envs/dl/bin/python",
      "type": "pythonEnvironment"
    }
  ],
  "jupyter.jupyterServerType": "remote",
  "terminal.integrated.defaultProfile.linux": "bash",
  "python.condaPath": "/home/你的用户名/miniconda3/bin/conda"
}
```

**人话解释**：

- **`python.defaultInterpreterPath`**
  指定默认 Python 解释器为 WSL 里 `dl` 环境的 `python`。这样打开 .py 或选解释器时会优先用这个，避免用到 Windows 的 Python。

- **`python.terminal.activateEnvironment`**
  为 `true` 时，在 VSCode 里新开终端会自动尝试激活该解释器对应的 Conda 环境（若检测到是 Conda 环境），省得你每次手动 `conda activate dl`。

- **`jupyter.kernels.filter`**
  这里用「只保留指定 Python 环境」的方式，让 Jupyter Kernel 列表里优先/只显示你这个环境，减少选错。
  （若你希望看到所有 Kernel，可以删掉这一段或改成空数组 `[]`。）

- **`jupyter.jupyterServerType`**
  设为 `"remote"` 表示使用「当前远程」（WSL）上的 Jupyter 服务，这样 Kernel 和 Python 都在 WSL 里，不会用 Windows 上的。

- **`terminal.integrated.defaultProfile.linux`**
  在 Linux（含 WSL）下，默认终端用 **bash**，符合本教程「使用 bash/zsh，不用 fish」的约定。

- **`python.condaPath`**
  告诉 VSCode Conda 的路径，方便自动发现所有 Conda 环境并在「选择解释器」里列出。

---

## 五、如何替换成你的路径

1. 在 WSL 终端里执行：
   ```bash
   conda activate dl
   which python
   which conda
   ```
2. 记下两行输出，例如：
   - `python` → `/home/zhangsan/miniconda3/envs/dl/bin/python`
   - `conda` → `/home/zhangsan/miniconda3/bin/conda`
3. 在 `settings.json` 里：
   - 把所有 **`/home/你的用户名/miniconda3`** 换成你实际路径里的 **`/home/zhangsan/miniconda3`**（同样，若环境名不是 `dl`，把 `dl` 换成你的环境名）。

---

## 六、常见错误与解决

### 1. 改完 settings.json 后仍然用错了 Python

- 确认当前窗口是 **「连到 WSL」** 的（左下角「WSL: Ubuntu」），且打开的是 **WSL 里的项目文件夹**。
- 用户级设置里若也配了 `python.defaultInterpreterPath`，可能覆盖工作区；若希望这个项目专用，就只保留 `.vscode/settings.json` 里的配置，或把用户级里相关项删掉/改成不冲突的值。

### 2. 终端没有自动激活 conda 环境

- 确认 `python.terminal.activateEnvironment` 为 `true`，且 `python.defaultInterpreterPath` 指向的是 **Conda 环境**里的 python（路径里一般有 `envs/环境名`）。
- 若仍不激活，在终端里手动执行一次 `conda activate dl` 即可。

### 3. Jupyter Kernel 列表为空或没有「Python (dl)」

- 确认在 WSL 里已经执行过：
  `python -m ipykernel install --user --name dl --display-name "Python (dl)"`。
- 若 `jupyter.kernels.filter` 写得太严导致看不到内核，可暂时删掉该段或改为 `[]`，再在「选择内核」里选一次。

---

## 七、下一步

配置好 settings.json 后，日常就是「打开项目 → 写 .py / .ipynb → 运行」；若遇到报错，先看 **13-常见错误与排查** 和 **appendix-常见问题FAQ**。
>>>>>>> ff3889da58936b63dc7f655f20a2ea32f3421ecd
