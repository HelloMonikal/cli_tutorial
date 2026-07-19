# 第 00 课：从"敲命令"到"造工具"

## 本课目标

- 理解 Terminal / Shell / CLI 的关系
- 掌握生存快捷键
- 学会用 `man` 自学任何命令
- **最重要的：建立"工具思维"**

---

## 工具思维

你在命令行输入的一切，本质上是**人给计算机下的指令**。

```
敲一行 grep ERROR app.log          → 一次性操作，用完即弃
写一个 analyze.sh 包装它            → 可复用的工具，明天还能跑
```

这个教程的目标不是让你记住 200 个命令，而是让你**用命令造工具**。

最终你会得到一个 `~/bin/` 目录，里面全是你自己写的实用程序：

```
~/bin/
├── organize    ← 整理散乱文件
├── analyze     ← 分析日志
├── scaffold    ← 生成项目骨架
├── cleanup     ← 清理旧文件
├── csvquery    ← 查询 CSV 数据
├── checkup     ← 检测网站状态
└── toolbelt    ← 统一入口
```

每一课，你都会往这个目录里加一个新工具。

---

## 概念速览

**Terminal ≠ Shell**

```
你 → Terminal.app（窗口）→ Shell/zsh（解释命令）→ 操作系统
```

- Terminal 是容器，Shell 是引擎
- macOS 默认 Shell 是 zsh，查看：`echo $SHELL`

**Prompt 拆解**

```
hellomonikal@MacBook ~ % echo hello
^^^^^^^^^^^^^ ^^^^^ ^ ^
  用户名      主机   当前目录 提示符
```

**生存快捷键**

| 快捷键 | 功能 |
|--------|------|
| `Ctrl+A` / `Ctrl+E` | 跳到行首 / 行尾 |
| `Ctrl+U` / `Ctrl+K` | 删到行首 / 行尾 |
| `Ctrl+W` | 删除前一个词 |
| `Ctrl+R` | 搜索历史命令 |
| `↑` / `↓` | 上一条 / 下一条 |
| `Tab` | 自动补全 |
| `Ctrl+C` | 终止当前命令 |

---

## 动手练

### 1. 认识你的环境

```sh
pwd          # 你在哪
whoami       # 你是谁
echo $SHELL  # 你的 Shell
date         # 今天几号
cal          # 日历
```

### 2. 历史命令

```sh
history      # 完整历史
# 按 Ctrl+R，输入 "cal"，找回你刚才那行
```

### 3. man——你的内置老师

```sh
man ls       # 查看 ls 手册
# 在 man 里：j/k 翻页，/ 搜索，n 下一个结果，q 退出
# 试试搜索 "human" 找到 -h 选项
```

### 4. 创建第一个"工具"——虽然它只是个脚本壳

```sh
mkdir -p ~/bin

cat > ~/bin/hello << 'SCRIPT'
#!/bin/bash
echo "你好，$(whoami)！"
echo "今天是 $(date +%Y年%m月%d日)"
SCRIPT

chmod +x ~/bin/hello
~/bin/hello
```

这个 `~/bin/hello` 就是你工具之路的起点。接下来 10 课，你会让它身后站满真正能干活的东西。

---

## 挑战题

1. 用 `man echo` 找出怎么让 `echo` 输出不换行（提示：`echo -n`）
2. 试试 `open .`。它什么时候有用？（命令行里用 Finder）
3. 把 `~/bin/hello` 加上一个参数功能：`~/bin/hello 张三` 输出 "你好，张三！"
4. 看看你的 `~/.zshrc` 文件：`cat ~/.zshrc`，想想这里面是什么

---

## 小结

- Terminal 是壳，Shell 是魂
- `Ctrl+R` 和 `Tab` 是效率炸弹
- `man` 是最重要的命令
- **从现在起，每敲一行命令都想："这能不能变成一个工具？"**
