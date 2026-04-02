# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev      # Start dev server at http://localhost:5173
npm run build    # Production build
npm run lint     # ESLint
npm run preview  # Preview production build
```

> **Note:** Vite 7+ requires Node.js 20.19+. This repo runs Vite 5 to support Node 20.11.x.

## Architecture

This is a single-component React app — all logic lives in `src/App.jsx`. There are no sub-components, no routing, and no external state management.

**State in `App`:**
- `transactions` — array of `{ id, description, amount, type, category, date }`. `amount` is stored as a string (known bug — causes string concatenation instead of numeric addition in the summary totals).
- Form state: `description`, `amount`, `type`, `category`
- Filter state: `filterType`, `filterCategory`

**Data flow:** filtering is computed inline (not memoized) from `transactions` on every render. Summary totals (income, expenses, balance) are also computed inline via `reduce`.

The app has no persistence — state resets on page reload.
