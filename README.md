# 🐧 L站签到 / L Site Check-in

**🔐 Cookie 登录 · 📖 随机浏览 · ❤️ 自动点赞 · 📬 多渠道通知 · ⏰ 全自动定时**

**简体中文 | [English](./README_EN.md)**

> 自动登录 L站，随机浏览帖子 + 点赞，实现每日签到与活跃度提升。

---

## 📖 简介

一个纯脚本化的签到工具：用浏览器 Cookie 登录，滚动浏览随机帖子并上报阅读时长（`/topics/timings`），对看到的帖子点赞，最后把结果推送到你配置的通知渠道。没有任何账号体系，也不上传 Cookie 到第三方。

支持两条运行路径：**GitHub Actions**（无需服务器，用仓库 Secret 保存 Cookie）和 **青龙面板**（自建定时）。

---

## ✨ 特性

- 🔐 **Cookie 自动登录** — 直接用浏览器 Cookie，不模拟账号密码登录
- 📖 **随机浏览** — 滚动加载候选帖（默认上限 50 个），从中浏览 20 个并上报阅读时长
- ❤️ **自动点赞** — 对本次浏览到的帖子点赞
- 🌐 **账户信息** — 拉取 Connect 信息（信任等级等）随通知一起发出
- 📬 **多渠道通知** — Telegram / Gotify / Server酱³ / wxpush，可同时配多个
- ⏰ **双运行路径** — GitHub Actions 每 5 小时跑一次；青龙面板按自定义 cron
- 🔄 **自动同步上游** — `sync.yml` 每周一 00:00 把上游改动合并回来；`immortality.yml` 每月跑一次，避免仓库长期无活动被 GitHub 停掉定时任务

---

## 🔧 环境变量

| 变量 | 说明 | 必填 | 默认 |
|------|------|:----:|------|
| `LINUXDO_COOKIES` | L站浏览器 Cookie 字符串 | ✅ | — |
| `TOPIC_LIMIT` | 发现帖子上限（滚动加载） | ❌ | `50` |
| `BROWSE_COUNT` | 每次浏览帖子数量 | ❌ | `20` |
| `BROWSE_ENABLED` | 是否浏览帖子 | ❌ | `true` |
| `GOTIFY_URL` + `GOTIFY_TOKEN` | Gotify 通知 | ❌ | — |
| `SC3_PUSH_KEY` | Server酱³ 通知 | ❌ | — |
| `WXPUSH_URL` + `WXPUSH_TOKEN` | wxpush 通知 | ❌ | — |
| `TELEGRAM_BOT_TOKEN` + `TELEGRAM_CHAT_ID` | Telegram 通知 | ❌ | — |

> 🍪 Cookie 获取：浏览器登录 L站 → F12 → Application → Cookies → 全选复制。
> Cookie 等同于账号凭据，只放进仓库 Secret 或本地环境变量，不要写进任何文件。

---

## 🚀 使用

### GitHub Actions（推荐，免服务器）

1. 🍴 Fork 本项目
2. ⚙️ Settings → Secrets and variables → Actions → 新建 `LINUXDO_COOKIES`
3. 🤖 到 Actions 页手动 `Run workflow` 跑一次，确认成功后再交给定时

### 青龙面板

1. 📦 Python3 依赖：
   ```bash
   pip install DrissionPage==4.1.0.18 wcwidth==0.2.13 tabulate==0.9.0 loguru==0.7.2 curl-cffi beautifulsoup4
   ```
2. 🐧 系统依赖：`chromium`（脚本用浏览器内核完成浏览与计时）
3. 🔑 环境变量：`LINUXDO_COOKIES`（必填），其余按需
4. 🐳 Docker 版青龙必须用 `whyour/qinglong:debian` 镜像，`alpine` 版装不上 Chromium

### ⏰ 定时规则

| 任务 | Cron | 说明 |
|------|------|------|
| 🐧 L站签到 | `5 */5 * * *` | 每 5 小时的第 5 分钟 |

---

## 📁 项目结构

```text
l-checkin/
├── main.py                  # 🐧 签到主脚本：登录、浏览、点赞、上报
├── notify.py                # 📬 通知模块：Telegram / Gotify / Server酱³ / wxpush
├── requirements.txt         # 📦 Python 依赖
├── .github/workflows/
│   ├── daily-check-in.yml   # ⏰ 定时签到（cron 5 */5 * * *）
│   ├── sync.yml             # 🔄 每周一自动同步上游（cron 0 0 * * 1）
│   └── immortality.yml      # 💓 每月给仓库制造活动，防止定时任务被 GitHub 停掉
├── README.md                # 本文件
└── README_EN.md             # 英文说明
```

---

## 🔧 故障排查

| 现象 | 原因与处理 |
|---|---|
| 登录失败 / 立刻退出 | Cookie 过期或格式不对；重新从浏览器复制整串 Cookie，注意别漏掉结尾分号 |
| 浏览数为 0 | `BROWSE_ENABLED` 被设成 `false`，或 `TOPIC_LIMIT` 太小导致没有候选帖 |
| 青龙里报找不到浏览器 | 镜像不是 `debian` 版，或系统缺 `chromium` |
| Actions 成功但没收到通知 | 对应渠道的变量只填了一半（如只填 `GOTIFY_URL` 没填 `GOTIFY_TOKEN`） |
| 点赞失败 | 当日点赞额度用完，或该帖已关闭点赞，属正常情况 |

---

## 📄 许可证

MIT License，见 [LICENSE](./LICENSE)。
