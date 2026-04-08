# Masin Contact Page — Improvements

Five targeted changes to increase lead capture and make the HubSpot form load faster.

---

## Problems Diagnosed

| Problem | Root Cause |
|---------|-----------|
| HubSpot form loads last | Script tag is deep in page body HTML; browser doesn't start downloading it until it reaches that line |
| No perceived progress | Empty white box while form loads — users assume the page is broken |
| Low form conversion | Generic headline + long paragraph; no trust signals near the form; no alternative contact paths |
| Leads who scroll away | Once a user scrolls to see office listings, there's no persistent prompt to come back |

---

## Files & What to Do

### `1-head-snippets.html` → WordPress `<head>` section
Adds preconnect hints and moves the HubSpot script tag to the `<head>` so it begins downloading **immediately** during page parse instead of halfway through rendering the body.

**How:** WordPress Admin → Appearance → Customize → Additional JS (or "Insert Headers and Footers" plugin → Header section).

After adding, **remove** the `<script src="https://js-eu1.hsforms.net/...">` line from your Elementor HTML widget (keep only the `<div class="hs-form-frame">`).

**Expected gain:** ~0.5–1.5 s faster form appearance on first load.

---

### `2-form-section-replacement.html` → Elementor HTML widget (right column)
Replaces the plain form embed with:
- A skeleton loading animation so the form area is never an empty white box
- "We respond within 24 hours" urgency badge
- Trust signals (response time, confidentiality, no obligation)
- "What happens next" — 3 steps that reduce anxiety about submitting

**How:** Elementor → Edit the HTML widget that contains your current `hs-form-frame` div → replace all its content with this file.

---

### `3-hero-section-replacement.html` → Elementor HTML widget (left column)
Replaces the current generic "Let's Start the Conversation" text block with:
- A specific, outcome-focused headline ("Facing a Construction Dispute? Let's Resolve It.")
- 4 value-prop bullets (scannable, no paragraph walls)
- Social proof numbers (25+ years, 500+ disputes, 10+ offices)
- Direct contact links (phone + WhatsApp) for people who won't fill a form

**How:** Elementor → Replace the Heading widget + Text Editor widget in the left column with a single HTML widget containing this code. (Or update the widgets individually — the HTML widget gives more control.)

---

### `4-floating-cta.html` → WordPress footer code
A sticky bar that slides up from the bottom after the user scrolls 600px — so visitors who scroll through office listings still have a persistent prompt to contact Masin, without scrolling back to the top.

Features:
- "Get in Touch" button scrolls back to the form
- "WhatsApp" button as a secondary path
- Dismissible (and session-remembers dismissal so it doesn't pester)

**How:** "Insert Headers and Footers" plugin → Footer section. Or Elementor Pro → Custom Code → Bottom of `</body>`.

Also: set the CSS ID `masin-form-anchor` on the hero/form section in Elementor (Section → Advanced → CSS ID).

---

### `5-hubspot-form-css-override.css` → WordPress Additional CSS
Makes the embedded HubSpot form match your site's typography, colours and button style. Removes the generic HubSpot look.

**How:** WordPress Admin → Appearance → Customize → Additional CSS → paste contents.

Note: these CSS rules only work if HubSpot renders the form inline (not inside a sandboxed iframe). If the form is inside an iframe, use the HubSpot form editor's built-in style settings instead.

---

## Priority Order

If you can only do one thing: **do Step 1** (head snippets). It's the single biggest fix for form load speed with the least risk.

If you can do two: add **Step 2** (skeleton + trust signals). It directly addresses the "people land but don't submit" problem.

Steps 3–5 are conversion optimisations — worth doing but optional.

---

## Metrics to Watch (in HubSpot + GA4)

- Form view rate (did they scroll to the form?)
- Form start rate (did they click the first field?)
- Form submission rate
- Page scroll depth (are people reading or bouncing?)
- WhatsApp link clicks (if added as a GA4 event)
