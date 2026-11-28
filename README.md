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
