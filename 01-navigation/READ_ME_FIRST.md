# 第 01-02 课：造一个文件整理工具 `organize`

## 场景

你的下载文件夹灾难现场——26 个文件混在一起：图片、文档、代码、音频、临时文件。每次找东西要翻半天。

**本课目标：写一个 `organize` 脚本，一键把它们分门别类。**

---

## Part 1：探索灾难现场（学导航）

```sh
cd 01-navigation/workspace/messy_downloads/
```

### 看看你在面对什么

```sh
pwd                    # 确认位置
ls -la                 # 全部列出，注意那个 .DS_Store
ls -lh                 # 人类可读格式
ls *.jpg               # 只看 jpg 图片
ls *.pdf               # 只看 PDF
ls 头像*               # 通配符匹配：所有"头像"开头的
```

### 理解路径

```
绝对路径：/Users/hellomonikal/Documents/cli_tutorial_real/01-navigation/workspace/messy_downloads
相对路径：./messy_downloads（从 workspace 看）
Home 快捷：~/Documents/cli_tutorial_real/...
```

### 分类盘点——看看每种类型有多少

```sh
ls *.pdf | wc -l       # PDF 有几个？
ls *.jpg *.png | wc -l # 图片有几个？
ls *.docx *.xlsx | wc -l # Office 文档有几个？
ls *.mp3 | wc -l       # 音频有几个？
```

---

## Part 2：动手整理（学文件操作）

```sh
cd 01-navigation/workspace/
```

### 创建分类目录

```sh
mkdir -p organized/{文档,图片,音频,代码,其他}
# mkdir -p 的好处：父目录不存在也自动建
```

### 移动文件

```sh
# 把 PDF 和 Office 文档挪到 文档/
mv messy_downloads/*.pdf organized/文档/
mv messy_downloads/*.docx organized/文档/
mv messy_downloads/*.xlsx organized/文档/

# 图片挪到 图片/
mv messy_downloads/*.jpg organized/图片/
mv messy_downloads/*.png organized/图片/
mv messy_downloads/*.svg organized/图片/

# 音频挪到 音频/
mv messy_downloads/*.mp3 organized/音频/

# 代码文件挪到 代码/
mv messy_downloads/*.py organized/代码/
mv messy_downloads/*.ts organized/代码/
```

### 检查结果

```sh
ls -R organized/
ls messy_downloads/    # 剩下的就是"其他"
mv messy_downloads/* organized/其他/ 2>/dev/null
```

---

## Part 3：写成脚本（工具化）

手动敲了这么多行，下次再乱怎么办？把它写成一个可复用的脚本：

```sh
cat > ~/bin/organize << 'SCRIPT'
#!/bin/bash
# organize — 按文件类型自动整理目录
# 用法: organize [目录路径]

TARGET="${1:-.}"   # 默认当前目录

cd "$TARGET" || exit 1

mkdir -p 文档 图片 音频 代码 其他

mv *.pdf *.docx *.xlsx *.txt *.md 文档/ 2>/dev/null
mv *.jpg *.jpeg *.png *.gif *.svg *.ico 图片/ 2>/dev/null
mv *.mp3 *.mp4 *.wav *.flac *.aac 音频/ 2>/dev/null
mv *.py *.js *.ts *.go *.java *.sh *.html *.css 代码/ 2>/dev/null

# 剩下的零散文件扔其他
for f in *; do
    [ -f "$f" ] && mv "$f" 其他/ 2>/dev/null
done

echo "整理完成！"
ls -R 文档 图片 音频 代码 其他 2>/dev/null
SCRIPT

chmod +x ~/bin/organize
```

### 测试你的工具

```sh
# 先恢复混乱状态
cd ~/Documents/cli_tutorial_real/01-navigation/workspace/
rm -rf organized messy_downloads_backup
cp -r messy_downloads messy_downloads_backup   # 备份

# 在 messy_downloads 里执行 organize
cd messy_downloads_backup
~/bin/organize .
```

---

## 核心命令速查

| 命令 | 用途 | 本课用在哪 |
|------|------|-----------|
| `ls -la` / `ls *.pdf` | 列出文件 | 盘点文件类型 |
| `cd` / `pwd` / `cd ..` | 导航 | 在目录间穿梭 |
| `mkdir -p` | 递归创建目录 | 建分类文件夹 |
| `mv *.pdf 文档/` | 移动文件 | 归类 |
| `cp -r` | 递归复制 | 备份 |
| `touch` | 创建空文件 | — |
| `rm` / `rm -rf` | 删除 | 清理（慎用） |
| `cat > file << 'EOF'` | 写脚本 | 创建工具 |

---

## 挑战题

1. 给 `organize` 加上 `--dry-run` 模式：不真正移动，只打印"会移动 xxx → 文档/"
   （提示：用 `if` 判断 `$2` 是不是 `--dry-run`）
2. `mv *.txt` 匹配不到文件时会报错。怎么让它静默？（提示：`2>/dev/null`）
3. 你的 `~/Downloads` 现在乱吗？试试在里面跑 `~/bin/organize`
4. 改进脚本：自动处理文件名中的空格（提示：用 `find ... -print0 | xargs -0`）

---

## 小结

你刚刚用一个脚本替代了 20 次手动操作。这就是工具思维——**把重复劳动变成一行命令**。

`~/bin/organize` 现在是一个真正的工具。以后每次下载文件夹乱了，`organize ~/Downloads` 一秒搞定。
