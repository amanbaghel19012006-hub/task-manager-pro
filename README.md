# Task Manager Pro

A complete frontend project built with **React, JavaScript (JS), CSS, and HTML** — designed to demonstrate real-world React patterns in an interview.

## Run it locally

```bash
npm install
npm run dev
```

Open the URL Vite prints (usually `http://localhost:5173`).

## What this project demonstrates

### React Concepts (the important part for interviews)
| Concept | Where it's used | Why it matters |
|---|---|---|
| `useState` | Form inputs, filters, search | Basic local state |
| `useEffect` | Auto-focus input, persist theme | Side effects, lifecycle |
| `useRef` | Input focus, drag-and-drop indices | DOM refs without re-render |
| `useMemo` | Filtered/sorted task list, stats | Performance — avoid recalculating on every render |
| `useCallback` | All dispatch handlers | Performance — stable function references for child props |
| `useReducer` | Task CRUD (add/edit/delete/toggle) | Redux-style state management for complex state |
| `useContext` + `createContext` | Theme (light/dark mode) | Global state without prop drilling |
| Custom Hooks | `usePersistedState`, `useDebounce` | Reusable logic extraction |

### JavaScript (JS) Concepts
- Array methods: `map`, `filter`, `sort`, `reduce`-style reducer
- Destructuring, spread/rest operators
- Template literals
- Closures (debounce implementation)
- `Date.now()` for timestamps and relative time calculation

### CSS Concepts
- **Flexbox** — form rows, controls bar, task items
- **CSS Grid** — stats dashboard (`repeat(4, 1fr)`)
- **Custom Properties (variables)** — full light/dark theme system
- **Animations** — `@keyframes slideUp`, `slideIn`, staggered delays
- **Media queries** — responsive breakpoints at 768px and 480px
- **Accessibility** — `:focus-visible`, `prefers-reduced-motion`

### HTML Concepts
- Semantic elements: `<header>`, `<main>`, `<form>`, `<ul>`/`<li>`
- Form validation attributes and `noValidate` with custom JS validation
- `draggable` attribute for drag-and-drop

### Features (functional, not just decorative)
- Add / edit (double-click) / delete / complete tasks
- Filter by status (all/active/completed) and category
- Debounced search (300ms)
- Sort by date or priority
- Drag-and-drop reordering
- Live stats dashboard with progress bar
- Dark/light theme toggle (persisted)
- Form validation with inline error messages
- Empty state handling

## Talking points for your interview

1. **"Why useReducer instead of useState for tasks?"** — Task state has multiple related actions (add, toggle, delete, edit, reorder, clear). A reducer centralizes that logic in one place instead of scattering `setTasks` calls, making it predictable and testable.

2. **"Why useMemo on the filtered list?"** — Without it, filtering/sorting would re-run on every render, even for unrelated state changes like opening the search box. `useMemo` only recalculates when `tasks`, `filter`, `categoryFilter`, `debouncedSearch`, or `sortBy` actually change.

3. **"Why debounce the search?"** — Without debouncing, every keystroke triggers a full filter/sort pass. Debouncing waits 300ms after the user stops typing, reducing unnecessary computation.

4. **"Why Context for theme but not for tasks?"** — Theme is truly global and rarely changes — a good Context fit. Tasks change frequently and are only needed in one component tree, so `useReducer` local to that tree is more appropriate and avoids unnecessary re-renders across the app.

## Next steps to extend it (good interview follow-up answers)
- Connect to a real backend (`fetch`/`axios` + a REST API or Firebase)
- Replace the in-memory store with real `localStorage` or IndexedDB
- Add unit tests with Vitest + React Testing Library
- Add TypeScript for type safety
