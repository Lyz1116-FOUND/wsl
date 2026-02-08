# 贡献指南

感谢您对本项目的关注！我们欢迎各种形式的贡献。

## 如何贡献

### 报告问题

如果您发现了错误或有改进建议：

1. 在 [Issues](https://github.com/Lyz1116-FOUND/wsl/issues) 中搜索是否已有相关问题
2. 如果没有，创建新的 Issue
3. 清楚地描述问题：
   - 问题的具体表现
   - 复现步骤
   - 您的环境信息（操作系统、Python 版本等）
   - 错误信息截图

### 提交改进

1. **Fork 本仓库**
   ```bash
   # 在 GitHub 上点击 Fork 按钮
   ```

2. **克隆到本地**
   ```bash
   git clone https://github.com/YOUR_USERNAME/wsl.git
   cd wsl
   ```

3. **创建新分支**
   ```bash
   git checkout -b feature/your-feature-name
   # 或
   git checkout -b fix/your-bug-fix
   ```

4. **进行修改**
   - 保持代码风格一致
   - 添加必要的注释
   - 更新相关文档

5. **提交更改**
   ```bash
   git add .
   git commit -m "描述您的更改"
   ```

6. **推送到 GitHub**
   ```bash
   git push origin feature/your-feature-name
   ```

7. **创建 Pull Request**
   - 在 GitHub 上打开您的 Fork
   - 点击 "New Pull Request"
   - 填写 PR 描述

## 贡献类型

### 文档改进
- 修正错别字
- 改进表达
- 添加示例
- 翻译内容

### 代码示例
- 添加新的代码示例
- 改进现有代码
- 优化性能

### 新内容
- 添加新章节
- 补充缺失内容
- 添加实践项目

### 资源推荐
- 推荐优质学习资源
- 更新过时链接

## 代码规范

### Markdown 文档
- 使用中文标点符号
- 代码块指定语言
- 保持格式一致

### Python 代码
```python
# 使用 4 空格缩进
# 添加类型提示
# 添加文档字符串

def example_function(param: int) -> str:
    """
    函数说明

    Args:
        param: 参数说明

    Returns:
        返回值说明
    """
    return str(param)
```

## 提交信息规范

使用清晰的提交信息：

```
类型: 简短描述

详细描述（可选）

相关 Issue: #123
```

类型：
- `feat`: 新功能
- `fix`: 修复错误
- `docs`: 文档更新
- `style`: 格式调整
- `refactor`: 代码重构
- `test`: 测试相关
- `chore`: 其他更改

示例：
```
docs: 更新 PyTorch 安装说明

- 添加 CUDA 12.4 支持
- 更新验证代码
- 修正错别字

相关 Issue: #42
```

## 审核流程

1. 提交 PR 后，维护者会进行审核
2. 可能会要求修改
3. 通过审核后会被合并
4. 您的贡献会被记录在致谢中

## 行为准则

- 尊重他人
- 保持友善
- 接受建设性批评
- 关注项目目标

## 问题？

如有任何问题，欢迎：
- 在 Issues 中提问
- 在 Discussions 中讨论

感谢您的贡献！🎉
