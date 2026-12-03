# House style

The look of the T-apps: an **espresso bar, warm paper, cream cards, rust and
peach**. It started as Thumpline's colours; Threeline's editor and landing page
are where it was first worked out in full.

**See it:** open `index.html`. It shows every colour, type size, button and
component, in light and dark, with a theme switch.

## Use it in a new app

Copy the two files next to the app's page (the apps are single files that work
offline, so copying beats linking) and load them before the app's own CSS:

```html
<link rel="stylesheet" href="tokens.css">
<link rel="stylesheet" href="components.css">
```

For an app that must stay one self-contained file, paste both into its
`<style>` instead. `tokens.css` alone is enough to get the colours and fonts;
`components.css` adds the bar, buttons, cards and fields.

A minimal app shell:

```html
<div class="bar">
  <span class="brand">Three<span>line</span></span>
  <div class="seg"><button class="btn on">Edit</button><button class="btn">Practice</button></div>
  <span class="spacer"></span>
  <button class="btn primary">Play</button>
</div>
<main class="wrap">
  <div class="card"><span class="label">Song</span> …</div>
</main>
```

Set `<meta name="theme-color" content="#2a2622">`, and in a PWA manifest use
`"theme_color": "#2a2622", "background_color": "#f4f1ea"`.

## The files

| File | What it holds |
| --- | --- |
| `tokens.css` | Colours, fonts, radii, shadows as CSS variables, light and dark |
| `components.css` | `.bar` `.brand` `.btn` `.seg` `.band` `.card` `.plate` `.sheet` `.field` `.mark` `.steps` `.dashes` `.badge` `.tip` and type classes |
| `index.html` | The style guide: every piece in use |

## The colours

| Token | Light | Use |
| --- | --- | --- |
| `--bg` | `#f4f1ea` | the page: warm paper |
| `--panel` | `#fffdf8` | cards and panels: cream |
| `--panel-2` | `#f7f2e9` | hover, inset |
| `--line` | `#ddd5c8` | borders |
| `--ink` | `#2a2622` | text |
| `--ink-2` | `#7a7066` | secondary text |
| `--accent` | `#b5532b` | rust: fills, focus, marks |
| `--accent-ink` | `#8a3b1c` | rust for small text and links |
| `--accent-soft` | `#f6e4da` | tints, "on" buttons |
| `--bar` | `#2a2622` | the espresso bar and bands |
| `--bar-ink` / `--bar-mute` | `#f4f1ea` / `#bdb3a6` | text on the bar |
| `--peach` | `#e9a27f` | the bold mark on dark |

Dark mode follows the system; `<html data-theme="light">` or `"dark"` forces
one. In dark mode the espresso goes all the way down and peach takes over from
rust as the accent.

## The rules

- **Espresso** for the top bar of every app. A landing page gets an espresso
  hero band and footer band, so it starts and ends dark.
- **Peach only on the espresso:** the main button, the second half of the
  wordmark, the one highlighted phrase.
- **Rust on paper:** fills, focus rings, step numbers, the playing note.
  Small text and links use `--accent-ink`.
- **One mark per page, one primary button per view.**
- **Music, charts and print stay on white** (`.sheet`), also in dark mode.
- **Wordmark:** bold, normal case, the name split in two, first part cream and
  second peach: Thump|line, Three|line, Tune|warp.
- **Type:** a book serif (`--display`) for headings and the eyebrow, the system
  sans for everything you read or click, monospace for values and keys.
  Bold sans headings are allowed too: Thumpline keeps them as part of its
  brand. Pick one per app and use it throughout.
- **Shape:** cards 12 px, fields 7 px, pill buttons on landing pages and bars.

## Contrast

Checked against WCAG AA (4.5:1 for normal text):

| Pair | Ratio |
| --- | --- |
| ink on paper | 13.3 |
| espresso on peach | 7.1 |
| bar-mute on espresso | 7.3 |
| white on rust | 5.0 |
| accent-ink on accent-soft | 6.3 |
| ink-2 on cream card | 4.8 |
| ink-2 on paper | 4.3 — use from 15 px up, or on a card |
| rust on paper | 4.4 — for marks and large text; links use accent-ink |

## Licence

MIT, see `LICENSE`.
