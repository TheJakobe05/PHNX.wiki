# Custom Theming (CT)

PHNX lets you create your own theme by defining colors and optional images in the `PHNX.txt` config file.  
All custom theme values use the `CT` prefix. Colors support hex with alpha; image options take file paths.

## Screenshot Examples

<table align="center">
  <tr>
    <td align="center"><img src="https://github.com/TheJakobe05/PHNX/blob/main/wiki-pictures/mtg-theme.png?raw=true" alt="mtg-theme" width="500"></td>
    <td align="center"><img src="https://github.com/TheJakobe05/PHNX/blob/main/wiki-pictures/aruthor-theme.png?raw=true" alt="aruthor-theme" width="500"></td>
    <td align="center"><img src="https://github.com/TheJakobe05/PHNX/blob/main/wiki-pictures/zelda-theme.png?raw=true" alt="zelda-theme" width="500"></td>
  </tr>
</table>


## How It Works

1. Open your config file (`PHNX.txt` in your home directory) via **Preferences → Open Config** or by editing it directly.
2. Set or change any of the `CT...` values.
3. Save the file.
4. PHNX automatically reloads the config and applies the custom theme.

You can also switch to the custom theme from **Preferences → Select Theme → Custom**.

## Color Format

| Format       | Example       | Description                    |
|--------------|---------------|--------------------------------|
| `#RGB`       | `#F0A`        | Short form                     |
| `#RRGGBB`    | `#FF00AA`     | Standard 6-digit               |
| `#RRGGBBAA`  | `#FF00AA80`   | 8-digit with alpha (last)      |

- Alpha is optional and comes **last** (`#RRGGBBAA`).
- Invalid colors fall back to black.

## Image & Wallpaper Options

| Property              | Type   | Description                                      |
|-----------------------|--------|--------------------------------------------------|
| `CTtextAreaWallpaper` | Path   | Full path to a background image for the editor   |
| `CTtextAreaEmblem`    | Path   | Full path to an emblem/logo drawn over the editor|
| `CTtextAreaWOE`       | `0`/`1`/`2`| `1` = show emblem, `2` = show wallpaper, `0` = disable them  |

- Paths can be absolute (recommended) or relative.
- Supported formats: PNG, JPG, JPEG, GIF, BMP, WebP.
- When `CTtextAreaWOE = 1`, the wallpaper is drawn behind the text and the emblem is centered (semi-transparent).
- Set `CTtextAreaWOE = 0` to turn the images off without deleting the paths.

## All CT Properties

| Property                          | Controls                              |
|-----------------------------------|---------------------------------------|
| `CTtextAreaBackground`            | Main editor background                |
| `CTtextAreaforeground`            | Main text color                       |
| `CTtextAreaCaretColor`            | Caret color                           |
| `CTtextAreaSelectionColor`        | Selection background                  |
| `CTtextAreaSelectedTextColor`     | Selected text color                   |
| `CTlineNumbersBackground`         | Line number gutter background         |
| `CTlineNumbersForeground`         | Line number text                      |
| `CTcurrentLineNumberForeground`   | Current line number                   |
| `CTstatusPanelBackground`         | Status bar background                 |
| `CTcolRowLabel`                   | Line/column label                     |
| `CTdocTypeLabel`                  | Document type label                   |
| `CTscrollbarTrack`                | Scrollbar track                       |
| `CTscrollbarThumb`                | Scrollbar thumb                       |
| `CTfileTreeNonSelectionColor`     | File tree background (unselected)     |
| `CTfileTreeSelectionColor`        | File tree selection background        |
| `CTfileTreeTextNonSelectionColor` | File tree text (unselected)           |
| `CTfileTreeTextSelectionColor`    | File tree text (selected)             |
| `CTfileTreeTitleBackground`       | File tree title bar background        |
| `CTfileTreeTitleForeground`       | File tree title text                  |
| `CTfileTreeDividerBackground`     | Split pane divider                    |
| `CTfileTreeBackground`            | File tree background                  |
| `CTfileTreeForeground`            | File tree foreground                  |
| `CTminiMapBackground`             | Minimap background                    |
| `CTminiMapViewport`               | Minimap viewport fill                 |
| `CTminiMapViewportBorder`         | Minimap viewport border               |
| `CTtextAreaWallpaper`             | Editor wallpaper image path           |
| `CTtextAreaEmblem`                | Editor emblem/logo image path         |
| `CTtextAreaWOE`                   | Enable wallpaper & emblem (`1`/`2`)   |

## Example Config

```ini
selectedTheme = 0
customTheme = 1

CTtextAreaBackground = #0A0F0A
CTtextAreaforeground = #39FF14
CTtextAreaCaretColor = #39FF14
CTtextAreaSelectionColor = #1A4D1A
CTtextAreaSelectedTextColor = #B6FF9C

CTlineNumbersBackground = #050805
CTlineNumbersForeground = #1E7A1E
CTcurrentLineNumberForeground = #FFB000

CTstatusPanelBackground = #050805
CTcolRowLabel = #FFB000
CTdocTypeLabel = #FFB000

CTscrollbarTrack = #050805
CTscrollbarThumb = #39FF14

CTfileTreeNonSelectionColor = #00000000
CTfileTreeSelectionColor = #1E501EB4
CTfileTreeTextNonSelectionColor = #39FF14
CTfileTreeTextSelectionColor = #FFB000
CTfileTreeTitleBackground = #050805
CTfileTreeTitleForeground = #39FF14
CTfileTreeDividerBackground = #FFB000
CTfileTreeBackground = #050805
CTfileTreeForeground = #39FF14

CTminiMapBackground = #0A0F0A
CTminiMapViewport = #39FF1450
CTminiMapViewportBorder = #39FF14

CTtextAreaWallpaper = C:/Users/yourusername/Wallpapers/PHNXWallpaper.jpg
CTtextAreaEmblem = C:/Users/yourusername/Wallpapers/PHNXEmblem.PNG
CTtextAreaWOE = 1