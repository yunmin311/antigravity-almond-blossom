<div align="center">

<img src="./assets/logo.svg" width="96" height="96" alt="Almond Blossom Glass Logo" />

# Almond Blossom Glass

**A paired Light & Dark UI theme plugin for Google Antigravity, inspired by Vincent van Gogh's *Almond Blossom* (1890).**

*灵感源自梵高《盛开的杏花》（1890）的 Antigravity 亮/暗双模式主题插件：锐利油画笔触、清透光学质感、联动闪烁花朵微粒与无边框阅读列矢量雕花。*

[![Version](https://img.shields.io/badge/version-1.2.2-0b6e7d?style=flat-square)](https://github.com/yunmin311/antigravity-almond-blossom)
[![Modes](https://img.shields.io/badge/modes-Dark%20%2B%20Light-58d4dc?style=flat-square)](#preview)
[![WCAG AA](https://img.shields.io/badge/contrast-WCAG%20AA%20Verified-176f51?style=flat-square)](#color-palette)
[![License: MIT](https://img.shields.io/badge/license-MIT-8f5209?style=flat-square)](./LICENSE)

[Preview](#preview) · [Highlights](#highlights) · [Installation](#installation) · [Color Palette](#color-palette) · [Architecture](#architecture)

</div>

---

## Preview

### Dark Mode — Nocturne Teal（月夜深青）

<p align="center">
  <img src="./docs/preview-dark.gif" width="100%" alt="Almond Blossom Glass Dark Mode animated preview" />
</p>

### Light Mode — Daylight Cerulean（晴空青瓷）

<p align="center">
  <img src="./docs/preview-light.gif" width="100%" alt="Almond Blossom Glass Light Mode animated preview" />
</p>

---

## Highlights

- **Authentic 1890 Van Gogh Impasto — Zero Muddy Blur**
  Preserves crisp oil brushwork across both **Daylight Cerulean (Light)** and **Moonlit Nocturne (Dark)** editions, with a smooth, box-free ND-optical readability zone in Chat so long-form prose and code blocks stay effortless to read (`> 12:1` text contrast).
- **Cascading Twinkling Botanical Animations (`chat` + `chatColumn`)**
  - **`wallpapers.chat`**: 20-frame seamless animated `.webp` wallpapers with diagonally linked twinkling floral glyphs (`✿ ❀ ✾ ✧ ✦ ◦ ∘ ·`) along the framing branches.
  - **`wallpapers.chatColumn`**: Box-free, 100% transparent 60fps CSS-animated SVG reading-column overlays featuring carved 5-petal almond blossoms, buds, and botanical sprigs anchored cleanly in the outer `3rem` gutters (fully honors `prefers-reduced-motion`).
- **Fast Cold-Start Home Wallpapers (`v1.2.2`)**
  Single-frame high-resolution WebP Home canvases (`~280–330 KiB`, ~6× lighter than animated Home frames) minimize cold-start decode latency while keeping full motion inside conversations.
- **Complete 36-Token Design System**
  18 harmonized UI surface/status tokens (`background`, `sidebar`, `card`, `border`, `cardBorder`, `homeGlow`, `*Strong`, `primary`, `codeForeground`, `link`, `success`, `warning`, `error`) paired with all 18 Prism `syntax` highlighting tokens.

---

## Installation

### macOS / Linux

```bash
git clone https://github.com/yunmin311/antigravity-almond-blossom.git ~/.gemini/config/plugins/almond-blossom-glass
```

### Windows (PowerShell)

```powershell
git clone https://github.com/yunmin311/antigravity-almond-blossom.git "$env:USERPROFILE\.gemini\config\plugins\almond-blossom-glass"
```

### Applying the Theme

1. Open Antigravity and navigate to **Plugins / Customizations → Almond Blossom Glass** (restart once if the newly cloned folder has not refreshed yet).
2. Click **Apply** on the **Almond Blossom Glass** card under **Themes**.
3. Toggle between **Light** and **Dark** modes (or revert to `Default`) anytime under **Settings → Appearance → Preset**.

---

## Color Palette

All body copy, cards, sidebars, primary controls, inline code, links, status badges, and code comments are verified against **WCAG AA** (`>= 4.7:1` Light, `>= 6.5:1` Dark).

| Token | Light (Daylight Cerulean) | Dark (Nocturne Teal) | Role |
| :--- | :--- | :--- | :--- |
| `background` | `#d9ecec` | `#08141c` | Primary canvas backdrop |
| `sidebar` | `#c9e4e6` | `#0c1d28` | Navigation sidebar surface |
| `card` | `#ebf6f5` | `#112634` | Composer, user bubbles & popovers |
| `foreground` | `#0d232a` *(13.3:1)* | `#eef8f9` *(17.2:1)* | Primary body typography |
| `primary` | `#0b6e7d` | `#58d4dc` | Primary actions & active accents |
| `codeForeground` | `#08535f` | `#88eee8` | Inline code spans |
| `link` | `#09627a` | `#74dceb` | Hyperlinks & references |
| `success` / `warning` / `error` | `#176f51` / `#8f5209` / `#ae3146` | `#6ae0ae` / `#f4c874` / `#f490a2` | Semantic status & diff indicators |

---

## Architecture

```text
antigravity-almond-blossom/
├── plugin.json                     # Plugin manifest, metadata & suggested prompts
├── themes/
│   ├── almond-blossom-light.json   # Light preset (18 seeds + 18 syntax + 3 wallpapers)
│   └── almond-blossom-dark.json    # Dark preset (18 seeds + 18 syntax + 3 wallpapers)
├── assets/
│   ├── logo.svg                    # Custom vector squircle plugin icon
│   ├── home-light.webp             # Fast-load single-frame Home canvas (Light)
│   ├── home-dark.webp              # Fast-load single-frame Home canvas (Dark)
│   ├── chat-light.webp             # 20-frame seamless animated Chat canvas (Light)
│   ├── chat-dark.webp              # 20-frame seamless animated Chat canvas (Dark)
│   ├── chat-column-light.svg       # Box-free 60fps carved floral SVG margins (Light)
│   └── chat-column-dark.svg        # Box-free 60fps carved floral SVG margins (Dark)
└── docs/
    ├── preview-dark.gif            # Animated Dark Mode showcase
    └── preview-light.gif           # Animated Light Mode showcase
```

### Platform Scope Note

Antigravity's native theme plugin architecture is intentionally declarative (JSON tokens + sandboxed `<img>` wallpapers). Custom CSS injection, DOM mutations, cursor-reactive wallpaper JavaScript, and custom splash screens are not exposed by the host engine. This theme maximizes every officially supported visual surface within that sandbox.

---

## Credits & License

- **Artwork Reference**: Vincent van Gogh, *Almond Blossom* (Saint-Rémy-de-Provence, 1890) — Public Domain (Wikimedia Commons / Van Gogh Museum).
- **License**: Released under the [MIT License](./LICENSE) © 2026 [yunmin311](https://github.com/yunmin311).
