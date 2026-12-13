## 2. Color System

### Primary Palette
| Color | Hex | PMS | Usage |
|-------|-----|-----|-------|
| True Blue | `#0053E2` | 2728 C | Primary brand blue, headlines, CTAs |
| White | `#FFFFFF` | — | Backgrounds, text on dark |
| Spark Yellow | `#FFC220` | 1235C | Spark icon, highlights, accents |

### Accent Blues
| Color | Hex | PMS | Usage |
|-------|---|-------|
| Sky Blue | `#A0DDF7` | 9441C | Backgrounds, chart hierarchy |
| Everyday Blue | `#40BDF5` | 297C | Charts, graphs, infographics |
| Bentonville Blue | `#001E60` | 2757C | Typography, dark text |

### Semantic Colors
| Token | Hex | Usage |
|-------|-----|-------|
| `red.100` | `#EA1100` | Error, danger, destructive |
| `green.100` | `#2A8703` | Success, positive |
| `spark.140` | `#995213` | Warning text |
| `spark.10` | `#FFF8E1` | Warning background |

### Neutrals
| Token | Hex | Usage |
|-------|-----|-------|
| `gray.5` | `#F8F8F8` | Page background |
| `gray.10` | `#F1F1F2` | Subtle card/section bg |
| `gray.50` | `#C0C0C8` | Borders, dividers |
| `gray.100` | `#74747B` | Secondary text |
| `gray.160` | `#2E2F32` | Primary text |

### Interactive States
Default → Hover (+10) → Pressed (+30). Example: `blue.100` → `blue.110 (#004AC9)` → `blue.130 (#003A9E)`.
Disabled: `gray.50` (light) / `gray.100` (dark).

### Button Colors
- **Primary:** `blue.100` bg, white text
- **Secondary:** white bg, `gray.160` border
- **Destructive:** `red.100` bg, white text

### Approved Color Pairings
| Background | Text | Spark | Usage |
|-----------|------|-------|-------|
| White `#FFFFFF` | True Blue `#0053E2` | Yellow `#FFC220` | **Primary** — most comms |
| Sky Blue `#A0DDF7` | True Blue `#0053E2` | Yellow `#FFC220` | Special use |
| True Blue `#0053E2` | White `#FFFFFF` | Yellow `#FFC220` | High impact |
| Spark Yellow `#FFC220` | True Blue `#0053E2` | True Blue `#0053E2` | Accent |
| Bentonville Blue `#001E60` | White `#FFFFFF` | Yellow `#FFC220` | Max contrast |

**Note:** True Blue type is reserved for high-impact, low-content applications (video end cards, supers, signage). Don’t use True Blue for small, dense, or detailed copy.

### Over Photography
- Default: **White type and White logos**
- Lighter photos: True Blue wordmark + yellow Spark may give better contrast

### Waterfall Treatment
Organize blues (+ White) into a gradient for hierarchy in charts, tables, graphs.

### Accessibility
- **WCAG 2.2 Level AA** minimum (aim for AAA)
- Normal text: **4.5:1** contrast ratio
- Large text (14pt bold / 18pt regular): **3:1**
- True Blue text is NOT AAA compliant at small sizes — avoid

### Color Don’ts
1. Don’t use wordmark in unapproved colors
2. Don’t use wordmark at partial opacity
3. Don’t use low-contrast colors for wordmark
4. Don’t use text colors that inhibit legibility
5. Don’t use text colors that cause visual discomfort
6. Don’t combine too many type colors in layout
7. Don’t recolor individual sparklets
8. Don’t use Spark in unapproved colorways
9. Don’t use yellow Spark on low-contrast colors

The pairing table does not override logo-specific colorways or the restriction on dense True Blue text. Verify actual contrast; do not assume a listed pairing passes AA.
