# 🎨 Installing Custom Themes in PHNX

PHNX supports fully customizable and shareable community themes! This guide will walk you through how to install, structure, and apply custom themes to your editor.

---

## 📁 1. The Theme Directory

PHNX looks for installed themes in a specific directory inside your user home folder:

* **Windows:** `C:\Users\<YourUsername>\PHNX\installed-themes\`
* **macOS / Linux:** `/Users/<YourUsername>/PHNX/installed-themes/` *(or `~/.PHNX/installed-themes/`)*

If you don't see the `installed-themes` folder, you can create it manually, or PHNX will automatically generate it when it boots up.

---

## 🧩 2. Theme Folder Structure

Each theme must reside in its own dedicated subfolder under `installed-themes`. Inside that folder, you must include a `config.txt` file containing the theme's properties and a unique identifier (`CTthemeUUID`).

**Example Directory Tree:**

```text
PHNX/
└── installed-themes/
    └── Bed of Roses/
        ├── config.txt
        └── (optional assets, wallpapers, or emblems)
```

---

## 📄 3. Writing a Theme `config.txt`

Every theme requires a `config.txt` file. At a minimum, it must include a unique numeric **UUID between 1001 and 999999999** (`CTthemeUUID`) so PHNX can differentiate it from default built-in themes.

Here is a template you can use for a custom theme:

```ini
# --- THEME METADATA ---
CTthemeUUID = 8709310500

# --- EDITOR AREA COLORS ---
CTtextAreaBackground = #282c34
CTtextAreaforeground = #abb2bf
CTtextAreaCaretColor = #528bff
CTtextAreaSelectionColor = #3e4451
CTtextAreaSelectedTextColor = #ffffff

# --- LINE NUMBERS ---
CTlineNumbersBackground = #282c34
CTlineNumbersForeground = #4b5263
CTcurrentLineNumberForeground = #98c379

# --- STATUS BAR ---
CTstatusPanelBackground = #21252b
CTcolRowLabel = #abb2bf
CTdocTypeLabel = #61afef

# --- SCROLLBAR ---
CTscrollbarTrack = #282c34
CTscrollbarThumb = #4b5263

# --- FILE TREE / SIDEBAR ---
CTfileTreeBackground = #21252b
CTfileTreeForeground = #abb2bf
CTfileTreeNonSelectionColor = #5c6370
CTfileTreeSelectionColor = #61afef
CTfileTreeTextNonSelectionColor = #9da5b4
CTfileTreeTextSelectionColor = #ffffff
CTfileTreeTitleBackground = #1b1d23
CTfileTreeTitleForeground = #ffffff
CTfileTreeDividerBackground = #181a1f

# --- MINIMAP ---
CTminiMapBackground = #21252b
CTminiMapViewport = #3e4451
CTminiMapViewportBorder = #528bff

# --- Wallpaper or Emblem OPTIONS ---
CTtextAreaWOE = 0     # 0 = Neither, 1 = Emblem, 2 = Wallpaper
```

---

## 🚀 4. Step-by-Step Installation

1. **Download or Create** your theme folder containing your custom `config.txt`.
2. **Move the Folder** into your installed themes directory:
   `C:\Users\<YourUsername>\PHNX\installed-themes\<your-theme-name>\`
3. **Launch (or Restart) PHNX**. The editor will automatically scan the folder and register your theme into the menu.

---

## 🎛️ 5. Selecting Your Theme

You can activate your newly installed theme in two ways:

### Method A: Through the UI
1. Open PHNX.
2. Navigate to the top menu and select **Preferences > Select Theme > Installed Themes...**
3. Click on your theme's name in the list. It will apply instantly and automatically check itself.

### Method B: Through your Main `config.txt`
If you want your theme to change the theme through the main config, open your main configuration file at `C:\Users\<YourUsername>\PHNX\config.txt` and set the `selectedTheme` property to match your theme's `CTthemeUUID`:

```ini
selectedTheme = 8709310500
```

---

## 🛠️ Troubleshooting

* **My theme isn't showing up in the menu:** Ensure that your theme folder is placed directly inside `installed-themes/` and that it contains a valid `config.txt` file.
* **The editor crashes or ignores the theme:** Make sure your `CTthemeUUID` is a valid large number (greater than `1000`). Avoid using letters or symbols in the UUID field since PHNX parses it numerically.