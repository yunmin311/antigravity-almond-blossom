<div align="center">
  <img src="./assets/logo.svg" width="64" height="64" alt="Flora Atelier" />
  <h2 align="center">Flora Atelier</h2>
  <p align="center">
    Botanical masterpiece themes for Google Antigravity — 6 museum editions (12 Light &amp; Dark presets): Van Gogh's <em>Almond Blossom</em> &amp; <em>Irises</em>, Monet's <em>Water Lilies</em>, <em>Poppy Field (Giverny)</em> &amp; <em>Poppies at Argenteuil</em>, and Hermann Urban's <em>Sunflowers</em>.<br />
    <sub>花卉名画主题画室 · 六大博物馆原生横画 · 12 套亮暗预设 · 顺画赋活差异化 ASCII 动效与通透细线植物蚀刻边饰</sub>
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

### 04 · Sunflowers — Hermann Urban (1924)

**Dark — Sunset Terracotta**

![Sunflowers Dark](./assets/sunflowers-chat-dark.webp)

**Light — Apricot Amber**

![Sunflowers Light](./assets/sunflowers-chat-light.webp)

### 05 · Poppy Field — Monet (Giverny, 1891)

**Dark — Crimson Dusk**

![Poppy Field Dark](./assets/poppy-field-chat-dark.webp)

**Light — Giverny Coral**

![Poppy Field Light](./assets/poppy-field-chat-light.webp)

### 06 · Argenteuil Poppies — Monet (1873)

**Dark — Argenteuil Twilight**

![Argenteuil Poppies Dark](./assets/argenteuil-poppies-chat-dark.webp)

**Light — Argenteuil Linen**

![Argenteuil Poppies Light](./assets/argenteuil-poppies-chat-light.webp)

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

Open **Plugins → Flora Atelier**, click **Apply** under **Themes**, and switch between all 6 editions (**Almond Blossom**, **Water Lilies**, **Irises**, **Sunflowers**, **Poppy Field**, and **Argenteuil Poppies** — Light / Dark) anytime in **Settings → Appearance → Preset**.

---

## Palettes

| Edition | Background (L / D) | Sidebar 91% (L / D) | Card 91% (L / D) | Primary (L / D) | Link (L / D) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **01 · Almond Blossom** | `#d9ecec` / `#08141c` | `#cde6e8e8` / `#0b1c27e8` | `#ebf6f5e8` / `#112634e8` | `#0b6e7d` / `#58d4dc` | `#09627a` / `#74dceb` |
| **02 · Water Lilies** | `#dceaf5` / `#0d1828` | `#d1e2f1e8` / `#101e32e8` | `#eef5fbe8` / `#182b44e8` | `#265f9c` / `#6eb4f4` | `#1f5b9e` / `#7ec2ff` |
| **03 · Irises** | `#f1f4fa` / `#0d1324` | `#e8edf8e8` / `#10182ce8` | `#f8faffe8` / `#151f38e8` | `#324bb8` / `#7d99ff` | `#2b45b0` / `#8eaaff` |
| **04 · Sunflowers** | `#f8ede3` / `#180e09` | `#f2ded0e8` / `#23130be8` | `#fdf6f0e8` / `#2a180fe8` | `#c24f16` / `#f28844` | `#b54612` / `#f69858` |
| **05 · Poppy Field** | `#fbf3f0` / `#170e12` | `#f4e1dce8` / `#22141ae8` | `#fffaf8e8` / `#2a1920e8` | `#c43834` / `#f27268` | `#b23230` / `#f6887e` |
| **06 · Argenteuil Poppies** | `#f6f4ee` / `#101716` | `#e4eadfe8` / `#192321e8` | `#fbfaf6e8` / `#202d2ae8` | `#c4432b` / `#f27458` | `#24628f` / `#7ac4ec` |

Every edition includes 18 WCAG AA UI tokens, 18 Prism syntax tokens, a fast single-frame Home canvas, a 20-frame seamless animated Chat canvas with adaptive center readability and bespoke painting-aware botanical ASCII motion, and dual-side sidebar-safe 60fps fine-line etched SVG reading margins (`chatColumn`).

---

## Structure

```text
├── plugin.json
├── themes/
│   ├── almond-blossom-light.json     / almond-blossom-dark.json
│   ├── water-lilies-light.json       / water-lilies-dark.json
│   ├── irises-light.json             / irises-dark.json
│   ├── sunflowers-light.json         / sunflowers-dark.json
│   ├── poppy-field-light.json        / poppy-field-dark.json
│   └── argenteuil-poppies-light.json / argenteuil-poppies-dark.json
└── assets/
    ├── logo.svg
    ├── *home-*.webp       # Fast single-frame native-landscape Home canvases
    ├── *chat-*.webp       # 20-frame seamless animated Chat canvases
    └── *column-*.svg      # Dual-side sidebar-safe 60fps fine-line botanical reading margins
```

---

## Roadmap

- [x] Edition 01 — **Almond Blossom** (Van Gogh 1890, Light & Dark, drifting spring blossom margins)
- [x] Edition 02 — **Water Lilies** (Monet 1906, Light & Dark, floating lotus & expanding pond-ripple margins)
- [x] Edition 03 — **Irises** (Van Gogh 1889, Light & Dark, asymmetric Provence iris wind-waves & lone white-iris halo)
- [x] Edition 04 — **Sunflowers** (Hermann Urban 1924, Light & Dark, warm apricot-terracotta palette & painting-locked 3-bloom sunlit coronas)
- [x] Edition 05 — **Poppy Field** (Monet 1891 Giverny, Light & Dark, coral-crimson dusk embers, horizontal summer breeze ASCII & fine-line etched poppy chalice margins)
- [x] Edition 06 — **Argenteuil Poppies** (Monet 1873, Light & Dark, French linen sage / eucalyptus twilight, diagonal passing-sunbeam grass hatching & fine-line wild grass + cerulean parasol margins)
- [ ] Real desktop screen-recording GIF previews
- [ ] Multi-harness theme adapters for other agent interfaces
- [ ] Antigravity Official Marketplace submission

---

## Credits

- Base artworks (Public Domain, Wikimedia Commons):
  - Vincent van Gogh, *Almond Blossom* (1890)
  - Claude Monet, *Water Lilies* (1906, Art Institute of Chicago)
  - Vincent van Gogh, *Irises* (1889, J. Paul Getty Museum)
  - Hermann Urban, *Sonnenblumen* (*Sunflowers*, 1924)
  - Claude Monet, *Poppy Field (Giverny)* (1891, Art Institute of Chicago)
  - Claude Monet, *Poppies (Les Coquelicots, Argenteuil)* (1873, Musée d'Orsay / Google Art Project)
- License: [MIT](./LICENSE) © 2026 [yunmin311](https://github.com/yunmin311).
