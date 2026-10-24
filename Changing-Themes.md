# 🎨 Change theme & Basic Configuration Guide

Personalize your workspace with built-in preset themes or build your own custom color scheme using our **Custom Theme (CT)** engine.

---

## 🎭 Selecting Built-in Preset Themes

The editor comes bundled with several out-of-the-box themes designed for optimal contrast and aesthetic comfort.

To activate a preset theme, select Preferences → Select Themes then pick one of the follow themes:

| Preset Name | Description | Dominant Colors |
| :--- | :--- | :--- |
| `"Alabaster"` | Clean, minimal light mode with crisp porcelain background | Pure White, Soft Stone Gray, Ink Black | 
| `"Cinder & Ash"` | Dark volcanic theme with glowing ember accents | Charcoal, Warm Ash Gray, Ember Orange | 
| `"Vaporwave"` | Retro 80s neon aesthetic with vibrant synthwave gradients | Deep Purple, Cyber Magenta, Neon Cyan | 
| `"Matcha Latte"` | Soothing earthy green theme inspired by calm tea tones | Creamy Off-White, Forest Green, Soft Sage | 
| `"Crème Brûlée"` | Warm, cozy dessert palette with rich caramelized contrast | Dark Espresso, Custard Yellow, Caramel Gold | 

## 🖼️ Screenshot Examples

<table align="center">
  <tr>
    <td align="center"><img src="https://github.com/TheJakobe05/PHNX/blob/main/wiki-pictures/alabaster.png" alt="alabaster-theme" width="500"></td>
    <td align="center"><img src="https://github.com/TheJakobe05/PHNX/blob/main/wiki-pictures/cinderandash.png" alt="cinderandash-theme" width="500"</td>
    <td align="center"><img src="https://github.com/TheJakobe05/PHNX/blob/main/wiki-pictures/vaporwave77.png" alt="vaporwave77-theme" width="500"></td>
    <td align="center"><img src="https://github.com/TheJakobe05/PHNX/blob/main/wiki-pictures/matchalatte.png" alt="matchalatte-theme" width="500"></td>
    <td align="center"><img src="https://github.com/TheJakobe05/PHNX/blob/main/wiki-pictures/cremebrulee.png" alt="cremebrulee-theme" width="500"></td>
  </tr>
</table>


### 📝Example Config:
```ini
  selectedTheme = 3   # this will load the Vaporwave 77 theme
```

---

## 💎 Custom Theme (CT) Mode

Want full control over every background, caret, and panel tint? Switch to **Custom Theme** mode!

1. Set `"customTheme = "` in `PHNX.txt` to `1`:
```ini
  selectedTheme = 0   # this will allow the CT options to be loaded instead of the installed themes
  customTheme = 1   # this will make the editor load all of the CT options in the config file
```
2. Open your `PHNX.txt` in your home directory and define the custom variables that have the **`CT` prefix**.

---

## 🔄 Switching Themes at Runtime

You can dynamically swap themes without restarting the editor:

1. **Preferences:** Click Preferences then Select Theme to see all the themes`.
2. **Easter Egg Triggers:** Type `fallout` or `vault76` to load a fallout theme, or type `iddqd` to load a DOOM theme!

---

## 🛠 Advanced CT Configuration

For full developer documentation on variable mappings, alpha channel transparency values, and technical implementation details, visit the official **[CT Implementation Page](https://github.com/TheJakobe05/PHNX/wiki/CT-Implementation)**.