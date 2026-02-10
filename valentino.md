# Valentino — Repository Analysis

## Overview

**Valentino** is a **Valentine's Day themed promotional web experience** for **HDFC Bank** products. It's a single-page, mobile-first, animated "love letter" reveal that promotes one of four banking products (Smart Buy, Pixel Credit Card, Smart EMI, or Limit Enhancement) based on a URL query parameter.

The entire application lives in a single `index.html` file (~903 lines) — no build tools, no frameworks — just HTML, inline CSS, inline JS, and external CDN libraries.

---

## Tech Stack

| Layer       | Technology                                                                 |
| :---------- | :------------------------------------------------------------------------- |
| Structure   | HTML5 (single `index.html`)                                                |
| Styling     | Inline `<style>` block (vanilla CSS, CSS variables, keyframe animations)   |
| Animation   | **GSAP 3.12.5** (CDN) — Timelines for scene transitions                   |
| Lottie      | **lottie-web 5.12.2** (CDN) — Envelope opening animation                  |
| Fonts       | Google Fonts: Instrument Serif, MonteCarlo, Playfair Display, Source Serif 4|
| Assets      | Local PNGs, SVGs, Lottie JSONs in `assets/` directory                      |

---

## File Structure

```
valentino/
├── .gitignore            # Ignores .DS_Store and node_modules/
├── gsap_eases.md         # Reference doc for GSAP easing functions
├── index.html            # The entire application (HTML + CSS + JS)
└── assets/
    ├── background.png    # Full-screen sky/clouds background image
    ├── Letter.svg        # SVG used as a letter/paper background behind the message
    ├── letter.json       # Lottie animation — envelope opening
    ├── heart.json        # Lottie animation — heart (loaded but not currently used in code)
    ├── g1.png – g7.png   # "Gift" floating decorative assets (gift boxes, flowers, etc.)
    ├── c1.png, c2.png    # Cloud images used in Scene 1
    ├── c2-1.png          # Alternate cloud (unused in current code)
    ├── pixel.png         # Pixel Credit Card product image
    ├── smartbuy.png      # Smart Buy product image
    ├── semi.png          # Smart EMI product image
    ├── limit.png         # Limit Enhancement product image
    └── .keep             # Empty placeholder to keep directory in git
```

---

## How It Works — The User Journey

The experience is a **3-scene cinematic sequence** followed by an **interactive letter reveal**:

### 1. Loader Screen
- A **pulsing blurred heart SVG** with the text *"finding the perfect match for you"*.
- Displays for a minimum of **2.5 seconds** (`minTime = 2500`).
- Fades out, then the main animation timeline begins.

### 2. Scene 1 — Personal Greeting
- Text: **"Hi Anoop"** (hardcoded name).
- Three floating gift/decorative assets (`g1.png`, `g2.png`, `g3.png`) and two cloud images (`c1.png`, `c2.png`) animate in from deep z-space (z: -2000) and fly *toward* the viewer (z: 1200) with blur-to-sharp-to-blur transitions.
- Creates a **3D "fly-through"** parallax effect using CSS `perspective: 1200px` on the device frame.
- Duration: ~4.5s total, elements stagger in and then fade/blur out.

### 3. Scene 2 — Mystery Teaser
- Text: **"A letter from your secret admirer"** (note: has a typo — "from from").
- Four more floating assets (`g4.png`–`g7.png`) do the same z-space fly-through animation.
- Scene 2 starts overlapping Scene 1 by 1.5s (crossfade transition).

### 4. Scene 3 — Envelope Reveal
- An **envelope Lottie animation** (`letter.json`) scales up from small to large (0.3 → 1.89).
- Text **"Tap"** and **"to open"** fade in above and below the envelope.
- The envelope floats gently (y-axis yoyo animation).
- **User interaction required**: Tapping/clicking the envelope triggers:
  - The Lottie envelope animation **plays** (envelope opens).
  - "Tap" / "to open" text fades away.

### 5. Letter Reveal (Post Envelope Open)
- The envelope fades out.
- A **letter overlay** slides down into view with:
  - **Letter background** (`Letter.svg`) — a decorative paper/stationery background.
  - **Header**: "My dear, ♥ Anoop ♥" in elegant cursive.
  - **Message body**: Product-specific copy (determined by URL param).
  - **Product image**: The relevant product logo/card image with a pulsing blurred heart behind it.
  - **Footer**: "With care and love, [Product Name]" in cursive.
  - **CTA Button**: E.g., "Meet SmartBuy" — sticky at the bottom with a fade overlay above.

### 6. CTA Button Interaction
- Clicking the CTA button triggers a **heart particle flurry** — 25 pairs of heart SVGs burst from the left and right edges of the button, float upward with random trajectories, and fade out.
- The button does a quick scale bounce on click.
- CTA link destinations are set to `#` (placeholder — not wired to real URLs yet).

---

## Product Switching System

The app supports **4 products**, selected via the `?product=` URL query parameter:

| Query Param       | Product              | Image          | CTA Text                  |
| :---------------- | :------------------- | :------------- | :------------------------ |
| `?product=smartbuy` (default) | Smart Buy            | `smartbuy.png` | "Meet SmartBuy"           |
| `?product=pixel`  | Pixel Credit Card    | `pixel.png`    | "Meet Pixel"              |
| `?product=semi`   | Smart EMI            | `semi.png`     | "Convert to Smart EMI"    |
| `?product=le`     | Limit Enhancement    | `limit.png`    | "Upgrade Credit Limit"    |

The `initProduct()` function:
1. Reads `?product=` from the URL (defaults to `smartbuy`).
2. Shows the matching `[data-product]` message block, hides others.
3. Updates the product image (`<img class="pixel-logo-reveal">`).
4. Updates the footer name text.
5. Updates the CTA button text and (if provided) the link.

---

## Animation Architecture

### GSAP Timeline Structure
```
masterTL (paused, starts after loader)
  ├── scene1TL  (z-space fly-through with gifts + clouds + greeting text)
  ├── scene2TL  (overlaps scene1 by 1.5s, same fly-through pattern)
  └── scene3TL  (overlaps scene2 by 1.2s, envelope entrance + floating)
```

### Key Animation Techniques
- **3D Z-Space Movement**: All scene assets animate from `z: -2000` → `z: 1200` on a container with `perspective: 1200px`, creating a parallax fly-through effect.
- **Blur Transitions**: Assets start heavily blurred (`blur(40px)`), sharpen, then blur again as they "pass" the viewer.
- **Stagger**: GSAP stagger is used so elements don't all appear at once (0.15s apart).
- **Will-change Hints**: CSS `will-change: transform, opacity, filter` on animated elements for GPU compositing.
- **Backface Visibility Hidden**: Used throughout to prevent flickering on WebKit browsers.

### Lottie Animations
- **Envelope** (`letter.json`): Loaded into `#lottie-envelope`, plays on click, fires `complete` event to trigger letter reveal.
- **Heart** (`heart.json`): Exists in `assets/` but is **not loaded/used** in the current code (likely deprecated — replaced by the inline SVG pulsing heart).

---

## Design & Styling

### Color Palette
| Element              | Color         | Notes                          |
| :------------------- | :------------ | :----------------------------- |
| Background           | `#1a1a1a`     | Dark base behind the scenes    |
| Primary Blue         | `#0091F9`     | Headlines, CTA button, loader text |
| Gradient Blue        | `#0091F9 → #006BB7` | Scene 2 headline gradient  |
| Letter Pink          | `#983A68`     | Letter body text               |
| Letter Highlight     | `#7A2B53`     | Bold product names in letter   |
| Accent Pink          | `#D584A2`     | "My dear" text, lined notebook |
| CTA Active           | `#971D54`     | Button press state             |
| Heart Particles      | `#F8BBD0`, `#E1BEE7`, `#FCE4EC`, etc. | Random pink/purple |

### Typography
| Usage          | Font Family        | Style            |
| :------------- | :----------------- | :--------------- |
| Headlines      | Instrument Serif   | Italic, 36px     |
| Letter Body    | Source Serif 4     | Regular, 14px    |
| Name/Signature | MonteCarlo         | Cursive, 32-36px |
| "My dear"      | Playfair Display   | Regular, 16px    |
| CTA Button     | Inter (implicit)   | Semibold, 14px   |

### Mobile Optimizations
- `viewport-fit=cover` for iPhone notch.
- `apple-mobile-web-app-capable` for full-screen on iOS.
- `user-scalable=no` prevents zoom.
- Safe area insets used for padding.
- Touch callout and highlight disabled.

---

## Known Issues & Observations

1. **Typo in Scene 2**: The heading reads *"A letter from **from** your secret admirer"* — duplicate "from".
2. **Hardcoded Name**: "Anoop" is hardcoded in both Scene 1 heading and the letter header. There's no dynamic name injection via URL params (unlike the product switching).
3. **CTA Links are Placeholders**: All `ctaLink` values are `'#'` — not wired to actual landing pages yet.
4. **Unused Assets**: `heart.json` (Lottie) and `c2-1.png` are present in assets but not referenced in the code.
5. **No Git History**: The repo has a `.git` directory but zero commits (`main` branch has no commits yet).
6. **No Separation of Concerns**: All CSS and JS are inline in `index.html`. No external stylesheets or script files.
7. **No Dynamic Name Support**: The greeting could benefit from a `?name=` URL parameter similar to the product switching mechanism.
8. **Heart JSON Reference**: There's a commented-out line (`// window.heartProductAnimation = null; // No longer needed`) suggesting the heart Lottie was previously used in the product reveal section but was replaced by an inline SVG.

---

## CSS Variables

```css
:root {
    --anim-duration: 4s;       /* Not actively used in JS animations */
    --scene-2-delay: 3.5s;     /* Not actively used — GSAP timeline handles timing */
    --scene-3-delay: 7s;       /* Not actively used — GSAP timeline handles timing */
}
```
These appear to be **legacy variables** from before the GSAP timeline approach was adopted. The actual timing is fully controlled by GSAP.

---

## Summary

This is a **polished, mobile-first promotional microsite** designed for Valentine's Day marketing. It uses a romantic "secret admirer" theme to present HDFC Bank products in an engaging, animated letter format. The core technical approach is a GSAP-driven 3D parallax timeline that transitions through greeting → teaser → interactive envelope → letter reveal, culminating in a product CTA. The product content is dynamically swapped via URL parameters, making it reusable across campaigns.
