# Crossplatform Architect

[简体中文](README.md) | English

> Cross-platform tech-selection architect — technology decisions and pitfall guides across three dimensions: business cost, team DNA, and long-term maintenance.

An AI-agent skill for cross-platform technology selection. It helps developers, CTOs, and founders make the optimal call among Flutter / React Native / uni-app / Taro / pure native / HarmonyOS and other approaches.

---

## ✨ Key Features

| Feature | Description |
|------|------|
| **4-node decision tree** | Rendering → multi-platform coverage → low-level hardware → premium interaction; stop at the first match, no redundant traversal |
| **Team-DNA check up front** | Prefer matching the existing stack; avoid the "learn a brand-new framework from zero" trap |
| **Confidence labeling** | Framework maturity labeled high/medium/low; confident assertions about preview-stage features are forbidden |
| **CTO business perspective** | Outsourcing price ranges, hiring costs, stack lock-in risk, phased investment strategy |
| **Desktop coverage** | Electron / Tauri / Flutter Desktop / Qt / .NET MAUI |
| **Anti-pattern docs** | 6 categories of common mistakes, in three-part comparisons (wrong → why wrong → right way) |

---

## 🚀 Quick Start

### Use in Hermes Agent / Opensquilla

Drop this folder into the workspace's `skills/` directory and trigger it via conversation:

```
skills/
└── crossplatform-architect/
    ├── SKILL.md
    ├── LICENSE
    ├── README.md
    └── references/
```

### Or copy any of these prompts

```
"I want to build an e-commerce app. Team uses Vue, needs WeChat mini-program + native app + H5. What should we choose?"
"Budget of ¥50K, launch in 2 weeks — a QR-code ordering system, WeChat mini-program only. Which technology?"
"Our company plans an overseas social app, iOS + Android only, a 10-person all-React team. Recommended framework?"
```

---

## 📁 File Structure

```
crossplatform-architect/
├── SKILL.md                       # Main file (decision tree + output format + edge cases + FAQ)
├── LICENSE                        # Apache 2.0 license
├── README.md                      # This file
└── references/                    # In-depth reference docs
    ├── anti-patterns.md           # 6 anti-patterns + improvement comparison
    ├── faq-deep.md                # 10 deep-dive Q&As on edge cases
    ├── sample-reports.md          # 3 complete end-to-end selection examples
    └── skill-checklist.md         # One-page quick self-check
```

---

## 📤 Output Structure

Every consultation produces these 5 parts:

| Part | Content |
|------|------|
| 🎯 **Core verdict** | One sentence + confidence label (high/medium/low) |
| 🧠 **Decision path** | Reasoning + matched decision-tree nodes |
| ⚠️ **Ceilings & pitfalls** | 2–3 fatal pitfalls + mitigation strategies |
| 💡 **CTO business advice** | Outsourcing cost / hiring cost / long-term maintenance |
| 📚 **Further reading** | Pointers into relevant references/ docs |

---

## 🌳 Decision Tree at a Glance

```
Pre-check: team match → prefer the existing stack
  ├── Node 1: Rendering vs business logic (game/3D? → Cocos/Unity)
  ├── Node 2: Multi-platform coverage (≥3 targets? → uni-app/Taro)
  ├── Node 3: Low-level hardware dependencies (Bluetooth/NFC/serial? → pure native)
  └── Node 4: Premium interaction demands (silky-smooth UI? → Flutter/RN)
       ├── No → uni-app / PWA / H5
       └── Desktop → Tauri / Electron / Flutter Desktop
```

> Stop at the first match; do not re-traverse.

---

## 📜 License

[Apache License 2.0](./LICENSE) · Copyright 2025 QinLuza

---

## 👤 Author

GitHub: [@QinLuza](https://github.com/QinLuza)
