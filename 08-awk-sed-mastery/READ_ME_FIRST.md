# 第 08 课：造一个 CSV 查询工具 `csvquery`

## 场景

老板发来 `sales.csv`——28 行，让你回答：iPhone 在华北卖了多少钱？各产品总销量？哪个区域业绩最好？

你不想打开 Excel。你需要一个命令行里的 SQL。

**本课目标：写 `csvquery`，用 sed 和 awk 像查数据库一样查 CSV。**

---

## 兵器 1：sed — 行级手术刀

```sh
# 替换
sed 's/debug: true/debug: false/' config.yaml    # 第一处
sed 's/debug: true/debug: false/g' config.yaml   # 全局

# 删除
sed '/^#/d' config.yaml          # 删除注释行
sed '1d' data.csv                # 删除表头行

# 提取
sed -n '2,5p' data.csv           # 打印第2-5行
sed -n '/iPhone/p' sales.csv     # 打印含 iPhone 的行
```

---

## 兵器 2：awk — 列级数据分析

```sh
# awk 把每行按分隔符切成 $1 $2 $3 ...
awk -F',' '{print $2, $4}' sales.csv          # 第2列和第4列
awk -F',' '$2=="iPhone" {print}' sales.csv    # 产品=iPhone 的行
awk -F',' 'NR>1 {sum+=$4} END {print sum}' sales.csv  # 第4列求和
awk -F',' '{count[$2]++} END {for(p in count) print p, count[p]}' sales.csv  # 分组计数
```

---

## `csvquery` 工具

```sh
cat > ~/bin/csvquery << 'SCRIPT'
#!/bin/bash
# csvquery — 像 SQL 一样查 CSV
# 用法: csvquery <csv文件> <操作> [参数]

set -euo pipefail

FILE="$1"
OP="${2:-help}"

if [ ! -f "$FILE" ]; then
    echo "用法: csvquery <csv文件> <操作>"
    echo ""
    echo "操作:"
    echo "  head         前5行预览"
    echo "  cols         列名"
    echo "  count        总行数（不含表头）"
    echo "  sum <列名>   求和"
    echo "  top <列名> <N>  频率排行TOP N"
    echo "  grep <列名> <值>  按值过滤"
    exit 1
fi

case "$OP" in
    head)
        head -5 "$FILE" | column -t -s','
        ;;
    cols)
        head -1 "$FILE" | tr ',' '\n' | nl
        ;;
    count)
        awk 'NR>1' "$FILE" | wc -l | tr -d ' '
        ;;
    sum)
        COL="$3"
        COLNUM=$(head -1 "$FILE" | tr ',' '\n' | grep -n "$COL" | cut -d: -f1)
        awk -F',' -v c="$COLNUM" 'NR>1 {sum+=$c} END {printf "%.2f\n", sum}' "$FILE"
        ;;
    top)
        COL="$3"
        N="${4:-5}"
        COLNUM=$(head -1 "$FILE" | tr ',' '\n' | grep -n "$COL" | cut -d: -f1)
        awk -F',' -v c="$COLNUM" 'NR>1 {count[$c]++} END {for(v in count) print count[v], v}' "$FILE" | sort -rn | head -"$N"
        ;;
    grep)
        COL="$3"
        VAL="$4"
        COLNUM=$(head -1 "$FILE" | tr ',' '\n' | grep -n "$COL" | cut -d: -f1)
        head -1 "$FILE"
        awk -F',' -v c="$COLNUM" -v v="$VAL" '$c==v' "$FILE"
        ;;
    *)
        echo "未知操作: $OP"
        ;;
esac
SCRIPT

chmod +x ~/bin/csvquery
```

### 试跑

```sh
cd 08-awk-sed-mastery/data/
~/bin/csvquery sales.csv head
~/bin/csvquery sales.csv cols
~/bin/csvquery sales.csv count
~/bin/csvquery sales.csv sum total
~/bin/csvquery sales.csv top product 5
~/bin/csvquery sales.csv grep product iPhone
```

---

## 核心命令

| 命令 | 用途 |
|------|------|
| `sed 's/old/new/g'` | 全局替换 |
| `sed '/^#/d'` | 删除匹配行 |
| `awk -F',' '{print $2}'` | 按逗号切，取第2列 |
| `awk 'NR>1 {sum+=$4} END {print sum}'` | 累加+输出 |
| `awk '{count[$x]++} END {for...}'` | 分组计数 |
| `head -1 \| tr ',' '\n' \| nl` | 显示列名和列号 |

---

## 挑战题

1. 给 `csvquery` 加 `filter`：`csvquery sales.csv filter "total > 500000"`
2. 加 `group`：`csvquery sales.csv group region sum total`
3. 把输出变成 Markdown 表格格式
4. 支持 `--delimiter $'\t'` 处理 TSV 文件

---

## 小结

`csvquery sales.csv grep product iPhone` — 一行命令代替打开 Excel、筛选、数数。`awk` 是你的数据瑞士军刀。
