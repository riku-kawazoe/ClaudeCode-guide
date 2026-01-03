# CLAUDE.md - AI Assistant Development Guide

## Project Overview

**Project Name:** TODO Application (TODOアプリ)
**Type:** Client-side web application
**Language:** Japanese (UI), English (code comments welcome)
**Tech Stack:** Vanilla JavaScript, HTML5, CSS3
**Data Persistence:** LocalStorage
**Browser Target:** Modern browsers with ES6+ support

This is a lightweight, standalone TODO list application with no external dependencies or build process. The application runs entirely in the browser and persists data using the browser's LocalStorage API.

## Codebase Structure

```
ClaudeCode-guide/
├── index.html          # Main HTML structure and DOM layout
├── app.js              # Application logic and state management
├── styles.css          # Styling and visual presentation
└── CLAUDE.md          # This file - AI assistant guide
```

### File Responsibilities

#### index.html (996 bytes)
- Defines the semantic HTML structure
- Links external resources (styles.css, app.js)
- Provides container for TODO list rendering
- Uses Japanese language for UI text (lang="ja")
- Contains:
  - Input section for adding new tasks
  - Filter buttons (all/active/completed)
  - Empty `<ul>` for dynamic TODO rendering
  - Stats display for task count

#### app.js (3,864 bytes)
- Core application logic and state management
- Key responsibilities:
  - DOM manipulation and event handling
  - TODO CRUD operations (Create, Read, Update, Delete)
  - LocalStorage persistence layer
  - Filter logic (all/active/completed)
  - XSS prevention through HTML escaping
- Architecture pattern: Functional programming with module-level state
- No classes or OOP patterns used

#### styles.css (2,921 bytes)
- Modern CSS with flexbox layout
- Features:
  - Purple gradient background (667eea → 764ba2)
  - Responsive design with max-width container
  - Smooth transitions and hover effects
  - Custom scrollbar styling
  - Mobile-friendly padding and spacing

## Architecture and Patterns

### State Management
```javascript
// Module-level state (lines 9-10)
let todos = [];           // Array of todo objects
let currentFilter = 'all'; // Filter state: 'all', 'active', or 'completed'
```

### Data Model
```javascript
// TODO object structure (lines 35-39)
{
  id: Date.now(),        // Unique identifier (timestamp-based)
  text: string,          // Task description
  completed: boolean     // Completion status
}
```

### Core Functions

1. **Data Persistence** (app.js:13-24)
   - `loadTodos()` - Reads from LocalStorage on init
   - `saveTodos()` - Writes to LocalStorage after mutations

2. **CRUD Operations** (app.js:26-64)
   - `addTodo()` - Creates new todo with validation
   - `deleteTodo(id)` - Removes todo by ID
   - `toggleTodo(id)` - Toggles completion status

3. **Filtering & Rendering** (app.js:66-109)
   - `getFilteredTodos()` - Applies current filter
   - `renderTodos()` - Re-renders entire list (imperative DOM)
   - `updateCount()` - Updates task counter

4. **Security** (app.js:117-122)
   - `escapeHtml(text)` - Prevents XSS attacks

### Event-Driven Architecture
- Event listeners attached in app.js:124-145
- Re-render on every state change (add/delete/toggle/filter)
- Enter key support for task addition

## Development Workflow

### Local Development
1. **No build step required** - Open `index.html` directly in browser
2. **Browser dev tools** - Use for debugging and testing
3. **Live Server** - Recommended for development (auto-reload)

### Testing Approach
- **Manual testing** - No automated test framework currently
- **Test checklist:**
  - Add tasks with various text inputs
  - Toggle completion status
  - Delete tasks
  - Test all filter modes (all/active/completed)
  - Refresh page to verify LocalStorage persistence
  - Test edge cases: empty input, special characters, long text
  - Cross-browser compatibility (Chrome, Firefox, Safari, Edge)

### Browser Developer Tools
- **Console** - Check for JavaScript errors
- **Application tab** - Inspect LocalStorage (`todos` key)
- **Elements tab** - Inspect dynamically generated DOM

## Code Conventions

### Naming Conventions
- **Variables/Functions:** camelCase (`todoInput`, `addTodo`)
- **Constants:** Not used (could use UPPER_SNAKE_CASE if needed)
- **CSS classes:** kebab-case (`todo-item`, `filter-btn`)
- **DOM IDs:** camelCase (`todoInput`, `addBtn`)

### JavaScript Style
- ES6+ syntax (arrow functions, template literals, spread operator)
- Functional approach (map, filter, forEach)
- No semicolons on line endings (consistent omission)
- Single quotes for strings (preference)
- 4-space indentation

### Code Organization
- Group related functions together
- Event listeners at bottom of file
- Initialization code as last statement
- Comment sections with Japanese comments

### DOM Manipulation
- **Pattern:** innerHTML with template literals
- **Security:** Always use `escapeHtml()` for user input
- **Event delegation:** Not used - events attached per item

### State Updates
**Critical pattern to maintain:**
```javascript
// 1. Update state
todos = todos.filter/map/push(...)

// 2. Persist to LocalStorage
saveTodos()

// 3. Re-render UI
renderTodos()
```

## Security Considerations

### XSS Prevention
- **NEVER** insert user input directly into innerHTML
- **ALWAYS** use `escapeHtml()` function (app.js:118-122)
- Current implementation: ✅ Secure
  ```javascript
  <span class="todo-text">${escapeHtml(todo.text)}</span>
  ```

### LocalStorage Limitations
- Data stored as plaintext (no encryption)
- Limit: ~5-10MB depending on browser
- Accessible via JavaScript (XSS risk if vulnerable)
- Not suitable for sensitive data

## Git Workflow

### Branch Naming
- Feature branches: `claude/[description]-[session-id]`
- Current branch: `claude/claude-md-mjxpr50qpzlfannq-RFiMZ`

### Commit Messages
- Use descriptive messages in Japanese or English
- Examples: "TODOアプリを実装", "Add filter functionality", "Fix XSS vulnerability"

### Before Committing
1. Test functionality in browser
2. Check console for errors
3. Verify LocalStorage persistence
4. Review code for security issues

## AI Assistant Guidelines

### When Modifying This Codebase

#### DO:
- ✅ Maintain vanilla JavaScript (no frameworks)
- ✅ Keep the simple architecture (no over-engineering)
- ✅ Use `escapeHtml()` for ALL user-generated content
- ✅ Follow the state update pattern (update → save → render)
- ✅ Test in browser before committing
- ✅ Preserve Japanese UI text unless asked to change
- ✅ Keep consistent code style (spacing, quotes, semicolons)
- ✅ Update this CLAUDE.md if architecture changes significantly

#### DON'T:
- ❌ Add build tools or bundlers (keep it simple)
- ❌ Introduce frameworks (React, Vue, etc.) without explicit request
- ❌ Use innerHTML without HTML escaping
- ❌ Break LocalStorage persistence
- ❌ Change filter behavior without testing
- ❌ Modify CSS extensively without considering mobile view
- ❌ Add dependencies (keep zero-dependency)

### Common Tasks

#### Adding a New Feature
1. Read existing code to understand patterns
2. Plan where new code fits (app.js for logic, styles.css for styling)
3. Follow existing naming conventions
4. Test thoroughly in browser
5. Update CLAUDE.md if architecture changes

#### Fixing Bugs
1. Reproduce the bug first
2. Check browser console for errors
3. Inspect LocalStorage state
4. Make minimal changes to fix root cause
5. Verify fix doesn't break other features

#### Refactoring
1. Keep changes scoped and focused
2. Don't over-engineer (maintain simplicity)
3. Test before and after to ensure parity
4. Consider: "Is this making the code significantly better?"

#### Code Review Checklist
- [ ] No XSS vulnerabilities (escapeHtml used)
- [ ] State updates follow update→save→render pattern
- [ ] Event listeners properly attached
- [ ] No console errors in browser
- [ ] LocalStorage persistence works
- [ ] All filter modes work correctly
- [ ] Responsive design maintained
- [ ] Code follows existing style conventions

### Performance Considerations

#### Current Approach
- Re-renders entire list on every change (acceptable for small lists)
- No virtual DOM or diffing algorithm
- LocalStorage accessed synchronously

#### When to Optimize
- **< 100 tasks:** Current approach is fine
- **100-1000 tasks:** Consider virtual scrolling or incremental rendering
- **> 1000 tasks:** Consider pagination, search, or backend persistence

### Extending the Application

#### Common Extension Ideas
1. **Task editing** - Add inline edit functionality
2. **Due dates** - Add date picker and sorting
3. **Categories/Tags** - Add organizational features
4. **Search** - Filter by text content
5. **Export/Import** - JSON download/upload
6. **Drag-and-drop** - Reorder tasks
7. **Dark mode** - Theme toggle

#### Adding Features - Template
```javascript
// 1. Update data model if needed
const todo = {
  id: Date.now(),
  text: string,
  completed: boolean,
  // newField: value  // Add here
};

// 2. Add UI in index.html if needed
// 3. Add logic function in app.js
// 4. Add styling in styles.css
// 5. Test thoroughly
// 6. Update this CLAUDE.md
```

### Debugging Tips

#### LocalStorage Issues
```javascript
// View todos in console
JSON.parse(localStorage.getItem('todos'))

// Clear all todos
localStorage.removeItem('todos')

// Check storage size
JSON.stringify(localStorage.getItem('todos')).length
```

#### Common Issues
1. **Tasks not persisting:** Check `saveTodos()` is called after mutations
2. **Filter not working:** Verify `currentFilter` state and `getFilteredTodos()` logic
3. **XSS vulnerability:** Ensure `escapeHtml()` wraps user content
4. **Event listeners not working:** Check DOM elements exist before attaching

### Language Considerations

- **UI Text:** Japanese (maintained in HTML)
- **Code:** English variable names and comments preferred for international collaboration
- **Comments:** Either language acceptable, but English recommended
- **Commit messages:** Either language acceptable
- **This file:** English for broader AI assistant compatibility

## File Size Budget

Current sizes:
- index.html: ~1 KB
- app.js: ~4 KB
- styles.css: ~3 KB
- **Total:** ~8 KB (excellent for performance)

### Guidelines
- Keep total under 20 KB for optimal load time
- No external dependencies to maintain zero network overhead
- Consider minification only if size exceeds 50 KB

## Browser Compatibility

### Required Features
- ES6+ JavaScript (arrow functions, template literals, spread operator)
- LocalStorage API
- CSS Flexbox
- addEventListener

### Tested Browsers
- ✅ Chrome/Edge (Chromium)
- ✅ Firefox
- ✅ Safari
- ⚠️ IE11: Not supported (uses ES6+)

### Progressive Enhancement
- Basic functionality works without CSS
- JavaScript required for all functionality
- No server-side rendering or fallbacks

## Future Considerations

### Potential Improvements
1. **Accessibility (a11y)**
   - Add ARIA labels
   - Keyboard navigation improvements
   - Screen reader support

2. **Testing**
   - Add unit tests (Jest or Vitest)
   - E2E tests (Playwright or Cypress)
   - Accessibility testing

3. **Data Management**
   - Backend API integration
   - Cloud sync across devices
   - Import/export functionality

4. **UX Enhancements**
   - Undo/redo functionality
   - Task animation on add/delete
   - Confirmation dialogs
   - Keyboard shortcuts

### When to Introduce Build Tools
Consider adding build tools when:
- Adding TypeScript for type safety
- Need code splitting or lazy loading
- Want CSS preprocessing (Sass/Less)
- Require module bundling
- Adding automated testing

**Until then:** Keep it simple and dependency-free!

## Version History

- **v1.0** (Current) - Initial implementation with core TODO features
  - Add/delete/toggle tasks
  - Filter by status (all/active/completed)
  - LocalStorage persistence
  - Japanese UI
  - XSS protection

## Contact & Resources

- **Repository:** riku-kawazoe/ClaudeCode-guide
- **Branch:** claude/claude-md-mjxpr50qpzlfannq-RFiMZ
- **Issues:** Report via GitHub issues
- **Documentation:** This file (CLAUDE.md)

---

**Last Updated:** 2026-01-03
**Maintained by:** AI Assistant (Claude)
**Status:** Active Development
