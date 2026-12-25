<div align="center">
  <img src="./assets/logo.svg" width="64" height="64" alt="Flora Atelier" />
  <h2 align="center">Flora Atelier</h2>
  <p align="center">
    Botanical masterpiece themes for Google Antigravity — Van Gogh's <em>Almond Blossom</em> (1890), Monet's <em>Water Lilies</em> (1906) &amp; Van Gogh's <em>Irises</em> (1889).<br />
    <sub>花卉名画主题画室 · 原生横向笔触 · 亮暗双模式 · 侧栏零碰撞定制阅读边栏动效</sub>
  </p>
</div>

## Editions

### 01 · Almond Blossom — Van Gogh (1890)

**Dark — Nocturne Teal**

![Almond Blossom Dark](./assets/chat-dark.webp)

**Light — Daylight Cerulean**

![Almond Blossom Light](./assets/chat-light.webp)

### 02 · Water Lilies — Monet (1906)

**Dark — Sapphire Twilight**

![Water Lilies Dark](./assets/water-lilies-chat-dark.webp)

**Light — Giverny Azure**

![Water Lilies Light](./assets/water-lilies-chat-light.webp)

### 03 · Irises — Van Gogh (1889)

**Dark — Saint-Rémy Nocturne**

![Irises Dark](./assets/irises-chat-dark.webp)

**Light — Saint-Rémy Daylight**

![Irises Light](./assets/irises-chat-light.webp)

<sub>Real desktop screen-recording GIFs will replace the raw wallpaper previews once captured.</sub>

---

## Install

**macOS / Linux**

```bash
git clone https://github.com/yunmin311/antigravity-flora-atelier.git ~/.gemini/config/plugins/flora-atelier
```

**Windows (PowerShell)**

```powershell
git clone https://github.com/yunmin311/antigravity-flora-atelier.git "$env:USERPROFILE\.gemini\config\plugins\flora-atelier"
```

Open **Plugins → Flora Atelier**, click **Apply** under **Themes**, and switch between **Almond Blossom**, **Water Lilies**, and **Irises** (Light / Dark) anytime in **Settings → Appearance → Preset**.

---

## Palettes

| Role | Almond Blossom (Light / Dark) | Water Lilies (Light / Dark) | Irises (Light / Dark) |
| :--- | :--- | :--- | :--- |
| Background | `#d9ecec` / `#08141c` | `#dceaf5` / `#0d1828` | `#f1f4fa` / `#0d1324` |
| Sidebar | `#cde6e8e8` / `#0b1c27e8` | `#d1e2f1e8` / `#101e32e8` | `#e8edf8e8` / `#10182ce8` |
| Surface / Card | `#ebf6f5e8` / `#112634e8` | `#eef5fbe8` / `#182b44e8` | `#f8faffe8` / `#151f38e8` |
| Foreground | `#0d232a` / `#eef8f9` | `#102033` / `#ecf3fb` | `#161e36` / `#ebf0fc` |
| Primary | `#0b6e7d` / `#58d4dc` | `#265f9c` / `#6eb4f4` | `#324bb8` / `#7d99ff` |
| Code | `#08535f` / `#88eee8` | `#1d5185` / `#88ded6` | `#264296` / `#9bb6ff` |
| Link | `#09627a` / `#74dceb` | `#1f5b9e` / `#7ec2ff` | `#2b45b0` / `#8eaaff` |

Every edition includes 18 WCAG AA UI tokens, 18 Prism syntax tokens, a fast single-frame Home canvas, a 20-frame seamless animated Chat canvas with adaptive center readability, and a sidebar-safe right-anchored 60fps SVG reading margin (`chatColumn`) using nested responsive viewports so animations never collide with an expanded left sidebar.

---

## Structure

```text
├── plugin.json
├── themes/
│   ├── almond-blossom-light.json / almond-blossom-dark.json
│   ├── water-lilies-light.json   / water-lilies-dark.json
│   └── irises-light.json         / irises-dark.json
└── assets/
    ├── logo.svg
    ├── *home-*.webp       # Fast single-frame native-landscape Home canvases
    ├── *chat-*.webp       # 20-frame seamless animated Chat canvases
    └── *column-*.svg      # Sidebar-safe right-anchored 60fps botanical margins
```

---

## Roadmap

- [x] Edition 01 — **Almond Blossom** (Van Gogh 1890, Light & Dark, engraved blossom breeze)
- [x] Edition 02 — **Water Lilies** (Monet 1906, Light & Dark, buoyant lotus & expanding pond ripples)
- [x] Edition 03 — **Irises** (Van Gogh 1889, Light & Dark, sculptural stained-glass iris petals & luminous dew bokeh)
- [ ] Real desktop screen-recording GIF previews
- [ ] Multi-harness theme adapters for other agent interfaces
- [ ] Antigravity Official Marketplace submission

---

## Credits

- Base artworks: Vincent van Gogh, *Almond Blossom* (1890), Claude Monet, *Water Lilies* (1906, Art Institute of Chicago), and Vincent van Gogh, *Irises* (1889, J. Paul Getty Museum), Public Domain (Wikimedia Commons).
- License: [MIT](./LICENSE) © 2026 [yunmin311](https://github.com/yunmin311).
