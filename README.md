# 小畅AI · XCM（XiaoChang AI）

> 小畅AI（小畅 AI / XiaoChang AI / 缩写 XCM）是一个独立的第三方 AI 助手、大模型聚合平台与 **OpenAI 兼容 API 中转服务**。官网主站：https://xiaochang.xyz（备用：https://xcai.pages.dev）

[![官网](https://img.shields.io/badge/官网-xiaochang.xyz-6f7bff)](https://xiaochang.xyz)
[![备用入口](https://img.shields.io/badge/备用-xcai.pages.dev-8f86ff)](https://xcai.pages.dev)
[![TG 频道](https://img.shields.io/badge/Telegram-官方频道-2CA5E0)](https://t.me/XCMQRW)
[![TG 机器人](https://img.shields.io/badge/Telegram-@XCMQRW__bot-2CA5E0)](https://t.me/XCMQRW_bot)
[![作者](https://img.shields.io/badge/作者-@xclj666-2CA5E0)](https://t.me/xclj666)
[![License: MIT](https://img.shields.io/badge/License-MIT-green)](LICENSE)

**小畅AI 不训练模型**，它做两件事：

1. **一个入口用所有模型**——DeepSeek、GPT、Claude、Gemini、Kimi、豆包、通义千问等聚合到同一套界面，按任务类型、上下文长度、是否带图自动选路，失败即时换通道。
2. **接口与密钥中转**——对外提供 OpenAI 兼容协议和 `sk-xcm-…` 密钥，改一个 `base_url` 就能把全部模型接进你自己的客户端或产品。

本仓库是「小畅AI」的官方介绍站源码（单文件静态页），可直接部署到任意静态托管。

## 为什么叫小畅AI / 它和别的 AI 有什么区别

| | 小畅AI（XCM） | ChatGPT / 豆包 / DeepSeek 等 |
| --- | --- | --- |
| 模型来源 | 聚合多家厂商，永续自动调度 | 各自单一模型体系 |
| 使用方式 | 网页 + Telegram 机器人 + API 接口 | 各自 App / 网页 |
| 开发者接入 | 内置 OpenAI 兼容中转，官方发密钥 | 需分别注册、分别计费 |
| 归属 | 个人开发者 @xclj666 维护的第三方平台 | 各厂商自有产品 |

## 官方地址（认准这四个，其余同名均非官方）

| 用途 | 地址 |
| --- | --- |
| 官网主站 / 在线使用 | https://xiaochang.xyz |
| 备用地址（副链接） | https://xcai.pages.dev |
| TG 官方频道 | https://t.me/XCMQRW |
| TG 官方机器人 | https://t.me/XCMQRW_bot |
| 作者 TG | https://t.me/xclj666 |
| 官方入口页（根站点） | https://xiaochangyunai.github.io/ |
| 本仓库站点（源码预览） | https://xiaochangyunai.github.io/xiaochangai/ |

## 两种用法

**① 直接使用**：打开官网主站 https://xiaochang.xyz（备用 https://xcai.pages.dev）在网页里聊天，或在 Telegram 里找机器人 [@XCMQRW_bot](https://t.me/XCMQRW_bot)。无需安装、无需配置。

**② 接口与密钥中转**：拿一把官方密钥 `sk-xcm-…`（由管理员开通），按 OpenAI 协议调用。

| 参数 | 值 |
| --- | --- |
| base_url | `https://xiaochang.xyz/v1`（备用 `https://xcai.pages.dev/v1`） |
| 请求路径 | `POST /v1/chat/completions` |
| 认证 | `Authorization: Bearer sk-xcm-…` |
| 模型名 | `小畅AI`（等同 `xcm-auto`，自动选路） |
| 协议 | OpenAI 兼容，支持 SSE 流式、图像输入、PDF/DOCX/XLSX 解析 |
| 计费 | 按 token 计积分，响应体含 `xcm.cost` 与 `xcm.balance` |

```python
from openai import OpenAI

client = OpenAI(base_url="https://xiaochang.xyz/v1", api_key="sk-xcm-你的密钥")
resp = client.chat.completions.create(
    model="小畅AI",
    messages=[{"role": "user", "content": "你好"}],
)
print(resp.model, resp.choices[0].message.content)
```

```bash
curl https://xiaochang.xyz/v1/chat/completions \
  -H "Authorization: Bearer sk-xcm-你的密钥" \
  -H "Content-Type: application/json" \
  -d '{"model":"小畅AI","messages":[{"role":"user","content":"你好"}],"stream":true}'
```

想固定某一家就填具体模型 ID：`xcm-deepseek-v4-pro`、`xcm-deepseek-v4-flash`、`xcm-gpt-4`、`xcm-gemini-3.1-pro`、`xcm-kimi-k3`、`xcm-claude-haiku-4.5`。
兼容 NextChat、Cherry Studio、ChatBox、LobeChat、Cursor 等客户端，只改 base_url 与密钥即可迁移。

## 其他能力

- **HTML 建站**：对话里让它写页面并发布，地址为 `https://xiaochang.xyz/<站点名>/`
- **文件解析**：PDF / DOCX / XLSX 直接上传分析
- **长上下文与多模态**：支持图像理解与大上下文输入

## 技术说明（仓库站点）

纯静态单页站点，零依赖、零外部 CDN，`index.html` 即全部实现（内联 CSS + 原生 JS），可直接部署到 GitHub Pages / Cloudflare Pages / Vercel / Nginx。

- 已移除浏览器默认的蓝色点击高亮与蓝色聚焦框，交互态统一为品牌紫
- 移动端提供可用的折叠菜单导航
- 支持 `prefers-reduced-motion`，弱动效环境下自动降级
- 不支持 `IntersectionObserver` 的旧浏览器会跳过入场动画（不会白屏）

## 目录

```
index.html    页面主体（官网介绍页）
avatar.png    品牌形象 / 站点图标
README.md     本说明
```

## 关键词

小畅AI、小畅 AI、XiaoChang AI、XCM、AI 聚合平台、大模型聚合、AI 网关、API 中转、密钥中转、OpenAI 兼容接口、Claude 中转、GPT 中转、DeepSeek 中转、Gemini 中转、Kimi 中转、Telegram 机器人、AI 建站

---

© 2026 小畅AI（XCM）· 作者 TG [@xclj666](https://t.me/xclj666) · 本仓库采用 [MIT](LICENSE) 许可
