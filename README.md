# Almond Blossom Glass — Antigravity Theme Plugin

A paired **Light & Dark** UI theme plugin for **Google Antigravity**, inspired by Vincent van Gogh's *Almond Blossom* (1890).

> 一套灵感源自梵高《盛开的杏花》（1890）的 **Antigravity 亮/暗双模式主题插件**：保留锐利油画笔触、清透光学质感、联动闪烁花朵字符，以及无边框阅读列矢量雕花叠层。

## Features

- **Paired Light & Dark Modes (`Almond Blossom Glass`)**
  - **Light (晴空青瓷)**: Van Gogh cerulean-celadon sky palette (`#d9ecec` / `#c9e4e6` sidebar / `#ebf6f5` porcelain cards) with crisp deep teal ink (`#0d232a`).
  - **Dark (月夜深青)**: Moonlit Prussian sea-teal palette (`#08141c` / `#0c1d28` sidebar / `#112634` matte cards) with luminous ivory typography (`#eef8f9`).
- **Seamless 20-Frame Animated WebP Wallpapers (`home` & `chat`)**
  - Sharp Van Gogh impasto brushwork (0px muddy blur) paired with subtle optical sky sheen and cascading twinkling floral glyphs (`✿ ❀ ✾ ✧ ✦ ◦ ∘ ·`).
  - Smooth center ND-optical readability zone on Chat views so prose and code remain effortlessly legible.
- **Box-Free Carved Floral Reading-Column Overlay (`chatColumn`)**
  - Pure transparent, 60fps CSS-animated SVG margins featuring carved 5-petal almond blossoms, buds, botanical sprigs, and twinkling floral glyphs along the outer 3rem reading gutters (respects `prefers-reduced-motion`).
- **Full 18-Token Prism Syntax Highlighting**
  - Harmonized WCAG AA syntax colors across comments, keywords, functions, classes, strings, numbers, regex, and diffs.

## Installation

Clone this repository directly into your Antigravity global plugins directory:

```bash
git clone https://github.com/yunmin311/antigravity-almond-blossom.git ~/.gemini/config/plugins/almond-blossom-glass
```

On Windows PowerShell:

```powershell
git clone https://github.com/yunmin311/antigravity-almond-blossom.git "$env:USERPROFILE\.gemini\config\plugins\almond-blossom-glass"
```

Then in Antigravity:
1. Open **Plugins / Customizations -> Almond Blossom Glass** and click **Apply** under **Themes** (or restart Antigravity once if the new folder hasn't appeared yet).
2. Switch between Light & Dark modes anytime under **Settings > Appearance > Preset**.

## Bundle Layout

```text
almond-blossom-glass/
├── plugin.json
├── themes/
│   ├── almond-blossom-light.json
│   └── almond-blossom-dark.json
└── assets/
    ├── logo.svg
    ├── home-light.webp
    ├── chat-light.webp
    ├── chat-column-light.svg
    ├── home-dark.webp
    ├── chat-dark.webp
    └── chat-column-dark.svg
```

## Credits & License

- Base painting: Vincent van Gogh, *Almond Blossom* (1890), Public Domain (Wikimedia Commons / Van Gogh Museum).
- Theme configuration, vector ornaments, and animation assets: MIT License © 2026 [yunmin311](https://github.com/yunmin311).
