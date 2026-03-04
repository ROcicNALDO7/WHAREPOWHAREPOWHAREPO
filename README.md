## Brand Playground · CIC · CICONIX · LUMINAR

A tiny front‑end sandbox project built just for fun.  
It explores three fictional brands — **CIC**, **CICONIX**, and **LUMINAR** — in a simple, single‑page layout.

There is **no build step** and **no framework**: everything is plain HTML, CSS, and vanilla JavaScript.

---

### What this project shows

- **Structured project layout**: `index.html`, a `src` folder with `styles` and a small `main.js`.
- **Simple interactions**: clicking a brand card updates the active brand section.
- **Light design work**: gradients, cards, and a minimal dark UI that looks decent in screenshots.

---

### Project structure

- **`index.html`**: main page that wires everything together.
- **`src/styles/base.css`**: resets and typography.
- **`src/styles/layout.css`**: layout and page shell.
- **`src/styles/theme-cards.css`**: visuals for the brand cards.
- **`src/main.js`**: tiny script that switches the “active brand” content.
- **`package.json`**: simple metadata, plus an optional `start` script using `serve`.

---

### Running locally

You can open the project in two ways:

1. **Just open the file**
   - Open `index.html` in your browser (double‑click it or drag it into a tab).

2. **Optional: small local server (Node required)**
   - Install Node.js if you don’t have it.
   - In a terminal, from this folder:

     ```bash
     npm install serve --global
     serve .
     ```

   - Then visit the URL it prints (usually `http://localhost:3000`).

---

### License

MIT. Use, tweak, or fork this project however you like.

