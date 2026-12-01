# Catthode for T3 Code

> **From CRT to OLED.** Bringing warmth back to a world of cold themes. [cattho.de](https://cattho.de/)

A true-black [T3 Code](https://t3.codes) theme with white phosphor text, an amber accent, and warm tan and clay highlights across the sidebar, chat, composer, code blocks, search, and terminal drawer.

## Install

1. Download [`catthode.json`](catthode.json).
2. In T3 Code, open **Settings → Appearance → Add a theme**.
3. Drop in `catthode.json` (or paste its contents), then click **Add theme**.
4. Select **Catthode**. It is a dark theme, so set it as your dark theme or switch appearance to **Dark**.

### From the terminal

T3 Code also loads themes from its user data folder:

```sh
curl -fsSL https://raw.githubusercontent.com/catthode/t3-code/main/catthode.json \
  -o ~/.t3/userdata/themes/catthode.json
```

Then pick **Catthode** in **Settings → Appearance**.

## Palette

| Role | Hex | Used for |
| :--- | :--- | :--- |
| Base | `#000000` | Canvas, chat, terminal |
| Sidebar | `#0a0a0a` | Sidebar |
| Surface | `#141414` | Raised panels, messages, code blocks |
| Selection | `#2d2d2d` | Borders, hover, active rows |
| Ember | `#3a2a1c` | Selected rows, accent surfaces, text selection |
| Text | `#ffffff` | Primary text |
| Variable | `#e8e8e8` | Sidebar and toolbar text |
| Comment | `#b3b3b3` | Muted text and icons |
| Wheat | `#fae2c8` | Inline code, accent-surface text |
| Tan | `#d9b98c` | Secondary labels |
| Gold | `#ffb86c` | Warnings, links |
| Amber | `#ff9e3b` | Accent, focus, cursor, active search match |
| Red | `#ff6b6b` | Errors |
| Green | `#b9d665` | Updates |

## Remove

Pick any built-in theme in **Settings → Appearance**, or hover **Catthode** and use the remove action.

## License

MIT
