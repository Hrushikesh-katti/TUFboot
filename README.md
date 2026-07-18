# TUFboot

A modern, animation-first UEFI boot manager written in Rust.

> **Current Status:** Early development (Milestone 1)

---

# Repository Structure

```text
.
├── assets
├── Cargo.lock
├── Cargo.toml
├── crates
│   ├── animation
│   ├── app
│   ├── boot
│   ├── graphics
│   ├── platform
│   └── theme
├── docs
├── .gitignore
├── LICENSE
├── PROJECT.md
├── README.md
├── screenshots
├── themes
└── tools
```

---

# Directory Overview

| Path | Purpose |
|------|---------|
| `assets/` | Fonts, icons, wallpapers and future visual assets |
| `crates/app` | Main TUFboot application |
| `crates/platform` | UEFI platform abstraction |
| `crates/graphics` | Rendering engine |
| `crates/animation` | Animation engine and timelines |
| `crates/theme` | Theme loading and configuration |
| `crates/boot` | Boot discovery and chainloading |
| `docs/` | Additional documentation |
| `themes/` | User-installable themes |
| `tools/` | Development utilities and helper scripts |
| `screenshots/` | Screenshots for documentation |
| `PROJECT.md` | Engineering notebook and project history |
| `README.md` | Project overview |
| `Cargo.toml` | Cargo workspace configuration |

---

# Workspace Crates

| Crate | Responsibility | Depends On |
|------|----------------|------------|
| `app` | Main TUFboot executable | platform, graphics, animation, theme, boot |
| `platform` | UEFI abstraction layer | — |
| `graphics` | Rendering engine | platform |
| `animation` | Animation system | graphics |
| `theme` | Theme loading & assets | graphics |
| `boot` | Boot discovery & chainloading | platform |

---

# Development

Current milestone:

- ✅ Repository initialized
- ✅ Cargo workspace created
- ✅ Modular crate layout established

Next milestone:

- Build the first UEFI executable (`BOOTX64.EFI`)
