# Copilot Workspace Instructions

## Development Checklist

Before committing any changes, ensure:

- [ ] `uv run ruff check .` passes with no errors
- [ ] `uv run pytest` passes
- [ ] Code follows Python conventions (snake_case, type hints)
- [ ] No unused variables or imports

## Project Overview

**Soc Ops** is a Social Bingo game built with Python (FastAPI + Jinja2 + HTMX). Players find people who match questions to mark squares and get 5 in a row.

## Architecture

```
app/
├── templates/       # Jinja2 HTML templates
│   ├── base.html
│   ├── home.html
│   └── components/  # bingo_board, bingo_modal, game_screen, start_screen
├── static/          # CSS & JS assets
├── models.py        # Pydantic models (GameState, BingoSquare)
├── game_logic.py    # Board generation & bingo detection
├── game_service.py  # Session management (GameSession)
├── data.py          # Question bank
└── main.py          # FastAPI routes & HTMX endpoints
tests/
├── test_api.py      # API endpoint tests (httpx + TestClient)
└── test_game_logic.py  # Game logic unit tests
```

## Key Commands

```bash
uv run uvicorn app.main:app --reload --port 8000  # Run dev server
uv run pytest                                       # Run tests
uv run ruff check .                                 # Lint
```

## Styling

Uses custom CSS utility classes (Tailwind-like) in `app/static/css/app.css`:
- Layout: `.flex`, `.grid`, `.items-center`
- Spacing: `.p-4`, `.mb-2`, `.mx-auto`
- Colors: `.bg-accent`, `.bg-marked`, `.text-gray-700`

## Design Guide

### Theme: Space Galaxy Glow

The current UI theme is **Space Galaxy Glow** — a deep-space aesthetic combining dark cosmic backgrounds, luminous neon accents, and star-field atmosphere.

**Color Palette**
- Background: deep navy/black (`#050a1a`, `#0d1b3e`)
- Primary glow: electric cyan (`#00e5ff`)
- Secondary glow: violet-magenta (`#b936f5`)
- Accent: neon blue-white (`#7df9ff`)
- Text: ice white (`#e0f7ff`), muted starlight (`#8ab4cc`)

**Typography**
- Headings: `Orbitron` (Google Fonts) — geometric, futuristic
- Body: `Exo 2` — readable with a sci-fi feel
- Avoid: system-ui, Inter, Roboto, Arial

**Visual Effects**
- Star-field backgrounds using layered CSS radial-gradient / box-shadow dot patterns
- Glowing text with `text-shadow` (multi-layer cyan/violet blur)
- Glowing borders and buttons with `box-shadow` neon pulses
- Subtle `@keyframes` animations: float, pulse-glow, staggered fade-in on page load

**Layout Principles**
- Full-viewport dark canvas; content centered vertically and horizontally
- Card components with semi-transparent dark glass (backdrop-filter blur, rgba backgrounds)
- Generous whitespace to let glow effects breathe
- Mobile-first; single-column stacked layout

**CSS Conventions**
- Add new utilities to `app/static/css/app.css` following the existing Tailwind-like pattern
- Use CSS variables (`:root`) for theme colors so they propagate consistently
- Keep specificity low; compose single-purpose utilities

**State Management**
- `GameSession` manages game state server-side
- State persisted via signed cookies (itsdangerous)
- HTMX handles partial page updates without full reloads
