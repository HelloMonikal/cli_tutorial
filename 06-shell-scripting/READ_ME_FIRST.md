# 第 06 课（续）：`scaffold` 进阶——变量、循环、函数

## 这课聚焦脚本内功

你已经会写脚本了，这课让你真正掌握 shell 脚本的核心能力——然后用它们强化 `scaffold`。

---

## 变量

```sh
NAME="myapp"              # 赋值（等号两边不能有空格！）
echo "$NAME"              # 引用变量（双引号防止分词）
readonly VERSION="1.0"    # 只读变量

echo "脚本名: $0"          # 特殊变量
echo "参数1: $1, 参数2: $2"
echo "全部参数: $@"
echo "参数个数: $#"
echo "退出码: $?"           # 上条命令的返回值，0=成功
```

## 条件判断

```sh
if [ "$1" = "web" ]; then
    echo "创建 Web 项目"
elif [ "$1" = "cli" ]; then
    echo "创建 CLI 项目"
else
    echo "创建空项目"
fi

# 文件测试
[ -f "$FILE" ]  # 是普通文件
[ -d "$DIR" ]   # 是目录
[ -x "$SCRIPT" ] # 可执行
[ -z "$VAR" ]   # 字符串为空
```

## 循环

```sh
# for — 遍历列表
for dir in src tests docs; do
    mkdir -p "$dir"
done

# while — 条件循环
count=0
while [ $count -lt 3 ]; do
    echo "Round $count"
    count=$((count + 1))
done
```

## 函数

```sh
log_info() {
    echo "[INFO] $*"       # $* = 所有参数
}

log_error() {
    echo "[ERROR] $*" >&2  # >&2 = 输出到 stderr
}

log_info "项目创建开始"
log_error "目录已存在"
```

---

## 练习：强化 `scaffold`

把之前 `scaffold` 里的内联代码都改成函数：

```sh
scaffold_web() { ... }
scaffold_cli() { ... }
show_help() { ... }
```

然后在文件末尾根据参数调用：

```sh
case "${1:-}" in
    web) scaffold_web "${2:-}" ;;
    cli) scaffold_cli "${2:-}" ;;
    -h|--help) show_help ;;
    *) show_help ;;
esac
```

---

## 调试技巧

```sh
bash -x ~/bin/scaffold myapp web   # 逐行打印执行过程
set -x      # 脚本内开启调试
set +x      # 关闭
```

---

## 挑战题

1. 给 `scaffold` 的函数加上错误处理：任一命令失败则退出
2. 用 `shift` 处理 `--name myapp --type web` 这种长参数
3. 给 scaffold 的输出加 ANSI 颜色：`\033[32m成功\033[0m`
