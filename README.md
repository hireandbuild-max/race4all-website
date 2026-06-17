# Race4All — Racing Event Booking App Landing Page

A premium, single-page promotional landing page for **Race4All**, a mobile app to
discover and book racing events anywhere in India. Built to be pasted directly into
an **Elementor HTML widget**.

## Brand & design

- **Primary:** Black · **Secondary:** Red (`#e10600`) · **Tertiary:** White
- Premium, energetic motorsport aesthetic
- Smooth, GPU-friendly transitions: scroll reveals, hover glows, animated counters,
  speed-streak hero background, marquee ticker, interactive "how it works" phone,
  sticky blurred nav, animated mobile menu
- Fully responsive (desktop / tablet / mobile)
- Honors `prefers-reduced-motion` for accessibility

## File

- [`race4all-landing.html`](./race4all-landing.html) — the complete, self-contained
  landing page (HTML + CSS + JS in one file).

## Sections

Hero · feature ticker · 6 core features · 3-step "how it works" · stats band ·
testimonials · download CTA (App Store / Google Play) · footer.

## Use in Elementor

1. Edit your page in Elementor and drag an **HTML** widget onto a full-width section
   (a "Canvas" / no-header page template works best).
2. Open [`race4all-landing.html`](./race4all-landing.html), copy its **entire**
   contents, and paste them into the HTML widget.
3. Update / publish.

All CSS and JS are scoped under the `#r4a` wrapper so they will not clash with your
theme. No external libraries are required (fonts load from Google Fonts via `@import`).

## Preview locally

Open `race4all-landing.html` directly in any browser, or serve it:

```bash
python3 -m http.server 8080
# then visit http://localhost:8080/race4all-landing.html
```
