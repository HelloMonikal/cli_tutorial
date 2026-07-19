# 第 10 课：`toolbelt` — 你的 CLI 瑞士军刀

## 目标

把 `~/bin/` 里六个独立工具统一成一个入口：

```sh
toolbelt organize ~/Downloads
toolbelt analyze server.log
toolbelt scaffold my-app web
toolbelt cleanup . --dry-run
toolbelt csvquery sales.csv sum total
toolbelt checkup sites.txt
```

**统一的好处**：一个命令记住全部、统一帮助系统、方便安装给队友。

---

## `toolbelt` 完整脚本

```sh
cat > ~/bin/toolbelt << 'TOOLBELT'
#!/bin/bash
# toolbelt — CLI 工具箱
# 用法: toolbelt <子命令> [参数...]

set -euo pipefail

TOOLS_DIR="$HOME/bin"

show_help() {
    cat << 'EOF'
╔══════════════════════════════════════════╗
║           🛠️  toolbelt — CLI 工具箱     ║
╠══════════════════════════════════════════╣
║                                          ║
║  organize  <目录>      整理散乱文件      ║
║  analyze   <日志>      分析日志          ║
║  scaffold  <名> <类型>  生成项目骨架      ║
║  cleanup   <目录>      清理旧文件        ║
║  csvquery  <文件> <操作> 查询CSV         ║
║  checkup   <文件|--url> 网站状态检查     ║
║                                          ║
║  version               版本信息          ║
║  help                  此帮助            ║
║                                          ║
╚══════════════════════════════════════════╝
EOF
}

show_version() {
    echo "toolbelt v1.0.0"
    echo "已安装工具:"
    for tool in organize analyze scaffold cleanup csvquery checkup; do
        if [ -x "$TOOLS_DIR/$tool" ]; then
            printf "  ✅ %s\n" "$tool"
        else
            printf "  ❌ %s (未找到)\n" "$tool"
        fi
    done
}

case "${1:-help}" in
    organize)
        shift
        exec "$TOOLS_DIR/organize" "$@"
        ;;
    analyze)
        shift
        exec "$TOOLS_DIR/analyze" "$@"
        ;;
    scaffold)
        shift
        exec "$TOOLS_DIR/scaffold" "$@"
        ;;
    cleanup)
        shift
        exec "$TOOLS_DIR/cleanup" "$@"
        ;;
    csvquery)
        shift
        exec "$TOOLS_DIR/csvquery" "$@"
        ;;
    checkup)
        shift
        exec "$TOOLS_DIR/checkup" "$@"
        ;;
    version|--version|-v)
        show_version
        ;;
    help|--help|-h|"")
        show_help
        ;;
    *)
        echo "未知子命令: $1"
        echo "运行 toolbelt help 查看可用命令"
        exit 1
        ;;
esac
TOOLBELT

chmod +x ~/bin/toolbelt
```

---

## 试跑

```sh
toolbelt help
toolbelt version
toolbelt checkup --url https://httpbin.org/status/200
```

---

## 让它随处可用

确认 `~/bin` 在你的 PATH 里：

```sh
echo $PATH | tr ':' '\n' | grep bin
# 如果没看到 /Users/hellomonikal/bin，添加到 ~/.zshrc

echo 'export PATH="$HOME/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

现在任何目录里都能直接敲 `toolbelt`。

---

## 你的最终工具箱

```
~/bin/
├── toolbelt     ← 统一入口
├── organize     ← 文件整理
├── analyze      ← 日志分析
├── scaffold     ← 项目生成
├── cleanup      ← 旧文件清理
├── csvquery     ← CSV 查询
└── checkup      ← 网站监控
```

---

## 挑战题

1. 给 `toolbelt` 加上 tab 自动补全（提示：研究 zsh 的 `compdef`）
2. 把 `toolbelt` 装成 Homebrew formula，分享给朋友
3. 加一个 `toolbelt update` 从 GitHub 自动拉取最新版
4. 写一个 `toolbelt backup` 子命令，把 `~/bin/` 打包备份

---

## 恭喜！🎉

你完成了 10 节课，从一个只会 `cd` 和 `ls` 的 CLI 新手，变成了能在命令行里造工具的人。

你现在拥有的不仅是 7 个实用工具，更是一种思维方式：**看到重复劳动 → 写脚本自动化 → 变成可复用的工具**。

这个能力会跟你一辈子。以后每次遇到"这能不能自动化？"的问题，答案大概率是"能"。
