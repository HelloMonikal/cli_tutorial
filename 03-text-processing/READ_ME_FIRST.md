# 第 03-04 课：造一个日志分析工具 `analyze`

## 场景

服务器挂了，老板问"刚才发生了什么"。你打开 `server.log`，27 行日志混着 INFO、WARN、ERROR。你需要一个工具，一秒给出答案。

**本课目标：写 `analyze`，输入一份日志，输出一份分析报告。**

---

## Part 1：手工分析热身（学 grep / sort / uniq）

```sh
cd 03-text-processing/data/
```

### 一眼看趋势——各等级日志数量

```sh
grep -o 'INFO\|WARN\|ERROR' server.log | sort | uniq -c | sort -rn
```

拆解这条管线：

```
grep -o 'INFO\|WARN\|ERROR'    → 从每行提取出日志等级（-o 只输出匹配部分）
sort                            → 把 INFO/WARN/ERROR 归拢到一起
uniq -c                         → 相邻重复计数
sort -rn                        → 按数量从高到低排
```

### 找出所有错误

```sh
grep ERROR server.log
grep -c ERROR server.log       # 多少条？
grep -n ERROR server.log       # 在第几行？
```

### 只看某个时间段

```sh
grep "08:03" server.log         # 08:03 这一分钟发生了什么？
```

### 排除噪音

```sh
grep -v "Health check" server.log | grep -v "INFO"  # 不看心跳和普通信息
```

---

## Part 2：管道组合拳（学 `|` / `>` / `2>`）

### 错误类型排行榜

```sh
grep ERROR server.log | cut -d' ' -f4- | sort | uniq -c | sort -rn
```

`cut -d' ' -f4-` 切掉时间戳和等级，只保留错误描述，然后统计哪种错误最多。

### 找出需要关注的问题

```sh
# 所有错误 + 警告，按类型排
grep -E 'ERROR|WARN' server.log | cut -d' ' -f4- | sort | uniq -c | sort -rn
```

### 生成报告文件

```sh
{
  echo "=== 服务器日志分析 ==="
  echo "时间: $(date)"
  echo ""
  echo "日志总数: $(wc -l < server.log)"
  echo "ERROR: $(grep -c ERROR server.log)"
  echo "WARN:  $(grep -c WARN server.log)"
  echo "INFO:  $(grep -c INFO server.log)"
  echo ""
  echo "--- 错误类型排行 ---"
  grep ERROR server.log | cut -d' ' -f4- | sort | uniq -c | sort -rn
} > report.txt

cat report.txt
```

---

## Part 3：写成 `analyze` 工具

```sh
cat > ~/bin/analyze << 'SCRIPT'
#!/bin/bash
# analyze — 日志快速分析
# 用法: analyze <日志文件>

set -euo pipefail
LOG="${1:-}"

if [ -z "$LOG" ] || [ ! -f "$LOG" ]; then
    echo "用法: analyze <日志文件>"
    exit 1
fi

echo "══════════════════════════════════════"
echo "  日志分析: $LOG"
echo "══════════════════════════════════════"
echo ""
echo "📊 总行数: $(wc -l < "$LOG")"
echo ""
echo "📈 日志等级分布:"
grep -oE 'INFO|WARN|ERROR|DEBUG|FATAL' "$LOG" | sort | uniq -c | sort -rn
echo ""
echo "🔥 ERROR 详情:"
grep -n ERROR "$LOG" || echo "  (无)"
echo ""
echo "⚠️  WARN 详情:"
grep -n WARN "$LOG" | head -10 || echo "  (无)"
echo ""
echo "🔍 关键词快搜:"
echo "  timeout: $(grep -ci timeout "$LOG") 处"
echo "  redis:   $(grep -ci redis "$LOG") 处"
echo "  memory:  $(grep -ci memory "$LOG") 处"
SCRIPT

chmod +x ~/bin/analyze
```

### 试跑

```sh
cd 03-text-processing/data/
~/bin/analyze server.log
```

---

## 核心命令速查

| 命令 | 本课用法 |
|------|---------|
| `grep ERROR file` | 搜索含 ERROR 的行 |
| `grep -c` | 统计匹配行数 |
| `grep -n` | 带行号 |
| `grep -v` | 排除匹配行 |
| `grep -oE` | 只输出匹配部分 + 支持正则 |
| `cut -d' ' -f4-` | 按空格切，取第4列及之后 |
| `sort \| uniq -c \| sort -rn` | 频率排行三连 |
| `\|`（管道） | 前一个命令的输出喂给后一个 |
| `> file` | 输出到文件（覆盖） |
| `2>/dev/null` | 丢弃错误输出 |

---

## 挑战题

1. 给 `analyze` 加上 `--top N` 参数，控制显示前 N 名
2. 加上 `--export report.txt` 把报告存到指定文件
3. 用 `tail -f` 实时监控日志，配合 `analyze` 做滚动分析
4. 试试对 `audit_log.csv` 跑 analyze——它能不能兼容 CSV 格式？

---

## 小结

`~/bin/` 里现在有两个工具：
- `organize` — 一键整理文件
- `analyze` — 一秒看懂日志

下一个：`scaffold` — 一键生成项目骨架。
