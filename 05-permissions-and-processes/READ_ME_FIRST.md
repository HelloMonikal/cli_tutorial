# 第 05-06 课：造一个项目脚手架 `scaffold`

## 场景

每次开新项目都要手动建目录、写配置文件、初始化 git。烦。

**本课目标：写 `scaffold <项目名>`，一键生成标准项目骨架。**

---

## Part 1：理解权限（chmod）

你写的脚本要能执行，需要 `chmod +x`：

```sh
# 权限三组：user / group / others
# -rwxr-xr-x = 755 = u:rwx g:rx o:rx
chmod +x script.sh        # 加执行权限
chmod 755 script.sh       # 数字模式：rwxr-xr-x
```

---

## Part 2：Shell 脚本能力

### 变量

```sh
NAME="myproject"
echo "Creating $NAME..."
```

### 条件判断

```sh
if [ -d "$NAME" ]; then
    echo "目录 $NAME 已存在！"
    exit 1
fi
```

### 函数

```sh
create_readme() {
    cat > README.md << EOF
# $NAME
Created by scaffold on $(date)
EOF
}
```

---

## Part 3：`scaffold` 完整脚本

```sh
cat > ~/bin/scaffold << 'SCRIPT'
#!/bin/bash
set -euo pipefail

NAME="${1:-}"
TYPE="${2:-web}"   # web / cli / empty

if [ -z "$NAME" ]; then
    echo "用法: scaffold <项目名> [web|cli|empty]"
    exit 1
fi

if [ -d "$NAME" ]; then
    echo "❌ $NAME 已存在"
    exit 1
fi

echo "🛠️  正在创建 $NAME ($TYPE)..."

mkdir -p "$NAME"/{src,tests,docs,scripts}
cd "$NAME"

# 通用文件
cat > README.md << MDEOF
# $NAME
> Created by scaffold on $(date +%Y-%m-%d)
MDEOF

cat > .gitignore << GITIGNORE
node_modules/
__pycache__/
*.pyc
.env
.DS_Store
dist/
build/
GITIGNORE

# 按类型生成
case "$TYPE" in
    web)
        mkdir -p src/{components,pages,styles,utils}
        cat > src/main.js << 'JSEOF'
// Entry point
console.log("Hello from $NAME");
JSEOF
        cat > package.json << PKGEOF
{
  "name": "$NAME",
  "version": "1.0.0",
  "private": true
}
PKGEOF
        echo "📦 Web 项目骨架已生成"
        ;;
    cli)
        cat > src/main.sh << SHEOF
#!/bin/bash
set -euo pipefail
echo "$NAME v1.0.0"
SHEOF
        chmod +x src/main.sh
        echo "🔧 CLI 项目骨架已生成"
        ;;
    *)
        echo "📁 空白项目骨架已生成"
        ;;
esac

git init -q
echo "✅ $NAME 创建完成！"
ls -la
SCRIPT

chmod +x ~/bin/scaffold
```

### 测试

```sh
cd /tmp
~/bin/scaffold my-web-app web
~/bin/scaffold my-cli-tool cli
~/bin/scaffold random-idea
```

---

## 核心命令

| 命令 | 用途 |
|------|------|
| `chmod +x` / `chmod 755` | 加执行权限 |
| `if [ -d "$DIR" ]` | 判断目录是否存在 |
| `case $X in ... esac` | 多分支选择 |
| `for f in *.txt` | 循环 |
| `$(date +%Y-%m-%d)` | 命令替换 |
| `cat > file << 'EOF'` | here-document 写文件 |

---

## 挑战题

1. 给 `scaffold` 加上 `--git` 自动 git init + 首次提交
2. 加 `--template ~/my-template/` 从自定义模板目录生成
3. 在 `~/bin/scaffold` 里加上 `--list` 列出所有模板类型
4. 用 `trap` 让 scaffold 按 Ctrl+C 时清理已创建的文件

---

## 小结

`scaffold my-app web` — 三秒建好一个标准项目。`~/bin/` 现在有三件工具了。
