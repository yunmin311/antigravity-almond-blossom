<p align="center">
  <img src="./assets/logo.svg" width="76" height="76" alt="Almond Blossom Glass" />
</p>

<h1 align="center">Almond Blossom Glass</h1>

<p align="center">
  A paired Light & Dark theme for Google Antigravity, drawn from Van Gogh's <em>Almond Blossom</em> (1890).
  <br />
  <sub>梵高《盛开的杏花》主题插件 · 亮暗双模式 · 动态花朵微粒与无边框阅读雕花</sub>
</p>

<br />

## Preview

**Dark — Nocturne Teal**

![Dark Mode Wallpaper](./assets/chat-dark.webp)

**Light — Daylight Cerulean**

![Light Mode Wallpaper](./assets/chat-light.webp)

<sub>Real desktop screen-recording GIFs will replace the static wallpaper previews in the next update.</sub>

---

## Install

**macOS / Linux**

```bash
git clone https://github.com/yunmin311/antigravity-almond-blossom.git ~/.gemini/config/plugins/almond-blossom-glass
```

**Windows (PowerShell)**

```powershell
git clone https://github.com/yunmin311/antigravity-almond-blossom.git "$env:USERPROFILE\.gemini\config\plugins\almond-blossom-glass"
```

Open **Plugins → Almond Blossom Glass**, click **Apply** under **Themes**, and switch between Light and Dark anytime in **Settings → Appearance → Preset**.

---

## Palette

| Role | Light | Dark |
| :--- | :--- | :--- |
| Background | `#d9ecec` | `#08141c` |
| Sidebar | `#c9e4e6` | `#0c1d28` |
| Surface / Card | `#ebf6f5` | `#112634` |
| Foreground | `#0d232a` | `#eef8f9` |
| Primary | `#0b6e7d` | `#58d4dc` |
| Code | `#08535f` | `#88eee8` |
| Link | `#09627a` | `#74dceb` |

All text, code, and status pairings meet WCAG AA contrast requirements. Full 18-token Prism syntax highlighting is included for both modes.

---

## Structure

```text
├── plugin.json
├── themes/
│   ├── almond-blossom-light.json
│   └── almond-blossom-dark.json
└── assets/
    ├── logo.svg
    ├── home-light.webp / home-dark.webp        # Fast single-frame Home canvases
    ├── chat-light.webp / chat-dark.webp        # 20-frame seamless animated Chat canvases
    └── chat-column-light.svg / dark.svg        # Box-free 60fps carved floral margins
```

---

## Roadmap

- [ ] Real desktop screen-recording GIF previews (Dark & Light)
- [ ] Botanical Theme Series — unified floral design language across multiple flower editions & bespoke ASCII margin motifs
- [ ] Multi-harness adapters — bringing the botanical theme language to other agent interfaces (e.g. Codex CLI / compatible hosts)
- [ ] Antigravity Official Marketplace submission

---

## Credits

- Base artwork: Vincent van Gogh, *Almond Blossom* (1890), Public Domain.
- License: [MIT](./LICENSE) © 2026 [yunmin311](https://github.com/yunmin311).
