# askshubh.com — Design System (current site)

Reverse-engineered from the live site (https://www.askshubh.com/) on 11 Dec 2026, for the migration rebuild.

**How these values were captured:** colors were sampled pixel by pixel from high-resolution screenshots of the live site. The fonts were identified by rendering candidate typefaces side by side with the live text. The site is a Next.js build with hashed CSS, so the source stylesheet wasn't readable from outside. Hex values are accurate to roughly ±2 per channel; sizes are approximate (measured from a 1440 px wide viewport). If you get access to the repo, confirm against `globals.css` / `tailwind.config`.

---

## 1. Brand feel

Premium, mystical and editorial. A deep plum-black night sky with antique gold accents and warm cream type. Display type is a soft, high-contrast serif with italic emphasis. UI and body text are a neutral sans in uppercase with wide tracking. Generous whitespace, hairline borders, pill buttons. The site switches to a light cream "parchment" theme for the content-heavy sections (Readings grid, FAQ, legal pages).

---

## 2. Color palette

### Dark theme (default: Home hero, Cosmic Map, Planets, About, Contact, Booking, Blog, footer)

| Token | Hex | Use |
|---|---|---|
| `--night` | `#140008` | Page background (deep plum-black) |
| `--night-2` | `#150109` | Background variant / body |
| `--night-raised` | `#1F090A` | Button fill, raised surfaces |
| `--line-dark` | `#27141B` | Hairline dividers (About stats rule) |
| `--line-dark-2` | `#38262B` | Input borders, wheel rings |
| `--footer-rule` | `#210D15` | Footer top border |
| `--gold` | `#D4AF37` | **Primary accent**: logo "Kour", eyebrows, pills, stat numbers, planet orbs |
| `--gold-soft` | `#E9CE8E` | Italic display emphasis ("*cosmic pattern*"), wheel labels |
| `--gold-border` | `#664B1B` | Outline on pill buttons (≈ gold at 40% opacity on night) |
| `--cream` | `#F3EBDD` | Headings, logo caps, button text |
| `--text-muted` | `#A59993` | Body copy on dark |
| `--text-nav` | `#B0A59C` | Nav links |
| `--text-subtle` | `#847673` | Planet themes, footer links, small labels |
| `--text-faint` | `#6D5E5D` | Footer tagline |
| `--text-ghost` | `#574749` | Copyright line |

### Light theme (Readings section, FAQ, Privacy, Refund)

| Token | Hex | Use |
|---|---|---|
| `--parchment` | `#F7F3ED` | Page background (alt `#F8F4EE`) |
| `--parchment-cell` | `#E1DCD6` | Empty grid cell filler |
| `--line-light` | `#D2CBC6` | Card grid borders, accordion borders |
| `--ink` | `#2C1810` | Headings (warm espresso brown) |
| `--ink-body` | `#7D7069` | Body copy |
| `--ink-muted` | `#A79C95` | Meta text (durations, "Last updated") |
| `--wine` | `#4A001F` | **Light-theme accent**: eyebrows, card numbers, prices, links |
| `--wine-soft` | `#B1919A` | Price unit suffix ("/reading") |
| `--nav-on-light` | `#58494C` | Sticky header over cream (dark header at ~70% opacity + blur) |

### Utility

| Token | Hex | Use |
|---|---|---|
| `--whatsapp` | `#25D366` | Floating WhatsApp button (sampled #23D264) |
| `--white` | `#FFFFFF` | Active currency pill border |

```css
:root {
  /* dark */
  --night: #140008;
  --night-raised: #1F090A;
  --line-dark: #27141B;
  --line-dark-2: #38262B;
  --gold: #D4AF37;
  --gold-soft: #E9CE8E;
  --gold-border: rgba(212, 175, 55, 0.4);
  --cream: #F3EBDD;
  --text-muted: #A59993;
  --text-nav: #B0A59C;
  --text-subtle: #847673;
  --text-faint: #6D5E5D;
  /* light */
  --parchment: #F7F3ED;
  --line-light: #D2CBC6;
  --ink: #2C1810;
  --ink-body: #7D7069;
  --ink-muted: #A79C95;
  --wine: #4A001F;
  --wine-soft: #B1919A;
  /* utility */
  --whatsapp: #25D366;
}
```

---

## 3. Typography

| Role | Font | Notes |
|---|---|---|
| Display / headings | **Fraunces** (Google Fonts) | Regular 400, upright + italic. Used for H1–H4, logo, card titles, planet names, stat numbers, accordion-free headings |
| Body / UI | **Inter** (Google Fonts) | 300–400 for body, 400–500 for UI. Nav, buttons, eyebrows and labels are UPPERCASE with wide tracking |

Loaded via `next/font` (self-hosted). The heading font was matched visually against 14 candidate serifs; Fraunces' italic is the distinctive match.

```html
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,400;1,9..144,400&family=Inter:wght@300;400;500&display=swap" rel="stylesheet">
```

### Type scale (approx., desktop 1440 px)

| Element | Font | Size / line-height | Style |
|---|---|---|---|
| Hero H1 | Fraunces 400 | ~84px / 1.05 | Centered. Second line italic in `--gold-soft` |
| Section H2 | Fraunces 400 | ~48px / 1.15 | Max-width ~460px, left-aligned |
| Page H1 (About, Contact, FAQ, legal) | Fraunces 400 | ~48px / 1.15 | |
| CTA H2 ("Let's read your sky.") | Fraunces 400 | ~60px | Centered |
| Card title (H4) | Fraunces 400 | ~20px | `--ink` |
| Legal H2 | Fraunces 400 | ~20px | |
| Logo | Fraunces 400 | ~24px | "SHUBHDEEP" caps, tracking ~0.08em, `--cream`, plus "*Kour*" italic in `--gold` |
| Stat number | Fraunces 400 | ~24px | `--gold` |
| Eyebrow | Inter 400–500 | ~11px | UPPERCASE, tracking ~0.3em, `--gold` on dark / `--wine` on light. Numbered on Home: "01 — YOUR COSMIC MAP" |
| Body / lead | Inter 300–400 | 16–17px / 1.6 | `--text-muted` / `--ink-body` |
| Nav link | Inter 400 | ~12px | UPPERCASE, tracking ~0.15em, `--text-nav` |
| Button label | Inter 400–500 | ~13px | UPPERCASE, tracking ~0.15em, `--cream` |
| Small label (planet theme, stat label, duration) | Inter 400 | ~11px | UPPERCASE, tracking ~0.08em |
| Footer links | Inter 400 | ~13px | Sentence case, `--text-subtle` |

---

## 4. Layout

- **Container:** ~1140px max on content sections (Readings grid ~1140px). Prose pages are narrower, about 700px (About, legal, FAQ).
- **Section padding:** very generous, about 120–160px vertically. Hero is near full viewport height, content centered.
- **Grid:** Readings uses a 3-column grid with shared 1px hairline borders (cells touch, no gaps). The empty 6th cell is filled with `--parchment-cell`. Contact is a 2-column split (copy | form).
- **Alignment:** section headings left-aligned. Hero, closing CTA, FAQ title and footer centered.
- **Header:** 70px tall, sticky. Logo on the left; nav, currency pill and Book Now on the right. 1px bottom hairline. Over light sections it turns translucent (`--nav-on-light`, likely `backdrop-filter: blur`).
- **Footer:** centered stack of logo, tagline, link row and copyright. 1px top rule.

---

## 5. Components

**Primary button (pill, outlined):**
`background: var(--night-raised); border: 1px solid var(--gold-border); border-radius: 999px; padding: 18px 32px; color: var(--cream);` Inter uppercase, tracked, trailing "→". Used for Explore Your Chart, Book Now, Book Your Reading, Book Your Session. The disabled state (Send Message, Submit) uses the same shape with dimmed text.

**Currency pill:** small rounded-full toggle with a flag emoji and code (🌎 USD / 🇮🇳 INR). Hairline border by default. Active state: white border and gold text.

**Specialty pill / tag (About):** outline pill, `border: 1px solid var(--gold-border)`, gold text, ~13px Inter, padding 8px 16px.

**Stat block:** gold Fraunces number above an uppercase Inter label in `--text-subtle`. Three columns, separated from the content above by a hairline.

**Service card (Readings):**
- Parchment cell with 1px `--line-light` borders and ~40px padding.
- Number "01" (Inter, tracked, `--wine`), then a Fraunces title in `--ink`, then an Inter description in `--ink-body`.
- Price row: `₹2,100` in `--wine` (Inter 500) followed by `/reading` in `--wine-soft`.
- Duration tag: uppercase Inter in `--ink-muted`.
- The whole card is a link. Add a subtle hover tint.

**Accordion (FAQ):** stacked cards with 1px `--line-light` border, ~8px radius, 20–24px padding. The question is Inter 500 in `--ink`. A circular 24px "+" / "−" chip with a light grey fill sits on the right. The answer is Inter in `--ink-body`. Only one item is open at a time.

**Inputs (Contact, popup):** dark fill `--night`, 1px `--line-dark-2` border, ~4px radius, placeholder in `--text-muted`, ~16px Inter, ~48px tall. The textarea is ~140px tall.

**Contact list item:** a 34px circular outlined icon chip (✉ 💬 ◎) followed by the value in `--text-nav`.

**Cosmic Map wheel:** two concentric hairline circles (~440px and ~320px), drawn in `--line-dark-2`. Twelve interactive points around the ring (house labels). The center shows a gold sunburst glyph plus a Fraunces label in `--gold-soft` and an uppercase sub-label ("1ST HOUSE — SELF"). Hover or click rotates the wheel. Built with SVG/CSS, no images.

**Planet orb:** a 64px circle with a radial gold gradient (`#E1C26D` highlight → `#D4AF37` → darker rim) and a soft gold glow (`box-shadow: 0 0 24px rgba(212,175,55,.35)`). Below it sit a Fraunces name in `--cream` and an uppercase theme label in `--text-subtle`. Laid out as a horizontal row that scrolls or overflows on narrow screens.

**Lead popup ("Let's Chat!"):** a bottom-right card ~290px wide with `--night` fill, a 1px `--line-dark-2` border, ~12px radius and a large shadow. Fraunces title, Inter subtext, three inputs and a pill Submit button. Close "✕" at top right.

**WhatsApp FAB:** a 54px green (`--whatsapp`) circle with a white glyph, fixed bottom right (~24px inset), with a soft halo ring around it.

---

## 6. Effects and motion

- Hero content fades/slides in on load (the hero is blank for a moment before animating in).
- Wheel rotates on click and shows a glow behind the center on hover.
- Planet orbs have a static glow.
- No photography or illustrations anywhere. Atmosphere comes from color, type and glow alone.

---

## 7. Section theme map

| Section | Theme |
|---|---|
| Header | Dark (translucent over light sections) |
| Home: Hero, Cosmic Map, Planets | Dark |
| Home: Readings | Light |
| Home: Closing CTA, Footer | Dark |
| About, Blog, Contact, Booking | Dark |
| FAQ, Privacy, Refund | Light |

---

## 8. Rebuild notes

- Both Google fonts are free, so there are no licensing issues.
- Keep the dark/light rhythm. The cream sections give long-form content readability.
- Contrast (WCAG AA needs 4.5:1 for body text). Measured ratios:
  - Dark: `--text-muted` 7.3 ✓, `--text-subtle` 4.7 ✓, `--text-faint` 3.3 ✗, `--text-ghost` 2.3 ✗
  - Light: `--ink-body` 4.3 (just under AA, so darken it slightly, e.g. #6F625B), `--ink-muted` 2.4 ✗, `--wine-soft` 2.6 ✗
  - Darken or lighten the failing tokens in the rebuild. `--wine-soft` can stay for the decorative price suffix only.

---

## 9. The chosen design: Dream Sky (24 Dec 2026)

The three ocean-core options (Pink Mermaid, Aqua Gloss, Tide) were dropped. Only Dream Sky remains, and it is now the main site in `preview/`. It follows the client's 23 Dec brief: "do exactly the same as shicuki.com". Copy the layout, colours, fonts and mood, never Shicuki's artwork or branding.

**Pages** (static mock-ups, `preview/*.html`): `index.html` (home), `services.html`, `about.html`, `blog.html`, `post-*.html` (sample posts), `faq.html`, `contact.html`, `booking.html`, `privacy.html`, `refund.html`. All copy is verbatim from `data.md`.

**Look:**
- Fonts: Mrs Saint Delafield (logo), Playball (menu, tile titles), Pinyon Script (page titles), Jost (body), Cutive (blog titles).
- Fixed pink sky: mauve to dusty pink to pale blue-green, with drifting clouds and animated twinkling stars on a canvas.
- Header: script logo, currency toggle (INR/USD), Instagram and WhatsApp icons, a frosted white menu strip, and ornamental sacred-geometry towers down both edges (full page height on inner pages).
- Home: a faded collage hero (lotus mandala, Shubh, shells, coral, a ringed planet, glitter), a rose caption band, then a white band with three photo link tiles (white frame, washed photo, curved shadow underneath), then the blog list.
- Panels: lavender service cards and content sheets. Blog cards and article pages are white panels like Shicuki's.
- Footer: soft mint panel, social icons, a lavender-to-rose strip of underlined links, copyright.
- Phone: the menu strip becomes a hamburger on the left that opens a fullscreen drawer. The hero gets a portrait collage of its own.

**Differences from the live site:** the booking page sends details to WhatsApp (the live booking is broken), the contact form opens an email, and the lead popup and floating WhatsApp button are left out.

**Credits:** the collage art is Haeckel nature plates and NASA images (public domain, via Wikimedia Commons) plus generated pieces. `blog-zodiac.webp` is Alphonse Mucha, *Zodiac* (1896), and `blog-saturn.webp` is a NASA/JPL Cassini image of Saturn at equinox, both public domain. The three home tile photos and five service-card photos were supplied by the client side; confirm they may be published, because the repo is public.

**Hero collage pieces:** the glitter coral, watercolour coral, iridescent conch shells, sparkle stars, heart and cherry-blossom vines are cut-outs the client side supplied (in a `cutouts` folder, 24 Dec); confirm they may be published, because the repo is public. The jellyfish, pearls, urchin and starfish are earlier public-domain and generated art in `assets/img/*-pink.webp`.

**Home page = hero + services only (28 Dec):** the client asked for the first page to look the same but show only services and prices, with no intro, blog or planets. The home page is now the hero (her new photo in an arch frame, lotus outline, coral and shell collage, dimmer palette) and the price list grouped as Live phone readings, Voice note readings, Predictions & guidance and Vedic astrology. The menu is Home, Services, Book a Reading. About, Cosmic Map, Blog, FAQ and the sample posts are still in the repo but linked from nowhere. The currency toggle is hidden because no USD prices were given.

The Cosmic Map page was removed on 28 Dec (client side decision); the menu is Home, Services, About, FAQ, Contact. The Cosmic Map description above is kept only as a record of the live site.

The About page was removed on 29 Dec. The menu is Home, Services, FAQ, Contact, and the home page has a single link tile (Our Services). The General Reading card image is now a pastel dreamscape arch, replacing the mirror photo.
