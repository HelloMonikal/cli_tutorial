```
# 📋 CLI 速查表

## 导航

| 命令 | 作用 | 常用例子 |
|------|------|----------|
| `pwd` | 当前目录 | `pwd` |
| `cd` | 切换目录 | `cd ~`, `cd ..`, `cd -` |
| `ls` | 列出文件 | `ls -la`, `ls -lh`, `ls -lt` |
| `tree` | 目录树 | `tree -L 2` |

## 文件操作

| 命令 | 作用 | 常用例子 |
|------|------|----------|
| `mkdir` | 创建目录 | `mkdir -p a/b/c` |
| `touch` | 创建/更新时间戳 | `touch file.txt` |
| `cp` | 复制 | `cp -r src/ dst/` |
| `mv` | 移动/重命名 | `mv old new` |
| `rm` | 删除 | `rm -rf dir/` ⚠️ |
| `cat` | 查看文件 | `cat file.txt` |
| `less` | 分页查看 | `less large.log` |
| `head` | 前 N 行 | `head -20 file.txt` |
| `tail` | 后 N 行 | `tail -f app.log` |
| `ln` | 链接 | `ln -s target link` |
| `file` | 文件类型 | `file mystery.bin` |

## 文本处理

| 命令 | 作用 | 常用例子 |
|------|------|----------|
| `grep` | 搜索文本 | `grep -rn "error" .`, `grep -v "debug"` |
| `sed` | 流编辑器 | `sed 's/old/new/g' file` |
| `awk` | 列处理 | `awk '{print $1,$3}' file` |
| `cut` | 按分隔符切列 | `cut -d',' -f1,3 data.csv` |
| `sort` | 排序 | `sort -n -k2 file` |
| `uniq` | 去重 | `sort file | uniq -c | sort -rn` |
| `wc` | 计数 | `wc -l file` |
| `tr` | 字符转换 | `tr '[:lower:]' '[:upper:]'` |

## 管道与重定向

| 符号 | 作用 |
|------|------|
| `|` | 管道：前一个命令的输出交给后一个 |
| `>` | 重定向输出（覆盖） |
| `>>` | 重定向输出（追加） |
| `<` | 重定向输入 |
| `2>` | 错误输出重定向 |
| `2>&1` | 错误合并到标准输出 |
| `/dev/null` | 黑洞，丢弃输出 |

## 权限与进程

| 命令 | 作用 |
|------|------|
| `chmod +x script` | 加执行权限 |
| `chmod 755 dir` | 数字模式设权限 |
| `ps aux` | 所有进程 |
| `top` / `htop` | 实时进程监控 |
| `kill -9 PID` | 强杀进程 |
| `jobs` | 后台任务列表 |
| `fg` / `bg` | 前后台切换 |
| `Ctrl+Z` | 挂起当前任务 |
| `&` | 命令末尾加 & 后台运行 |

## Shell 脚本

```sh
# 变量
NAME="world"
echo "Hello $NAME"

# 条件
if [ -f "$FILE" ]; then
  echo "存在"
fi

# 循环
for f in *.txt; do
  echo "处理 $f"
done

# 函数
greet() {
  echo "Hello, $1"
}
greet "Codex"
```

## 查找

```sh
# 按名称找
find . -name "*.log"

# 按大小找 (>10MB)
find . -size +10M

# 按时间找 (最近1天修改)
find . -mtime -1

# 找到后执行
find . -name "*.tmp" -delete
find . -name "*.jpg" -exec mv {} images/ \;

# xargs 批量处理
find . -name "*.txt" | xargs wc -l
```

## 网络

| 命令 | 作用 |
|------|------|
| `curl -O URL` | 下载文件 |
| `curl -s URL | jq` | 请求 JSON API |
| `ssh user@host` | 远程登录 |
| `scp file user@host:/path` | 远程拷贝 |
| `lsof -i :3000` | 查看谁在用 3000 端口 |
| `nc -zv host port` | 端口连通测试 |
| `ping -c 3 host` | 网络延迟 |

## 快捷键 (macOS Terminal)

| 快捷键 | 作用 |
|--------|------|
| `Ctrl+A` | 跳到行首 |
| `Ctrl+E` | 跳到行尾 |
| `Ctrl+U` | 删除到行首 |
| `Ctrl+K` | 删除到行尾 |
| `Ctrl+W` | 删除前一个词 |
| `Ctrl+R` | 搜索历史命令 |
| `!!` | 重复上一条命令 |
| `!$` | 上一条命令的最后一个参数 |
```
