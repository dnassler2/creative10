# Dual Creative Coding Showcase

A lightweight, single-file responsive split-screen showcase for displaying two creative coding sketches or web apps together in `<iframe>` panes.

## Features

- **Dual-pane layout**: Full-viewport (`100vw` × `100dvh`) Flexbox container with a 4px divider between two embedded `<iframe>` panels.
- **Desktop orientation toggle**: Floating **Switch to Stacked** / **Switch to Side-by-Side** button (`#toggleBtn`) to toggle between horizontal and vertical layouts and dispatch a `window` `resize` event.
- **In-page & URL-based app configuration**: Click **Edit URLs** to change either `<iframe>` URL on the fly (persisted in `localStorage` and synced to `?app1=...&app2=...` query parameters), click **Copy Link** to copy a shareable URL for the currently displayed apps, or pass `?app1=<url>&app2=<url>` directly in the URL.
- **Auto-hiding controls**: The floating control bar fades out after 2 seconds without mouse movement on the parent window and stays visible while hovered or while the URL editor is open.
- **Responsive mobile layout**:
  - **Portrait** (`max-width: 768px`): Automatically stacks panes vertically and hides the toggle button.
  - **Landscape** (`max-height: 500px`): Automatically arranges panes side-by-side and hides the toggle button.
- **No build step**: Pure HTML, CSS, and vanilla JavaScript in `index.html`.

## Customization

You can configure the embedded apps in three ways:

1. **In-page UI**: Click **Edit URLs** in the bottom-right corner, enter new `http(s)` URLs, and click **Apply** (or **Reset** to restore defaults).
2. **Query parameters**: Pass `app1` and/or `app2` in the URL, for example:
   ```text
   ?app1=https://example.com/sketch1&app2=https://example.com/sketch2
   ```
3. **HTML defaults**: Update `DEFAULT_URLS` and the `<iframe>` `src` attributes in `index.html`.

## Running Locally

Open `index.html` directly in your browser, or serve the directory with any static file server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.
