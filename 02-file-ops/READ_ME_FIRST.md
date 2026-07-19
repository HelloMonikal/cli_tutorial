# 第 02 课（续）：`organize` 进阶——批量重命名

## 场景

`organize` 把文件分好了，但你看一眼 `文档/` 目录：
- `important_合同_final_v3_最终版_真的最终.pdf` ← 什么鬼
- `项目计划_v1.docx` `项目计划_v2.docx` ← 有重复

现在给 `organize` 加上**批量重命名**功能。

---

## 动手

```sh
cd 01-navigation/workspace/organized/文档/
ls
```

### 清理文件名——去掉版本号和废话

```sh
# mv 的本质就是重命名
mv "important_合同_final_v3_最终版_真的最终.pdf" "合同.pdf"

# 可以用通配符模式做批量重命名
for f in 项目计划_v*.docx; do
    echo "处理: $f"
done
```

### 升级 organize——加上 clean 子命令

```sh
cat >> ~/bin/organize << 'SCRIPT'

# 用法: organize clean [目录] — 清理文件名
clean_names() {
    local dir="${1:-.}"
    cd "$dir" || return
    # 去掉 _v1 _v2 这种版本号后缀
    for f in *_v[0-9]*; do
        [ -f "$f" ] || continue
        newname=$(echo "$f" | sed 's/_v[0-9]*//')
        mv "$f" "$newname" 2>/dev/null
        echo "重命名: $f → $newname"
    done
}

# 如果第一个参数是 clean
if [ "$1" = "clean" ]; then
    clean_names "${2:-.}"
    exit 0
fi
SCRIPT
```

---

## 核心命令

| 命令 | 用途 |
|------|------|
| `mv old new` | 重命名（和移动是同一个命令） |
| `cp -r src dst` | 递归复制 |
| `cat file1 file2 > merged` | 合并文件 |
| `ln -s target link` | 创建软链接（快捷方式） |
| `file unknown` | 查看文件真实类型 |

---

## 挑战题

1. 给 `organize` 加上 `dedup` 功能：找出同名文件，按大小保留最大的
2. 用 `ln -s` 给 `organize` 在桌面建一个快捷方式
3. 改进 `clean_names`：也去掉 "最终版"、"真的最终"、"final" 这种词

---

## 小结

`organize` 现在有两个能力：`organize <目录>` 分类整理，`organize clean <目录>` 清理文件名。一个工具在成长。
