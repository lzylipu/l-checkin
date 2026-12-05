# 🐧 L-Checkin — L Site Auto Check-in

**🔐 Cookie Login · 📖 Topic Browsing · ❤️ Auto Like · 📬 Multi-channel Notify · ⏰ Fully Automated**

**English | [简体中文](./README.md)**

> 🐧 Automated daily check-in for the L Site (LINUX DO forum): random topic browsing with scroll-reading timing reports, auto liking, Connect info fetching, and multi-channel push notifications. Runs on GitHub Actions or a Qinglong panel — set it and forget it.

---

## 📖 Overview

A pure-script check-in tool: log in with a browser Cookie, scroll through random topics while reporting reading time to `/topics/timings`, like the posts you land on, then push the result to whichever notification channel you configured. There is no account system and the Cookie is never sent anywhere but the site itself.

Two runtimes are supported: **GitHub Actions** (no server needed — keep the Cookie in a repo secret) and a **Qinglong panel** (self-hosted scheduler).

---

## ✨ Features

- 🔐 **Cookie-based login** — no password simulation, just paste your browser Cookie
- 📖 **Real reading behaviour** — scroll-to-load candidates (50 by default), browse 20 and report reading time
- ❤️ **Auto like** — likes the topics visited in the current run
- 🌐 **Connect info** — fetches trust level and account stats, included in the notification
- 📬 **Multi-channel notifications** — Telegram / Gotify / ServerChan³ / wxpush, any combination
- ⏰ **Two runtimes** — GitHub Actions every 5 hours, or your own Qinglong cron
- 🔄 **Upstream sync** — `sync.yml` merges upstream changes every Monday; `immortality.yml` keeps the scheduled workflow alive

---

## 🔧 Environment Variables

| Variable | Description | Required | Default |
|----------|-------------|:--------:|---------|
| `LINUXDO_COOKIES` | L Site browser Cookie string | ✅ | — |
| `TOPIC_LIMIT` | Max topics to discover (scroll loading) | ❌ | `50` |
| `BROWSE_COUNT` | Number of topics to browse per run | ❌ | `20` |
| `BROWSE_ENABLED` | Enable topic browsing | ❌ | `true` |
| `GOTIFY_URL` + `GOTIFY_TOKEN` | Gotify notifications | ❌ | — |
| `SC3_PUSH_KEY` | ServerChan³ notifications | ❌ | — |
| `WXPUSH_URL` + `WXPUSH_TOKEN` | wxpush notifications | ❌ | — |
| `TELEGRAM_BOT_TOKEN` + `TELEGRAM_CHAT_ID` | Telegram notifications | ❌ | — |

> 🍪 **Cookie extraction**: log in via browser → F12 → Application → Cookies → copy all.
> The Cookie is a credential. Keep it in a repo secret or local env var — never in a file that gets committed.

---

## 🚀 Usage

### GitHub Actions (recommended, no server)

1. 🍴 Fork this repo
2. ⚙️ Settings → Secrets and variables → Actions → add `LINUXDO_COOKIES`
3. 🤖 Run the workflow once manually from the Actions tab; once it succeeds, let the schedule take over

### Qinglong Panel

1. 📦 Python3 dependencies:
   ```bash
   pip install DrissionPage==4.1.0.18 wcwidth==0.2.13 tabulate==0.9.0 loguru==0.7.2 curl-cffi beautifulsoup4
   ```
2. 🐧 System dependency: `chromium` (the script drives a real browser engine to browse and time reports)
3. 🔑 Environment variable: `LINUXDO_COOKIES` (required), the rest optional
4. 🐳 Docker-based Qinglong must use the `whyour/qinglong:debian` image — the `alpine` image cannot install Chromium

### ⏰ Schedule

| Task | Cron | Description |
|------|------|-------------|
| 🐧 L Site Check-in | `5 */5 * * *` | Every 5 hours at :05 |

---

## 📁 File Structure

```text
l-checkin/
├── main.py                  # 🐧 Main script: login, browse, like, timing reports
├── notify.py                # 📬 Notification module: Telegram / Gotify / ServerChan³ / wxpush
├── requirements.txt         # 📦 Python dependencies
├── .github/workflows/
│   ├── daily-check-in.yml   # ⏰ Scheduled check-in (cron 5 */5 * * *)
│   ├── sync.yml             # 🔄 Weekly upstream sync (cron 0 0 * * 1)
│   └── immortality.yml      # 💓 Monthly keep-alive so GitHub keeps the schedule enabled
├── README.md                # Chinese docs
└── README_EN.md             # This file
```

---

## 🔧 Troubleshooting

| Symptom | Cause and fix |
|---|---|
| Login fails / exits immediately | Cookie expired or malformed; copy the whole Cookie string again from the browser, trailing semicolon included |
| Zero topics browsed | `BROWSE_ENABLED` set to `false`, or `TOPIC_LIMIT` too small to produce candidates |
| Qinglong cannot find a browser | Not the `debian` image, or `chromium` missing on the system |
| Action succeeds but no notification arrives | Only half of a channel is configured (e.g. `GOTIFY_URL` without `GOTIFY_TOKEN`) |
| Likes not registered | Daily like quota exhausted, or the topic has reactions disabled — expected behaviour |

---

## 📄 License

[MIT](./LICENSE) License
