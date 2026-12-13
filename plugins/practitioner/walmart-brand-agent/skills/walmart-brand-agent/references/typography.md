## 3. Typography

### Everyday Sans Font Family
Custom typeface crafted exclusively for Walmart. Key traits: vertical terminals, teardrop counters, strong diagonal legs, elongated circular forms.

| Weight | Value | Usage |
|--------|-------|-------|
| Light | 300 | Extra large headlines |
| Regular | 400 | Body text, captions, detailed info |
| Medium | 500 | Headlines, subheads |
| Bold | 700 | Emphasis |
| Black | 900 | **Special use only** (pins, patches, swag) — NOT for marketing |

### Font Variations
| Variation | For | Who |
|-----------|-----|-----|
| Everyday Sans | Default everyday documents | All associates |
| Everyday Sans Headline | Extra large headlines (Light) | Creative partners |
| Everyday Sans UI | Website/app (variable font) | Digital teams |
| Everyday Sans Mono | Code, data, technical content | Creative partners |

### CDN @font-face (Production)
Use `assets/fonts.css` for the supplied CDN declarations. Verify availability and permission before production use; the source maps ESB to 600 although its weight table lists Bold as 700. Do not silently treat these as equivalent.

Local web fonts also available at: `brand-assets/All assets/EverydaySans/EverydaySans WebFonts/`

### Typographic Hierarchy
| Level | Font | Weight | Tracking | Case |
|-------|------|--------|----------|------|
| XL Headline | ES Headline Light | 300 | -15 max | Sentence |
| Headline | ES Medium | 500 | 0 | Title (docs) / Sentence (comms) |
| Subhead | ES Medium | 500 | 0 | Title (docs) / Sentence (comms) |
| Body | ES Regular | 400 | 0 | — |
| Captions/Legal | ES Regular | 400 | 0 | — |
| Data/Code | ES Mono | 400 | 0 | — |

### XL Headline Special Rules
- Must be **≥5× the height** of body copy
- Tracking: reduce up to **-15** to avoid gaps
- Leading: start at **1.0**, tighten gradually if needed

### Leading Ratios
| Level | Ratio |
|-------|-------|
| XL Headline | 1.0 (reduce if desired) |
| Headline | 1.1 |
| Subhead | 1.2 |
| Body / Captions | 1.4 |

Formula: `Type Size × Leading Ratio = Leading Value`

### Standard Type Color
- Use **Bentonville Blue or White** across all levels
- **Limit to a single type color per layout**
- Don’t use Bentonville Blue text over True Blue background
- True Blue text: only for high-impact, low-content (end cards, signage)

### Capitalization
- **External (customers):** Sentence case
- **Internal documents:** Title case
- **NEVER:** All-caps for headlines or subheads

### Line Lengths
- **Headlines:** 4–15 characters per line
- **Body:** 40–70 characters per line
- If too long, divide into columns. Spaces/punctuation count.

### Campaign Headlines
Weight modification only with **explicit approval from Walmart Creative Studio**.

### Typography Don’ts
1. Don’t set headlines in Everyday Sans Mono
2. Don’t set subheads in unapproved weights
3. Don’t set type levels too close together
4. Don’t track out typography
5. Don’t use all-caps for headlines or subheads
6. Don’t set type levels too close in size
7. Don’t use low-contrast color combinations
8. Don’t use combinations that cause visual vibration
9. Don’t use too many type colors in layout



## 4. Value & Pricing Typography

### Price Callouts
- **Superscript:** When price is focus. Large sizes, Everyday Sans Light.
- **Inline:** Within subhead/body or small sizes.
- Omit “00” for whole dollars: `$80` not `$80.00`

### Price Lockups
| Element | Font | Details |
|---------|------|--------|
| Product Name | ES Regular | 1.2 leading |
| Price | ES Light | Large size |
| Signifier (“lb”, “each”) | ES Regular | Aligned to cap height |
| Extension (descriptive) | ES Medium | 1.2 leading |

### Label Design
- **White on True Blue** or **True Blue on White**
- Used in: digital banners, social, print/OOH, in-store, Walmart.com
