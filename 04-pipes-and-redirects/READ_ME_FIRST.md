# 第 04 课（续）：`analyze` 进阶——管道与重定向深度

## 场景

你的 `analyze` 工具能跑了，但每次分析旧日志不够——你需要**实时监控**，并且在问题出现时自动告警。

---

## Part 1：实时监控模式

```sh
# tail -f 持续追踪文件末尾
tail -f server.log | grep --line-buffered ERROR
```

开两个终端：一个往里写日志，另一个跑这行——你会看到 ERROR 实时跳出。

---

## Part 2：三个流的思维模型

```
每条命令运行时，OS 给它开三根管：

  stdin (0)  ← 从哪读
  stdout (1) ← 正常结果
  stderr (2) ← 错误/警告
```

你通过重定向控制这三根管流向哪：

```
analyze server.log > report.txt        # stdout 存文件
analyze nofile.log 2>/dev/null         # stderr 扔掉
analyze server.log > out.txt 2>&1      # 两股合并
```

---

## Part 3：升级 `analyze` — 加 `--watch` 模式

```sh
cat >> ~/bin/analyze << 'SCRIPT'

# 用法: analyze --watch <日志文件>
if [ "${1:-}" = "--watch" ]; then
    LOG="${2:-}"
    echo "🔴 实时监控 $LOG (Ctrl+C 退出)..."
    tail -f "$LOG" | while read line; do
        if echo "$line" | grep -q ERROR; then
            echo "🚨 $(date +%H:%M:%S) ALERT: $line"
        fi
    done
    exit 0
fi
SCRIPT
```

---

## 核心概念

| 符号 | 含义 |
|------|------|
| `cmd1 \| cmd2` | cmd1 的输出给 cmd2 |
| `cmd > file` | stdout 存文件 |
| `cmd >> file` | stdout 追加 |
| `cmd 2> file` | stderr 存文件 |
| `cmd 2>/dev/null` | stderr 扔掉 |
| `cmd > file 2>&1` | 全部进一个文件 |
| `cmd < file` | 从文件读输入 |
| `cmd <<< "str"` | 把字符串当输入喂给 cmd |

---

## 挑战题

1. 写一个 `watchdog` 模式：每 5 秒跑一次 `analyze`，只在有 ERROR 时才输出
   （提示：`while true; do ...; sleep 5; done`）
2. 用 `tee` 命令：怎么让输出同时显示在屏幕和存进文件？
3. 给 `analyze` 加上 `--summary` 只输出统计，不输出详情

---

## 小结

`analyze` 现在能**查历史**也能**看实时**。你已经掌握了管道和重定向的核心。
