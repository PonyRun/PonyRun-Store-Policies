# Pony Run · Store Privacy Policies

微软商店应用隐私政策的托管站点（GitHub Pages）。

站点地址：`https://ponyrun.github.io/PonyRun-Store-Policies/`

## 应用与地址

| 应用 | 中文 | English |
| --- | --- | --- |
| FileScoper | `https://ponyrun.github.io/PonyRun-Store-Policies/filescoper/zh.html` | `https://ponyrun.github.io/PonyRun-Store-Policies/filescoper/en.html` |
| Winmate | `https://ponyrun.github.io/PonyRun-Store-Policies/winmate/zh.html` | `https://ponyrun.github.io/PonyRun-Store-Policies/winmate/en.html` |
| PrivPix | `https://ponyrun.github.io/PonyRun-Store-Policies/privpix/zh.html` | `https://ponyrun.github.io/PonyRun-Store-Policies/privpix/en.html` |
| PicoView | `https://ponyrun.github.io/PonyRun-Store-Policies/picoview/zh.html` | `https://ponyrun.github.io/PonyRun-Store-Policies/picoview/en.html` |
| DocViewer | `https://ponyrun.github.io/PonyRun-Store-Policies/docviewer/zh.html` | `https://ponyrun.github.io/PonyRun-Store-Policies/docviewer/en.html` |

首页：`https://ponyrun.github.io/PonyRun-Store-Policies/`（英文：`index_en.html`）

> 历史文档中出现的 `mayesheng.github.io` 已失效（404），对外地址统一使用 `ponyrun.github.io`。

## DocViewer 商店身份（用于 Partner Center 核对）

| 字段 | 取值 |
| --- | --- |
| Package/Identity/Name | `PonyRun.DocViewer` |
| Package/Identity/Publisher | `CN=EFD4F816-C7E0-480F-8C36-8D4AB2BE1EE8` |
| PublisherDisplayName | `PonyRun` |
| Package Family Name (PFN) | `PonyRun.DocViewer_d2k0mq9zy9mvg` |
| Package SID | `S-1-15-2-24898917-1908029297-3491353667-1346320242-512271585-1490550677-1448617941` |
| Store ID | `9NKDPX227GKB` |
| 支持邮箱 | `Pony_Run@126.com` |

## 目录结构

```
index.html            中文首页
index_en.html         英文首页
filescoper/zh.html    应用页面（由 source/*.md 生成）
winmate/zh.html
privpix/zh.html
picoview/zh.html
picoview/en.html
docviewer/zh.html
docviewer/en.html
source/               政策 Markdown 源文件（与各应用 packaging 目录保持一致）
```

## 更新流程

1. 修改各应用 `packaging/privacy.md`（或 `packaging/privacy_policy_*.md`）；
2. 同步复制到本仓库 `source/`；
3. 重新生成 HTML 后提交推送（首页需同步更新“适用应用”行与卡片）；
4. 推送后复测中英两页均返回 200。

## 联系

Pony_Run@126.com
