# Warlock Orca Dark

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

Optional: set the terminal **Font family** to Geist Mono.

## The palette

| Role | Color |
|---|---|
| Chat, sidebar, right panel, tab bar, status bar, terminal | `#141414` |
| Full pages (Tasks, Automations, Settings) | `#0a0a0a` (see below) |
| Hairlines (status bar, panel edges, dividers, tab separators) | `#191919` |
| Text: primary / secondary / tertiary | `#d4d4d4` / `#8f8f8f` / `#838383` |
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
edge, the outline on the selected row in pickers, and some sidebar card borders. Orca lifts the chat 5% toward the text color and paints full pages (Tasks, Automations, Settings) on the raw base,
so the two always differ by about 10 steps. The theme lands the chat exactly on the panel color; full pages sit
10 steps darker. Making every screen identical needs a one-line change in Orca (let themes set the chat lift).

## Licenses

- Theme: MIT.
- Instrument Sans: SIL Open Font License 1.1, © The Instrument Sans Project Authors. See `fonts/OFL.txt`.
