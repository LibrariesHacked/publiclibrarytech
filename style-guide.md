---
title: Style guide
nav_exclude: true
search_exclude: true
editorial_reviewed: true
published: true
---

# Style guide

Design tokens, components and writing conventions used on **Public library technology**, built on Just the Docs.

## Colours

The primary brand colour is configured in `_data/brand.yml` (`--plt-brand`) and paired with high-contrast slate neutrals for accessible reading (WCAG 2.2 AA).

<div class="sg-swatches">
  <div class="sg-swatch">
    <div class="sg-swatch-colour" style="background: var(--plt-brand, #1565c0);"></div>
    <div class="sg-swatch-meta"><strong>Brand</strong><code>--plt-brand (#1565c0)</code></div>
  </div>
  <div class="sg-swatch">
    <div class="sg-swatch-colour" style="background: #0f172a;"></div>
    <div class="sg-swatch-meta"><strong>Ink</strong><code>--plt-ink (#0f172a)</code></div>
  </div>
  <div class="sg-swatch">
    <div class="sg-swatch-colour" style="background: #475569;"></div>
    <div class="sg-swatch-meta"><strong>Muted text</strong><code>--plt-muted (#475569)</code></div>
  </div>
  <div class="sg-swatch">
    <div class="sg-swatch-colour" style="background: #f8fafc;"></div>
    <div class="sg-swatch-meta"><strong>Surface</strong><code>--plt-surface (#f8fafc)</code></div>
  </div>
  <div class="sg-swatch">
    <div class="sg-swatch-colour" style="background: #e2e8f0;"></div>
    <div class="sg-swatch-meta"><strong>Border</strong><code>--plt-border (#e2e8f0)</code></div>
  </div>
</div>

## Typography

- **Font stack**: System UI sans-serif (`-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif`) for fast loading and zero third-party font requests.
- **Line height**: `1.65` on body copy for comfortable long-form reading.
- **Headings**: Tightened tracking (`-0.015em`); `h2` includes a subtle bottom rule (`--plt-border`) to separate sections clearly.

### Example heading hierarchy

> Blockquotes use a left brand accent bar on a `--plt-surface` background.

## Tables

Tables are wrapped in `.table-wrapper` with a `1px` border, `8px` radius, uppercase column headers, and row hover highlighting.

| Column | Example | Notes |
|---|---|---|
| Supplier | Open Fifth | Formerly PTFS Europe |
| System | Koha | Open source LMS |

## Tags

Metatags render inside `.metatags` as pill badges using a soft tint of `--plt-brand` that fills on hover:

<div class="metatags">
  <p class="label"><a href="#tags">Open Fifth</a></p>
  <p class="label"><a href="#tags">Koha</a></p>
  <p class="label"><a href="#tags">Open source</a></p>
</div>

## Writing style

- **Plain English**: Write short, direct sentences. Avoid jargon and filler.
- **British spelling**: Use UK spelling (*organisation*, *programme*, *cataloguing*, *procurement*).
- **Dates**: Use `D Month YYYY` in prose (e.g. *14 December 2020*) and `YYYY-MM-DD` in front matter.
- **Accuracy and sources**: Only state facts verified against primary sources; link to the original source where available.
- **Editorial review**: Set `editorial_reviewed: true` in front matter only after checking text and summaries against their sources.
