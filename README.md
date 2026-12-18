# Hi, I'm databreachs 👋

I build local-first security tools and automation bots. I like small, fast apps that keep data on the device and do one job well.

## What I work on

### 🛡️ Amethyst — desktop lockdown app

A local-first security and lockdown companion for macOS and Windows.

- Full-screen lockdown sessions with a live timer and input monitoring
- Passcode unlock with Argon2id-hashed local accounts (Touch ID on supported Macs)
- Local accounts with **Remember me**, admin panel, ban/unban, password reset, and announcements
- Login history with OS and approximate location
- Local SQLite logs, export, profiles, and Discord alert webhooks
- Built with **Tauri 2, React, TypeScript, and Rust**
- Privacy first: no keystroke content, no screenshots, data stays on the device

### 🤖 Amethyst Discord bot

A Node.js bot that manages Amethyst accounts directly from Discord.

- Account commands: `/who` (OS + login locations), `/ban`, `/unban`, `/remove`, `/rename`
- Passwords: `/password` and `/resetpassword`
- `/announce`, `/download`, and `/update` for announcements and GitHub releases
- AI assistant with tool calling: `/ask`, @mentions, and DMs
- Slash commands, permission checks, and audit embeds to Discord webhooks

### 🔧 Other things I build

- Local-first desktop apps
- Discord bots and automation
- Security-focused tooling

## Toolbox

**Languages:** TypeScript, Rust, JavaScript, Swift (Touch ID helper), SQL

**Frameworks & tools:** Tauri 2, React, Vite, Node.js, Discord.js, SQLite, Git, macOS LaunchAgents

## Currently

- Building Amethyst for macOS and Windows
- Adding Windows input hooks and login tracking (OS + approximate location)
- Improving the Discord bot's AI assistant
- Keeping everything secure: Argon2id passwords, strict CSP, validated inputs, no secrets in git

## This profile

The `databreachs/databreachs` repo is my GitHub profile README. The Amethyst source repo is private.

---

*Data stays local. Build small. Ship useful things.*
