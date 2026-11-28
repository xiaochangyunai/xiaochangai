# 小畅 AI

> 一个入口，连接所有大模型。

小畅 AI 是一站式智能助手与模型网关：一个 OpenAI 兼容端点接住所有主流大模型，写作、编程、数据分析、建站，一句话搞定。

## 官方地址

| 用途 | 地址 |
| --- | --- |
| 官网 / 在线使用 | https://xcai.pages.dev |
| TG 官方频道 | https://t.me/XCMQRW |
| TG 官方机器人 | https://t.me/XCMQRW_bot |
| 作者 TG | https://t.me/xclj666 |
| 仓库站点（本站源码） | https://xiaochangyin.github.io/xiaochangai/ |

## 两种用法

**① 直接使用**：打开官网 https://xcai.pages.dev 在网页里聊天，或在 Telegram 里找机器人 @XCMQRW_bot。无需安装、无需配置。

**② 接口与密钥中转**：小畅 AI 同时提供 OpenAI 兼容接口和官方 API 密钥，把模型接进你自己的客户端或产品。

| 参数 | 值 |
| --- | --- |
| base_url | `https://xcai.pages.dev/v1` |
| API 密钥 | `sk-xcm-…`（由管理员开通） |
| 模型名 | `小畅AI`（等同 `xcm-auto`，自动选路） |
| 协议 | OpenAI 兼容，支持 SSE 流式、图片输入、PDF/DOCX/XLSX 解析 |
| 计费 | 按 token 计积分，响应体含 `xcm.cost` 与 `xcm.balance` |

```python
from openai import OpenAI

client = OpenAI(base_url="https://xcai.pages.dev/v1", api_key="sk-xcm-你的密钥")
resp = client.chat.completions.create(
    model="小畅AI",
    messages=[{"role": "user", "content": "你好"}],
)
print(resp.model, resp.choices[0].message.content)
```

想固定某一家厂商就填具体模型 ID，例如 `xcm-deepseek-v4-pro`、`xcm-gpt-4`、`xcm-gemini-3.1-pro`、`xcm-kimi-k3`、`xcm-claude-haiku-4.5`。兼容 NextChat、Cherry Studio、ChatBox、Cursor 等客户端，只改 base_url 与密钥即可迁移。

## 技术说明

纯静态单页站点，零依赖、零外部 CDN，`index.html` 即全部实现（内联 CSS + 原生 JS），可直接部署到任意静态托管（GitHub Pages / Cloudflare Pages / Vercel / Nginx）。

- 已移除浏览器默认的蓝色点击高亮与蓝色聚焦框，交互态统一为品牌紫
- 移动端提供可用的折叠菜单导航
- 支持 `prefers-reduced-motion`，弱动效环境下自动降级
- 不支持 `IntersectionObserver` 的旧浏览器会自动跳过入场动画（不会白屏）

## 目录

```
index.html    页面主体
avatar.png    品牌形象 / 站点头像
```

---

© 2026 小畅 AI · 作者 TG @xclj666
