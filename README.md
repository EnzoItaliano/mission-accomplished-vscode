# Mission Accomplished for VS Code

Dark military theme for VS Code: matte black, smoked greys, and a crimson accent used sparingly. It uses the same palette as the [Mission Accomplished HyDE theme](https://github.com/EnzoItaliano/MissionAccomplished-HyDE), its kitty colors and its NvChad theme.

## Palette

| Role | Color |
|---|---|
| Background | `#0A0A0A` (editor), `#0F0F0F` (side bar, status bar), `#141414` (active tab, current line) |
| Text | `#D4D4D4`, bright `#EEE6E8` |
| Borders | `#1F1F1F` |
| Accent | crimson `#9E1B32`: active tab, buttons, badges. Selection uses `#52131F` |
| Keywords | `#C93A55` |
| Functions | steel `#7E9AAC` |
| Strings | olive `#8A9E6A` |
| Types | brass `#B8A26A` |
| Numbers, constants | khaki `#D1BD85` |
| Tags | `#DB6478` |
| Regex, namespaces | teal `#7EAAA6` |
| Decorators, macros | wine `#AE6A8E` |
| Comments | `#5C5C5C` italic |

The integrated terminal uses the same 16 ANSI colors as the kitty theme.

## Install

From a clone of this repository:

```sh
ln -s "$PWD" ~/.vscode/extensions/mission-accomplished-theme
```

Use `~/.vscode-oss/extensions` for VSCodium or Code - OSS. Then restart VS Code, open the Command Palette (`Ctrl+Shift+P`) → **Preferences: Color Theme** → **Mission Accomplished**.

Or build a `.vsix` file and install it:

```sh
npx @vscode/vsce package
code --install-extension mission-accomplished-theme-0.1.0.vsix
```

## Notes

- VS Code has no built-in window transparency, so the editor stays solid black, unlike kitty and rofi.
- Matching font and icons are up to you. Tela-style folder icons and a monospace font with italics both fit well.
