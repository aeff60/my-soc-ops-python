# Soc Ops — Copilot Instructions

**Soc Ops** is a Social Bingo game built with FastAPI + Jinja2 + HTMX. Players find people matching questions on a 5×5 board to get 5 in a row.

## Commands

> ⚠️ **Windows Application Control Policy** on this machine blocks `.venv` DLLs. Always use `python -m` instead of `uv run` for running and testing.

```bash
# Dev server
python -m uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

# Tests
python -m pytest tests/ -v

# Lint
uv run ruff check .
```

## Architecture

```
app/
├── main.py          # FastAPI routes — GET /, POST /start /toggle/{id} /reset /dismiss-modal
├── game_service.py  # GameSession — owns board state, called by all routes
├── game_logic.py    # Pure functions: generate_board(), toggle_square(), check_bingo()
├── models.py        # Pydantic (frozen): BingoSquareData, BingoLine, GameState(StrEnum)
├── data.py          # QUESTIONS list + FREE_SPACE constant
├── templates/       # Jinja2 — base.html, home.html, components/
└── static/          # app.css (custom utility classes), htmx.min.js
tests/
├── test_api.py      # httpx TestClient — full route tests
└── test_game_logic.py  # Pure unit tests for game_logic.py
```

## Key Conventions

- **State is server-side**: `GameSession` lives in an in-memory dict keyed by `session_id` cookie (signed via `itsdangerous`/`SessionMiddleware`).
- **HTMX partial responses**: Routes return rendered Jinja2 component fragments, not full pages. Check `hx-target` in templates to understand which component each route replaces.
- **Immutable board state**: `BingoSquareData` and `BingoLine` use `model_config = ConfigDict(frozen=True)`. Use `.model_copy(update={...})` to produce new instances.
- **No JavaScript**: All interactivity via HTMX attributes in templates. Do not add JS except in `static/js/`.
- **Python 3.13+**: Use `match`, `StrEnum`, `X | Y` union syntax freely.
- **Type hints required**: All functions must have full type annotations.

## Design Guide

**Theme: Space Galaxy Glow** — deep void backdrop, OKLCH nebula palette, purposeful glow on state changes. Every bingo square is a star; marking it activates the star; a completed line = a constellation.

### Fonts
| Font | Usage |
|---|---|
| `Orbitron` (700) | Game title `<h1>` only — use `.font-orbitron` |
| `Space Grotesk` (400/600/700) | All body, UI, labels |

### Color Tokens (CSS custom properties in `:root`)
| Token | Role |
|---|---|
| `--space-void` | Body background (darkest) |
| `--space-deep` | Header / panel background |
| `--space-surface` | Card / square surfaces |
| `--space-nebula` | Violet primary accent |
| `--space-cyan` | Marked-state glow |
| `--space-star` | Winning-state amber |
| `--space-text` | Primary text |
| `--space-dim` | Secondary / muted text |
| `--space-border` | Subtle border |

### Key Component Classes
| Class | Purpose |
|---|---|
| `.text-glow` | Violet text-shadow — title only |
| `.btn-nebula` | Violet gradient button with hover glow |
| `.btn-ghost` | Ghost nav button (header back link) |
| `.space-card` | Info panel — dark surface + nebula left border |
| `.space-header` | Game header bar |
| `.space-overlay` | Modal backdrop with `backdrop-filter: blur` |
| `.space-modal` | Modal panel with nebula border glow |
| `.cosmic-banner` | Bingo alert banner |
| `.sq-unmarked` | Default board square |
| `.sq-marked` | Activated square — cyan glow |
| `.sq-winning` | Winning-line square — amber supernova + `pulse-glow` |
| `.sq-free` | FREE SPACE — nebula gradient |

### Rules
- **No Tailwind / Bootstrap / CDN CSS** — all styles in `app/static/css/app.css`
- **No new JS** — all interactivity via HTMX; CSS-only animations
- **Orbitron title-only** — never use on labels, buttons, or body copy
- **OKLCH for all new colors** — never add raw hex/rgb; extend `--space-*` vars
- **Glow = state** — cyan glow means marked; amber glow means winning; nebula glow means interactive hover. Don't add glow decoratively

### Styling Reference
Full utility class list: [css-utilities.instructions.md](instructions/css-utilities.instructions.md)

## Testing Patterns

- API tests use `httpx.TestClient(app)` with session cookies set manually.
- Game logic tests call pure functions directly — no app context needed.
- 25 tests must pass before committing (`python -m pytest`).
- Lint must pass: `uv run ruff check .`

## Available Agents & Prompts

| Agent/Prompt | Purpose |
|---|---|
| [Quiz Master](agents/quiz-master.agent.md) | Generate themed icebreaker questions for `data.py` |
| [Pixel Jam](agents/pixel-jam.agent.md) | Iterative UI design with live Playwright feedback |
| [UI Review](agents/ui-review.agent.md) | Deep Playwright-based UI/UX audit with prioritized findings |
| [TDD Supervisor](agents/tdd.agent.md) | Orchestrates full Red → Green → Refactor TDD cycle |
| [TDD Red](agents/tdd-red.agent.md) / [Green](agents/tdd-green.agent.md) / [Refactor](agents/tdd-refactor.agent.md) | Individual TDD phase agents |
| [setup.prompt.md](prompts/setup.prompt.md) | Onboard a fresh dev environment end-to-end |