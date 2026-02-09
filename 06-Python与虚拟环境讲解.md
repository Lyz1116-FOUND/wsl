<<<<<<< HEAD
# 06 - Python 与虚拟环境讲解

这一节用「人话」讲清楚：Python 和解释器是什么、`python` 和 `python3` 的区别、pip 和 conda 的区别，以及我们为什么用 Conda 环境来跑代码。

---

## 一、这一步在干什么

- 理解 **Python** 和 **解释器**是什么。
- 搞懂在 Linux 里 **python** 和 **python3** 为什么经常并存、该用哪个。
- 分清 **pip** 和 **conda**：各自干什么、在咱们这套环境里怎么选。

---

## 二、Python 和解释器是什么

### Python 是什么

**Python** 是一门编程语言：你写的是一行行「代码」，要有一个东西把这些代码**翻译成电脑能执行的动作**，那个「东西」就是 **Python 解释器**。

可以类比：

- **Python 语言** = 剧本（写好的台词和剧情）。
- **Python 解释器** = 演员 + 导演（按剧本真的演出来）。

我们平时说的「装 Python」，其实装的是 **Python 解释器**：你运行 `python xxx.py` 时，就是让这个解释器去「执行」你写的代码。

### 解释器在哪里

- 在 **Conda 环境**里：你执行 `conda activate 环境名` 之后，`python` 指向的是**这个环境**里装的解释器（一般在 `~/miniconda3/envs/环境名/bin/python`）。
- 在 **系统**里：Ubuntu 自带的 `python3` 一般在 `/usr/bin/python3`，那是给系统用的，我们**不要**用这个来装 PyTorch 或跑项目。

所以：**只要你在终端里先 `conda activate 你的环境名`，后面用的 `python` 就是该环境里的 Python，不会用到系统的。**

---

## 三、python 和 python3 的区别

### 在 Linux 里为什么经常看到两个命令

- 历史原因：早年 Python 2 和 Python 3 并存，很多系统把「python」留给 Python 2，「python3」留给 Python 3。
- 现在很多发行版已经只装 Python 3 了，但为了兼容旧脚本，可能仍然只有 `python3` 这个命令，没有 `python`。

### 在我们用的 Conda 环境里

- 用 **Conda 创建环境**时，我们选了 `python=3.11`，所以在这个环境里：
  - `python` 和 `python3` **通常都指向同一个 3.11 的解释器**（由 conda 配置好的）。
- 激活环境后，你直接用 **`python`** 即可（例如 `python --version`、`python 脚本.py`），不用刻意区分 `python3`，除非某条教程或脚本明确要求写 `python3`。

### 怎么确认自己用的是哪个 Python

在**已激活**的 Conda 环境里执行：

```bash
which python
python --version
```

若路径在你家目录下的 `miniconda3/envs/你的环境名/bin/python`，版本是 3.10 或 3.11，就说明用的是环境里的 Python，没问题。

---

## 四、pip 和 conda 的区别

### 各自是干什么的

| 对比项 | pip | conda |
|--------|-----|-------|
| 是什么 | Python 的**包**安装工具 | **包 + 环境**管理工具（装包、建环境、装 Python 本身） |
| 装的是 | Python 包（从 PyPI 下载） | Python 包 + 非 Python 依赖（如 CUDA 库） |
| 能否建环境 | 要配合 venv 等才有「环境」 | 自带环境，一个命令建环境、装 Python |

### 在我们这套环境里怎么选

- **装 Python 本身、建环境、装 PyTorch（尤其带 CUDA 的）**：优先用 **conda**（或按 PyTorch 官网给的 conda 命令）。
- **装纯 Python 库**（如 numpy、pandas、jupyter）：**conda** 和 **pip** 都可以；为了一致性，建议**同一个环境里尽量只用一种**（要么主要用 conda，缺的再用 pip 补）。
- **不要混用过头**：例如同一个包不要先用 conda 装又用 pip 装，容易依赖乱掉。若某库官方只给了 pip 装法（如很多 Hugging Face 的库），用 pip 装在那个环境里即可。

总结：**环境用 conda 建，PyTorch 用 conda（或官网给的命令）装，其它库优先 conda，没有再用 pip。**

---

## 五、命令小结（复习）

| 目的 | 建议做法 |
|------|----------|
| 确认当前用的是哪个 Python | 先 `conda activate 环境名`，再 `which python` 和 `python --version` |
| 装 PyTorch | 用 conda 或 PyTorch 官网给的命令（见 07 节） |
| 装其它 Python 库 | 同一环境里优先 conda：`conda install 包名`；没有再用 pip：`pip install 包名` |
| 避免混乱 | 不在 base 里乱装；建一个专用环境，在该环境里装齐所有需要的包 |

---

## 六、常见错误与解决

### 1. 没激活环境就装包，结果装到系统或 base 里了

- **现象**：装完在环境里 `import` 不到，或 VSCode 选不到这个环境里的包。
- **解决**：先 `conda activate 你的环境名`，再装包；装完用 `which python` 和 `pip list`（或 `conda list`）确认是在当前环境。

### 2. 混用 pip 和 conda 后依赖报错

- **现象**：某个包版本冲突、或 conda 提示「发现 pip 安装的包」。
- **解决**：尽量在同一环境里以 conda 为主，pip 只补 conda 没有的；若已经乱了，可以新建一个干净环境，只用一个渠道装齐需要的包。

### 3. 系统里有 python3，但 conda 环境里想用 python 命令

激活环境后，环境里的 `python` 会优先于系统的；若没有，可用 `python3` 代替，或重装该环境的 Python：`conda install python=3.11`。

---

## 七、下一步

理解「当前用的 Python 是环境里的」「pip 和 conda 怎么选」之后，就可以在**已激活的环境**里继续：**07-PyTorch-Nightly安装** 和 **08-深度学习常见库安装**，把 PyTorch 和常用库都装进这个环境。
=======
# 06 - Python 与虚拟环境讲解

这一节用「人话」讲清楚：Python 和解释器是什么、`python` 和 `python3` 的区别、pip 和 conda 的区别，以及我们为什么用 Conda 环境来跑代码。

---

## 一、这一步在干什么

- 理解 **Python** 和 **解释器**是什么。
- 搞懂在 Linux 里 **python** 和 **python3** 为什么经常并存、该用哪个。
- 分清 **pip** 和 **conda**：各自干什么、在咱们这套环境里怎么选。

---

## 二、Python 和解释器是什么

### Python 是什么

**Python** 是一门编程语言：你写的是一行行「代码」，要有一个东西把这些代码**翻译成电脑能执行的动作**，那个「东西」就是 **Python 解释器**。

可以类比：

- **Python 语言** = 剧本（写好的台词和剧情）。
- **Python 解释器** = 演员 + 导演（按剧本真的演出来）。

我们平时说的「装 Python」，其实装的是 **Python 解释器**：你运行 `python xxx.py` 时，就是让这个解释器去「执行」你写的代码。

### 解释器在哪里

- 在 **Conda 环境**里：你执行 `conda activate 环境名` 之后，`python` 指向的是**这个环境**里装的解释器（一般在 `~/miniconda3/envs/环境名/bin/python`）。
- 在 **系统**里：Ubuntu 自带的 `python3` 一般在 `/usr/bin/python3`，那是给系统用的，我们**不要**用这个来装 PyTorch 或跑项目。

所以：**只要你在终端里先 `conda activate 你的环境名`，后面用的 `python` 就是该环境里的 Python，不会用到系统的。**

---

## 三、python 和 python3 的区别

### 在 Linux 里为什么经常看到两个命令

- 历史原因：早年 Python 2 和 Python 3 并存，很多系统把「python」留给 Python 2，「python3」留给 Python 3。
- 现在很多发行版已经只装 Python 3 了，但为了兼容旧脚本，可能仍然只有 `python3` 这个命令，没有 `python`。

### 在我们用的 Conda 环境里

- 用 **Conda 创建环境**时，我们选了 `python=3.11`，所以在这个环境里：
  - `python` 和 `python3` **通常都指向同一个 3.11 的解释器**（由 conda 配置好的）。
- 激活环境后，你直接用 **`python`** 即可（例如 `python --version`、`python 脚本.py`），不用刻意区分 `python3`，除非某条教程或脚本明确要求写 `python3`。

### 怎么确认自己用的是哪个 Python

在**已激活**的 Conda 环境里执行：

```bash
which python
python --version
```

若路径在你家目录下的 `miniconda3/envs/你的环境名/bin/python`，版本是 3.10 或 3.11，就说明用的是环境里的 Python，没问题。

---

## 四、pip 和 conda 的区别

### 各自是干什么的

| 对比项 | pip | conda |
|--------|-----|-------|
| 是什么 | Python 的**包**安装工具 | **包 + 环境**管理工具（装包、建环境、装 Python 本身） |
| 装的是 | Python 包（从 PyPI 下载） | Python 包 + 非 Python 依赖（如 CUDA 库） |
| 能否建环境 | 要配合 venv 等才有「环境」 | 自带环境，一个命令建环境、装 Python |

### 在我们这套环境里怎么选

- **装 Python 本身、建环境、装 PyTorch（尤其带 CUDA 的）**：优先用 **conda**（或按 PyTorch 官网给的 conda 命令）。
- **装纯 Python 库**（如 numpy、pandas、jupyter）：**conda** 和 **pip** 都可以；为了一致性，建议**同一个环境里尽量只用一种**（要么主要用 conda，缺的再用 pip 补）。
- **不要混用过头**：例如同一个包不要先用 conda 装又用 pip 装，容易依赖乱掉。若某库官方只给了 pip 装法（如很多 Hugging Face 的库），用 pip 装在那个环境里即可。

总结：**环境用 conda 建，PyTorch 用 conda（或官网给的命令）装，其它库优先 conda，没有再用 pip。**

---

## 五、命令小结（复习）

| 目的 | 建议做法 |
|------|----------|
| 确认当前用的是哪个 Python | 先 `conda activate 环境名`，再 `which python` 和 `python --version` |
| 装 PyTorch | 用 conda 或 PyTorch 官网给的命令（见 07 节） |
| 装其它 Python 库 | 同一环境里优先 conda：`conda install 包名`；没有再用 pip：`pip install 包名` |
| 避免混乱 | 不在 base 里乱装；建一个专用环境，在该环境里装齐所有需要的包 |

---

## 六、常见错误与解决

### 1. 没激活环境就装包，结果装到系统或 base 里了

- **现象**：装完在环境里 `import` 不到，或 VSCode 选不到这个环境里的包。
- **解决**：先 `conda activate 你的环境名`，再装包；装完用 `which python` 和 `pip list`（或 `conda list`）确认是在当前环境。

### 2. 混用 pip 和 conda 后依赖报错

- **现象**：某个包版本冲突、或 conda 提示「发现 pip 安装的包」。
- **解决**：尽量在同一环境里以 conda 为主，pip 只补 conda 没有的；若已经乱了，可以新建一个干净环境，只用一个渠道装齐需要的包。

### 3. 系统里有 python3，但 conda 环境里想用 python 命令

激活环境后，环境里的 `python` 会优先于系统的；若没有，可用 `python3` 代替，或重装该环境的 Python：`conda install python=3.11`。

---

## 七、下一步

理解「当前用的 Python 是环境里的」「pip 和 conda 怎么选」之后，就可以在**已激活的环境**里继续：**07-PyTorch-Nightly安装** 和 **08-深度学习常见库安装**，把 PyTorch 和常用库都装进这个环境。
>>>>>>> ff3889da58936b63dc7f655f20a2ea32f3421ecd
