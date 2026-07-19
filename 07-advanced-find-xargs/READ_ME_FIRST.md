# 第 07 课：造一个旧文件清理工具 `cleanup`

## 场景

项目跑了一年，`logs/` 和 `backup/` 里堆满了过期文件。哪些占空间最大？哪些超过 30 天了？手动清不现实。

**本课目标：写 `cleanup`，自动找出并清理旧文件、大文件、空文件。**

---

## 核心武器：find

```sh
# 基本格式
find <路径> <条件> <动作>

# 按名称
find . -name "*.log"
find . -name "*.tmp" -o -name "*.bak"    # -o = OR

# 按大小
find . -size +10M          # 大于 10MB
find . -size -1k           # 小于 1KB
find . -empty              # 空文件

# 按时间
find . -mtime -7           # 最近 7 天修改的
find . -mtime +30          # 超过 30 天没动过的

# 找到后执行
find . -name "*.tmp" -delete                        # 直接删
find . -name "*.log" -exec wc -l {} \;              # 统计行数
find . -name "*.log" -exec wc -l {} +               # + 批量传，更快
find . -name "*.gz" -exec mv {} /tmp/archived/ \;   # 移到别处
```

---

## 批量处理：xargs

```sh
# find + xargs 比 -exec + 更灵活
find . -name "*.log" | xargs wc -l      # 统计所有 log 文件行数
find . -name "*.tmp" -print0 | xargs -0 rm   # -print0 -0 处理文件名中的空格
find . -name "*.jpg" | xargs -P 4 -I {} convert {} {}.png  # 并行 4 路转格式
```

---

## `cleanup` 工具

```sh
cat > ~/bin/cleanup << 'SCRIPT'
#!/bin/bash
set -euo pipefail

DIR="${1:-.}"
DRY_RUN=false

[ "${2:-}" = "--dry-run" ] && DRY_RUN=true

echo "🧹 扫描 $DIR ..."
echo ""

# 1. 大文件 (>50MB)
echo "📦 大文件 (>50MB):"
if $DRY_RUN; then
    find "$DIR" -type f -size +50M -exec ls -lh {} \;
else
    find "$DIR" -type f -size +50M -exec ls -lh {} \;
fi

# 2. 旧文件 (>90天)
echo ""
echo "📅 90天前的文件:"
find "$DIR" -type f -mtime +90 -exec ls -lh {} \; | head -20

# 3. 空文件
echo ""
echo "🕳️  空文件:"
EMPTY_COUNT=$(find "$DIR" -type f -empty | wc -l | tr -d ' ')
echo "  共 $EMPTY_COUNT 个"
if ! $DRY_RUN && [ "$EMPTY_COUNT" -gt 0 ]; then
    find "$DIR" -type f -empty -delete
    echo "  已删除"
fi

# 4. node_modules
echo ""
echo "📁 node_modules 目录:"
find "$DIR" -type d -name "node_modules" -maxdepth 3 | while read d; do
    SIZE=$(du -sh "$d" 2>/dev/null | cut -f1)
    echo "  $d ($SIZE)"
done

echo ""
echo "✅ 扫描完毕"
[ "$DRY_RUN" = true ] && echo "💡 --dry-run 模式，未实际删除。去掉 --dry-run 来真正清理。"
SCRIPT

chmod +x ~/bin/cleanup
```

---

## 动手

```sh
cd 07-advanced-find-xargs/workspace/
~/bin/cleanup . --dry-run
```

---

## 核心命令

| 命令 | 用途 |
|------|------|
| `find . -name "*.log"` | 按名称查找 |
| `find . -size +50M` | 按大小查找 |
| `find . -mtime +90` | 按时间查找 |
| `find . -empty -delete` | 找空文件 + 删除 |
| `find ... -exec ... {} \;` | 每个文件执行一次 |
| `find ... -exec ... {} +` | 批量执行 |
| `find ... -print0 \| xargs -0` | 安全处理文件名空格 |
| `xargs -P 4` | 4 路并行 |

---

## 挑战题

1. 给 `cleanup` 加上 `--delete`，确认后才真正删除
2. 用 `du -sh` 统计 `cleanup` 能释放多少空间
3. 加 `--type log` 只清理某类文件
4. 试试在 `~/Downloads` 跑 `cleanup ~/Downloads --dry-run`

---

## 小结

`cleanup` 帮你一眼看穿磁盘上的冗余。`~/bin/` 四件工具，下一个：数据查询。
