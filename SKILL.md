---
name: pushplus
description: "PushPlus 消息推送服务——支持微信/企业微信/钉钉/飞书/邮件/短信/语音/App等多渠道推送。cron 任务结果投递、实验完成通知、服务器告警的轻量解决方案。"
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  pushplus:
    homepage: https://www.pushplus.plus
    doc: https://www.pushplus.plus/doc/
    api_doc: https://www.pushplus.plus/doc/guide/api.html
    channels: [wechat, webhook, cp, mail, sms, voice, extension, app, clawbot]
    templates: [html, txt, json, markdown]
---

# PushPlus 消息推送

PushPlus（推送加）是一个聚合了微信、企业微信、钉钉、飞书、邮件、短信、语音、App 等多渠道的消息推送平台。只需调用简单 API 即可完成推送。

**官网**: https://www.pushplus.plus
**文档**: https://www.pushplus.plus/doc/
**在线调试**: https://api.pushplus.plus/

## 快速开始

1. 访问 https://www.pushplus.plus 注册并登录
2. 在「个人中心」→「消息token」获取你的 token
3. 关注「pushplus 推送加」微信公众号（微信渠道必需）

## 核心 API

### 1. 发送消息接口

```
POST/GET http://www.pushplus.plus/send
Content-Type: application/json
```

**必填参数：**
| 参数 | 说明 |
|------|------|
| token | 用户 token 或消息 token |
| content | 消息内容 |

**可选参数：**
| 参数 | 默认值 | 说明 |
|------|--------|------|
| title | 无 | 消息标题 |
| topic | 无 | 群组编码，不填仅发给自己 |
| template | html | 发送模板 |
| channel | wechat | 发送渠道 |
| option | 无 | 渠道配置参数（cp/webhook/mail 必填渠道编码） |
| callbackUrl | 无 | 发送结果回调地址 |
| timestamp | 无 | 毫秒时间戳，用于防重复发送 |
| to | 无 | 好友令牌（微信公众号/企业微信） |

**响应（code=200 表示服务端收到请求，异步处理）：**
```json
{"code": 200, "msg": "请求成功", "data": "消息流水号"}
```

### 2. 多渠道发送接口

```
POST http://www.pushplus.plus/batchSend
```

通过一个请求同时发送多个渠道。channel 和 option 用逗号分隔，一一对应。

## 渠道（channel）枚举

| 渠道 | 免费 | 说明 |
|------|------|------|
| wechat | ✓ | 微信公众号（默认） |
| webhook | ✓ | 第三方 webhook（企业微信/钉钉/飞书/bark/Gotify 等） |
| cp | ✓ | 企业微信应用 |
| mail | ✓ | 邮箱 |
| sms | 收费 | 短信（10积分/条 ≈ 0.1元） |
| voice | 收费 | 语音（30积分/条 ≈ 0.3元） |
| extension | ✓ | 浏览器插件/桌面程序 |
| app | ✓ | App（安卓/鸿蒙/iOS） |
| clawbot | ✓ | 微信 ClawBot |

## 模板（template）枚举

| 模板 | 说明 |
|------|------|
| html | 默认，支持 HTML 文本 |
| txt | 纯文本，不转义 HTML |
| json | JSON 格式展示 |
| markdown | Markdown 格式展示 |

## curl 调用示例

**微信公众号（最简）：**
```bash
curl -X POST "http://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{
    "token": "你的PUSHPLUS_TOKEN",
    "title": "实验完成",
    "content": "训练已跑完，最终 loss: 0.0234"
  }'
```

**Markdown 模板（推荐）：**
```bash
curl -X POST "http://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{
    "token": "你的PUSHPLUS_TOKEN",
    "title": "训练日报",
    "content": "## 今日训练\n- Epoch: 100/100\n- Loss: 0.0234\n- 状态: ✅ 完成",
    "template": "markdown"
  }'
```

**企业微信应用（cp 渠道）：**
```bash
curl -X POST "http://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{
    "token": "你的PUSHPLUS_TOKEN",
    "title": "服务器告警",
    "content": "GPU 温度超过 80°C",
    "channel": "cp",
    "option": "你的企业微信编码"
  }'
```

## Python 调用示例

```python
import requests
import os

def pushplus_send(token: str, title: str, content: str,
                  template: str = "html", channel: str = "wechat",
                  option: str = None) -> dict:
    """发送 PushPlus 消息"""
    url = "http://www.pushplus.plus/send"
    payload = {
        "token": token,
        "title": title,
        "content": content,
        "template": template,
        "channel": channel,
    }
    if option:
        payload["option"] = option

    resp = requests.post(url, json=payload, timeout=10)
    return resp.json()

# 使用（token 从文件读取，文件权限设为 600）
token = open("/path/to/your/pushplus_key.txt").read().strip()
result = pushplus_send(
    token=token,
    title="实验完成",
    content="Baseline 已跑通，结果保存在 results/baseline/",
    template="markdown"
)
print(result)
```

## 常见问题

**收不到消息？**
1. 确认 token 正确
2. 微信公众号渠道需关注"pushplus 推送加"公众号
3. 检查是否触发频率限制（免费用户每分钟 3 条）
4. 参考：https://www.pushplus.plus/doc/help/message

**账号被封？**
参考：https://www.pushplus.plus/doc/help/lockdown

**请求限制？**
参考：https://www.pushplus.plus/doc/help/limit

## 发布到 SkillsMP / ClawHub

Hermes Agent 的 skills 可以发布到公开市场，供其他 agent 使用。

| 平台 | CLI 命令 | 说明 |
|------|---------|------|
| ClawHub | `hermes skills publish PATH --to clawhub` | 官方市场，scan+手动提交 |
| GitHub | `hermes skills publish PATH --to github --repo user/repo` | SkillsMP 从 GitHub 自动索引 |

**发布流程（SkillsMP）：**
1. `hermes skills publish ~/.hermes/skills/infrastructure/pushplus --to github --repo 你的用户名/pushplus-skill`
2. 在 GitHub 仓库添加 SKILL.md（pushplus skill 已完整）
3. SkillsMP 会定期从 GitHub 爬取，自动出现在 https://skillsmp.com 搜索结果中

## 与 Hermes Cron 集成

在 cron job 的 prompt 里直接调 PushPlus API，实验/cron 完成后推送微信通知：

```bash
# cron job prompt 示例
# 实验完成后执行：
PUSHPLUS_KEY=$(cat /path/to/your/pushplus_key.txt)
curl -X POST "http://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d "{
    \"token\": \"\$PUSHPLUS_KEY\",
    \"title\": \"Cron 任务完成\",
    \"content\": \"每日任务已跑完，请查看结果\",
    \"template\": \"markdown\"
  }"
```

环境变量需在 cron 环境的 `.env` 或 shell profile 中配置。

## 参考资料

- `references/api.md` — PushPlus API v1.14 精简参考（渠道枚举、模板、回调 payload、响应格式）
