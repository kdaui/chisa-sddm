# Chisa-SilentSDDM

A Chisa (Wuthering Waves) themed configuration for [SilentSDDM](https://github.com/uiriansan/SilentSDDM) - a highly customizable SDDM login manager theme.

Blur with clock:
![Blur Preview](blur.png)

Password prompt:
![Password preview](Password-part.png)

## Color Palette

| Element | Color |
|---------|-------|
| Highlight | `#D43A4A` (crimson red) |
| Accent | `#503A3F` (mauve-brown) |
| Text | `#E8D5CC` (warm cream) |
| Background | `#202533` (deep navy) |

## Prerequisites

Requires [SilentSDDM](https://github.com/uiriansan/SilentSDDM) installed.

## Installation

### Option 1: Automated Script (Recommended)

```bash
git clone https://github.com/kdaui/chisa-sddm.git
cd chisa-sddm
./install.sh
```

The script will:
- Check that SDDM and SilentSDDM are installed
- Offer to install SilentSDDM automatically if missing
- Copy theme files to the right locations
- Configure metadata.desktop to use the Chisa theme
- Ask to preview the theme (via SilentSDDM's test.sh)
- Ask before restarting SDDM

Options:
```bash
./install.sh --skip-test         # skip the test prompt
./install.sh --skip-sddm-restart # skip the restart prompt
./install.sh --skip-silent-install  # skip SilentSDDM install check
./install.sh --help              # show all options
```

### Option 2: Manual Installation

1. **Download the theme files:**
   ```bash
   git clone https://github.com/kdaui/chisa-sddm.git
   cd chisa-sddm
   ```

2. **Copy the configuration file to SilentSDDM:**
   ```bash
   sudo cp chisa.conf /usr/share/sddm/themes/silent/configs/
   ```

3. **Copy the background image to SilentSDDM:**
   ```bash
   sudo cp chisa.jpg /usr/share/sddm/themes/silent/backgrounds/
   ```

4. **Update SilentSDDM to use this configuration:**

   Edit `/usr/share/sddm/themes/silent/metadata.desktop` and change:
   ```
   ConfigFile=configs/default.conf
   ```
   to:
   ```
   ConfigFile=configs/chisa.conf
   ```

5. **Restart SDDM:**
   ```bash
   sudo systemctl restart sddm
   ```

## Customization

You can edit `chisa.conf` to customize:

- **Background**: Change `background = "chisa.jpg"` to any image in `backgrounds/`
- **Login position**: Change `position = "left"` to `"left"`, `"center"`, or `"right"`
- **Clock position**: Change `position = "center-left"` (options: `top-left`, `top-center`, `top-right`, `center-left`, `center`, `center-right`, `bottom-left`, `bottom-center`, `bottom-right`)
- **Blur intensity**: Change `blur = 32` (0 = no blur, higher = more blur)
- **Colors**: All colors are defined as hex values (e.g., `#D43A4A`)

For full customization options, see the [SilentSDDM Wiki](https://github.com/uiriansan/SilentSDDM/wiki).

## Credits

- **SilentSDDM**: [uiriansan/SilentSDDM](https://github.com/uiriansan/SilentSDDM) - The customizable SDDM theme framework this configuration is made with.
- **Chisa**: Character from Wuthering Waves by Kuro Games.
