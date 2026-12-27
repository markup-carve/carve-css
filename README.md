# carve-css

[![CI](https://img.shields.io/github/actions/workflow/status/markup-carve/carve-css/ci.yml?branch=main&label=CI)](https://github.com/markup-carve/carve-css/actions/workflows/ci.yml)
[![npm](https://img.shields.io/npm/v/@markup-carve/carve-css)](https://www.npmjs.com/package/@markup-carve/carve-css)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

CSS for sites that display HTML rendered from Carve 0.2. Styles are scoped to a `.carve` container. See the [Carve documentation](https://markup-carve.github.io/carve/) for the language and renderer.

## Install

```sh
npm install @markup-carve/carve-css
```

The package declares no Node.js engine requirement. Add the `.carve` class to the element containing rendered Carve HTML.

## Usage

```css
@import "@markup-carve/carve-css";
```

Import `recipes.css`, `contrast.css`, or `print.css` separately when needed.

## Documentation

- [Carve documentation](https://markup-carve.github.io/carve/)
- [CSS guide](https://github.com/markup-carve/carve-css/blob/main/docs/guide.md) for HTML hooks, source examples, checks, and browser previews
