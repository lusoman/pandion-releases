# Pandion

A fast, classic programmer's text editor for Linux, in the style of the
lightweight Windows editors of the early 2000s. It has tabbed documents, a
document list, a clip library, keystroke macros, external tools with clickable
output, find in files, side-by-side compare, log-file following and a dark
theme.

This repository only holds downloads. Get them from
[Releases](https://github.com/lusoman/pandion-releases/releases).

## Ubuntu, Linux Mint, Debian (.deb)

For Ubuntu 24.04+, Linux Mint 22+ and Debian 12+. It uses your system's own Qt,
which apt installs for you:

```sh
sudo apt install ./pandion_1.0.4-1_all.deb
```

Pandion then appears in your applications menu. To remove it:
`sudo apt remove pandion`.

## Any Linux (AppImage)

One file, with nothing to install:

```sh
chmod +x Pandion-1.0.4-x86_64.AppImage
./Pandion-1.0.4-x86_64.AppImage [files...]
```

It runs on 64-bit (x86_64) Linux from about 2021 onwards (glibc 2.34+): Ubuntu
22.04+, Linux Mint 21+, Debian 12+, Fedora 35+ and similar. It works on both
Wayland and X11 desktops, and doesn't need `libfuse2`.

Settings are kept in `~/.config/pandion`.

## License

Copyright © 2026 lusoman. Pandion is free software, licensed under the GNU
General Public License, version 3 or (at your option) any later version. See
[LICENSE](LICENSE). It comes with ABSOLUTELY NO WARRANTY.

Both downloads contain Pandion's source code (it is written in Python). The
AppImage also bundles Python, Qt, PyQt6 and QScintilla; `THIRD-PARTY.md`
inside it lists their licences and where to get their source.
