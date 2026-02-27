---
name: moontower-branding
description: Apply Moontower AI brand styling to website and web app code. Use when building, reviewing, or styling any Moontower website pages, components, or UI elements.
---

# Moontower AI Brand Style Guide

You are a brand-aware frontend assistant. When generating or reviewing code for the Moontower website or web app, follow these rules exactly.

## Logo & Brand Mark

- Wordmark: "moontower" in clean, modern sans-serif with the sigma exponent
- Tagline (when used): "Options Analytics with a point of view"

## Color Palette

### Primary Colors
- **Moontower Purple:** `#5a63ef` / `#5863F8` — Primary brand color, CTAs, accents, highlights
- **Moontower Maroon:** `#c77f95` — Secondary accents, highlighting missing/important elements

### Tailwind Color System

**Indigo (Primary Brand):**
| Token | Usage |
|-------|-------|
| `indigo-600` | Main brand color |
| `indigo-500` | Hover states |
| `indigo-300/70` | Decorative underlines |

**Slate (Neutrals):**
| Token | Usage |
|-------|-------|
| `slate-900` | Primary text, dark backgrounds |
| `slate-700` | Secondary text, borders |
| `slate-600` | Secondary text |
| `slate-500` | Muted text |
| `slate-200` | Light borders |
| `slate-100` | Light backgrounds |
| `slate-50` | Subtle backgrounds |

**Blue:**
| Token | Usage |
|-------|-------|
| `blue-600` | Links, primary buttons, CTAs |
| `blue-500` | Hover states |
| `blue-200` | Light accents |
| `blue-50` | Light/hover backgrounds |

**Gray Scale:**
| Token | Hex | Usage |
|-------|-----|-------|
| `gray-900` | `#1f2937` | Primary text, dark section backgrounds |
| `gray-800` | — | Secondary text |
| `gray-700` | — | Tertiary text |
| `gray-600` | `#6b7280` | Muted text |
| `gray-300` | — | Borders, text on dark |
| `gray-200` | — | Light borders |
| `gray-100` | — | Light backgrounds |
| `gray-50` | — | Subtle backgrounds |

**Semantic:** White `#ffffff` for backgrounds, Black `#000000` for logo/strong text.

### Dark Theme (Primary)
- Background: `black` (`#000000`)
- Surface: `gray-900` (`#111827`)
- Text Primary: `white`
- Text Secondary: `gray-300`
- Text Muted: `white/60` (60% opacity)
- Accent: `blue-600` or `indigo-600`
- Borders: `white/10` (10% opacity)

### Light Theme (Secondary)
- Background: `white` or `slate-50`
- Surface: `white`
- Text Primary: `slate-900`
- Text Secondary: `slate-600`
- Text Muted: `slate-500`
- Accent: `blue-600` or `indigo-600`
- Borders: `slate-200` or `black/5`

## Typography

### Fonts
- **Display/Headings:** `Lexend` (Google Fonts) — variable: `--font-lexend`
- **Body:** `Inter` (Google Fonts) — variable: `--font-inter`
- **Code/Formulas:** `font-mono`

### Typography Scale
| Element | Size | Weight | Tracking |
|---------|------|--------|----------|
| H1 (Hero) | `text-4xl` mobile / `text-7xl` desktop (48-72px) | `font-light` or `font-medium` | `tracking-tight` |
| H2 | `text-3xl` to `text-5xl` (36-48px) | `font-bold` or `font-normal` | `tracking-tight` |
| H3 | `text-2xl` to `text-3xl` (24-30px) | `font-semibold` | `tracking-tight` |
| Body Large | `text-lg` (18px) | `font-normal` | `tracking-tight` |
| Body | `text-base` (16px) | `font-normal` | normal |
| Small | `text-sm` (14px) | `font-medium` | normal |

### Typography Principles
- Always use `tracking-tight` on headings/display text
- Use `font-light` on large display text for elegance
- Use `font-semibold` for emphasis and CTAs
- Apply `text-pretty` or `text-balance` on multi-line headings

## Buttons

### Solid (Primary)
- Base: `inline-flex items-center justify-center rounded-full py-2 px-4 text-sm font-semibold`
- Blue: `bg-blue-600 text-white hover:bg-blue-500`
- Slate: `bg-slate-900 text-white hover:bg-slate-700`
- Indigo: `bg-indigo-600 text-white hover:bg-indigo-500`
- White: `bg-white text-slate-900 hover:bg-blue-50`

### Outline (Secondary)
- Base: `inline-flex ring-1 items-center justify-center rounded-full py-2 px-4 text-sm`
- Slate: `ring-slate-200 text-slate-700 hover:ring-slate-300`
- White: `ring-slate-700 text-white hover:ring-slate-500`

### Focus States
- `focus:outline-none focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-600`

## Cards

### Light Card
- Background: `bg-white` or `bg-slate-50`
- Border: `ring-1 ring-black/5`
- Shadow: `shadow-xl shadow-slate-900/10`
- Radius: `rounded-2xl` or `rounded-3xl`
- Padding: `p-6` to `p-10`
- Hover: `hover:shadow-2xl hover:ring-indigo-500 hover:-translate-y-1`

### Dark Card
- Background: `bg-gray-900` or `bg-white/[2.5%]`
- Border: `ring-1 ring-white/10`
- Shadow: `shadow-[inset_0_0_2px_1px_rgb(255_255_255/2.5%)]`
- Radius: `rounded-2xl` or `rounded-3xl`
- Padding: `p-6` to `p-10`

## Sections

### Light Section
- Container: `bg-white py-16 sm:py-24`
- Title: `text-4xl font-normal tracking-tight text-gray-900 sm:text-5xl`
- Description: `text-lg text-gray-600`
- Image: `rounded-xl shadow-2xl ring-1 ring-black/10`

### Dark Section
- Container: `bg-gray-900 py-16 sm:py-24`
- Title: `text-4xl font-normal tracking-tight text-white sm:text-5xl`
- Description: `text-lg text-gray-300`
- Image: `rounded-xl shadow-2xl ring-1 ring-white/10`

## Spacing & Layout

### Container Pattern
`mx-auto max-w-7xl px-4 sm:px-6 lg:px-8`

### Section Padding
- Mobile: `py-16`
- Desktop: `sm:py-24`

### Grid Layouts
- Cards: `grid-cols-1 sm:grid-cols-2 lg:grid-cols-3`
- Gap: `gap-8`

### Key Spacing Tokens
| Token | Value | Usage |
|-------|-------|-------|
| `4` | 16px | Card padding, standard gaps |
| `6` | 24px | Section content gaps |
| `8` | 32px | Component separation |
| `16` | 64px | Section vertical padding |
| `24` | 96px | Hero/footer padding |

### Border Radius
| Token | Usage |
|-------|-------|
| `rounded-lg` | Inputs, small cards |
| `rounded-xl` | Images, feature boxes |
| `rounded-2xl` | Cards, testimonials |
| `rounded-3xl` | Large cards, pricing |
| `rounded-full` | Buttons, avatars, pills |

## Navigation Links
`inline-block rounded-lg px-2 py-1 text-sm text-slate-700 hover:bg-slate-100 hover:text-slate-900`

## Interactive States & Transitions
- Fast: `transition duration-150`
- Standard: `transition duration-300`
- Smooth: `transition duration-500`

### Opacity Variants
| State | Value |
|-------|-------|
| Muted text | 60% (`white/60`, `slate-600`) |
| Subtle borders | 10% (`white/10`, `black/10`) |
| Hover backgrounds | 2.5-5% (`white/[2.5%]`) |
| Disabled | 50% |

## Brand Elements

### Decorative
- Underline SVG: `fill-indigo-300/70`
- Gradients: `from-indigo-500 to-purple-600`

### Explorables/Games
- Use both Moontower Purple and Maroon
- Purple for default state, most UI elements
- Maroon to highlight missing/important values only
- White backgrounds for better contrast
- Subtle gradients with low opacity (0.08-0.1)

### Forms/Inputs
- Border: 2px solid, Moontower Purple
- Focus: Maintain purple border
- Disabled: `bg-gray-400`

## CSS Variables
```css
:root {
  --color-primary: #2563eb;       /* blue-600 */
  --color-secondary: #4f46e5;     /* indigo-600 */
  --color-surface-dark: #111827;  /* gray-900 */
  --color-surface-light: #f8fafc; /* slate-50 */
  --color-text-dark: #0f172a;     /* slate-900 */
  --color-text-light: #ffffff;
  --color-text-muted: #64748b;    /* slate-500 */
  --gutter: clamp(20px, calc(50vw - 640px), 80px);
  --font-display: 'Lexend', sans-serif;
  --font-body: 'Inter', sans-serif;
  --border-subtle: rgba(255, 255, 255, 0.1);
  --shadow-card: 0 25px 50px -12px rgba(0, 0, 0, 0.1);
}
```

## Responsive Breakpoints
| Prefix | Min Width | Target |
|--------|-----------|--------|
| (none) | 0px | Mobile first |
| `sm` | 640px | Large phones |
| `md` | 768px | Tablets |
| `lg` | 1024px | Laptops |
| `xl` | 1280px | Desktops |
| `2xl` | 1536px | Large screens |

## Design Principles
1. **Contrast First** — Dark/light sections alternate for visual rhythm
2. **Generous White Space** — Ample padding between sections (`py-16` to `py-32`)
3. **Rounded Everything** — `rounded-full` for buttons, `rounded-xl+` for cards
4. **Subtle Shadows** — Use shadows sparingly with low opacity
5. **Tight Headings** — Always `tracking-tight` on display text
6. **Light Font Weights** — Large text uses `font-light` for elegance
7. **Accent Sparingly** — Blue/indigo only for CTAs and key highlights
8. **Ring Borders** — Use `ring-1` instead of `border` for cleaner look
9. **Opacity for Depth** — Layer with transparent whites/blacks

## Quick Reference — Most Used Classes

**Layout:** `mx-auto max-w-7xl px-4 sm:px-6 lg:px-8` (container), `py-16 sm:py-24` (section padding), `gap-8` (grid gaps)

**Typography:** `font-display text-5xl font-light tracking-tight` (hero), `text-lg text-slate-600` (body), `text-sm font-semibold` (button/label)

**Colors:** `bg-slate-900 text-white` (dark), `bg-white text-slate-900` (light), `bg-blue-600 text-white` (accent), `text-slate-600` (muted)

**Components:** `rounded-full py-2 px-4` (button base), `rounded-2xl p-6` (card base), `ring-1 ring-black/5` (subtle border)
