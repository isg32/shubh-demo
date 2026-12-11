# askshubh.com — Content & Migration Inventory

Dec 11, 2026 · @Sapan

Complete extraction of the current site (https://www.askshubh.com/) for migration. All copy below is captured verbatim from the live site. Design tokens (colors, fonts, components) are in the companion **design.md**.

## 1. Snapshot

| Item | Value |
| --- | --- |
| Business | Shubhdeep Kour — Vedic Astrology & Tarot consultations |
| Domain | askshubh.com (www → CNAME to apex) |
| Site title (all pages) | The Cosmic Map — Vedic Astrology Consultations |
| Meta description | Vedic astrology birth-chart reading by a practicing astrologer, covering career, relationships, marriage and finances (same on every page) |
| Platform | **Next.js** (React), not WordPress |
| Hosting | **Vercel** |
| Domain / DNS | **GoDaddy** (nameservers ns27/ns28.domaincontrol.com) |
| Payments | Razorpay (per Privacy Policy) |
| Email | askshubhtech@gmail.com (no domain email: domain has no MX records) |
| Pages | 9 live routes + 404 |
| Images | None. All visuals are CSS/SVG (no image assets to migrate) |

## 2. Platform & hosting (evidence)

- **Next.js:** pages carry the `next-size-adjust` meta tag (added by `next/font`), and unknown URLs return Next.js's stock 404 ("404 / This page could not be found.") inside the site layout. The site is client-rendered React; there is no CMS admin.
- **Vercel:** the apex A record is `216.198.79.1`, which is one of Vercel's anycast IPs for custom domains. Probing `/wp-login.php` returns Vercel's firewall page ("This request was blocked", 403, request ID prefixed with a Vercel region code).
- **Not WordPress:** no `/wp-` paths, no WP markup. Treat this as a custom-coded site. The developer who built it owns the code repo, and probably the Vercel account too.
- **DNS at GoDaddy:** NS = ns27/ns28.domaincontrol.com. SOA = dns.jomax.net (GoDaddy). No TXT, SPF or MX records.

**Migration access needed from the client:** GoDaddy login (DNS cutover), Vercel project or Git repo (optional, for reference), Razorpay dashboard (keys, webhooks, refund settings), and whatever backend powers bookings and the lead-capture popup. That backend could not be identified from the outside.

## 3. Sitemap

| URL | Page | Theme | Status |
| --- | --- | --- | --- |
| / | Home | Dark, with a light Readings section | Live |
| /about | About | Dark | Live |
| /blog | Blog | Dark | Placeholder, "coming soon" |
| /faq | FAQ | Light (cream) | Live |
| /contact | Contact | Dark | Live, with form |
| /booking | Booking | Dark | **Broken: stuck on "Loading services…"** |
| /booking?service={slug} | Booking, preselected service | Dark | Same issue |
| /privacy | Privacy Policy | Light | Live, marked as a draft template |
| /refund | Refund & Rescheduling Policy | Light | Live, marked as a draft template |
| /sitemap.xml, /robots.txt | — | — | **Missing (404)** |

**Service slugs** (preserve them, or 301-redirect them): `tarot-one-question`, `general-tarot-reading`, `love-tarot-reading`, `career-tarot-reading`, `birth-chart-remedies`.

## 4. Global elements

**Header (sticky):** a logo wordmark ("SHUBHDEEP" in caps + "*Kour*" in gold italic) that links to /. Nav: Home (/), Services (/#readings), About, Blog, FAQ, Contact. Then a currency toggle pill (🌎 USD ⇄ 🇮🇳 INR, auto-detected by visitor location) and a **Book Now** pill button (/booking). On mobile, the nav collapses to a ☰ "Toggle menu" button.

**Footer:** the logo wordmark, then the tagline "Vedic Astrology · Tarot · Personal Guidance". Links: About · Services · Blog · Contact · Privacy Policy · Refund Policy. Then "© 2026 Shubhdeep Kour. All rights reserved."

**Floating WhatsApp button** (bottom right, green): https://wa.me/917009079547 with the prefilled text "Hi, I'd like to know more about a reading."

**Lead-capture popup** (appears after a few seconds or on scroll): heading "Let's Chat!", subtext "We'll reply as soon as we can". Body: "Leave your details and we'll reach out — even if you've left the site." Fields: Name, Email, Message (optional). Button: Submit.

## 5. Home page (/)

**Hero**

- Eyebrow: VEDIC ASTROLOGY · TAROT · SHUBHDEEP KOUR
- H1: Your life has a *cosmic pattern*
- Sub: A precise Vedic reading of your birth chart — decoded by a practicing astrologer, not a generic app.
- CTA: Explore Your Chart → (anchors to #chart)

**Section 01 — Your Cosmic Map** (id `chart`)

- H2: Twelve houses. One pattern that's entirely yours.
- Intro: Hover a point on the wheel to see what that house governs.
- Interactive 12-point wheel. The center reads "— / Hover a house" until a house is hovered. Caption: Click any point to rotate the wheel.

| # | Label | Hover text |
| --- | --- | --- |
| 1 | Identity | 1st House — Self |
| 2 | Wealth | 2nd House — Resources |
| 3 | Communication | 3rd House — Expression |
| 4 | Home | 4th House — Roots |
| 5 | Creativity | 5th House — Romance |
| 6 | Health | 6th House — Service |
| 7 | Partnership | 7th House — Marriage |
| 8 | Transformation | 8th House — Depth |
| 9 | Purpose | 9th House — Dharma |
| 10 | Career | 10th House — Status |
| 11 | Community | 11th House — Gains |
| 12 | Release | 12th House — Spirit |

**Section 02 — Planetary Intelligence**

- H2: Nine forces. Nine parts of who you are.
- A horizontal row of gold orbs, each with a name and theme: Sun (Identity), Moon (Emotions), Mars (Drive), Mercury (Intellect), Jupiter (Expansion), Venus (Relationships), Saturn (Discipline), Rahu (Desire), Ketu (Detachment).

**Section 03 — Readings** (id `readings`, light background)

- H2: Consultations built around what you're actually asking.
- A 3-column grid of 5 service cards. Each card links to its booking URL.

| # | Service | Description | INR | USD | Duration tag |
| --- | --- | --- | --- | --- | --- |
| 01 | Tarot Reading — One Question | Have one specific question on your mind? A focused reading dedicated entirely to one situation — love, career, or any decision you're weighing. | ₹333 /question | $15 /question | Focused |
| 02 | General Tarot Reading | A comprehensive tarot session covering your current situation, emotions, relationships, career, opportunities, and the energies surrounding you. | ₹1,111 /reading | $49 /reading | 20 min |
| 03 | Love Tarot Reading | A deep-dive session on your love life — feelings, intentions, relationship dynamics, hidden energies, and future potential. | ₹2,100 /reading | $69 /reading | 30-40 min |
| 04 | Career Tarot Reading | Clarity on your professional path — job opportunities, career changes, business decisions, and what may be blocking your progress. | ₹2,100 /reading | $69 /reading | 30-40 min |
| 05 | Birth Chart Analysis + Remedies | A personalised astrology consultation based on your exact date, time, and place of birth — personality, career, relationships, and practical remedies. | ₹2,500 /reading | $89 /reading | Up to 30 min |

Note: USD prices are set separately, not converted from INR, so confirm both price lists with the client.

**Closing CTA:** H2 "Let's read your sky." with the button Book Your Reading → (/booking).

## 6. About (/about)

- Eyebrow: ABOUT
- H1: A guide between worlds.
- Para 1: Shubhdeep Kour is a Tarot Reader and Vedic Astrologer with over 3 years of experience and 500+ readings delivered — helping people find clarity on love, career, finances, and life direction through the combined lens of Tarot and Vedic Astrology.
- Para 2: Every reading blends Birth Chart Analysis, current planetary transits, and intuitive Tarot guidance into a private, personal session — not a generic template.
- Specialty pills: Vedic Astrology · Tarot Readings · Birth Chart Analysis · Yearly Forecasts · Relationship Guidance · Career Path
- Stats: **500+** Readings Done · **5★** Client Reviews · **3+** Years Experience
- CTA: Book Your Session → (/booking)
- No photo of Shubhdeep on the site. Ask the client for a portrait if the new site needs one.

## 7. Blog (/blog)

- Eyebrow: BLOG
- H1: Writing is on its way.
- Body: Astrology insights, planetary transit breakdowns, and reflections — coming soon.
- **No posts exist.** There is nothing to migrate.

## 8. FAQ (/faq)

Eyebrow: QUESTIONS · H1: Frequently Asked · Accordion (+ / − toggles)

**How do online readings work?** After you book and share your details, your reading is prepared privately and delivered as a recorded voice note or written response within the timeframe listed for that service — no live call needed unless the service specifies one.

**Do I need to believe in astrology for a reading to work?** No. Come with an open mind — the reading is meant to offer clarity and perspective, not to require belief. Many clients start skeptical and find the specificity of the reading speaks for itself.

**What details do I need for a birth chart reading?** Your exact date of birth, time of birth (as precise as possible — check your birth certificate if unsure), and place of birth. These three details are what make a Vedic astrology chart accurate.

**How soon will Shubhdeep contact me after payment?** Delivery timelines vary by service — most readings are delivered within 2–5 business days, shown on each service before you book. You will be contacted via the email or WhatsApp number you provide.

**Is my personal information kept private?** Yes. Your birth details and guidance notes are used solely to prepare your reading and are never shared with third parties.

**Can I reschedule or get a refund?** Reach out via WhatsApp or email as soon as possible if you need to reschedule. Refund eligibility depends on whether your reading has already been prepared — see the Refund Policy for full details.

**Content conflict to flag:** the FAQ says readings are delivered asynchronously (voice note or written response, in 2–5 business days). The service cards list session durations (20 min, 30–40 min), and the booking page says "Let's find your slot." Confirm the actual delivery model with the client.

## 9. Contact (/contact)

- Eyebrow: REACH OUT
- H1: Let's connect.
- Body: Whether you have a question, want to know more, or simply feel called to reach out — I'm here.
- ✉ askshubhtech@gmail.com (mailto)
- 💬 +91 70090 79547 (https://wa.me/917009079547)
- ◎ @ask.shhubh (https://instagram.com/ask.shhubh). Note the double "h" in the handle; verify it with the client.
- Form fields: Your name · Email · What's on your mind? (textarea). Button: Send Message → (disabled until filled). Where submissions go is unknown, so ask the client.

## 10. Booking (/booking)

- Eyebrow: BOOK A READING
- H1: Let's find your slot.
- The page **never loads services**: it stays on "Loading services…" and logs console errors. The booking backend is broken or unreachable, so the full booking flow (date/time picker, form fields, Razorpay checkout) could not be captured.
- Based on the Privacy Policy, the booking form collects: name, email, phone, plus date, time and place of birth (for astrology), plus guidance notes.

## 11. Privacy Policy (/privacy)

Eyebrow: LEGAL · H1: Privacy Policy · Last updated: 19 September 2026

- **Information we collect:** When you book a reading, we collect your name, email, phone number, and — for astrology readings — your date, time, and place of birth, along with any guidance notes you share.
- **How we use it:** This information is used solely to prepare and deliver your reading, and to contact you about your booking. It is never sold or shared with third parties for marketing purposes.
- **Payment information:** Payments are processed securely through Razorpay. We do not store your card or payment details on our servers.
- **Data retention:** Booking and reading details are retained as long as necessary to provide our services and for reasonable record-keeping purposes.
- **Contact:** Questions about this policy? Reach out at askshubhtech@gmail.com.
- Footnote (publicly visible): "This is a draft policy template — please have it reviewed by a legal professional before relying on it as your final published policy."

## 12. Refund & Rescheduling Policy (/refund)

Eyebrow: LEGAL · H1: Refund & Rescheduling Policy · Last updated: 19 September 2026

- **Rescheduling:** If you need to change your booked date or time, contact us via WhatsApp or email as soon as possible. We'll do our best to accommodate a new slot before your reading is prepared.
- **Refunds before your reading is prepared:** If you cancel before work on your reading has begun, you're eligible for a full refund.
- **Refunds after your reading is prepared or delivered:** Once a reading has been prepared or delivered, it is generally non-refundable, as it represents completed personalized work. Reach out if something went wrong — we review these on a case-by-case basis.
- **How to request a refund:** Email askshubhtech@gmail.com with your booking details, and we'll respond within 2 business days.
- Footnote (publicly visible): "This is a draft policy template — please have it reviewed by a legal professional and confirmed against your actual Razorpay refund settings before publishing."

## 13. Issues to fix in the new build

1. Booking page is broken (services never load). This is the site's main conversion path.
2. Both legal pages show a visible "draft template" disclaimer. They need legal review before going live.
3. Every page uses the same `<title>` and meta description. Write per-page SEO metadata.
4. There is no sitemap.xml, no robots.txt, no Open Graph tags and no favicon reference detected.
5. The blog is an empty placeholder. Either launch it with content or hide it from the nav.
6. The delivery model conflicts between the FAQ (async voice/written) and the cards and booking page (timed sessions or slots).
7. Email is on Gmail with no domain email (no MX). Consider setting up hello@askshubh.com.
8. Destinations for the contact form and lead popup are unknown. Confirm them so leads aren't lost during cutover.
9. Copyright says © 2026. Make it dynamic.

## 14. Assets checklist (to request from the client)

- Logo files. The current logo is live text only, with no image file.
- A portrait or brand photos (the site has none).
- Client testimonials backing the "5★ Client Reviews" claim (none are shown on the site).
- Final INR and USD price lists, delivery timelines per service, and the booking and calendar tool they want.
- Razorpay account access, GoDaddy DNS access, and Vercel/GitHub access if they want the old code kept.
