# Keenwood copy-fix drafts — 2026-12-11

- **Store:** https://keenwood.whop.site
- **Scope:** paste-ready replacement text for the six live contradictions found in the 2026-12-10 audit (`keenwood-claims-consistency-2026-12-10.md`).
- **Method:** re-fetched `/`, `/offer`, `/shipping`, `/refunds` with read-only `curl -sS -L` GET requests on 2026-12-11, then re-rendered `/` with Playwright and read `document.body.innerText` with the FAQ `<details>` opened. All four pages returned HTTP 200 with no redirect.
- **JS-injected content:** the home top bar and the "How long does shipping take?" / "What if I don't like it?" FAQ answers were rendered and read live, so they are **re-verified**, not audit-only. Everything else below is quoted from a page fetched on 2026-12-11.
- **Nothing was submitted, logged in, created, posted, or modified on the store.**

## Authoritative policy (from Kyle's own notes — copy must match this)

- US only. No international orders.
- **$59.99 one-time.**
- 30-day no-fault refund; **the customer keeps the sharpener** (no return needed).
- Straight-edge kitchen knives only: no serrated knives, no scissors.
- **No angle-number claim until the supplier sample confirms the product actually has 15° and 20° sides.** The sample has **not** been confirmed. Do not assert it has.

Every quote below was re-fetched on 2026-12-11 unless the cell says otherwise.

---

## `/` (home)

| Current text (quoted) | Proposed replacement (paste-ready) | Why |
|---|---|---|
| (top bar, JS-injected `STORE.topBar`) “Free tracked shipping worldwide” | `Free tracked shipping in the US` | Item 1 — US-only policy. Removes “worldwide” and leaves no second interpretation. |
| (promises list) “Ships within 24 hours, with tracking” | `We aim to ship within 24 hours, with tracking; occasionally up to 3 business days` | Item 4 — replace the unqualified 24-hour promise with the conservative conditional wording. |
| (promises list) “Arrives in about 8–14 days (US); longer abroad” | `Arrives in about 8–14 business days in the US` | Item 1 — drop “longer abroad”; align with `/shipping` (“8–14 business days”). |
| (“How long does shipping take?” answer, JS-injected `STORE.shippingFaq`) “Orders ship within 24 hours with tracking and usually arrive in 8–14 days in the US. Delivery to other countries varies and is usually longer. You'll get the tracking link by email.” | `We aim to ship within 24 hours, and occasionally it can take up to 3 business days. Orders to the US usually arrive 8–14 business days after they ship. You'll get the tracking link by email.` | Items 1 + 4 — remove “other countries,” make dispatch conditional. |
| (hero SVG label, the wooden block illustration) “15° · 20°” | `Magnetic guide` | Item 2 — removes the angle-number claim and does not imply the customer picks an angle. |
| (FAQ) “Which angle should I use?” → “Most Western chef's knives are 20°. Many Japanese knives are 15°. Not sure? Use 20°.” | **Delete this whole block, add nothing:** `<details><summary>Which angle should I use?</summary><p>Most Western chef's knives are 20°. Many Japanese knives are 15°. Not sure? Use 20°.</p></details>` | Item 2 — makes an unconfirmed 15°/20° number claim and tells the customer “Use 20°” (implies the customer sets the angle). Remove until the sample is confirmed; do not replace with a different angle claim. |
| (meta description) “A magnetic rolling knife sharpener. Set the angle, roll, and your kitchen knives cut clean again.” | `A magnetic rolling knife sharpener. Roll it along the blade and your kitchen knives cut clean again.` | Item 2 — “Set the angle” implies the customer sets the angle. Removes the implication and any number. |
| (comparison table) Pull-through “$10–30”; Whetstone “20–45 min” / “$40–150”; Pro sharpening “$5–15 per knife, every time” | **NEEDS KYLE INPUT** — use the one canonical set below, verified against a source before publishing | Item 5 — these figures differ from `/offer`. Neither page's numbers are verified. |

---

## `/offer`

| Current text (quoted) | Proposed replacement (paste-ready) | Why |
|---|---|---|
| (FAQ “What's your return policy?”) “If Keenwood isn't right for you, contact us to start a return. See our Refund policy below for the full terms.” | `If Keenwood isn't right for you, email us within 30 days of delivery and we'll refund you in full. You don't need to send it back — you keep the sharpener. See our <a href="/refunds">Refund policy</a> for the full terms.` | Item 3 — removes “start a return,” aligns to the keep-the-item policy, and fixes the broken “below” reference by linking to `/refunds`. |
| (FAQ “What angle does it sharpen at?”) “The magnetic block holds the knife at a fixed angle designed for typical kitchen knives — you don't choose or set the angle yourself. That's the point: there's no angle to learn.” | **HOLD — needs Decision 1** (paste one variant from “Decisions only Kyle can make” once Kyle confirms how the product works). No number claim either way. | Item 2 — this is the “fixed angle” wording the task flags. Whether it is accurate depends on the unconfirmed mechanism, so it needs one Kyle decision before any paste. |
| (hero sub) “The magnetic block holds your knife at a fixed angle, so there's no angle to learn and nothing to guess.” | **HOLD — same Decision 1** as the angle FAQ above. | Item 2 — same mechanism claim as the FAQ; decide together. |
| (comparison table) Pull-through “$10–$40”; Whetstone “15–30 minutes” / “$30–$80”; Pro sharpening “$8–$25 per knife” | **NEEDS KYLE INPUT** — use the one canonical set below, verified against a source before publishing | Item 5 — differs from `/`. Neither page's numbers are verified. |

---

## `/shipping` (last updated November 20, 2026)

| Current text (quoted) | Proposed replacement (paste-ready) | Why |
|---|---|---|
| “We ship to most countries. If we can't deliver to your address, we'll email you and refund you in full.” | `We ship to the United States only. We're not currently able to accept or fulfil orders outside the US.` | Item 1 — US-only policy; matches the exact wording already used on `/offer`. |
| “Shipping is free on every order, with tracking. Orders to the United States have no import duties. For other countries, your local customs may charge import duties or taxes, which are your responsibility.” | `Shipping is free on every order, with tracking. Orders to the United States have no import duties.` | Item 1 — removes the international customs paragraph; nothing ships outside the US. |
| “Orders to the United States usually arrive 8–14 business days after they ship. Other countries usually take longer and vary by destination. Your sharpener ships from our supplier's warehouse overseas, which is why delivery takes longer than from a local store.” | `Orders to the United States usually arrive 8–14 business days after they ship. Your sharpener ships from our supplier's warehouse overseas, which is why delivery takes longer than from a local store.` | Item 1 — removes “other countries”; keeps the US delivery estimate and the overseas-warehouse explanation. |
| (meta description) “Keenwood shipping: free tracked shipping, ships within 24 hours, US delivery in 8–14 business days, and a replacement or refund if your order is late.” | `Keenwood shipping: free tracked shipping in the US, aim to ship within 24 hours (occasionally up to 3 business days), US delivery in 8–14 business days, and a replacement or refund if your order is late.` | Items 1 + 4 — removes the unqualified “ships within 24 hours” and states US-only shipping. |
| (“When your order ships”) “We aim to ship within 24 hours of your order. Occasionally it can take up to 3 business days.” | **No change — already correct.** This is the required conditional wording. | Item 4 — this is the target wording the other pages should match. |

---

## `/refunds` (last updated November 20, 2026)

| Current text (quoted) | Proposed replacement (paste-ready) | Why |
|---|---|---|
| “30-day money-back guarantee” · “If you're not happy with your sharpener for any reason, email us within 30 days of delivery and we'll refund you in full. You don't need to explain why.” | **No change required.** | Already matches the 30-day policy. This page is the source of truth the other pages should follow. |
| “You keep the sharpener” · “You don't need to send it back. Keep it, give it away or pass it on.” | **No change required.** | Already matches “customer keeps the item.” Item 3 aligns `/offer` to this page, not the reverse. |
| (meta description) “Keenwood refund policy: 30-day money-back guarantee, no questions asked, and you keep the sharpener. Refunds are processed within 3 business days.” | **No change required.** | Consistent with policy. |

---

## Canonical competitor comparison set (item 5) — NEEDS KYLE INPUT

Neither page's figures are verified. Pick **one** set, source it, then paste the same values into both tables. Recommended conservative set (covers the wider of the two current ranges so nothing is understated):

| Method | Time per knife (proposed) | Cost (proposed) |
|---|---|---|
| Pull-through sharpener | `1–2 min` | `$10–$40` |
| Whetstone | `15–45 min` | `$30–$150` |
| Professional sharpening | `Drop-off, not instant` | `$5–$25 per knife` |

This is a recommendation, not a verified fact. **NEEDS KYLE INPUT:** confirm each row against a real source before publishing. Until then, do not paste these numbers.

---

## Decisions only Kyle can make

1. **How the sharpening-angle mechanism actually works** (fixed, non-adjustable block — or a block with 15° and 20° sides the customer picks between). The supplier sample has **not** confirmed this. This decides `/offer`'s hero sub and “What angle does it sharpen at?” FAQ. Paste-ready variants once decided:
   - **If fixed, non-adjustable:** keep `/offer` exactly as it is today — “The magnetic block holds the knife at a fixed angle designed for typical kitchen knives — you don't choose or set the angle yourself. That's the point: there's no angle to learn.” (number-free, and “you don't choose” is then accurate).
   - **If 15°/20° selectable sides** (only *after* the sample confirms it): replace the FAQ with `The magnetic block has 15° and 20° sides. Most Western chef's knives use 20°; many Japanese knives use 15°. Not sure? Use 20°.` and the hero sub with `The magnetic block has 15° and 20° sides — pick the one that matches your knife.` These reintroduce angle numbers, so do not use them before confirmation.
   - Either way, the home-page angle content above stays removed until this is settled. No angle number appears anywhere until the sample confirms it.
2. **Canonical competitor comparison figures + a source** (item 5, **NEEDS KYLE INPUT**). Choose the one set above (or another), and confirm where the numbers come from, before either comparison table is published.

---

## Nothing was applied

No store file was edited, no content was deployed, and nothing was posted, submitted or published on https://keenwood.whop.site. This document contains drafts only.
