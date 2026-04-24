---
description: CSS utility classes and styling practices for this Python/Jinja2 project.
---

# CSS Styling Practices — Space Galaxy Glow Theme

## Dev Checklist
Before committing, verify:
- [ ] `uv run ruff check .` — lint passes
- [ ] `python -m uvicorn app.main:app --reload` — app starts
- [ ] `python -m pytest tests/ -v` — all 25 tests pass

## Overview
Custom CSS utility classes (similar to Tailwind) in `app/static/css/app.css`. **Space Galaxy Glow** theme: deep void background, OKLCH palette, `Space Grotesk` body font, `Orbitron` for game title only. No Tailwind/Bootstrap/CDN CSS.

## CSS Custom Properties (`:root`)
```css
--space-void      /* body background (darkest) */
--space-deep      /* header/panel bg */
--space-surface   /* card/square surfaces */
--space-lift      /* hover lift state */
--space-nebula    /* violet primary accent */
--space-nebula2   /* deep violet secondary */
--space-cyan      /* marked state glow */
--space-rose      /* bingo celebration */
--space-star      /* winning squares (amber) */
--space-text      /* primary text */
--space-dim       /* secondary/muted text */
--space-border    /* subtle border */
--space-border-glow /* glowing border on active elements */
```

## Available Utilities

### Layout
```css
.flex, .flex-col, .flex-1
.grid, .grid-cols-5
.items-center, .justify-center, .justify-between
```

### Spacing
```css
.p-1, .p-3, .p-4, .p-6
.px-3, .px-4, .px-6, .px-8
.py-1\.5, .py-2, .py-3, .py-4
.mb-2, .mb-3, .mb-4, .mb-6, .mb-8, .mx-auto
.gap-1, .space-y-2
```

### Sizing
```css
.h-full, .w-full, .w-16, .min-h-full
.max-w-xs, .max-w-sm, .max-w-md
.aspect-square, .min-h-[60px]
```

### Colors (space-remapped)
```css
/* Backgrounds — now map to space vars */
.bg-white     → var(--space-surface)
.bg-gray-50   → var(--space-void)
.bg-gray-100  → var(--space-deep)
.bg-amber-100 → nebula glow tint
.bg-amber-200 → star glow tint
.bg-accent    → nebula gradient (linear-gradient)
.bg-marked    → cyan glow tint
.bg-black/50  → space overlay (dark + blur)

/* Text */
.text-white, .text-gray-500–900, .text-green-600, .text-green-800
.text-amber-500, .text-amber-800, .text-amber-900
```

### Typography
```css
/* Sizes (only these exist) */
.text-xs, .text-sm, .text-lg, .text-3xl, .text-4xl, .text-5xl
.font-semibold, .font-bold
.font-orbitron   /* Orbitron — use only for game title */
.text-center, .text-left, .leading-tight
```

### Borders & Shadows
```css
.border, .border-b
.border-gray-200, .border-gray-300, .border-amber-400, .border-marked-border
.rounded, .rounded-lg, .rounded-xl
.shadow-sm, .shadow-xl  /* shadow-xl now includes nebula glow */
```

### Space Components
```css
.text-glow       /* violet text-shadow glow — use on titles */
.btn-nebula      /* violet gradient button with hover glow */
.btn-ghost       /* ghost button — header nav */
.space-header    /* game header bar */
.space-card      /* how-to-play / info panel with nebula left border */
.space-overlay   /* modal backdrop with blur */
.space-modal     /* modal panel */
.cosmic-banner   /* bingo alert banner */
```

### Bingo Square States
```css
.sq-unmarked  /* default square — dark surface, dim border */
.sq-marked    /* activated — cyan glow border + box-shadow */
.sq-winning   /* winning line — amber supernova + pulse-glow animation */
.sq-free      /* FREE space — nebula gradient */
.star-mark    /* ★ icon on marked squares (cyan) */
.star-mark-win /* ★ icon on winning squares (amber) */
```

### Positioning & Interactivity
```css
.fixed, .absolute, .relative, .inset-0
.top-0\.5, .right-0\.5, .z-50
.select-none, .wrap-break-word, .hyphens-auto
```

### Transitions & Animation
```css
.transition-all, .transition-colors, .duration-150
.animate-[bounce_0.5s_ease-out]  /* remapped to float-in */
/* @keyframes: pulse-glow, supernova, float-in, bounce */
```

## Best Practices

1. **Space vars for color**: Always use `var(--space-*)` instead of raw hex/rgb
2. **Orbitron sparingly**: Only game title (`h1.font-orbitron`) — not headings, labels, or buttons
3. **No glassmorphism everywhere**: `backdrop-filter` is reserved for `space-overlay` only
4. **Square states via classes**: Use `.sq-unmarked / .sq-marked / .sq-winning / .sq-free` — not ad-hoc color utilities on board buttons
5. **Glow = state change**: Box-shadow glows communicate state (cyan=marked, amber=winning, nebula=hover) — don't add glow purely decoratively

## Example Component Styling
```html
<!-- Start screen -->
<h1 class="font-orbitron text-4xl font-bold text-glow">Soc Ops</h1>
<button class="w-full btn-nebula font-semibold py-4 px-8 rounded-lg text-lg">Launch Game</button>

<!-- Info card -->
<div class="space-card rounded-lg p-6 mb-8">...</div>

<!-- Bingo square (marked) -->
<button class="sq-marked border rounded ...">...</button>
```