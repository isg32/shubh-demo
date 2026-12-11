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

## 9. Redesign directions: Home page (11 Dec 2026)

Sections 1–8 record the current site. These are three proposals for the new "Ask Shubh" Home, drawn on the
design canvas at desktop (1280) and phone (390): https://claude.ai/artifact/4aYcmCDaTsXen56EnNqSAa

**Same in all three:** copy and prices from `data.md`; hero → 12-house wheel that becomes a North Indian kundli
→ nine grahas → 5 readings as flip cards → closing CTA → footer; ₹/$ toggle; WhatsApp button; One Question is
async, the other four are live; reduced-motion turns animation off.

### A · Regal Observatory
Antique brass instruments and engraved star charts. Quiet, premium, closest to today's brand.

- **Palette:** night `#140008`, raised `#1F090A`, gold `#D4AF37`, soft gold `#E9CE8E`, cream `#F3EBDD`, parchment `#F7F3ED`, wine `#4A001F`
- **Type:** Fraunces 300 (+ italic), Inter 300–500, wide-tracked small caps
- **Shapes:** hairlines, tick-marked rings, arched tarot cards, 3×3 navagraha grid
- **Motion:** armillary orrery with the grahas orbiting "you" (Rahu and Ketu opposite and retrograde), cursor tilt, yantras that draw themselves, a side rail whose graha changes as you scroll

### B · Living Cosmos
Luminous planets with depth and colour. Dreamy and alive.

- **Palette:** void `#0E0322`, panel `#241043`, amber `#FFB347`, violet `#C9A6FF`, text `#F6EFE6`; one colour per graha
- **Type:** Fraunces 300, very large and centred; Inter
- **Shapes:** spheres, soft aurora glows, rounded panels
- **Motion:** tilted 3D solar system (CSS only), drifting aurora, twinkling stars, floating graha carousel, glowing wheel, constellation line-draw, comet progress bar

### C · Modern Mystic
Bold editorial type and tarot-card graphics. Playful, made for Instagram visitors.

- **Palette:** cream `#F3EBDD`, ink `#1E0A12`, wine `#4A001F`, marigold `#F5A623`, vermilion `#B3361A`, indigo `#2B2A6B`
- **Type:** Fraunces 900 (+ italic) oversized; Inter 600
- **Shapes:** hard borders, offset shadows, full-colour section blocks
- **Motion:** shuffling Moon / Sun / Star card fan, turning sunburst, graha ticker, wheel that snaps into the kundli, zodiac sticker that spins with scroll

---

## 10. Chosen direction: A · Regal Observatory (11 Dec 2026)

Palette, type and shapes as in §9 A, with these changes. Where they differ, this section wins.

- **Hero:** centred copy above Living Cosmos's tilted 3D solar system, redrawn as outlines in gold only (no fills, gradients or per-planet colours), with a tick-marked brass rim and a self-drawing yantra as the Sun.
- **Kundli:** wheel ⇄ square every 4.5 s. Each return from square to wheel makes the next house glow (1 → 12, looping). Tapping a house selects it and the cycle continues from there.
- **Wordmark:** "Ask Shubh" in Fraunces 900 italic, "Ask" cream `#F3EBDD`, "Shubh" gold `#D4AF37`.
- **Navbar:** Living Cosmos style: no divider, sentence-case links, soft currency pill, solid cream "Book now" pill.
- **Phone (≤860px):** floating buttons stacked bottom right: menu, currency, WhatsApp. The header keeps the wordmark and "Book now".

---

## 11. Planet tiles + "old book" variant (11 Dec 2026)

- **Planets (both observatory versions):** the ruled table is replaced by Modern Mystic's separate rounded tiles, 3×3, one colour per graha.
- **A2 · Old book** (variant awaiting a decision), from a reference photo of a candlelit tarot table:
  - Type: IM Fell English (+ SC) for headings, EB Garamond for body. Wordmark unchanged.
  - Surfaces: aged paper `#E9D9B4` for the chart and planet "pages" (Chapter I, II); dark wood for readings; ink `#2A170B`, brick `#8E2A1A`.
  - Light: flickering candle glows and two drawn candles in the hero.
  - Cards: 1909 Rider-Waite-Smith scans (`assets/tarot/`, from Wikimedia Commons), celestial purple-and-gold backs. One Question → High Priestess, General → Wheel of Fortune, Love → Lovers, Career → Magician, Birth Chart → Star; Moon and Sun in the hero.

**Update (11 Dec 2026):** in both observatory versions the solar system now sits *behind* the hero copy as a faint backdrop (about 28% opacity, not interactive), instead of below it. This replaces the hero layout in §10.

**Update (11 Dec 2026):** A2's hero no longer has the Moon and Sun tarot cards; the candles and candle glow stay. Tarot art appears only in the readings.

**Update (11 Dec 2026):** the drawn candles are also removed from A2's hero. The soft warm glow remains.

**Update (11 Dec 2026):** A2's hero glow is now three embers that fade in and out one after another (7.8 s cycle), each reappearing at a random spot in the left or right margin so they stay clear of the copy.

**Update (11 Dec 2026), phone header (replaces the floating buttons in §10):** the header holds the wordmark, currency toggle and hamburger, and stays fixed at the top while scrolling. "Book now" lives inside the hamburger menu. Only WhatsApp still floats.

**Update (11 Dec 2026), navbar (desktop and phone):** at the top of the page there is no bar or outline, so the wordmark and buttons float. After about 24px of scroll it becomes a sticky bar: translucent night with blur, a faint gold hairline and a soft shadow.

**Update (11 Dec 2026), wordmark (replaces §10):** styled like Modern Mystic's headline: Fraunces 900 at the display optical size (`opsz` 144), tracking -0.02em, upright "Ask" in cream and italic "Shubh" in gold. Header and footer.

**Update (11 Dec 2026), chart motion (all four designs):** every morph, in both directions, advances one house. The highlight is a single plain glowing ball that glides from the old number to the next in step with the morph (1.4s). No swirl or pulsing.

## 12. Client preview

`preview/index.html` is a hub linking four working Home pages: `observatory.html` (current favourite), `old-book.html`, `cosmos.html`, `mystic.html`. Plain HTML, open directly in a browser; needs internet only for Google Fonts. They are design previews, not the production build: booking buttons show a "next step" notice.
