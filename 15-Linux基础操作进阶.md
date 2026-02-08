# Linux 基础操作进阶

> 📅 **预计学习时间**：3-5天
>
> 🎯 **学习目标**：掌握深度学习开发所需的 Linux 命令和操作技巧

---

## 📚 目录

1. [为什么深度学习需要 Linux](#为什么深度学习需要-linux)
2. [文件系统深入理解](#文件系统深入理解)
3. [进程管理与监控](#进程管理与监控)
4. [Shell 脚本编写](#shell-脚本编写)
5. [远程连接与文件传输](#远程连接与文件传输)
6. [实用工具与技巧](#实用工具与技巧)
7. [实践项目](#实践项目)

---

## 为什么深度学习需要 Linux

### Linux 在深度学习中的优势

1. **服务器环境**：大多数 GPU 服务器运行 Linux
2. **包管理**：apt/yum 方便安装依赖
3. **脚本自动化**：批量处理数据和实验
4. **资源监控**：实时查看 GPU、CPU、内存使用
5. **稳定性**：长时间训练不易崩溃

### 您的环境：WSL2 + Ubuntu

```bash
# 查看系统信息
uname -a
lsb_release -a

# 查看 WSL 版本
wsl --version  # 在 Windows PowerShell 中运行
```

---

## 文件系统深入理解

### 1. 目录结构

```bash
/                    # 根目录
├── home/           # 用户主目录
│   └── lyz/        # 您的用户目录
├── usr/            # 用户程序
│   ├── bin/        # 用户命令
│   └── local/      # 本地安装的软件
├── opt/            # 可选软件包（如 Miniconda）
├── tmp/            # 临时文件
└── var/            # 可变数据（日志等）
```

### 2. 路径操作

```bash
# 绝对路径 vs 相对路径
pwd                          # 显示当前目录
cd /home/lyz/projects        # 绝对路径
cd ../data                   # 相对路径（上一级的 data）
cd ~                         # 回到主目录
cd -                         # 回到上一个目录

# 路径快捷方式
~                            # 主目录 /home/lyz
.                            # 当前目录
..                           # 上级目录
-                            # 上一个工作目录
```

### 3. 文件操作进阶

```bash
# 创建目录结构
mkdir -p ~/projects/deep-learning/{data,models,logs,scripts}

# 批量创建文件
touch file{1..10}.txt        # 创建 file1.txt 到 file10.txt

# 复制并保留属性
cp -a source/ dest/          # 保留所有属性
cp -r --parents path/to/file dest/  # 保留目录结构

# 移动多个文件
mv *.txt ~/backup/

# 查找并删除
find . -name "*.pyc" -delete
find . -type f -size +100M   # 查找大于 100MB 的文件

# 软链接（类似快捷方式）
ln -s /mnt/d/datasets ~/datasets  # 创建数据集软链接
```

### 4. 文件权限详解

```bash
# 查看权限
ls -lh

# 输出示例：
# -rwxr-xr-x 1 lyz lyz 4.0K Feb  7 18:00 train.py
# │││││││││
# ││││││││└─ 其他用户权限 (r-x: 读和执行)
# │││││└──── 组权限 (r-x: 读和执行)
# ││└────── 所有者权限 (rwx: 读、写、执行)
# │└─────── 文件类型 (- 普通文件, d 目录, l 链接)

# 修改权限
chmod +x script.sh           # 添加执行权限
chmod 755 train.py           # rwxr-xr-x
chmod 644 data.txt           # rw-r--r--

# 修改所有者
chown lyz:lyz file.txt
```

**权限数字对照表**：
- 4 = 读 (r)
- 2 = 写 (w)
- 1 = 执行 (x)
- 7 = 4+2+1 = rwx
- 6 = 4+2 = rw-
- 5 = 4+1 = r-x

---

## 进程管理与监控

### 1. 查看进程

```bash
# 查看所有进程
ps aux                       # 详细信息
ps aux | grep python         # 查找 Python 进程

# 实时监控
top                          # 传统监控工具
htop                         # 更友好的界面（需安装）

# 查看 GPU 进程
nvidia-smi                   # 查看 GPU 使用情况
watch -n 1 nvidia-smi        # 每秒刷新

# 查看特定进程
pgrep -a python              # 查找所有 Python 进程
pidof python                 # 获取 Python 进程 ID
```

### 2. 进程控制

```bash
# 后台运行
python train.py &            # 后台运行
nohup python train.py &      # 后台运行，忽略挂断信号
nohup python train.py > train.log 2>&1 &  # 重定向输出

# 查看后台任务
jobs                         # 查看当前 shell 的后台任务
fg %1                        # 将任务 1 调到前台
bg %1                        # 将任务 1 继续在后台运行

# 终止进程
kill PID                     # 正常终止
kill -9 PID                  # 强制终止
killall python               # 终止所有 Python 进程
pkill -f train.py            # 终止匹配的进程

# Ctrl+Z 暂停进程，Ctrl+C 终止进程
```

### 3. 资源监控

```bash
# CPU 和内存
free -h                      # 查看内存使用
df -h                        # 查看磁盘使用
du -sh *                     # 查看当前目录各文件大小
du -h --max-depth=1          # 查看一级子目录大小

# 实时监控脚本
watch -n 1 'free -h && df -h'

# 查看系统负载
uptime                       # 系统运行时间和负载
cat /proc/cpuinfo            # CPU 信息
cat /proc/meminfo            # 内存信息
```

### 4. 深度学习专用监控

```bash
# GPU 监控脚本
watch -n 0.5 nvidia-smi      # 每 0.5 秒刷新

# 监控特定 GPU
nvidia-smi -i 0              # 只看 GPU 0

# 查看 GPU 进程详情
nvidia-smi pmon              # 进程监控模式

# 设置 GPU 可见性
export CUDA_VISIBLE_DEVICES=0  # 只使用 GPU 0
```

---

## Shell 脚本编写

### 1. 基础脚本结构

创建 `hello.sh`：

```bash
#!/bin/bash
# 这是注释

echo "Hello, Deep Learning!"
echo "当前用户: $USER"
echo "当前目录: $PWD"
```

运行：
```bash
chmod +x hello.sh
./hello.sh
```

### 2. 变量和参数

```bash
#!/bin/bash

# 变量定义（注意等号两边不能有空格）
NAME="PyTorch"
VERSION=2.2

echo "框架: $NAME"
echo "版本: $VERSION"

# 命令替换
CURRENT_DATE=$(date +%Y-%m-%d)
echo "日期: $CURRENT_DATE"

# 脚本参数
echo "脚本名: $0"
echo "第一个参数: $1"
echo "第二个参数: $2"
echo "所有参数: $@"
echo "参数个数: $#"
```

### 3. 条件判断

```bash
#!/bin/bash

# 检查 CUDA 是否可用
if command -v nvidia-smi &> /dev/null; then
    echo "✅ CUDA 可用"
    nvidia-smi --query-gpu=name --format=csv,noheader
else
    echo "❌ CUDA 不可用"
fi

# 检查文件是否存在
if [ -f "model.pth" ]; then
    echo "模型文件存在"
else
    echo "模型文件不存在"
fi

# 检查目录是否存在
if [ -d "data" ]; then
    echo "数据目录存在"
else
    echo "创建数据目录"
    mkdir data
fi
```

**常用条件判断**：
- `-f file`：文件存在
- `-d dir`：目录存在
- `-z string`：字符串为空
- `-n string`：字符串非空
- `$a -eq $b`：数字相等
- `$a -lt $b`：小于
- `$a -gt $b`：大于

### 4. 循环

```bash
#!/bin/bash

# for 循环
for i in {1..5}; do
    echo "Epoch $i"
    python train.py --epoch $i
done

# 遍历文件
for file in *.py; do
    echo "处理文件: $file"
    python $file
done

# while 循环
counter=1
while [ $counter -le 5 ]; do
    echo "迭代 $counter"
    ((counter++))
done
```

### 5. 函数

```bash
#!/bin/bash

# 定义函数
check_gpu() {
    if nvidia-smi &> /dev/null; then
        echo "GPU 可用"
        return 0
    else
        echo "GPU 不可用"
        return 1
    fi
}

train_model() {
    local model_name=$1
    local epochs=$2

    echo "训练模型: $model_name"
    echo "训练轮数: $epochs"

    python train.py --model $model_name --epochs $epochs
}

# 调用函数
check_gpu
train_model "resnet50" 100
```

### 6. 实用训练脚本

创建 `train_with_monitor.sh`：

```bash
#!/bin/bash

# 深度学习训练监控脚本

MODEL_NAME=${1:-"resnet"}
EPOCHS=${2:-100}
BATCH_SIZE=${3:-32}
LOG_DIR="logs"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
LOG_FILE="$LOG_DIR/${MODEL_NAME}_${TIMESTAMP}.log"

# 创建日志目录
mkdir -p $LOG_DIR

# 检查 GPU
echo "检查 GPU 状态..."
if ! nvidia-smi &> /dev/null; then
    echo "❌ 错误: GPU 不可用"
    exit 1
fi

echo "✅ GPU 可用"
nvidia-smi --query-gpu=name,memory.total --format=csv,noheader

# 开始训练
echo "开始训练..."
echo "模型: $MODEL_NAME"
echo "轮数: $EPOCHS"
echo "批大小: $BATCH_SIZE"
echo "日志: $LOG_FILE"

# 后台运行训练，并记录日志
nohup python train.py \
    --model $MODEL_NAME \
    --epochs $EPOCHS \
    --batch-size $BATCH_SIZE \
    > $LOG_FILE 2>&1 &

TRAIN_PID=$!
echo "训练进程 PID: $TRAIN_PID"

# 监控训练
echo "监控训练进程（Ctrl+C 退出监控，不影响训练）..."
while kill -0 $TRAIN_PID 2> /dev/null; do
    clear
    echo "=== 训练监控 ==="
    echo "PID: $TRAIN_PID"
    echo "时间: $(date)"
    echo ""
    echo "=== GPU 状态 ==="
    nvidia-smi --query-gpu=utilization.gpu,memory.used,memory.total --format=csv,noheader
    echo ""
    echo "=== 最新日志 ==="
    tail -n 10 $LOG_FILE
    sleep 5
done

echo "训练完成！"
```

使用：
```bash
chmod +x train_with_monitor.sh
./train_with_monitor.sh resnet50 100 32
```

---

## 远程连接与文件传输

### 1. SSH 连接（如果使用远程服务器）

```bash
# 基本连接
ssh username@server_ip

# 指定端口
ssh -p 2222 username@server_ip

# 使用密钥
ssh -i ~/.ssh/id_rsa username@server_ip

# 配置免密登录
ssh-keygen -t rsa                    # 生成密钥对
ssh-copy-id username@server_ip       # 复制公钥到服务器
```

### 2. 文件传输

```bash
# scp 传输文件
scp local_file.txt username@server:/path/to/dest/
scp username@server:/path/to/file.txt ./

# 传输目录
scp -r local_dir/ username@server:/path/to/dest/

# rsync 同步（更高效）
rsync -avz --progress local_dir/ username@server:/path/to/dest/
rsync -avz --progress username@server:/path/to/dir/ ./

# 排除某些文件
rsync -avz --exclude '*.pyc' --exclude '__pycache__' project/ server:~/project/
```

### 3. WSL 与 Windows 文件互访

```bash
# 在 WSL 中访问 Windows 文件
cd /mnt/c/Users/LYZPTT/Desktop
cd /mnt/d/datasets

# 在 Windows 中访问 WSL 文件
# 文件资源管理器输入: \\wsl$\Ubuntu\home\lyz

# 创建软链接方便访问
ln -s /mnt/d/datasets ~/datasets
ln -s /mnt/d/projects ~/projects
```

---

## 实用工具与技巧

### 1. 文本处理

```bash
# grep 搜索
grep "error" train.log                    # 搜索错误
grep -i "error" train.log                 # 忽略大小写
grep -r "TODO" .                          # 递归搜索
grep -n "loss" train.log                  # 显示行号
grep -A 5 "error" train.log               # 显示匹配行及后 5 行
grep -B 5 "error" train.log               # 显示匹配行及前 5 行

# sed 替换
sed 's/old/new/g' file.txt                # 替换（不修改原文件）
sed -i 's/old/new/g' file.txt             # 直接修改文件
sed -n '10,20p' file.txt                  # 打印 10-20 行

# awk 处理
awk '{print $1}' file.txt                 # 打印第一列
awk -F',' '{print $2}' data.csv           # 指定分隔符
awk '/error/ {print $0}' log.txt          # 打印包含 error 的行

# 统计
wc -l file.txt                            # 统计行数
wc -w file.txt                            # 统计单词数
sort file.txt                             # 排序
uniq file.txt                             # 去重
```

### 2. 管道和重定向

```bash
# 管道 |
cat train.log | grep "loss" | tail -n 10

# 重定向
python train.py > output.log              # 标准输出重定向
python train.py 2> error.log              # 错误输出重定向
python train.py > all.log 2>&1            # 合并输出
python train.py >> output.log             # 追加模式

# tee 同时输出到屏幕和文件
python train.py | tee train.log
```

### 3. 压缩与解压

```bash
# tar 打包
tar -czf project.tar.gz project/          # 压缩
tar -xzf project.tar.gz                   # 解压
tar -tzf project.tar.gz                   # 查看内容

# zip
zip -r project.zip project/               # 压缩
unzip project.zip                         # 解压
unzip -l project.zip                      # 查看内容

# 压缩大型数据集
tar -czf - dataset/ | split -b 1G - dataset.tar.gz.part  # 分卷压缩
cat dataset.tar.gz.part* | tar -xzf -     # 解压分卷
```

### 4. 别名和快捷命令

编辑 `~/.bashrc`：

```bash
# 添加别名
alias ll='ls -lh'
alias la='ls -lah'
alias gpu='watch -n 1 nvidia-smi'
alias py='python'
alias jn='jupyter notebook'
alias ca='conda activate'

# 快速进入常用目录
alias proj='cd ~/projects'
alias dl='cd ~/projects/deep-learning'

# 保存并生效
source ~/.bashrc
```

### 5. 环境变量

```bash
# 查看环境变量
echo $PATH
echo $HOME
env                                       # 查看所有环境变量

# 临时设置
export CUDA_VISIBLE_DEVICES=0

# 永久设置（添加到 ~/.bashrc）
echo 'export CUDA_VISIBLE_DEVICES=0' >> ~/.bashrc
source ~/.bashrc
```

---

## 实践项目

### 项目 1：创建深度学习项目结构

```bash
#!/bin/bash
# create_dl_project.sh - 创建深度学习项目结构

PROJECT_NAME=$1

if [ -z "$PROJECT_NAME" ]; then
    echo "用法: $0 <项目名>"
    exit 1
fi

echo "创建项目: $PROJECT_NAME"

# 创建目录结构
mkdir -p $PROJECT_NAME/{data/{raw,processed},models,logs,notebooks,scripts,configs}

# 创建文件
touch $PROJECT_NAME/README.md
touch $PROJECT_NAME/requirements.txt
touch $PROJECT_NAME/.gitignore

# 创建 .gitignore
cat > $PROJECT_NAME/.gitignore << EOF
# Python
__pycache__/
*.py[cod]
*.so
.Python
env/
venv/

# Jupyter
.ipynb_checkpoints/

# Data
data/raw/*
data/processed/*
!data/raw/.gitkeep
!data/processed/.gitkeep

# Models
models/*.pth
models/*.pt
*.ckpt

# Logs
logs/
*.log

# IDE
.vscode/
.idea/
EOF

# 创建 .gitkeep
touch $PROJECT_NAME/data/raw/.gitkeep
touch $PROJECT_NAME/data/processed/.gitkeep

# 创建 README
cat > $PROJECT_NAME/README.md << EOF
# $PROJECT_NAME

## 项目结构

\`\`\`
$PROJECT_NAME/
├── data/              # 数据目录
│   ├── raw/          # 原始数据
│   └── processed/    # 处理后的数据
├── models/           # 保存的模型
├── logs/             # 训练日志
├── notebooks/        # Jupyter notebooks
├── scripts/          # 训练和评估脚本
├── configs/          # 配置文件
├── requirements.txt  # 依赖
└── README.md         # 说明文档
\`\`\`

## 安装依赖

\`\`\`bash
pip install -r requirements.txt
\`\`\`

## 使用方法

TODO
EOF

echo "✅ 项目创建完成！"
tree $PROJECT_NAME
```

使用：
```bash
chmod +x create_dl_project.sh
./create_dl_project.sh my-cnn-project
```

### 项目 2：数据集下载脚本

```bash
#!/bin/bash
# download_dataset.sh - 下载常用数据集

DATASET=$1
DATA_DIR="data/raw"

mkdir -p $DATA_DIR

case $DATASET in
    "mnist")
        echo "下载 MNIST 数据集..."
        python -c "
from torchvision import datasets
datasets.MNIST('$DATA_DIR', download=True)
print('✅ MNIST 下载完成')
"
        ;;
    "cifar10")
        echo "下载 CIFAR-10 数据集..."
        python -c "
from torchvision import datasets
datasets.CIFAR10('$DATA_DIR', download=True)
print('✅ CIFAR-10 下载完成')
"
        ;;
    "cifar100")
        echo "下载 CIFAR-100 数据集..."
        python -c "
from torchvision import datasets
datasets.CIFAR100('$DATA_DIR', download=True)
print('✅ CIFAR-100 下载完成')
"
        ;;
    *)
        echo "用法: $0 {mnist|cifar10|cifar100}"
        exit 1
        ;;
esac
```

### 项目 3：实验管理脚本

```bash
#!/bin/bash
# run_experiment.sh - 运行实验并记录

EXPERIMENT_NAME=$1
CONFIG_FILE=$2

if [ -z "$EXPERIMENT_NAME" ] || [ -z "$CONFIG_FILE" ]; then
    echo "用法: $0 <实验名> <配置文件>"
    exit 1
fi

# 创建实验目录
EXP_DIR="experiments/$EXPERIMENT_NAME"
mkdir -p $EXP_DIR/{logs,models,results}

# 记录实验信息
cat > $EXP_DIR/info.txt << EOF
实验名称: $EXPERIMENT_NAME
开始时间: $(date)
配置文件: $CONFIG_FILE
Git Commit: $(git rev-parse HEAD 2>/dev/null || echo "N/A")
GPU: $(nvidia-smi --query-gpu=name --format=csv,noheader)
EOF

# 复制配置文件
cp $CONFIG_FILE $EXP_DIR/config.yaml

# 运行训练
echo "开始实验: $EXPERIMENT_NAME"
python train.py \
    --config $CONFIG_FILE \
    --output-dir $EXP_DIR \
    | tee $EXP_DIR/logs/train.log

# 记录结束时间
echo "结束时间: $(date)" >> $EXP_DIR/info.txt

echo "✅ 实验完成！结果保存在 $EXP_DIR"
```

---

## 📝 练习题

### 基础练习

1. **文件操作**：创建一个包含 100 个子目录的目录结构
2. **权限管理**：创建一个只有所有者可以读写的文件
3. **进程管理**：启动一个 Python 脚本并在后台运行
4. **文本处理**：从日志文件中提取所有包含 "loss" 的行

### 进阶练习

1. **编写脚本**：创建一个自动备份脚本，每天备份项目文件
2. **监控脚本**：编写一个脚本，当 GPU 使用率低于 10% 时发送通知
3. **批处理**：编写脚本批量处理图像文件
4. **日志分析**：从训练日志中提取 loss 和 accuracy，绘制曲线

---

## 🎯 检验标准

完成本章学习后，您应该能够：

- ✅ 熟练使用 Linux 命令行进行文件操作
- ✅ 理解文件权限和进程管理
- ✅ 编写 Shell 脚本自动化任务
- ✅ 监控 GPU 和系统资源
- ✅ 使用管道和重定向处理数据
- ✅ 创建和管理深度学习项目结构

---

## 📚 参考资源

1. **Linux 命令行与 Shell 脚本编程大全**
2. **鸟哥的 Linux 私房菜**
3. [Linux 命令大全](https://www.runoob.com/linux/linux-command-manual.html)
4. [Shell 脚本教程](https://www.shellscript.sh/)

---

## ⏭️ 下一步

恭喜完成 Linux 基础操作进阶！

接下来学习：[16-Python编程基础强化](./16-Python编程基础强化.md)

---

**记住：熟练使用 Linux 命令行会让您的深度学习开发效率提升 10 倍！** 🚀
