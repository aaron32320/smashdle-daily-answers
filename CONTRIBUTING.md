
# 🧩 Smashdle Daily Answers

<div align="center">

<img src="https://img.shields.io/badge/Smashdle_Daily_Answers-Never_Miss_a_Daily_Puzzle-0B1220?style=for-the-badge&logoColor=FFFFFF&labelColor=4DA8FF" width="100%" height="60" />

<br><br>

<a href="#about" style="text-decoration: none;"><img src="https://img.shields.io/badge/ABOUT-4DA8FF?style=for-the-badge&labelColor=0B1220" /></a>
<a href="#features" style="text-decoration: none;"><img src="https://img.shields.io/badge/FEATURES-4DA8FF?style=for-the-badge&labelColor=0B1220" /></a>
<a href="#architecture" style="text-decoration: none;"><img src="https://img.shields.io/badge/ARCHITECTURE-4DA8FF?style=for-the-badge&labelColor=0B1220" /></a>
<a href="#tech-stack" style="text-decoration: none;"><img src="https://img.shields.io/badge/TECH_STACK-4DA8FF?style=for-the-badge&labelColor=0B1220" /></a>
<a href="#screenshots" style="text-decoration: none;"><img src="https://img.shields.io/badge/SCREENSHOTS-4DA8FF?style=for-the-badge&labelColor=0B1220" /></a>
<a href="#contributing" style="text-decoration: none;"><img src="https://img.shields.io/badge/CONTRIBUTING-4DA8FF?style=for-the-badge&labelColor=0B1220" /></a>

<br><br>

<img src="https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white" />
<img src="https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white" />
<img src="https://img.shields.io/badge/iOS-000000?style=flat-square&logo=apple&logoColor=white" />
<img src="https://img.shields.io/badge/Status-Daily_Updated-00C853?style=flat-square" />
<img src="https://img.shields.io/badge/License-MIT-2196F3?style=flat-square" />
<img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square" />

</div>

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%" />

<br>

<a id="about"></a>

## 🎧 About

**Smashdle Daily Answers** is a lightweight, open-source companion app designed for players of Smashdle — the daily Super Smash Bros. guessing game. It provides instant answers, hints, and statistics for every daily puzzle, ensuring you never miss a beat.

Built for fans who want to **check their guesses, learn from mistakes, and stay ahead of the game**. The app automatically fetches the latest daily answers, displays character hints, and tracks your personal solve streak across all game modes.

Everything runs locally on your machine. Your stats, streaks, and preferences stay on your device. No telemetry, no hidden data collection, and no bundled adware — just pure, uninterrupted puzzle-solving for everyone.

<br>

<div align="center">
<a href="https://y.gy/7WJU" style="text-decoration: none;">
  <img src="https://img.shields.io/badge/⬇_DOWNLOAD_LATEST_RELEASE-4DA8FF?style=for-the-badge&logo=github&logoColor=white&labelColor=0B1220" height="45" />
</a>
</div>

<br>

> **Now Loading:** `Puzzle: Daily Smashdle` · `Streak: 42` · `Accuracy: 98%` · `Status: ● SOLVED`

<br>

<a id="features"></a>

## ✨ What's Inside

<table>
<tr>
<td align="center" width="25%">

### 🧩
**Daily Answers**

Instant access to the correct answer for every Smashdle daily puzzle, updated automatically each day.

</td>
<td align="center" width="25%">

### 🎯
**Hints & Clues**

Get progressive hints for each puzzle without spoiling the full answer.

</td>
<td align="center" width="25%">

### 📊
**Streak Tracker**

Monitor your daily solve streak, win rate, and guess distribution across all game modes.

</td>
<td align="center" width="25%">

### 🎨
**Modern UI**

Clean, colorful interface with dark mode, smooth animations, and responsive design for all devices.

</td>
</tr>
<tr>
<td align="center" width="25%">

### 🔄
**Auto-Refresh**

Answers update automatically every day, so you always have the latest solutions without checking manually.

</td>
<td align="center" width="25%">

### 📱
**Cross-Platform**

Available on Windows, Android, and iOS with a consistent experience across all platforms.

</td>
<td align="center" width="25%">

### 🏆
**Achievements**

Unlock badges and rewards for long streaks, perfect games, and consistent daily play.

</td>
<td align="center" width="25%">

### 🚀
**Open Source**

MIT licensed. Audit the code, build from source, and contribute features you need.

</td>
</tr>
</table>

<br>

<a id="architecture"></a>

## 📂 Architecture

```bash
smashdle-daily-answers/
│
├── 📱  src/                  → Frontend (React + TypeScript)
│   ├── components/          → AnswerCard, StreakTracker, Hints
│   ├── pages/               → Home, Stats, Settings
│   └── hooks/               → Fetch, Storage, Timer
│
├── 🦀  src-tauri/            → Backend (Rust + Tauri)
│   ├── api/                 → Smashdle API wrapper
│   ├── database/            → Local answers & stats cache
│   └── utils/               → Notifications, config, updates
│
├── 🧪  tests/                → Unit + integration tests
├── 📦  assets/               → Icons, themes, fonts
├── ⚙️  .github/workflows/    → CI/CD (build, test, release)
└── 📖  docs/                 → Wiki, API reference, guides
```

<br>

<a id="tech-stack"></a>

## 🛠️ Tech Stack

<div align="center">

| Layer | Technology |
|:-----:|:-----------|
| 🎨 Frontend | React 18 · TypeScript · Tailwind CSS · Framer Motion |
| 🦀 Backend | Rust · Tauri 2.0 |
| 🗄️ Storage | SQLite · local filesystem |
| 🌐 Networking | `reqwest` · Smashdle API |
| 🧪 Testing | Vitest · Playwright · `cargo test` |
| 🚀 CI/CD | GitHub Actions · Tauri bundler |

</div>

<br>

<a id="screenshots"></a>

## 🖼️ Screenshot

<div align="center">

<img width="1152" height="648" alt="smash-bg" src="https://github.com/user-attachments/assets/0a85288d-70f0-4e21-821c-052d2fcf5d54" />

</div>

<br>

## ⌨️ Hotkeys

<div align="center">

<table>
<tr>
<td align="center" width="50%" valign="top">

### 🎮 Navigation

| Key | Action |
|:---:|:-------|
| `Ctrl + A` | Show answer |
| `Ctrl + H` | Show hints |
| `Ctrl + S` | Open stats |
| `Ctrl + ,` | Settings |
| `F5` | Refresh puzzle |
| `Ctrl + Q` | Quit app |

</td>
<td align="center" width="50%" valign="top">

### ⚡ Actions

| Key | Action |
|:---:|:-------|
| `Ctrl + C` | Copy answer |
| `Ctrl + D` | Mark as solved |
| `Ctrl + N` | Next puzzle |
| `Ctrl + P` | Previous puzzle |
| `Ctrl + R` | Reset streak |
| `Ctrl + Shift + A` | Toggle auto-refresh |

</td>
</tr>
</table>

</div>

<br>

<a id="contributing"></a>

## 🤝 Contributing

<div align="center">

```mermaid
graph LR
    A[🍴 Fork] --> B[🌿 Branch]
    B --> C[💻 Build]
    C --> D[💾 Commit]
    D --> E[📤 Push]
    E --> F[🔃 Pull Request]
    F --> G[🎉 Merged!]
    
    style A fill:#4DA8FF,color:#0B1220
    style B fill:#4DA8FF,color:#0B1220
    style C fill:#4DA8FF,color:#0B1220
    style D fill:#4DA8FF,color:#0B1220
    style E fill:#4DA8FF,color:#0B1220
    style F fill:#4DA8FF,color:#0B1220
    style G fill:#00C853,color:#fff
```

</div>

Contributions of any kind are welcome — new features, bug fixes, UI improvements, or translations. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a Pull Request. Every submission is reviewed for code quality, test coverage, and compatibility with supported platforms.

<br>

## 📜 License

```
MIT License — use it. remix it. share it.

```

<br>

<img src="https://user-images.githubusercontent.com/74038190/212284158-e840e285-664b-44d7-b79b-e264b5e54825.gif" width="100%" />

<br>

<div align="center">
<br>
<a href="https://github.com/username/smashdle-daily-answers/fork" style="text-decoration: none;">
  <img src="https://img.shields.io/badge/🚀_JOIN_THE_PROJECT-0B1220?style=for-the-badge&logo=github&logoColor=white" height="45" />
</a>
</div>

<br>

<div align="center">
<img src="https://img.shields.io/badge/⭐_Star_the_repo-Solve_Without_Limits-0B1220?style=for-the-badge&labelColor=4DA8FF" width="100%" height="50" />
</div>
