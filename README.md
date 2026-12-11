# 🎲🎲 GNU Backgammon (╰•̀ω•́╯) 2D & 3D postsonde Dark Theme Bundle
> **⚡ RAW INTERFACE // postsonde·**
> 
>  A curated collection of **17 custom dark mode board themes** for **GNU Backgammon (`gnubg`)** — crafted for high contrast, low eye strain, and vibrant lighting. 

![GNU Backgammon 3D Dark Themes Preview](preview-3d.gif)

<br> 

> **Works seamlessly in both 3D OpenGL and classic 2D board modes!**


![GNU Backgammon 2D Dark Themes Preview](preview-2d.gif)

> **Author:** [postsonde](https://postsonde.github.io)  
> **License:** GNU General Public License v3.0 (GPLv3)  
> **Tested on:** GNU Backgammon `1.08.003` (Verified GUI Import, 3D & 2D Mode)


---

## 🎨 Included Themes (17)

| # | Theme Name | File | Board Base | Chequers (P1 / P2) | Vibe / Palette |
| :- | :--- | :--- | :--- | :--- | :--- |
| 01 | **Dracula 3D** | `dracula_3D` | `#282A36` | Purple & Ivory | Classic Dracula Dark |
| 02 | **Nord 3D** | `nord_3D` | `#2E3440` | Frost Blue & Sand | Cool Arctic Slate |
| 03 | **Gruvbox 3D** | `gruvbox_3D` | `#282828` | Copper & Cream | Warm Retro Earth |
| 04 | **Tokyo Night 3D** | `tokyo-night_3D` | `#1A1B26` | Sapphire & Coral | Deep Midnight Neon |
| 05 | **Catppuccin Mocha 3D** | `catppuccin-mocha_3D` | `#1E1E2E` | Lavender & Peach | Soft Pastel Dark |
| 06 | **Monokai Pro 3D** | `monokai-pro_3D` | `#2D2A2E` | Ice Cyan & Amber | Modern Charcoal |
| 07 | **Solarized Dark 3D** | `solarized-dark_3D` | `#002B36` | Teal & Parchment | Deep Ocean Petrol |
| 08 | **Synthwave 84 3D** | `synthwave-84_3D` | `#241B2F` | Neon Cyan & Magenta | 80s Cyber Violet |
| 09 | **Everforest 3D** | `everforest_3D` | `#232A2E` | Sage & Warm Sand | Calm Moss & Forest |
| 10 | **Rose Pine 3D** | `rose-pine_3D` | `#191724` | Foam & Rose Gold | Plum Twilight |
| 11 | **Kanagawa 3D** | `kanagawa_3D` | `#1F1F28` | Wave Blue & Sakura | Ink Indigo |
| 12 | **Obsidian Ember 3D** | `obsidian-ember_3D` | `#261C1A` | Ember & Ivory | Dark Mahogany |
| 13 | **Matrix Terminal 3D** | `matrix-terminal_3D` | `#0D110E` | Phosphor Green & Silver | CRT Hacker Terminal |
| 14 | **One Dark 3D** | `one-dark_3D` | `#282C34` | Sky Blue & Gold | Atom Graphite |
| 15 | **Ayu Mirage 3D** | `ayu-mirage_3D` | `#1F2430` | Amber & Ice Cyan | Deep Navy Slate |
| 16 | **Crimson Velvet 3D** | `crimson-velvet_3D` | `#241318` | Champagne & Ivory | Royal Burgundy |
| 17 | **Turkuaz 3D** | `turkuaz_3D` | `#12132A` | Electric Turquoise & Orange | Vivid Indigo-Violet |

---

## 🚀 Installation

### Option 1: Download Release Archive (`.tar.gz`) & Import via GUI
1. Download `gnubg-3D-postsonde-dark-theme-bundle.tar.gz` from the **[Releases](../../releases)** page and extract it:

![Bash](https://img.shields.io/badge/Bash-000000?logo=gnubash&logoColor=50FA7B)
![Shell](https://img.shields.io/badge/Shell-50FA7B)
   
   ```bash
   tar -xzvf gnubg-3d-dark-themes-v1.0.tar.gz
   ```
3. Open **GNU Backgammon**.
4. Go to **Settings → Board Appearance...** (`Einstellungen → Brett-Darstellung...`).
5. Click **Import...** (`Importieren...`) and select any `.xml` file from the extracted folder.
6. Switch freely between **3D** and **2D** display modes — every palette is tuned for both.
7. Click **Save** (`Speichern`) to keep the theme permanently.

---

### Option 2: Clone Repository & Import All Themes at Once (Linux / macOS)
If you want all 17 themes available immediately in your `~/.gnubg/boards.xml`:

![Bash](https://img.shields.io/badge/Bash-000000?logo=gnubash&logoColor=50FA7B)
![Shell](https://img.shields.io/badge/Shell-50FA7B)

```bash
git clone https://github.com/postsonde/gnubg-3D-dark-theme-bundle.git
cd gnubg-3D-dark-theme-bundle

# Backup existing boards.xml (if present)
cp ~/.gnubg/boards.xml ~/.gnubg/boards.xml.bak 2>/dev/null || true

# Merge all 17 themes into ~/.gnubg/boards.xml
mkdir -p ~/.gnubg
{
  echo '<?xml version="1.0" encoding="UTF-8"?>'
  echo '<board-designs>'
  awk '/<board-design>/,/<\/board-design>/' *.xml
  echo '</board-designs>'
} > ~/.gnubg/boards.xml
```

---

## 📄 License

* [![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)  **🄯** ![All Lights Returned](https://img.shields.io/badge/All%20Lights%20Returned-D4AF37) **©** [postsonde](https://postsonde.github.io)·

---

<p align="center"><code>Status: Active | postsonde.github.io | License: GNU GPLv3 | Simulated Gemini/Web Hybrid</code></p>
