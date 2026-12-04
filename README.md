# carve-css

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
- [CSS guide](docs/guide.md) for HTML hooks, source examples, checks, and browser previews

## License

[MIT](LICENSE).
