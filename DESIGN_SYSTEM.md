# Terracotta & Cotton — AhamStree Design System

Brand direction for AhamStree as an independent Indian textile house, not a
generic ethnic-wear store. Restraint over decoration: the products, not the
UI, provide the visual richness. This supersedes the earlier "Indigo Loom"
direction — the palette changed, the shape/elevation/anti-pattern rules
below (still the original rationale) did not.

## Colour tokens

All colours are CSS custom properties in `assets/styles.css` `:root`. Never
hardcode a hex value in a component — add or reuse a token instead.

| Token | Hex | Role |
|---|---|---|
| `--brand-signature` | `#C65B36` | Lead brand colour — decorative accents, "new"/sale highlights, star ratings. Large text/graphical use only (4.1–4.2:1 contrast) — never small body text or button fills (`--color-accent`) |
| `--brand-primary` | `#A24428` | Purchase actions, links, selected states — the deeper terracotta used wherever text-sized contrast matters (`--color-action`) |
| `--brand-primary-hover` | `#80351F` | Hover/active state on buttons and links (`--color-action-hover` / `--color-action-dark`) |
| `--brand-secondary` | `#315D43` | Bottle green — announcement bar, footer, craftsmanship/editorial sections. Used selectively, not as a second primary (`--color-brand`) |
| `--background` | `#FFFCF7` | Main site background (`--bg`) |
| `--surface` | `#FFFFFF` | Header, cards, inputs, drawers — functional surfaces |
| `--surface-secondary` | `#F4E5D7` | Soft clay — editorial sections, subtle visual separation, used sparingly (`--bg-warm`) |
| `--text-primary` | `#2B241E` | Deep brown — headings, product names, primary text (`--text`) |
| `--text-secondary` | `#6B5F52` | Muted brown — descriptions, supporting info (`--text-light`) |
| `--text-inverse` | `#FFFFFF` | Text on filled/dark surfaces |
| `--border` | `#E6DED5` | Decorative dividers (low-contrast by design, ~1.3:1 — see Accessibility below) |
| `--border-input` | `#6B5F52` | Form input borders — needs real contrast as an interactive boundary (6.2:1) |
| `--success` / `--error` / `--warning` / `--info` | `#315D43` / `#B42318` / `#946200` / `#245C8A` | Semantic states, independent of brand colour |

Distribution: white/warm-white backgrounds dominate; signature terracotta is
for brand identity and occasional decorative accents, not every heading, icon
or border; bottle green stays selective (announcement bar, footer,
craftsmanship sections); soft clay is sparing, for editorial separation only.
Don't alternate background colours mechanically between sections, and don't
introduce gradients, gold accents or other arbitrary colour variations beyond
this table.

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

- Original burgundy/rust/gold palette (`#5F1D28`, `#b5502f`, `#b8863b`), then
  the cooler Indigo Loom palette it was replaced with — both superseded by
  the Terracotta & Cotton tokens above. A handful of leftover `#ffd700` gold
  accents (sale/new-arrivals hero badges) survived the first repaint and were
  caught and fixed in this pass.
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
- Footer background gradient — flattened to a solid colour (now Bottle Green).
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

## Listing / PDP information architecture (sections 8–9 of the brief)

Audited against the brief's explicit asks:

- **PDP accordions** — already replaced by a tab bar (`#infoTabBar` /
  `.pd-tabbar`, proper `role="tablist"`/`aria-selected` wiring) before this
  pass; no accordion-heavy PDP to fix.
- **Sticky mobile purchase bar** — already present (`#pdMobileBar` /
  `.pd-mobile-bar`), cleaned of glassmorphism in the chrome pass above.
- **Filter/scroll persistence across back-navigation** — `products.html` and
  `collection.html` already had this. `sale.html` had it but the pagination
  offset tracking was broken (re-fetching only one page's worth of items on
  back-nav instead of everything the shopper had already scrolled past, so
  the saved scroll position landed past the end of a shorter page);
  `search.html` had no scroll-restore at all. Both fixed to match the
  `products.html` pattern (`sessionStorage` keyed by full URL, storing both
  `scrollY` and the paging offset).

## Still generic / not yet addressed

This pass reworked the **shared chrome** that every page inherits
(`assets/styles.css`, `assets/ui.js` header/footer, buttons, cards, badges,
hero banner shell, filter drawer, mobile nav), the sitewide font swap and
tagline cleanup, and the listing/PDP IA items above. Still open:

- Homepage section copy and structure beyond the hero/category tiles
  (brand-story section, product-discovery layout).
- Cart/checkout/account page-specific styling beyond what the shared
  tokens already cascade into (audited — already token-driven and
  restrained, no gradients/shadows/glassmorphism found needing removal).
- Any further "generic AI copy" audit beyond the one flagged phrase found
  sitewide ("Eternally Elegant"). A full copy pass per page is still open.

## Testing & verification (Phase 5)

- **Functional regression** — ran the existing Playwright suite (`tests/`)
  against this branch's local site. 114 passed, 40 skipped, 3 failed — all
  3 failures pre-date this redesign and are unrelated to it: a stale sold-out
  product fixture, an admin print-labels page the test checks for `<canvas>`
  elements that the current code renders as `<img>` instead, and a filter-chip
  test calling `.check()` directly on a radio input that's intentionally
  visually-hidden (1px-clipped) for accessibility, instead of clicking the
  visible chip label. No regressions from this redesign's CSS/JS changes.
- **WCAG 2.2 AA contrast** — computed relative-luminance contrast ratios for
  every rendered token pair (body text, buttons, footer/topbar text, links).
  All pass 4.5:1 for normal text / 3:1 for large text. `--color-neutral-border`
  against the main background sits around 1.3:1, same as the previous palette's
  border colour (~1.33:1) — not a regression, but a pre-existing low-contrast
  divider that's purely decorative on cards; it would only matter under WCAG
  1.4.11 for an interactive control boundary (e.g. `.input`), and that was
  already true before this redesign.
- **Focus-visible** — the sitewide `:focus-visible{outline:2px solid
  var(--focus-ring)}` rule uses `outline`, not `box-shadow`, so removing
  box-shadows elsewhere didn't weaken it. Checked outline contrast against
  every background it appears on (light surfaces, footer, topbar, lightbox,
  toasts) — all comfortably clear 3:1.
- **Palette swap (Indigo Loom → Terracotta & Cotton)** — user feedback was
  that Indigo Loom read too cold and flat. Replaced every token with the
  approved Terracotta & Cotton set (hex values supplied directly), re-verified
  contrast for all 18 rendered pairs (body text, buttons, links, badges,
  semantic states, footer/announcement text) — all pass, with the deeper
  `--brand-primary` used instead of `--brand-signature` anywhere text is
  small or on a button, per the explicit brief note that the signature shade
  (4.1–4.2:1) isn't safe at that size. Found and fixed a handful of small-text
  spots still using the signature shade from the first pass (price labels,
  star ratings, "new"/sale badges) that needed the same swap. Also caught two
  leftover `#ffd700` gold accents (sale hero badge/heading, new-arrivals badge
  dot) that survived the original Indigo Loom repaint untouched — not part of
  either approved palette, now replaced.
- **Deeper sweep after user flagged "pending areas"** — a targeted grep across
  every non-admin page and asset found a second layer of leftovers neither
  redesign pass had reached: a hardcoded beige gradient placeholder
  (`collections.html`), inline JS-set status colours on PDP/account/profile/
  checkout/orders/track pages (delivery-check, connected/linked, order &
  payment status, discount amount) that used ad-hoc hex instead of the new
  `--success`/`--error`/`--warning`/`--info` tokens, a draft-notice banner on
  terms/privacy/cookies still in old amber, and — unrelated to colour —
  several pill-shaped (`border-radius: 999px`/`40px`) badges and chips (sale/
  blog/new-arrivals hero eyebrows, order status badges, a coupon badge, search
  quick-links) that the original "no pill badges" cleanup had missed outside
  `assets/styles.css`. All now aligned; `review.html` has unrelated pre-existing
  uncommitted edits and was left alone — its 3 old gold/neutral star-rating
  colours are flagged here, not fixed, pending the user's own changes there.

Treat the current state as the foundation checkpoint, not the finished
redesign.
