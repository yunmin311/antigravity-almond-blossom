<div align="center">
  <img src="./assets/logo.svg" width="64" height="64" alt="Almond Blossom Glass" />
  <h2 align="center">Almond Blossom Glass</h2>
  <p align="center">
    Botanical masterpiece themes for Google Antigravity — Van Gogh's <em>Almond Blossom</em> (1890) &amp; Monet's <em>Water Lilies</em> (1905).<br />
    <sub>花卉名画系列主题包 · 亮暗双模式 · 动态花朵微粒与无边框阅读雕花</sub>
  </p>
</div>

## Editions

### 01 · Almond Blossom Glass — Van Gogh (1890)

**Dark — Nocturne Teal**

![Almond Blossom Dark](./assets/chat-dark.webp)

**Light — Daylight Cerulean**

![Almond Blossom Light](./assets/chat-light.webp)

### 02 · Water Lilies Glass — Monet (1905)

**Dark — Pond Nocturne**

![Water Lilies Dark](./assets/water-lilies-chat-dark.webp)

**Light — Giverny Mist**

![Water Lilies Light](./assets/water-lilies-chat-light.webp)

<sub>Real desktop screen-recording GIFs will replace the raw wallpaper previews once captured.</sub>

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

Open **Plugins → Almond Blossom Glass**, click **Apply** under **Themes**, and switch between **Almond Blossom Glass** and **Water Lilies Glass** (Light / Dark) anytime in **Settings → Appearance → Preset**.

---

## Palettes

| Role | Almond Blossom (Light / Dark) | Water Lilies (Light / Dark) |
| :--- | :--- | :--- |
| Background | `#d9ecec` / `#08141c` | `#e3e8f2` / `#0d111e` |
| Sidebar | `#c9e4e6` / `#0c1d28` | `#d6deec` / `#12182a` |
| Surface / Card | `#ebf6f5` / `#112634` | `#f0f3f9` / `#182036` |
| Foreground | `#0d232a` / `#eef8f9` | `#171e30` / `#edf0fa` |
| Primary | `#0b6e7d` / `#58d4dc` | `#524fa3` / `#9b96f2` |
| Code | `#08535f` / `#88eee8` | `#44428c` / `#b5b1fa` |
| Link | `#09627a` / `#74dceb` | `#3f539e` / `#98b8ff` |

Every edition includes 18 WCAG AA UI tokens, 18 Prism syntax tokens, a fast single-frame Home wallpaper, a 20-frame seamless animated Chat wallpaper, and a bespoke box-free 60fps carved floral SVG reading-column overlay (`chatColumn`).

---

## Structure

```text
├── plugin.json
├── themes/
│   ├── almond-blossom-light.json / almond-blossom-dark.json
│   └── water-lilies-light.json   / water-lilies-dark.json
└── assets/
    ├── logo.svg
    ├── home-*.webp / water-lilies-home-*.webp             # Fast single-frame Home canvases
    ├── chat-*.webp / water-lilies-chat-*.webp             # 20-frame animated Chat canvases
    └── chat-column-*.svg / water-lilies-column-*.svg      # Box-free 60fps carved botanical margins
```

---

## Roadmap

- [x] Edition 01 — Van Gogh *Almond Blossom* (Light & Dark)
- [x] Edition 02 — Monet *Water Lilies* (Light & Dark, bespoke lotus & ripple ornaments)
- [ ] Real desktop screen-recording GIF previews
- [ ] Additional botanical editions (e.g. Van Gogh *Irises*, *Sunflowers*)
- [ ] Multi-harness theme adapters for other agent interfaces
- [ ] Antigravity Official Marketplace submission

---

## Credits

- Base artworks: Vincent van Gogh, *Almond Blossom* (1890) & Claude Monet, *Nymphéas* (1905), Public Domain (Wikimedia Commons).
- License: [MIT](./LICENSE) © 2026 [yunmin311](https://github.com/yunmin311).
