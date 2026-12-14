# Pandion

A fast, classic programmer's text editor for Linux and Windows, in the
style of the lightweight Windows editors of the early 2000s. It has tabbed
documents, a document list, a clip library, keystroke macros, external tools
with clickable output, find in files, side-by-side compare, log-file
following and a dark theme.

This repository only holds downloads. Get them from
[Releases](https://github.com/lusoman/pandion-releases/releases).

## Linux (AppImage)

One file, with nothing to install:

```sh
chmod +x Pandion-1.0.0-x86_64.AppImage
./Pandion-1.0.0-x86_64.AppImage [files...]
```

It runs on 64-bit (x86_64) Linux from about 2021 onwards (glibc 2.34+): Ubuntu
22.04+, Linux Mint 21+, Debian 12+, Fedora 35+ and similar. It works on both
Wayland and X11 desktops, and doesn't need `libfuse2`.

Settings are kept in `~/.config/pandion`.
