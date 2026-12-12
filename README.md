# vueStargazer

Vue Stargazer is an interactive, browser-based star atlas for creating and exploring personal constellations. It provides a visual workspace where users can arrange stars, group them into patterns, connect relationships, and attach Markdown field notes.

## Live application

The published app is available on GitHub Pages:

[https://cemkozcan.github.io/vueStargazer/](https://cemkozcan.github.io/vueStargazer/)

Source repository:

[https://github.com/cemkozcan/vueStargazer](https://github.com/cemkozcan/vueStargazer)

## Main functions

- **Create a solitary star:** Click an empty area of the map. A **Create a star** dialog opens. Enter a name, choose a color, then click **Create**. If a constellation is expanded, the first empty-area click collapses it; click the empty area again to create a star.
- **Create and organize constellations:** Drag from one solitary star onto another solitary star. Enter a constellation name and description in the dialog, then click **Create constellation**. Linking a solitary star to an existing constellation member also assigns the solitary star to that constellation. Stars remain connected by a line and are shown as constellation members.
- **Create a linked star:** Drag from an existing star to an empty area of the map. Enter the new star's name in the dialog and click **Create constellation** (when starting from an unassigned star) or **Create linked star** (when starting from a constellation member). The new star is placed at the drop position and connected to the source star. Linked stars joined to a free star form a constellation automatically.
- **View or edit a star:** Click a star to open its field-note dialog, or focus it with Enter/Space when it has keyboard focus. Click **Star details** to edit the name or color. In **Move stars** mode, click a star without dragging it to open **Star details** directly. Use **Delete** and then **Delete star** in the confirmation dialog to remove it.
- **Add a star to an existing constellation:** Expand the constellation, then drag from one of its stars to an empty area of the map and follow the **Create linked star** dialog. The new member inherits the constellation.
- **Create or remove a connection:** Drag from one star and drop onto another star. Dropping onto an unconnected star creates a connection; dropping onto an already connected star removes that connection. Do not simply click the star: clicking opens its field notes, and dragging from it must move beyond the star.
- **Move stars:** Click the cross-arrows **Move stars** button in the desktop header (or choose **Move stars** in the mobile menu) to enable move mode. Drag a star to a new position. Click the button again to turn move mode off. In the same constellation, relative position is retained; for a solitary star, the absolute map position is updated.
- **Expand or collapse a constellation:** Click a constellation node on the map to expand it. Click the constellation title while expanded to collapse it. You can also press Enter or Space on a focused node/title. Right-click inside an expanded constellation's boundary to collapse it, or press the **Stargazer** wordmark/reset control to return to the full view.
- **Edit constellation details:** Expand a constellation and click the pencil button at the upper-right of its boundary, or focus it and press Enter/Space. Change the name or description and click **Save**.
- **Pan the map:** Press and hold the left mouse button on empty map area, then drag. Release to stop panning. The map can also be panned on touch-capable devices by dragging empty area with one finger.
- **Zoom the map:** Scroll the mouse wheel over the map to zoom toward the pointer. The lower-right **−** and **+** buttons zoom out and in. Zoom is limited to 65%–250%.
- **Focus or reset the view:** Click a constellation name in the bottom legend to center it. Click the **Reset map** circular-arrow button or the **Stargazer** wordmark to return to 100% zoom and the original map position.
- **Create or switch atlases:** Click the atlas name in the header to open the atlas menu. Choose an existing atlas to switch to it, or choose **+ Create atlas**, enter an atlas name, and click **Create atlas**. Escape closes the menu.
- **Open the star catalog:** Click **03 PATTERNS** in the desktop header or choose **03 Patterns** in the mobile menu. Click a star row to open its field notes. Use the **×** button or shaded outside area to close the catalog.
- **Write and preview field notes:** Click a star, then use the **Write** and **Preview** tabs. Enter Markdown in **Write**, switch to **Preview** to render it, and click **Save note** to save. Use **Download .md** to download the note, **Cancel** to close, or **Star details** to edit the star itself. Unsaved changes prompt for confirmation before closing.
- **Automatic saving:** Atlases, stars, constellations, connections, and field notes are saved automatically in browser `localStorage` after changes.

## Main technologies and addons

- [Vue 3](https://vuejs.org/) — component-based application framework and reactive state management.
- [Vite](https://vite.dev/) — development server and production build tool.
- [JavaScript](https://developer.mozilla.org/docs/Web/JavaScript) — application logic and browser interactions.
- [SVG](https://developer.mozilla.org/docs/Web/SVG) — rendering of the star map, patterns, and connections.
- [Tailwind CSS](https://tailwindcss.com/) — utility CSS integration.
- [Markdown-It](https://github.com/markdown-it/markdown-it) — parsing and rendering Markdown field notes.
- [Vue JSX](https://github.com/vuejs/babel-plugin-jsx) — JSX support for the Vue toolchain.
- [ESLint](https://eslint.org/) and [Oxlint](https://oxc.rs/docs/guide/usage/linter.html) — code linting and quality checks.
- [Prettier](https://prettier.io/) — source-code formatting.
- [GitHub Actions](https://github.com/features/actions) — automated build and GitHub Pages deployment.

## Run locally

```bash
npm install
npm run dev
```

Create a production build with:

```bash
npm run build
```
