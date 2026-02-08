# RNN 循环神经网络

> 📅 **预计学习时间**：3-4天
> 🎯 **学习目标**：掌握循环神经网络和序列建模
> 💻 **硬件**：RTX 5060 Laptop 8GB

---

## 📚 目录

1. [RNN 基础](#rnn-基础)
2. [LSTM 和 GRU](#lstm-和-gru)
3. [序列到序列模型](#序列到序列模型)
4. [PyTorch 实现](#pytorch-实现)
5. [实战项目](#实战项目)

---

## RNN 基础

### 为什么需要 RNN

传统神经网络假设输入是**独立的**，但很多任务（文本、语音、时间序列）中，**顺序信息**很重要。

### RNN 结构

```
输入序列: x₁ → x₂ → x₃ → ... → xₜ
         ↓    ↓    ↓         ↓
隐藏状态: h₁ → h₂ → h₃ → ... → hₜ
         ↓    ↓    ↓         ↓
输出序列: y₁ → y₂ → y₃ → ... → yₜ
```

### 数学公式

$$
h_t = \tanh(W_{hh} h_{t-1} + W_{xh} x_t + b_h)
$$

$$
y_t = W_{hy} h_t + b_y
$$

### PyTorch 实现

```python
import torch
import torch.nn as nn

class SimpleRNN(nn.Module):
    def __init__(self, input_size, hidden_size, output_size):
        super(SimpleRNN, self).__init__()
        self.hidden_size = hidden_size

        self.rnn = nn.RNN(input_size, hidden_size, batch_first=True)
        self.fc = nn.Linear(hidden_size, output_size)

    def forward(self, x):
        # x: (batch_size, seq_len, input_size)
        out, hidden = self.rnn(x)
        # out: (batch_size, seq_len, hidden_size)
        # hidden: (1, batch_size, hidden_size)

        # 使用最后一个时间步的输出
        out = self.fc(out[:, -1, :])
        return out

# 使用示例
model = SimpleRNN(input_size=10, hidden_size=64, output_size=2)
x = torch.randn(32, 20, 10)  # batch_size=32, seq_len=20, input_size=10
output = model(x)
print(f"输出形状: {output.shape}")  # (32, 2)
```

---

## LSTM 和 GRU

### 为什么需要 LSTM

普通 RNN 存在**梯度消失**问题，无法学习长期依赖。LSTM 通过**门控机制**解决这个问题。

### LSTM 结构

LSTM 包含三个门：
1. **遗忘门**：决定丢弃哪些信息
2. **输入门**：决定存储哪些新信息
3. **输出门**：决定输出哪些信息

### LSTM 实现

```python
class LSTMModel(nn.Module):
    def __init__(self, input_size, hidden_size, num_layers, output_size):
        super(LSTMModel, self).__init__()
        self.hidden_size = hidden_size
        self.num_layers = num_layers

        self.lstm = nn.LSTM(
            input_size,
            hidden_size,
            num_layers,
            batch_first=True,
            dropout=0.2 if num_layers > 1 else 0
        )
        self.fc = nn.Linear(hidden_size, output_size)

    def forward(self, x):
        # x: (batch_size, seq_len, input_size)
        out, (hidden, cell) = self.lstm(x)
        # out: (batch_size, seq_len, hidden_size)

        # 使用最后一个时间步
        out = self.fc(out[:, -1, :])
        return out

# 使用示例
model = LSTMModel(input_size=10, hidden_size=128, num_layers=2, output_size=2)
x = torch.randn(32, 20, 10)
output = model(x)
```

### GRU（门控循环单元）

GRU 是 LSTM 的简化版本，只有两个门。

```python
class GRUModel(nn.Module):
    def __init__(self, input_size, hidden_size, num_layers, output_size):
        super(GRUModel, self).__init__()
        self.gru = nn.GRU(
            input_size,
            hidden_size,
            num_layers,
            batch_first=True,
            dropout=0.2 if num_layers > 1 else 0
        )
        self.fc = nn.Linear(hidden_size, output_size)

    def forward(self, x):
        out, hidden = self.gru(x)
        out = self.fc(out[:, -1, :])
        return out
```

---

## 序列到序列模型

### Seq2Seq 架构

```
编码器: x₁ x₂ ... xₙ → 上下文向量 c
解码器: c → y₁ y₂ ... yₘ
```

### 实现

```python
class Seq2Seq(nn.Module):
    def __init__(self, input_size, hidden_size, output_size, num_layers=2):
        super(Seq2Seq, self).__init__()

        # 编码器
        self.encoder = nn.LSTM(
            input_size, hidden_size, num_layers, batch_first=True
        )

        # 解码器
        self.decoder = nn.LSTM(
            output_size, hidden_size, num_layers, batch_first=True
        )

        self.fc = nn.Linear(hidden_size, output_size)

    def forward(self, x, y=None, max_length=10):
        """
        x: 输入序列 (batch_size, seq_len, input_size)
        y: 目标序列（训练时）或 None（推理时）
        """
        batch_size = x.size(0)

        # 编码
        _, (hidden, cell) = self.encoder(x)

        # 解码
        if y is not None:
            # 训练：使用真实标签（Teacher Forcing）
            decoder_input = y
        else:
            # 推理：使用前一步的输出
            decoder_input = torch.zeros(batch_size, 1, self.fc.out_features).to(x.device)

        outputs = []
        decoder_hidden = (hidden, cell)

        for t in range(max_length):
            decoder_output, decoder_hidden = self.decoder(decoder_input, decoder_hidden)
            output = self.fc(decoder_output)
            outputs.append(output)

            if y is None:
                # 推理时使用预测结果
                decoder_input = output
            else:
                # 训练时使用真实标签
                if t < y.size(1) - 1:
                    decoder_input = y[:, t+1:t+2, :]
                else:
                    break

        return torch.cat(outputs, dim=1)
```

---

## PyTorch 实现

### 文本分类示例

```python
import torch
import torch.nn as nn
from torch.utils.data import Dataset, DataLoader

class TextClassifier(nn.Module):
    def __init__(self, vocab_size, embedding_dim, hidden_size, num_classes):
        super(TextClassifier, self).__init__()

        self.embedding = nn.Embedding(vocab_size, embedding_dim)
        self.lstm = nn.LSTM(
            embedding_dim,
            hidden_size,
            num_layers=2,
            batch_first=True,
            bidirectional=True,
            dropout=0.2
        )
        self.fc = nn.Linear(hidden_size * 2, num_classes)  # *2 因为是双向
        self.dropout = nn.Dropout(0.3)

    def forward(self, x):
        # x: (batch_size, seq_len)
        x = self.embedding(x)  # (batch_size, seq_len, embedding_dim)
        out, (hidden, _) = self.lstm(x)

        # 使用双向 LSTM 的最后一个时间步
        # hidden: (num_layers * 2, batch_size, hidden_size)
        hidden = torch.cat([hidden[-2], hidden[-1]], dim=1)  # 前向和后向

        hidden = self.dropout(hidden)
        output = self.fc(hidden)
        return output

# 使用示例
model = TextClassifier(
    vocab_size=10000,
    embedding_dim=128,
    hidden_size=256,
    num_classes=5
)

# 输入：batch_size=32, seq_len=50
x = torch.randint(0, 10000, (32, 50))
output = model(x)
print(f"输出形状: {output.shape}")  # (32, 5)
```

### 时间序列预测

```python
class TimeSeriesPredictor(nn.Module):
    def __init__(self, input_size, hidden_size, num_layers, output_size):
        super(TimeSeriesPredictor, self).__init__()

        self.lstm = nn.LSTM(
            input_size,
            hidden_size,
            num_layers,
            batch_first=True
        )
        self.fc = nn.Linear(hidden_size, output_size)

    def forward(self, x):
        # x: (batch_size, seq_len, input_size)
        out, (hidden, cell) = self.lstm(x)

        # 预测下一个时间步
        out = self.fc(out[:, -1, :])
        return out

# 训练示例
def train_time_series(model, train_loader, num_epochs=50):
    criterion = nn.MSELoss()
    optimizer = torch.optim.Adam(model.parameters(), lr=0.001)

    for epoch in range(num_epochs):
        model.train()
        total_loss = 0

        for batch_x, batch_y in train_loader:
            optimizer.zero_grad()

            # batch_x: (batch_size, seq_len, features)
            # batch_y: (batch_size, target_size)
            output = model(batch_x)
            loss = criterion(output, batch_y)

            loss.backward()
            optimizer.step()

            total_loss += loss.item()

        avg_loss = total_loss / len(train_loader)
        print(f'Epoch {epoch+1}, Loss: {avg_loss:.4f}')
```

---

## 实战项目

### 项目：情感分析

```python
import torch
import torch.nn as nn
from torch.utils.data import Dataset, DataLoader
from torchtext.vocab import GloVe

class SentimentDataset(Dataset):
    def __init__(self, texts, labels, vocab, max_length=100):
        self.texts = texts
        self.labels = labels
        self.vocab = vocab
        self.max_length = max_length

    def __len__(self):
        return len(self.texts)

    def __getitem__(self, idx):
        text = self.texts[idx]
        label = self.labels[idx]

        # 转换为索引
        indices = [self.vocab.get(word, 0) for word in text.split()]

        # 填充或截断
        if len(indices) < self.max_length:
            indices += [0] * (self.max_length - len(indices))
        else:
            indices = indices[:self.max_length]

        return torch.tensor(indices, dtype=torch.long), torch.tensor(label, dtype=torch.long)

class SentimentLSTM(nn.Module):
    def __init__(self, vocab_size, embedding_dim, hidden_size, num_classes=2):
        super(SentimentLSTM, self).__init__()

        self.embedding = nn.Embedding(vocab_size, embedding_dim)
        self.lstm = nn.LSTM(
            embedding_dim,
            hidden_size,
            num_layers=2,
            batch_first=True,
            bidirectional=True,
            dropout=0.3
        )
        self.fc = nn.Linear(hidden_size * 2, num_classes)
        self.dropout = nn.Dropout(0.5)

    def forward(self, x):
        x = self.embedding(x)
        out, (hidden, _) = self.lstm(x)

        # 使用最后一个时间步
        hidden = torch.cat([hidden[-2], hidden[-1]], dim=1)
        hidden = self.dropout(hidden)
        output = self.fc(hidden)
        return output

# 训练函数
def train_sentiment(model, train_loader, val_loader, num_epochs=20):
    device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
    model = model.to(device)

    criterion = nn.CrossEntropyLoss()
    optimizer = torch.optim.Adam(model.parameters(), lr=0.001)

    for epoch in range(num_epochs):
        model.train()
        train_loss = 0
        train_correct = 0
        train_total = 0

        for texts, labels in train_loader:
            texts, labels = texts.to(device), labels.to(device)

            optimizer.zero_grad()
            outputs = model(texts)
            loss = criterion(outputs, labels)
            loss.backward()
            optimizer.step()

            train_loss += loss.item()
            _, predicted = outputs.max(1)
            train_total += labels.size(0)
            train_correct += predicted.eq(labels).sum().item()

        # 验证
        val_acc = validate(model, val_loader, device)

        train_acc = 100. * train_correct / train_total
        print(f'Epoch {epoch+1}: Train Acc={train_acc:.2f}%, Val Acc={val_acc:.2f}%')

def validate(model, val_loader, device):
    model.eval()
    correct = 0
    total = 0

    with torch.no_grad():
        for texts, labels in val_loader:
            texts, labels = texts.to(device), labels.to(device)
            outputs = model(texts)
            _, predicted = outputs.max(1)
            total += labels.size(0)
            correct += predicted.eq(labels).sum().item()

    return 100. * correct / total
```

---

## 针对 8GB 显存的优化

```python
# 1. 使用较小的 hidden_size
hidden_size = 128  # 而不是 512

# 2. 减少层数
num_layers = 2  # 而不是 4

# 3. 使用梯度累积
accumulation_steps = 4

# 4. 截断序列长度
max_length = 100  # 而不是 512

# 5. 使用混合精度
from torch.cuda.amp import autocast, GradScaler
scaler = GradScaler()

with autocast():
    output = model(x)
    loss = criterion(output, y)
```

---

## 🎯 检验标准

- ✅ 理解 RNN、LSTM、GRU 的原理
- ✅ 能实现序列分类和预测模型
- ✅ 完成情感分析或时间序列预测项目
- ✅ 掌握序列到序列模型

---

## 📚 参考资源

1. **Understanding LSTM Networks** - Colah's Blog
2. **PyTorch RNN 教程**
3. **Sequence to Sequence Learning** - Sutskever et al., 2014

---

## ⏭️ 下一步

[21-Transformer与注意力机制](./21-Transformer与注意力机制.md)
