# Pytopia style v1

Every Pytopia teaching artifact (pages, slides, dashboards, diagrams) uses this style.
Source: Ali's "Search pages · warm restyle" design (ApplyLink). Tokens and components live in
[`pytopia.css`](pytopia.css); inline the whole file in each artifact's `<style>` (artifacts can't load
CSS from GitHub). Load Plus Jakarta Sans 500–800 from Google Fonts.

Live example: the course home page, https://claude.ai/artifact/1sNwdGDorFcDvwewBXbnNM

## Principles
- Visuals first. One custom picture or diagram per idea; text only where it is needed.
- Warm off-white ground, one ink colour, deep teal for actions, peach for "stubs" and warm surfaces.
- Bright "sentence" colours mark meaning: one colour per concept, reused for its words, icons, chips and charts.
- Big, rounded, soft: cards 24px radius, rows 20px, controls 14px or full pill. Hairline borders, soft shadows.

## Colour tokens
| Token | Light | Use |
|---|---|---|
| `--bg` | `#fbfaf9` | page ground |
| `--surface` | `#ffffff` | cards, tickets, inputs |
| `--ink` | `#14201c` | text |
| `--muted` | `#5b6b64` | labels, secondary text |
| `--teal` | `#0d8f80` | logo tile, route lines, dots |
| `--teal-deep` | `#0a6f63` | primary buttons, links, "current" |
| `--mint` | `#bfe5de` | soft teal fills, tag heads |
| `--peach` | `#e3a98d` | ticket stubs (16% on white = `--stub`), warm blob |
| `--clay` | `#b8432a` | to-do, deadlines |
| `--amber` | `#b45309` | soon / warning text |
| `--sun` | `#f6c453` | tag head for "now" |
| `--c-indigo` | `oklch(.585 .233 277)` | concept colour 1 |
| `--c-pink` | `oklch(.656 .241 354)` | concept colour 2 (Slides) |
| `--c-orange` | `oklch(.705 .213 48)` | concept colour 3 (Dashboards) |
| `--c-green` | `oklch(.723 .219 150)` | concept colour 4 (Interactive pages) |
| `--c-violet` | `oklch(.606 .25 293)` | AI / Claude |
| `--c-blue` | `#3b82f6` | concept colour 5 (Diagrams) |

Borders: `rgba(20,32,28,.07–.10)`. Shadow: `0 16px 40px rgba(20,32,28,.06)`.
No dark theme: pages always use the warm light ground, even when the viewer is in dark mode.

## Type
Plus Jakarta Sans. Sentence headline 44px / 800 / line-height 1.45 / -0.02em. Section 22px / 800.
Card title 18px / 800. Big figure 34px / 800. Body 16px / 500. Labels 13–14px / 600, muted. Sentence case, no all-caps eyebrows.

## Components (classes in pytopia.css)
- `.blobs` two blurred blobs (sage + peach) behind the top of the page.
- `.top` header: teal logo tile, text nav with teal underline on the current item.
- `.chip` grey pill for a short fact. `.deg` small tinted chip (`--c` sets its colour).
- `.t-sentence` + `.w` the big sentence with coloured, dashed-underlined words (`style="--c:var(--c-pink)"`).
- `.btn`, `.btn.primary` (deep teal pill), `.icon-btn`, `.link-arrow`.
- `.ask` pill input with violet sparkle and round deep-teal send button.
- `.tile` tinted square holding a stroke icon.
- `.card`, `.card.warm` (peach), `.dotted-head`, `.list-row`, `.row` (list item with columns).
- `.ticket` (only for dated things such as deadlines or events, never for session or lesson cards; Ali 2026-12-07) white top + notched corners + dotted tear line (6px dots fully inside the stub, 3px from its top edge) + peach `.tk-stub`; `.ticket.ghost` for a placeholder.
- `.ctag` calendar tag (DEC / 7), also used as a session tag (S / 01).
- `.segs` segment progress, `.bar` thin percentage bar.

Icons: 2px stroke, round caps and joins (Lucide style), coloured with a concept colour.
