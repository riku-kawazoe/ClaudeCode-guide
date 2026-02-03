# CLAUDE.md - AI Assistant Guide

This document provides guidance for AI assistants working with this codebase.

## Project Overview

A simple TODO application built with vanilla JavaScript, HTML, and CSS. The app allows users to create, complete, delete, and filter tasks with data persistence via localStorage.

**Language**: Japanese (UI text is in Japanese)

## Tech Stack

- **Frontend**: Vanilla JavaScript (ES6+)
- **Markup**: HTML5
- **Styling**: CSS3 with Flexbox
- **Storage**: Browser localStorage
- **Build Tools**: None (no bundler, runs directly in browser)

## Project Structure

```
.
├── index.html     # Main HTML structure and entry point
├── app.js         # Application logic and state management
├── styles.css     # All styling (gradient background, responsive design)
└── CLAUDE.md      # This file
```

## Architecture

### State Management (app.js)

The app uses a simple global state pattern:

- `todos`: Array of todo objects `{ id: number, text: string, completed: boolean }`
- `currentFilter`: String filter state (`'all'` | `'active'` | `'completed'`)

### Key Functions

| Function | Purpose |
|----------|---------|
| `loadTodos()` | Initialize state from localStorage |
| `saveTodos()` | Persist state to localStorage |
| `addTodo()` | Create new todo item |
| `deleteTodo(id)` | Remove todo by ID |
| `toggleTodo(id)` | Toggle completion status |
| `getFilteredTodos()` | Filter todos based on current filter |
| `renderTodos()` | Re-render the entire todo list |
| `escapeHtml(text)` | Security: escape HTML to prevent XSS |

### Data Flow

1. User action triggers event handler
2. State (`todos` array) is modified
3. `saveTodos()` persists to localStorage
4. `renderTodos()` re-renders the UI

## Code Conventions

### JavaScript

- DOM elements are cached at the top of the file
- Comments are written in Japanese
- IDs use camelCase (`todoInput`, `addBtn`)
- Event handlers are attached after DOM element queries
- Uses `Date.now()` for unique ID generation

### CSS

- BEM-like naming for component classes (`.todo-item`, `.todo-checkbox`, `.todo-text`)
- State classes use simple names (`.completed`, `.active`)
- CSS custom properties are not used; colors are hardcoded
- Primary color: `#667eea` (purple-blue)
- Danger color: `#ff4757` (red)

### HTML

- Uses `lang="ja"` for Japanese content
- Semantic elements where appropriate
- IDs for JavaScript hooks, classes for styling

## Security Considerations

- **XSS Prevention**: The `escapeHtml()` function sanitizes user input before rendering
- **localStorage**: Data is stored locally; no server communication

## Development Guidelines

### Running the App

Open `index.html` directly in a browser. No build step or server required.

```bash
# Option 1: Direct file open
open index.html

# Option 2: Simple HTTP server (if needed for development)
python -m http.server 8000
```

### Making Changes

1. **UI Changes**: Edit `index.html` for structure, `styles.css` for appearance
2. **Logic Changes**: Edit `app.js` for functionality
3. **Test manually** by opening `index.html` in browser

### Adding New Features

When adding features, follow the existing pattern:

1. Add necessary DOM elements in `index.html`
2. Cache new DOM elements at the top of `app.js`
3. Implement handler functions
4. Call `saveTodos()` after state changes
5. Call `renderTodos()` to update the UI

### State Modifications

Always follow this pattern when modifying todos:

```javascript
// 1. Modify the todos array
todos = todos.map(/* ... */) // or .filter(), .push(), etc.

// 2. Persist to storage
saveTodos();

// 3. Re-render
renderTodos();
```

## Common Tasks

### Add a new todo property

1. Update the todo object structure in `addTodo()`
2. Update `renderTodos()` to display the new property
3. Add any necessary UI controls in `index.html`

### Add a new filter

1. Add a new filter button in `index.html` with `data-filter="newFilter"`
2. Add a new case in `getFilteredTodos()` switch statement

### Modify styling

- All styles are in `styles.css`
- Color scheme uses purple-blue gradient background
- Component styles follow mobile-first responsive design

## Testing

No automated tests exist. Test manually by:

1. Adding new todos
2. Marking todos as complete/incomplete
3. Deleting todos
4. Using filters (all/active/completed)
5. Refreshing the page (verify localStorage persistence)

## Known Limitations

- No edit functionality for existing todos
- No drag-and-drop reordering
- No categories or tags
- Single user only (no auth/sync)
- No keyboard navigation beyond Enter to add
