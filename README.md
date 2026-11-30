# markdown.datatype

A datatype for Markdown documents (`.md`, `.markdown`) on **AmigaOS 3.2**.
MultiView, and every other program that uses datatypes, shows such files the
way GitHub or the preview of VS Code show them: headings, lists, tables, code
with colours, pictures and links, not plain text with stars and hashes.

![A Markdown document in MultiView](screenshots/markdown-text.png)

## Download

markdown.datatype is on Aminet:
[util/dtype/markdown_dt](https://aminet.net/package/util/dtype/markdown_dt).
Version **1.2.1**, with everything below, is being prepared and will be
published there; the screenshots are from it.

If something looks wrong, please tell me: open an issue here, or write to
the address in the ReadMe of the package.

## What it shows

- Headings in six levels, **bold**, *italic*, ~~struck out~~, `code`,
  keys (`<kbd>`), `<mark>`, `<ins>`, `<sup>`, `<sub>`
- Bullet, numbered and task lists, nested (`1.` / `i.` / `a.` as on GitHub)
- Quotes, also inside list items, and GitHub alerts (`> [!NOTE]`, `[!TIP]`,
  `[!IMPORTANT]`, `[!WARNING]`, `[!CAUTION]`)
- Code blocks with syntax colours (C/C++, Python, JavaScript/TypeScript,
  Java/C#, Rust, Go, shell, SQL, Lua, PHP, 68k assembler) and a "Copy"
  button; long lines wrapped with a mark
- Tables with column alignment, and HTML `<table>`s
- Pictures (PNG with alpha, JPEG and whatever your picture datatypes read),
  scaled to the window, centred or in a line of text (badges, icons), also
  as links; **pictures from the web** (http, and https with AmiSSL 5)
- Links: web addresses open your browser (openurl.library, or a browser you
  name), `#heading` and HTML anchors scroll, `other.md#heading` opens the
  file at the heading, e-mail addresses, and links to programs (they ask
  before they start the program)
- `<details>` that open and close with a click, footnotes `[^1]`
- Text can be marked with the mouse, word by word, and copied as plain text
  with MultiView's "Copy"
- Entities, `:emoji:` short codes and, with TrueType fonts, colour emoji
- A preferences program, **MarkdownPrefs** (MUI)

| | |
|---|---|
| ![Lists](screenshots/markdown-lists.png) | ![Tables](screenshots/markdown-tables.png) |
| ![Code](screenshots/markdown-code.png) | ![Pictures](screenshots/markdown-pictures.png) |
| ![Pictures in a line of text](screenshots/markdown-inline-pictures.png) | ![Quotes and alerts](screenshots/markdown-alerts.png) |
| ![Links](screenshots/markdown-links.png) | ![Folding and footnotes](screenshots/markdown-folding.png) |
| ![Marked text](screenshots/markdown-selection.png) | ![MarkdownPrefs](screenshots/markdownprefs.png) |

The screenshots show `Demo/Demo.md` of the package in MultiView, on AmigaOS
3.2.3 (WinUAE, Picasso96).

Not supported: printing, math, mermaid (shown as code), SVG pictures (unless
you have a datatype for them).

## Requirements

Needed:

- AmigaOS 3.2 or newer (developed and tested on 3.2.3)
- 68020 or better

For the full display:

- **utf8rastport.library** from
  [EmojiGear](https://github.com/krabobmkd/EmojiGear) by krabobmkd (TrueType
  text and colour emoji). Without it the datatype uses the system fonts:
  headings are not larger and there are no emoji.
- TrueType fonts in `FONTS:_ttf/`: `DejaVuSans.ttf`, `DejaVuSansMono.ttf`,
  and `NotoColorEmoji32.ttf` for emoji
- picture.datatype 43 or newer and the datatypes of the picture formats
- A graphics card screen (RTG) in 15 bit or more is recommended

Optional: openurl.library for web links; a TCP/IP stack, and AmiSSL 5 for
https, for pictures from the web; MUI 3.8 or newer for MarkdownPrefs (the
settings are a text file too).

The ReadMe in the package has the details, and what happens when something
is missing.

## Installing

Unpack the archive from Aminet on the Amiga and double-click
`Install-markdown_dt`. It checks the requirements, installs the datatype
and the icon for `.md` files (from 1.2.1 on also MarkdownPrefs), and can
remove them again.
**Reboot** afterwards: an older version stays in memory until you do. Then
open `Demo/Demo.md` of the package in MultiView.

## Reporting a problem

The most useful report has three things: the Markdown (a few lines are
enough), what GitHub shows, and what the datatype shows. Please add your
AmigaOS version, the screen mode, and whether utf8rastport.library is
installed.

## Licence

markdown.datatype and MarkdownPrefs are **freeware**. You may use them free
of charge and pass the complete, unchanged package on; it must not be sold
or be part of a product that is sold without my permission. There is no
warranty of any kind: you use them at your own risk. The source code is not
published.

This repository holds only this README and the screenshots; the program is
distributed through Aminet. The screenshots and the README may be shown to
present the program, for example in software catalogues and reviews.

Not part of the package, each with its own licence:

- utf8rastport.library and EmojiGear, by krabobmkd
- MUI (muimaster.library), by Stefan Stuntz and the MUI team, needed only
  for MarkdownPrefs
- AmiSSL and openurl.library, used when they are installed
- the TrueType fonts (DejaVu, Noto Color Emoji)

The pictures of the demo document and the icons are drawn for this package.

Copyright © 2026 Serkan Dursun

## Thanks

To Ferrán for the reports and the test documents, and to the author of Dash
for the detailed comparison with GitHub.
