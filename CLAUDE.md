# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A vanilla JavaScript bucket list web application with no build process or framework dependencies. The app runs entirely in the browser using LocalStorage for data persistence.

**Tech Stack:** HTML5, CSS3, Vanilla JavaScript (ES6+), Tailwind CSS (CDN)

## Running the Application

Since this is a static web application with no build process, choose any of these methods:

1. **Direct file opening**: Double-click `index.html` or drag it into a browser
2. **Python server**: `python -m http.server 8000` then visit `http://localhost:8000`
3. **VS Code Live Server**: Right-click `index.html` → "Open with Live Server"

No installation, build, or compilation steps required.

## Architecture

### Module Structure

The application uses a simple two-module architecture:

- **`js/storage.js`**: LocalStorage management module (`BucketStorage` object)
  - All CRUD operations for bucket list items
  - Data persistence via browser LocalStorage
  - Statistics calculations
  - Filter logic

- **`js/app.js`**: Main application logic (`BucketListApp` class)
  - UI rendering and updates
  - Event handling (add, edit, delete, toggle completion)
  - Modal management
  - Filter state management

Both modules are included via `<script>` tags in `index.html` - `storage.js` must load before `app.js` due to dependency.

### Data Model

```javascript
{
  id: "1730880000000",      // Timestamp-based unique ID
  title: "버킷 리스트 제목",
  completed: false,
  createdAt: "2025-11-06",  // ISO date string
  completedAt: null         // ISO date string when completed
}
```

Data is stored in LocalStorage under key `"bucketList"` as a JSON array.

### Key Design Patterns

- **Class-based App**: Single `BucketListApp` instance initialized on `DOMContentLoaded`
- **Object Module for Storage**: `BucketStorage` is a singleton object with methods, not a class
- **Global App Instance**: The `app` variable is globally accessible for inline event handlers (`onclick="app.handleToggle(...)"`)
- **Inline Event Handlers**: UI uses inline `onclick` attributes to call app methods (not addEventListener for dynamic elements)

## Code Conventions

- **Language**: All comments and UI text are in Korean (한국어)
- **Styling**: Tailwind utility classes in HTML + custom animations/responsive styles in `css/styles.css`
- **XSS Protection**: User input is escaped via `escapeHtml()` method before rendering
- **No External Dependencies**: No npm packages, no bundler, pure vanilla JavaScript

## Testing

No automated test suite exists. Manual testing via browser:
1. Open `index.html` in browser
2. Test add/edit/delete operations
3. Verify LocalStorage persistence (refresh page)
4. Test filtering and statistics updates
5. Check responsive design at different screen sizes
