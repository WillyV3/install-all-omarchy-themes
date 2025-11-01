# install-all-omarchy-themes

Batch installer for all 74 community Omarchy themes.

## Installation

```bash
curl -o ~/.local/bin/install-all-omarchy-themes https://raw.githubusercontent.com/willyv3/install-all-omarchy-themes/main/install-all-omarchy-themes
chmod +x ~/.local/bin/install-all-omarchy-themes
```

## Usage

```bash
install-all-omarchy-themes
```

Installs all community themes from the [Omarchy extra themes page](https://learn.omacom.io/2/the-omarchy-manual/90/extra-themes) to `~/.config/omarchy/themes/`.

Features:
- Parallel cloning (10 concurrent)
- Shallow clones for speed
- Skips already installed themes
- Progress reporting

After installation, browse themes with `omarchy-theme-set`.
