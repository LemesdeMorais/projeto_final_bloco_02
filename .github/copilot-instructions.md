# Copilot Instructions for front-farmacia

## Project Overview
This is a simple, static front-end project for a pharmacy management system. It consists of two main files:
- `index.html`: The main HTML file containing all UI, logic, and JavaScript for interacting with a backend API.
- `style.css`: The stylesheet for the UI.

## Architecture & Data Flow
- **Single Page App**: All UI and logic are in `index.html`. There is no build step or framework.
- **API Integration**: The app interacts with a REST API (default: `http://localhost:8080`) for CRUD operations on `categorias` (categories) and `produtos` (products).
- **Dynamic UI**: All DOM manipulation and event handling are done via vanilla JavaScript in a `<script>` tag at the bottom of `index.html`.
- **Tabs**: The UI is split into two main tabs: Categorias and Produtos, each with forms for create, update, delete, and search.

## Developer Workflows
- **No Build Step**: Open `index.html` directly in a browser to run. No npm, bundler, or dev server is required.
- **API Backend**: Requires a running backend API at the configured Base URL. The default is `http://localhost:8080`.
- **Debugging**: Use browser dev tools. All logic is in the `<script>` tag in `index.html`.

## Project-Specific Patterns
- **Helpers**: Utility functions like `showToast`, `money`, and `imgCell` are defined at the top of the script.
- **Event Binding**: All event listeners are attached directly in the script using `addEventListener`.
- **API Calls**: Use `fetch` with async/await for all HTTP requests. Error handling is done via `showToast` and `try/catch`.
- **State**: The API base URL is stored in `localStorage` under `farmacia_base`.
- **Table Rendering**: Data is rendered by dynamically creating `<tr>` elements and setting `innerHTML`.
- **Form Handling**: All forms use `preventDefault()` and custom submit handlers.

## Integration Points
- **Backend API**: All data is loaded/saved via REST endpoints (e.g., `/categorias`, `/produtos`).
- **No External JS Libraries**: Only vanilla JS is used. No dependencies.

## Examples
- To add a new category, fill the form under "Criar Categoria" and submit. The handler posts to `/categorias`.
- To update a product, use the "Editar" button in the product list, which fills the update form with the selected product's data.

## Key Files
- `index.html`: All logic, UI, and API integration.
- `style.css`: UI styling.

## Conventions
- Use `const $ = (sel) => document.querySelector(sel)` and `$$ = (sel) => document.querySelectorAll(sel)` for DOM selection.
- Always update the UI after API changes by calling the relevant list function (e.g., `catListarTodas`, `proListarTodos`).
- Use `showToast` for user feedback on all actions.

---

For any new features, keep all logic in `index.html` unless a major refactor is planned. Follow the existing patterns for DOM manipulation and API calls.
