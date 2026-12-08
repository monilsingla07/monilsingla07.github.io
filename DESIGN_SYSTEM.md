# The Indigo Loom — AhamStree Design System

Brand direction for AhamStree as an independent Indian textile house, not a
generic ethnic-wear store. Restraint over decoration: the products, not the
UI, provide the visual richness.

## Colour tokens

All colours are CSS custom properties in `assets/styles.css` `:root`. Never
hardcode a hex value in a component — add or reuse a token instead.

| Token | Hex | Role |
|---|---|---|
| `--color-handloom-indigo` | `#263F50` | Primary brand colour — buttons, links, selected state (`--color-action`) |
| `--color-cotton-white` | `#FCFAF6` | Main background (`--bg`) |
| `--color-vermilion` | `#B64E32` | Signature accent — used sparingly for "new"/sale highlights, star ratings, selected emphasis (`--color-accent`) |
| `--color-pale-sage` | `#D9DFD9` | Secondary surfaces, subtle separation |
| `--color-charcoal` | `#242624` | Primary text (`--text`) |
| `--color-secondary-text` | `#656963` | Supporting text (`--text-light`) |
| `--color-pure-white` | `#FFFFFF` | Functional surfaces (cards, inputs) |
| `--color-neutral-border` | `#DDDED8` | Dividers, borders, inputs (`--border`) |
| `--color-deep-indigo` | `#1B303E` | Hover states, footer background |

Target distribution (excluding product photography): ~70% Cotton White /
neutral, ~15% Handloom Indigo, ~8% Charcoal, ~5% Pale Sage, ~2% Vermilion.
Vermilion is a signature accent — if it starts showing up on more than a
handful of elements per page, pull it back.

## Typography

- Headings: **Libre Caslon Text** (`--font-heading`) — editorial serif, used
  for h1–h6, product titles on PDP, section titles.
- Body / UI: **Inter** (`--font-body`) — nav, buttons, product copy, forms.
- Devanagari brand mark / printed labels: **Noto Sans Devanagari** — unchanged,
  do not touch. It's load-bearing for `assets/print-engine.js` canvas text
  measurement (`fitText`) and `print-labels.css`; swapping it risks breaking
  label/invoice layout, which is out of scope for a visual redesign.
- No more than two Latin families. Avoid introducing a third without a
  specific editorial reason.

## Shape & elevation

- Radius scale is now near-rectangular: `--radius-sm/md: 2px`, `--radius-lg: 3px`.
  Circular shapes remain only where functional (icon buttons, carousel dots,
  the WhatsApp floating button) — never as decorative pill-shaping on cards,
  badges or buttons.
- Shadows are minimal by design: `--shadow-xs: none`, `--shadow-sm/md/lg` are
  1–4px, low-opacity. Prefer a 1px border or background-colour change for
  hover/active state over adding elevation.
- No glassmorphism. `backdrop-filter: blur()` was removed from the header,
  mobile nav drawer, filter drawer, floating CTA, PDP sticky bar and card
  components. It remains only on the full-screen image lightbox, where
  dimming the page behind an opened photo is the actual job of the blur.

## What was removed and why (don't reintroduce these)

- Burgundy/rust/gold palette (`#5F1D28`, `#b5502f`, `#b8863b`) — replaced by
  the Indigo Loom tokens above.
- Decorative noise/grain SVG overlays and repeating scan-line textures on
  the hero banner — pure texture, no function.
- Hero "deco" shapes (ornamental corner frames, diagonal stripe overlay,
  dot-grid pattern) per slide — decorative only, removed.
- The glass panel (`backdrop-filter: blur`) sitting behind hero headline
  text — the existing dark gradient over the photo already provides
  legibility; a frosted-glass box behind it was redundant decoration.
- The gradient "sparkle line" under every `.section-title` and across the
  top of the footer — a repetitive decorative flourish with no function.
- The oversized quote-mark glyph (`.t-quote-icon`) on testimonial cards —
  decorative, not functional.
- Footer background gradient — flattened to a solid Deep Indigo.
- Button gloss overlay (`::after` gradient sheen) and the lift-on-hover +
  heavy-shadow treatment on buttons and product cards — replaced with a
  simple colour/border change on hover.
- Pill-shaped (`border-radius: 999px`) product badges — now small
  rectangular tags (`2px` radius), consistent with the shape scale above.
- Generic footer tagline "Eternally Elegant" — removed site-wide (30 pages +
  `assets/ui.js`). Don't add a replacement flourish line; the wordmark
  alone is the better, more restrained choice per the brand brief. (The
  physical receipt footer in `assets/thermal-printer.js` is untouched — it's
  print output, not on-screen UI, and out of scope here.)

## Still generic / not yet addressed

This pass reworked the **shared chrome** that every page inherits
(`assets/styles.css`, `assets/ui.js` header/footer, buttons, cards, badges,
hero banner shell, filter drawer, mobile nav) plus the sitewide font swap
and tagline cleanup. It has not yet gone page-by-page for:

- Homepage section copy and structure beyond the hero/category tiles
  (brand-story section, product-discovery layout).
- Product listing / PDP layout-level changes (filters UX, PDP info
  architecture) called for in sections 8–9 of the brief.
- Cart/checkout/account page-specific styling beyond what the shared
  tokens already cascade into.
- Any further "generic AI copy" audit beyond the one flagged phrase found
  sitewide ("Eternally Elegant"). A full copy pass per page is still open.

Treat the current state as the foundation checkpoint, not the finished
redesign.
