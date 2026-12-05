# Warlock Orca

Two themes, **Warlock Orca Dark** and **Warlock Orca Light**, built on the same rules.

## Warlock Orca Dark

A quiet dark theme for [Orca](https://github.com/stablyai/orca). The whole app reads as one surface: one soft
charcoal, one faint hairline, gray type in three steps, no blue accents. Code uses two accents only (amber for
functions and types, mint for strings).

## Install

1. Install it from GitHub:

   ```
   orca plugin install ankurkakroo2/warlock-orca-dark
   ```

   It's a content-only plugin (colors and a font), so it installs without an approval prompt. Orca installs the
   newest version tag. To get later versions: `orca plugin update ankurkakroo2.warlock-orca-dark`.

   From a downloaded copy instead: unzip it and run `orca plugin install <path to the folder>`.
2. In **Settings → Appearance**:
   - **Dark theme:** Warlock Orca Dark
   - **IDE font:** Instrument Sans (it ships inside the theme, so nothing else to install)
   - **Terminal → Dark theme:** Warlock Orca Dark
   - **Terminal → Dark divider color:** `#1e1e1e` (this setting overrides the theme's pane divider)
   - **Chat UI → Match terminal interface:** on. Orca otherwise lifts the chat 5% lighter than everything else;
     with this on, the chat uses the theme's terminal colors and matches every other surface. The chat text then
     uses your terminal font.

Optional: set the terminal **Font family** to Geist Mono.

## The palette

| Role | Color |
|---|---|
| Every surface: chat, sidebar, right panel, full pages, tab bar, status bar, terminal | `#141414` |
| Hairlines (status bar, panel edges, dividers, tab separators) | `#191919` |
| Text: primary / secondary / tertiary | `#d4d4d4` / `#8f8f8f` / `#858585` |
| Selected row / hover in menus | `#212121` / `#262626` |
| Active tab | `#1c1c1c` fill, `#e4e4e4` text |
| Primary button | `#d4d4d4` fill, `#141414` text |
| Links and accent | `#8c8c8c` (underlined in chat) |
| Code accents | amber `#e8b87a`, mint `#9fd3c0` |

Every color passes Orca's own contrast rules, so Orca applies all of them. Orca rejects colors that fail its
rules and silently uses its defaults instead.

The UI font is Instrument Sans with regular text drawn at weight 450, so it stays sharp on a dark background.

## What a theme can't change

Orca draws a few outlines from a fixed share of the text color, which no theme can override: the message box
edge, the outline on the selected row in pickers, and some sidebar card borders. Without **Match terminal interface**, Orca lifts the chat about 10 steps lighter than every other surface; a theme
can't remove that lift.

## Warlock Orca Light

One very light cool gray, `#f6f7f8`, everywhere: chat, panels, full pages, tab bar, status bar and terminal.
In light mode Orca adds no chat lift, so every screen matches exactly, Settings included.

| Role | Color |
|---|---|
| Every surface | `#f6f7f8` |
| Raised things: message box, your messages, menus, code blocks | `#ffffff` |
| Selected row / active tab | `#e9eaeb` |
| Hover | `#eff0f0` |
| Hairlines | `#e6e6e8` |
| Text: primary / secondary / tertiary | `#25282c` / `#5f6368` / `#6b6f75` |
| Primary button | `#25282c` fill, `#f6f7f8` text |
| Links and accent | `#4a4f56` (underlined in chat) |
| Code accents | amber `#965a10`, teal `#1c7262` |

In **Settings → Appearance**: Light theme → Warlock Orca Light; Terminal → Light → Warlock Orca Light. Keep
Theme on **System** to follow macOS between the two.

## Licenses

- Theme: MIT.
- Instrument Sans: SIL Open Font License 1.1, © The Instrument Sans Project Authors. See `fonts/OFL.txt`.
