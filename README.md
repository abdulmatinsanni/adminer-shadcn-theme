# Adminer shadcn theme

A clean, modern theme for [Adminer](https://www.adminer.org/) styled after
[shadcn/ui](https://ui.shadcn.com/) — neutral palette, soft borders, a card-like
sidebar, a translucent top bar, focus rings, and tasteful SQL syntax highlighting.

It's a **single CSS file** that **adapts to your OS theme automatically**: light by
day, dark by night, no configuration.

![Adminer shadcn theme — table view](demo/select-dark.png)

## Demo

| Light | Dark |
| --- | --- |
| ![Login, light](demo/login-light.png) | ![Login, dark](demo/login-dark.png) |
| ![Database overview, light](demo/database-light.png) | ![Database overview, dark](demo/database-dark.png) |
| ![Table data, light](demo/select-light.png) | ![Table data, dark](demo/select-dark.png) |

## Features

- 🌗 **Automatic light & dark** via `prefers-color-scheme` — one file, both modes.
- 🎨 **shadcn design tokens** — the full palette lives in HSL CSS variables
  (`--background`, `--primary`, `--muted`, `--border`, `--ring`, `--radius`, …),
  so retheming is a few edits.
- 🧱 Styled end to end: sidebar, top bar, buttons (primary / secondary / ghost),
  inputs with focus rings and a custom select chevron, tables, alerts,
  pagination, fieldsets, and SQL syntax highlighting.
- 🪶 **Drop-in** — no build step, no plugin. Just one stylesheet.
- ✍️ Ships with both a readable `adminer.css` and a minified `adminer.min.css`.

## Installation

Adminer automatically loads a file named `adminer.css` (and `adminer-dark.css`)
sitting next to `adminer.php`. That's the entire mechanism.

### Plain Adminer (single-file install)

Download [`adminer.css`](adminer.css) (or the smaller
[`adminer.min.css`](adminer.min.css), renamed to `adminer.css`) and place it in
the **same directory** as your `adminer.php`:

```
/var/www/adminer/
├── adminer.php
└── adminer.css   ← this theme
```

That's it — reload Adminer.

### Docker (official `adminer` image)

Mount the file into the image's document root and **do not set `ADMINER_DESIGN`**
(this theme replaces the design system entirely):

```bash
docker run -d -p 8080:8080 \
  -v "$PWD/adminer.css:/var/www/html/adminer.css:ro" \
  adminer:5
```

Or with Docker Compose:

```yaml
services:
  adminer:
    image: adminer:5
    ports:
      - "8080:8080"
    volumes:
      - ./adminer.css:/var/www/html/adminer.css:ro
```

The theme is cache-busted by content hash, so a normal browser refresh picks up
any future edits.

## Light / dark behaviour

By default the theme follows your operating system's color scheme. If you'd
rather pin a single mode:

- **Dark only** — install the file as `adminer-dark.css` instead of `adminer.css`.
  Adminer then applies it only under `prefers-color-scheme: dark`.
- **Force one mode regardless of OS** — set `color-scheme` and remove the
  `@media (prefers-color-scheme: dark)` block (or the `:root` light block) from
  the CSS.

## Customizing

All colors are HSL triplets declared once at the top of the file. To recolor the
whole UI, change the tokens — for example a blue primary:

```css
:root {
  --primary: 221 83% 53%;
  --primary-foreground: 0 0% 100%;
  --radius: 0.5rem;
}
```

The theme also remaps Adminer's own `--bg/--fg/--dim/--lit` variables and the
`jush` syntax-highlighting variables (`--keyword-color`, `--string-color`,
`--number-color`, …), so editing those is all you need for deeper changes.

> Fonts (Inter + JetBrains Mono) are pulled from Google Fonts via `@import`, with
> a system-font fallback. If you want a fully offline/self-hosted setup, remove
> the first `@import` line — the UI falls back to your system sans/mono stack.

## Compatibility

Built and tested against **Adminer 5.x** (verified on 5.4.2) using the variable
based design system introduced in Adminer 5. It works for every driver Adminer
supports — the screenshots above use PostgreSQL.

## Credits

- [Adminer](https://www.adminer.org/) by Jakub Vrána — the database tool this
  themes.
- [shadcn/ui](https://ui.shadcn.com/) — the design language this borrows its
  palette and components from.
- Inspired by [adminer-filamentish](https://github.com/m-ristau/adminer-filamentish).

## License

[MIT](LICENSE) © Abdulmatin Sanni
