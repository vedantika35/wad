# Experiment: Admin dashboard + registration (AJAX + localStorage)

## What’s in this folder

| File | Purpose |
|------|--------|
| `dashboard.html` | Responsive admin UI: fixed **sidebar**, **Bootstrap** grid, **stat cards** (college / exam / e‑commerce style labels). |
| `registration.html` | Form → builds a **user object** → **AJAX POST** (`XMLHttpRequest`) to a demo API → **array** in memory + **`localStorage`** under key `users`. |
| `student-list.html` | Second page: reads `users` from **localStorage** and shows a **table** (the “data list”). |

## How to run

1. Open `dashboard.html` in a browser (double‑click or “Open with Live Server”).
2. Use **Registration** to add rows; open **Student List** to see them.
3. Data persists in the browser until you clear site data or change the key.

## Concepts (for viva / report)

- **Bootstrap**: `container`, `row`, `col-md-*`, `card`, `table` — responsive layout without much custom CSS.
- **`preventDefault()`**: keeps the form from reloading the page on submit.
- **AJAX POST**: `XMLHttpRequest` sends JSON to `https://jsonplaceholder.typicode.com/posts` (free test API). `onload` / `onerror` run when the request finishes.
- **`JSON.stringify` / `JSON.parse`**: localStorage only stores strings; objects/arrays must be converted.
- **`localStorage`**: key `users` holds a JSON array of `{ id, name, email }`.

## Note

The POST body is shaped like JsonPlaceholder expects (`title`, `body`, `userId`). Your own app would POST to your server and match its API contract.
