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

## State Management

- `GameSession` manages game state server-side
- State persisted via signed cookies (itsdangerous)
- HTMX handles partial page updates without full reloads

## Design Guide

### Visual Theme
- **Dark Mode**: The UI uses a deep space-inspired dark background with layered gradients and subtle galaxy effects.
- **Cyberpunk Neon Accents**: Neon green (#39ff14), cyan (#00fff7), and magenta (#ff00de) are used for glowing highlights, buttons, and headings.
- **Panel/Surface**: Panels and cards use semi-transparent, dark backgrounds with neon glow borders and shadows for depth.

### Typography
- **Fonts**: Uses 'Orbitron', 'Audiowide', and 'Share Tech Mono' (Google Fonts) for a futuristic, cyberpunk feel.
- **Headings**: Large, bold, and neon-glowing. Main title uses Orbitron/Audiowide.
- **Body/Text**: Monospaced or geometric sans-serif for clarity and style.

### Components
- **Buttons**: Neon gradient backgrounds, bold text, glowing box-shadows, animated on hover.
- **Bingo Board**: Each square is a dark panel with neon border; marked/winning squares glow in accent colors.
- **Modals**: Centered, with strong neon border and animated bounce-in effect.

### Effects & Motion
- **Background**: Animated galaxy gradient overlay for depth and atmosphere.
- **Glow**: Neon text and box-shadows on interactive elements.
- **Micro-interactions**: Button hover/focus states, modal entrance animation.

### CSS Utilities
- Compose with project utility classes (see app/static/css/app.css)
- Use `.neon`, `.neon-blue`, `.neon-pink`, `.btn-neon`, `.bg-panel` for theme elements

### Best Practices
- Avoid generic AI/boilerplate design. Commit to the theme.
- Use CSS variables and utility classes for consistency.
- Test in dark environments for contrast and readability.
