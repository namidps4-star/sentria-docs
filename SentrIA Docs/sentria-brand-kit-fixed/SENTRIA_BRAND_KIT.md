# SentrIA Brand Kit

Source: extracted from the live site (sentria-home-git-newfeat-sentria.vercel.app), computed styles and CSS variables on `:root`. Use these values exactly. Do not invent new colors, fonts, radii or shadows. If a need is not covered here, ask.

## 1. Colors

Use these CSS variable names in code. Hex values are exact.

| Token | Hex | Use |
|---|---|---|
| `--ink` | `#0b0c08` | Main page background (near-black, warm) |
| `--ink-2` | `#10120b` | Alternate section background |
| `--ink-3` | `#15170d` | Cards, panels |
| `--ink-4` | `#1b1e10` | Raised surfaces, borders on dark |
| `--paper` | `#14150f` | Alternate dark surface |
| `--cream` | `#f5f3ea` | Primary text on dark |
| `--sand` | `#ece7d6` | Secondary light text, light surfaces |
| `--lime` | `#d6ff3f` | Brand accent: primary button, highlight bands, key words in headings |
| `--lime-deep` | `#9fcc1b` | Lime for text on light, hover states |
| `--lime-dim` | `#7c9a2a` | Muted lime, decorative only |
| `--coral` | `#ff5a4e` | Critical alert (red status) |
| `--amber` | `#ffb84d` | Warning alert (amber status) |
| `--muted` | `#969989` | Captions, labels, meta text |
| `--muted-l` | `#65685c` | Quiet text, dividers on dark |

Rules:
- Default page = `--ink` background, `--cream` text.
- Only one accent per view: `--lime`. Do not add blue, purple, teal or gradients.
- Alerts use `--coral` (critical) and `--amber` (warning). Do not use lime for alerts.
- Lime bands use `--ink` text on `--lime` background.
- Never place cream text on lime. Never place lime on sand.

## 2. Typography

| Role | Family | Weights | Notes |
|---|---|---|---|
| Display / H1, H2 | **Syne** | 700 | H1 ~86px desktop, line-height ~1.02, letter-spacing ~-0.03em |
| Body, UI, buttons, labels | **Poppins** | 400, 500, 600 | Body 19px / line-height 1.55 on hero, 15px buttons (600) |
| Wordmark / decorative | **Michroma** | regular | Only for the logo wordmark and giant brand graphics |
| Available, rarely used | Chillax | 300, 400, 600 | Declared on site, do not use unless asked |

Fallback stack: `Poppins, system-ui, -apple-system, "Segoe UI", sans-serif`. Syne fallback: `sans-serif`.

Labels and eyebrows: small caps style, uppercase, letter-spacing ~0.12em, color `--muted`.

## 3. Shape, spacing, controls

- Pill buttons: `border-radius: 999px`, padding `0 24px`, height ~48px.
- Cards and panels: `border-radius: 20px`.
- Small chips and tags: `border-radius: 2px` (square feel).
- Circles only for avatars and dots: `50%`.
- Page side padding: `clamp(20px, 4vw, 56px)`. Use `--pad`.
- Easing: `cubic-bezier(.2, .7, .2, 1)` for normal motion, `cubic-bezier(.76, 0, .18, 1)` for big transitions.
- Transition durations: 0.15s for hover, longer only for section reveals.

## 4. Components (exact)

**Primary button ("Book a demo →")**
- Background `--lime`, text `--ink`, Poppins 600, 15px, pill radius.
- Arrow `→` at the end of the label.

**Secondary link ("Read the FEFO guide")**
- Text `--cream`, underline on hover, arrow `→`.

**Ticker / marquee band**
- Full-width `--lime` band, `--ink` text, Syne 700, large size, bullets `•` as separators.

**Alert card**
- `--ink-3` background, radius 20px, status dot coral/amber, title Poppins 600, body `--muted`.

**Stat strip**
- Lime band, three stats. Number in Syne 700, label uppercase, body Poppins.

**Feature block**
- Title Syne or Poppins 600, body `--muted`, then "You import:" line in `--cream`, then a "What you see" panel (ink-3, lime dot).

## 5. Logo

- Mark: lime-and-cream circle with a smaller ink dot offset (see nav). Do not redraw. Use the existing SVG from the site.
- Wordmark: "SentrIA" in Michroma on dark, lime variant for footers.
- Clear space: at least the height of the "S" on all sides.
- Never place the lime logo on lime.

## 6. Do / Don't for Claude

Do:
- Use only the tokens and fonts above.
- Use `--ink` backgrounds with `--cream` text by default.
- Use `--lime` for the one primary action per screen.
- Reuse the pill button and the card radius.
- Ask before adding any new color, font or icon style.

Don't:
- Invent palettes, gradients, shadows or glassmorphism.
- Use white backgrounds for the main product.
- Use Inter, Roboto or system fonts as headings.
- Use emojis or extra icon sets. Use the arrow `→` and the bullet `•` only.
- Use red for anything except critical alerts (`--coral`).

## 7. Content tone (short)

- Short sentences. Verbs first. "Order today." "Sell first or return."
- Numbers in figures: "4d", "18d", "32 boxes", "96,000 FCFA".
- No jargon without a one-line definition. FEFO = "first expired, first out".
- Currency: EUR for home pricing (€99/month). FCFA for African pharmacy copy. Do not mix on one page without a label.

## 8. Open items (confirm before using as final)

- Pricing currency: EUR on home, FCFA on the pharmacy page. Choose one per market.
- Logo SVG: not extracted here. Use the file from the repo, not a redraw.
- Michroma and Chillax: confirm they are licensed for production use.
