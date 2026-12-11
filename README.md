# Crest Launcher UI

Static HTML/CSS/JS mockups for the Crest Launcher desktop interface. There is no build step, no framework, and no backend — every screen is a self-contained document with inline styles, inline scripts, and embedded images.

## Screens

| File | Screen |
| --- | --- |
| `main.html` | Play/home: launch button, news, changelog, recent servers, console |
| `account.html` | Home page with the accounts drawer open |
| `settings.html` | Home page with the settings modal open |
| `skins.html` | Skin browser with search, tabs, pager, and preview panel |
| `server.html` | Server browser with cracked filter, search, pager, and console |
| `modpage.html` | Mod discovery with search and filter sidebar |

The mockups are desktop-only and are designed around a minimum viewport of **1180 × 700**.

## Merged prototype

A single-page version of all six screens lives on the `merge-html` branch in `index.html`. It combines the shared shell, adds hash-based navigation (`#play`, `#mods`, `#skins`, `#servers`), and makes the accounts drawer and settings modal available from every screen.

```bash
git switch merge-html
python3 -m http.server 8000
```

Then open <http://localhost:8000/index.html>.

Notes:

- No hosting or deployment setup is included.
- State is in-memory only; settings and accounts reset on refresh.
- The launch button runs a short simulated progress sequence — it does not launch Minecraft.
- Google Fonts are loaded from the network; everything else is embedded.

## Repository layout

```
account.html      standalone account mockup
main.html         standalone home mockup
modpage.html      standalone mods mockup
server.html       standalone servers mockup
settings.html     standalone settings mockup
skins.html        standalone skins mockup
design/           Figma PNG/SVG exports (reference only)
```

The `design/` directory contains the original Figma exports. It is large and is not referenced by any of the HTML screens.
