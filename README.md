<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Muhammer Taşçı — mechatronics engineering student, software and automation developer, Istanbul" width="100%">
</picture>

I study mechatronics engineering in Istanbul and write software: Windows desktop apps in C# / .NET, browser and AI automation in Python, web front ends in TypeScript. Most of what I build starts as a tool I need myself and ends up as one self-contained executable with no installer.

## Currently

- **Dosyaktar 2.3** — LAN file and game transfer for Windows. Six languages, eight themes, seven game stores, one 77 MB file.
- **Antigravity** — an agentic engineering core for Windows desktop automation. In private development.
- **B.Sc. Mechatronics Engineering** — in progress.

## Selected work

**Dosyaktar** — LAN transfer for Windows &nbsp;·&nbsp; `C#` `WPF` `.NET 8`

Moves files, folders and installed games between two Windows PCs on the same network. Files are split into 8 MB chunks and carried over 32 parallel TCP channels; devices pair with a 6-digit PIN, so there is no account and no cloud round trip. Seven game store libraries are scanned and the game is registered on the target machine. A phone can send and receive through its own browser. It ships as one self-contained `.exe` with six languages and eight themes, and the interface is measured at WCAG AA contrast.

<a href="https://github.com/muhammertasci11/Dosyaktar"><img src="https://raw.githubusercontent.com/muhammertasci11/Dosyaktar/main/docs/shots/en-games.jpg" width="100%" alt="Dosyaktar game library — seven stores, covers and sizes"></a>

[Download for Windows](https://github.com/muhammertasci11/Dosyaktar/releases/latest) &nbsp;·&nbsp; [Source](https://github.com/muhammertasci11/Dosyaktar) &nbsp;·&nbsp; [Website](https://muhammertasci11.github.io/Dosyaktar/)

## Toolbox

- **Desktop** — C# · .NET 8 · WPF
- **Automation** — Python · Playwright · LLM integration
- **Web** — TypeScript · Next.js · React
