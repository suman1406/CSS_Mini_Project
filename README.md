# Responsive Sidebar Menu

A self-contained HTML and CSS mini-project for exploring a collapsible navigation panel, icons and visual styling without a JavaScript framework.

## Structure

- `index.html`: page structure, checkbox-driven sidebar toggle, navigation and social icon markup.
- `style.css`: layout, transitions and menu styling.
- `photo.jpg`: local background image.
- `CNAME`: existing GitHub Pages custom-domain configuration.

The checkbox and associated labels control the open/closed state using CSS selectors. Navigation icons rely on the page's external icon stylesheet. The illustrated navigation is a visual demo rather than a set of fully implemented destination pages.

## View locally

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
```

Visit `http://localhost:8000/`. Check open/close behavior at mobile and desktop widths, and note that externally hosted icons require an internet connection. Keyboard accessibility and responsive behavior have not been tested in this documentation pass.

See the existing [license](LICENSE).
