# 360TG Pro · Quick Start Guide

> **Windows 64-bit Portable Edition** — Zero Python / Node.js setup required. Extract and run.

---

## 1. Quick Launch (3 Steps)

1. **Extract the Full Archive**
   Right-click the `.zip` file → **Extract All** (or use 7-Zip / WinRAR) into a **non-system drive** (e.g., `D:\360TGPro\`).
   > ⚠️ **Never** double-click the `.exe` directly inside the archive preview window, or data will not be saved!
2. **Launch the App**
   Open the extracted folder and double-click **`360TG群发助手.exe`**.
   > 💡 If Windows SmartScreen appears, click **More info → Run anyway**.
3. **Configure Proxies (Recommended)**
   For multi-account stability, add SOCKS5 proxies in **Config** or `config\proxy.txt` (one per line) to avoid sharing a single IP.

---

## 2. Core Workflow

1. Place your `.session` and matching `.json` files into the `accounts\` folder.
2. Click **Import & Login** in the app.
3. The app checks account health automatically and archives abnormal accounts:
   - `accounts_invalid\`: Invalid / kicked / permanently banned (auto-removed on first login)
   - `accounts_frozen\`: Frozen accounts
   - `accounts_restricted\`: Muted / restricted accounts
4. If you have **TData** accounts, use the built-in **Convert** module first (outputs to `convert\`).

---

## 3. Modules Overview

### Account Management
- **Select by Status**: Bulk-select accounts by Normal / Muted / Offline / Frozen / Session Invalid.
- **Remove Selected**: Remove selected accounts from the current workspace list (normal accounts remain in `accounts\` for use in other instances).
- **One-Click Warm-up**: Simulate natural daily activity for new accounts to reduce ban risk.
- **Check Mute (Use with Caution)**: Tests whether accounts are muted by Telegram. *Do not run frequently on healthy accounts.*
- **Unmute Appeal**: Automatically attempts to appeal restrictions for muted accounts.
- **Right-Click Menu**: View joined groups, view active login devices, copy, and paste.
- **Tabs**: Import Accounts, SMS Code Login (Windows / macOS), Profile Editor, Privacy Settings, Account Protection Center.
- **Log Center**: Filter by module/level, search keywords (double-click any row to copy), pause auto-scroll, toggle height (`1/4 screen`), switch `EN`, open `logs\` folder (logs retained for 3 days by default).

### Group Broadcast & Join
- **Broadcast**: Supports Direct Text, Forward, Postbot, Sticker, Voice, and Image attachments. Includes concurrency, group/round delays, active time windows, max groups per round, looping, random English prefix/suffix, mute-pause, leave-muted-groups, and simulated human typing.
- **Join Groups**: Import `.txt` group/folder links. Recommended delay is **≥ 200 seconds** per group per account. Supports FloodWait auto-wait, smart captcha unmute, auto-test message, AI Vision captcha solving, group capacity cleanup (leave partial/all), and exporting group/folder links.

### Bulk DM
- Import target users (`.txt` or paste `@username`, numeric ID, or `+countrycode` phone number).
- Supports text, media attachments, voice ring call alerts (default `5s`), concurrency, per-account send limits, and human simulation delays.

### Group Filter
- Import candidate group links, set concurrency and interval (`2–8s`), enforce basic thresholds (min members, non-muted, image/sticker permissions), and filter out dead/spam groups based on recent messages (`0%` = zero tolerance).
- Qualified groups auto-export to `exports\` and can be sent directly to **Join Groups**.

### Group Hype (Scripted Chat)
- Load or edit multi-role scripts (`Role1|Message content`), one line per message.
- Assigns different roles to selected accounts automatically, with configurable delays (`8–25s`), simulated typing, random reply-threading, and round looping.
- *(Group Clone Hype is currently planned / coming soon.)*

### Group Inviter (Add Members)
- Enter target group links (`https://t.me/...`, `@group`, or `https://t.me/+inviteHash`) and target user list.
- Configure concurrency, invite interval (`60–120s`, use conservatively), per-account invite cap (default `2`), and per-group cap (default `10`).

### Scraping
- **Member Scraper**: Extract active members by last message time or last seen time (works even on groups with hidden member lists by scanning message history). Export to `.txt` or copy directly.
- **Group Scraper**: Search public groups by keywords using Telegram search bots (`jisou`, `soso`, `smss`). Results are deduplicated and fed directly into the **Group Filter** candidate pool.

### Convert (Generate New Client)
- Re-sign accounts into a fresh client template (e.g., `macOS`, `Windows`), optionally update 2FA passwords, kick all other devices & Passkeys, and destroy/backup old sessions (`convert\old_backup\` → `convert\new_sessions\`).

### Config
- Switch UI language (`中文` / `English` / `Русский`).
- Enable **Image Noise** and configure **Simulation Delay** (`5–10s`).
- Configure **AI Vision** (RightAPI key & model) for automatic image captcha solving.
- Import and test **SOCKS5** proxies (`config\proxy.txt`).

---

## 4. Support & Links

- **Official Telegram Channel**: [@tg360x](https://t.me/tg360x)
- **Customer Support**: [@tg360x2](https://t.me/tg360x2)
- **Self-Service Bot**: [@tg360xbot](https://t.me/tg360xbot)
