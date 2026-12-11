# vueStargazer

Vue Stargazer is an interactive, browser-based star atlas for creating and exploring personal constellations. It provides a visual workspace where users can arrange stars, group them into patterns, connect relationships, and attach Markdown field notes.

## Live application

The published app is available on GitHub Pages:

[https://cemkozcan.github.io/vueStargazer/](https://cemkozcan.github.io/vueStargazer/)

Source repository:

[https://github.com/cemkozcan/vueStargazer](https://github.com/cemkozcan/vueStargazer)

## Main functions

- Create, edit, move, and delete stars on an interactive SVG map.
- Organize stars into constellations with custom names and descriptions.
- Add solitary stars and create linked stars with or without a constellation.
- Drag between stars to create or remove connections.
- Pan and zoom the map, focus on a constellation, and reset the view.
- Create and switch between multiple atlases.
- Open a catalog showing every star and its constellation or unassigned status.
- Write and preview star field notes using Markdown.
- Automatically save atlases, stars, constellations, links, and notes in browser `localStorage`.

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
