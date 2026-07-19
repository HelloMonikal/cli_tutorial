# 第 09 课：造一个网站监控工具 `checkup`

## 场景

你负责三个服务：前端、API、管理后台。时不时某个挂了没人知道。

**本课目标：写 `checkup`，批量检查网站状态，挂了的立刻标红。**

---

## 核心武器：curl

```sh
curl -s -o /dev/null -w "%{http_code}" https://example.com
# -s 静默  -o /dev/null 丢弃内容  -w 输出 HTTP 状态码

curl -s -o /dev/null -w "%{http_code} %{time_total}s\n" https://example.com
# 同时输出耗时
```

---

## `checkup` 工具

```sh
cat > ~/bin/checkup << 'SCRIPT'
#!/bin/bash
# checkup — 网站状态检查
# 用法: checkup <urls文件>  或  checkup --url https://example.com

set -euo pipefail

check_url() {
    local url="$1"
    local result
    result=$(curl -s -o /dev/null -w "%{http_code} %{time_total}" --max-time 10 "$url" 2>/dev/null)
    local code="${result%% *}"
    local time="${result##* }"

    if [ -z "$code" ]; then
        printf "❌ %-50s 无法连接\n" "$url"
    elif [ "$code" -ge 200 ] && [ "$code" -lt 400 ]; then
        printf "✅ %-50s %s (%.2fs)\n" "$url" "$code" "$time"
    elif [ "$code" -ge 400 ] && [ "$code" -lt 500 ]; then
        printf "⚠️  %-50s %s (%.2fs)\n" "$url" "$code" "$time"
    else
        printf "🚨 %-50s %s (%.2fs)\n" "$url" "$code" "$time"
    fi
}

if [ "${1:-}" = "--url" ]; then
    check_url "$2"
elif [ -f "${1:-}" ]; then
    echo "🔍 检查 $(wc -l < "$1" | tr -d ' ') 个站点..."
    echo ""
    while read -r url; do
        [ -z "$url" ] && continue
        check_url "$url"
    done < "$1"
else
    echo "用法:"
    echo "  checkup --url https://example.com"
    echo "  checkup sites.txt          (每行一个 URL)"
fi
SCRIPT

chmod +x ~/bin/checkup
```

### 试跑

```sh
# 单站点
~/bin/checkup --url https://httpbin.org/status/200
~/bin/checkup --url https://httpbin.org/status/404

# 批量
cat > /tmp/sites.txt << EOF
https://httpbin.org/status/200
https://httpbin.org/status/404
https://httpbin.org/status/500
https://httpbin.org/delay/3
EOF

~/bin/checkup /tmp/sites.txt
```

---

## 其他网络命令

| 命令 | 用途 |
|------|------|
| `curl -I URL` | 只看响应头 |
| `curl -X POST -d '{}' URL` | 发 POST |
| `ping -c 3 host` | 延迟测试 |
| `nc -zv host 443` | 端口是否通 |
| `lsof -i :3000` | 谁在用 3000 端口 |
| `ssh user@host "uptime"` | 远程执行命令 |
| `scp file user@host:/path` | 安全拷贝 |

---

## 挑战题

1. 给 `checkup` 加上 `--interval 30` 每 30 秒重复检查
2. 加 `--alert`：任何站点挂了就弹 macOS 通知
   （`osascript -e 'display notification "站点挂了" with title "checkup"'`）
3. 用 `jq` 解析 JSON API 返回的数据
4. 把结果写到 CSV 日志文件：`时间,URL,状态码,耗时`

---

## 小结

`checkup` 是你的运维哨兵。`~/bin/` 六件工具集结，最后一课把它们合成一把瑞士军刀。
