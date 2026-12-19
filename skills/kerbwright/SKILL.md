---
name: kerbwright
description: Source-level accessibility auditor and fixer for Shopify Liquid themes. Use when asked to audit or fix a Shopify theme for WCAG 2.1 A/AA problems (missing alt text, unlabeled icon buttons or form fields, missing lang/main/skip link, duplicate ids, heading skips, low-contrast CSS colours, removed focus outlines, target=_blank links). It patches the theme's Liquid/HTML/CSS source in a Shadow copy (no overlay JavaScript) and writes a unified diff, a JSON report, and an offline HTML scorecard. Local only, no network.
license: MIT
---

# Kerbwright skill

Kerbwright reads a Shopify theme folder (`layout/`, `sections/`, `snippets/`, `templates/`, `assets/*.css`)
and finds deterministic WCAG 2.1 A/AA defects in the source. It fixes the ones it can repair safely and lists
the rest for a human. Every Liquid tag (`{{ ... }}`, `{% ... %}`) is masked before analysis and restored byte for byte.

## When to use

- A merchant or agency asks "is my theme accessible?" or "fix the accessibility issues in this theme".
- Before swapping an overlay widget for real source fixes.
- As a pre-publish regression check on a duplicated (unpublished) theme.

## Commands (Python 3.10+, stdlib only)

Run from the `moonshot-kerbwright` folder:

```bash
# Read-only audit (human or JSON)
python3 -m kerbwright audit path/to/theme
python3 -m kerbwright audit path/to/theme --json

# Choose a new output directory and fresh evidence prefix outside the theme
python3 -m kerbwright fix path/to/theme --out path/to/theme-shadow --evidence out/theme
#   -> out/theme.diff  out/theme.report.json  out/theme.scorecard.html
```

## What it fixes (and what it leaves for a human)

| Rule | WCAG 2.1 | Auto-fix |
|---|---|---|
| `html-lang` | 3.1.1 (A) | adds `lang="{{ request.locale.iso_code }}"` |
| `landmark-main` | 1.3.1 / 2.4.1 (A) | renames the `content_for_layout` wrapper to `<main>`, or wraps it |
| `skip-link` | 2.4.1 (A) | inserts a skip link aimed at `<main>`, hidden until focused |
| `image-alt` | 1.1.1 (A) | Liquid alt from the image object (`product.featured_image.alt` falling back to `product.title`), logo, or `alt=""` for decorative files. Static content photos stay manual |
| `control-name` | 4.1.2 / 2.4.4 (A) | `aria-label` from icon/class keywords (close, search, cart, menu...). Unknown icons stay manual |
| `form-label` | 1.3.1 / 4.1.2 (A) | `aria-label` from placeholder (copies Liquid), field name, or type |
| `duplicate-id` | 4.1.1 (A, 2.1) | renames repeats (`-2`) or adds `-{{ forloop.index }}` in loops. Manual if CSS/JS references the id |
| `heading-order` | 1.3.1 (G141) | re-levels the tag and keeps the look with the theme's `.hN` class. Manual if the theme has no such class |
| `new-window-hint` | 3.2.5 (G201, advisory) | adds a visually hidden "(opens in a new window)" and `rel="noopener"` |
| `color-contrast` | 1.4.3 (AA) | nearest passing shade (WCAG relative luminance), keeping light-on-dark or dark-on-light. Light text with no known surface is flagged, not recoloured |
| `focus-visible` | 2.4.7 (AA) | appends a `:focus-visible` outline rule after `outline: none` traps |

## Guarantees

- Same theme in, byte-identical patch out. A second run gives an empty diff.
- Zero runtime JavaScript is added. The only CSS added is a small `<style data-kerbwright>` block, and only when a fix uses its helper classes.
- Claims stay honest: "fixed N detected issues in your source". Never say "compliant" or "lawsuit-proof".

## Kill-gate (fixtures)

`python3 -m kerbwright.verify_killgate` renders before/after pages in headless Chromium and checks console errors, overflow, layout geometry, pixel diff, idempotency, and an independent accessibility-tree check. Results: `results/killgate-results.json`, verdict: `KILLGATE-VERDICT.md`.
