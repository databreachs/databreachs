# databreachs

I study DFIR — digital forensics and incident response. Most of what I build sits somewhere around that: local-first tools, small desktop apps, and bots that keep an audit trail I can actually read the next morning.

I'm not a big fan of black boxes. If a tool records something, I want to know where it goes, how it's stored, and how to get it out again.

---

### What I'm working on

**Amethyst**
A desktop lockdown app for macOS and Windows, built with Tauri, React, TypeScript and Rust.

It started as a way to lock my own machine down and see what happens while it's locked. Now it does full-screen lockdown sessions, input monitoring (keyboard, mouse, trackpad — counts and timestamps, never key content), passcode unlock with locally hashed accounts, Touch ID on Macs that have it, and optional Discord alerts so I can see activity from my phone.

Accounts live in a local SQLite database. Passwords are Argon2id hashes with random salts. There's an admin panel for bans, password resets, announcements and renaming, plus login history that records the OS and an approximate location. Nothing leaves the machine unless I point a webhook at Discord myself.

**The Amethyst bot**
A Node.js bot that talks to the same database. I mostly use it for `/who` (account details, OS, login locations), bans and password resets when I'm not at the computer, and `/update` or `/download` to pull the newest build straight from GitHub releases. It has a small AI assistant wired to the admin actions, with the tool list limited by permission.

The Amethyst source repo is private for now.

---

### Things I'm learning and breaking

- DFIR fundamentals: disk, memory and network forensics; Windows artifacts; timeline reconstruction
- Host telemetry and how much (or how little) a simple event log really tells you
- Rust and Tauri internals, WebView security, Windows low-level hooks
- Incident labs and CTFs when I have a free evening

### Tools I reach for

Rust · TypeScript · React · Tauri 2 · Node.js · SQLite · Discord.js · Swift (for one macOS helper I'd rather not write twice) · Git

### Elsewhere

This repo is my profile README. The rest of my repos are mostly experiments, notes, and whatever I'm currently rebuilding.

*Local data, readable logs, fewer surprises.*
