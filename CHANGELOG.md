# Changelog

Notable changes to `@markup-carve/carve-css`.

## [Unreleased]

## [0.2.3] - 2026-12-30

### Fixes

- Selecting the sixth to twelfth tab shows only its own panel instead of all panels, and static tab panels and code groups stay inside their box (#97).
- A `::: steps` list that does not start at 1 shows its own numbers. An override that prints `counter(carve-step)` has to use `counter(list-item)` (#98).
- `data-columns="3"` and `data-columns="4"` collapse to one column on a narrow screen (#98).
- `data-carve-contrast="high"` keeps its whole palette when the system also asks for more contrast; before, a dark system got light text on a white page (#96).
- `print.css` prints a dark page with the light semantic colors, puts each ARIA tab title above its panel, and prints long `.scroll` listings in full without print media (#100).
- `print.css` prints the content of a closed `<details>` or spoiler; before, only the summary line was printed (#101).

### Improvements

- `data-carve-contrast="high"` without a `data-theme` follows a dark system theme. Set `data-theme="light"` to keep the light palette (#99).
- The figure of a table chart (`.chart-figure`, from the `carve.tableChart` extension) keeps a gap between its caption and the chart (#101).
- The styles are checked against carve-js 0.2.4 and cover the HTML of the Carve 0.2.4 corpus (#102).

## [0.2.2] - 2026-12-15

### Improvements

- This release is built on carve-js 0.2.2. The existing styles cover the HTML in the Carve 0.2.2 corpus without selector changes (#93).

## [0.2.1] - 2026-12-12

### Fixes

- Checked stylesheet coverage against the Carve 0.2.1 HTML output classes; the new reference attribute carrier needs no visual rule (#92).

### Improvements

- Update the stylesheet validation engine to Carve 0.2.1 (#92).
- README badges and a shorter license section (#90, #91).


## [0.2.0] - 2026-12-04

### Breaking

- The stylesheet targets the HTML that Carve 0.2 renders. Selectors for 0.1-only output and 0.1-only extension shapes are gone (#70, #71, #74, #75).
- Task styling keys on `li.task`. The `:has()` fallback that matched any bullet item with a leading checkbox is dropped, because 0.2 output always names its task items (#73).

### Fixes

- A figure group's own caption sits on its own row under the panels, and tab panels stay inside the bordered tabs box (#85).

### Improvements

- Style the 0.2 task item, titled plain figure, and optional tab panel shapes, with light and dark previews (#70, #71).
- A list can mix task items and plain items, bullet or ordered. Task text and plain text share one column, and ordered task items keep their number (#73).
- Tab sets, code groups, spoilers, callouts, tables of contents and glossaries are styled again for the 0.2 output; printed code-group labels sit with their panels (#78).
- `hr.page-break` starts a new printed page and shows a dashed rule on screen (#81).
- A heading shifted past level 6, which 0.2 renders as `div role="heading"`, gets the heading style (#81).
- The guide covers 0.2 source syntax and HTML hooks (#70, #81).
- Style code line options: a line-number gutter from `data-line`, highlighted lines with a marker, and a hanging indent for wrapped lines (markup-carve/carve#6791).
- Style a host code block header and copy button: `.code-block`, `.code-body`, `.code-header`, `.code-title`, `.code-lang` and `.code-copy`.

## [0.1.10] - 2026-11-12

### Fixes

- A host `body` font now applies when `.carve` sits on `<body>`; before, the page fell back to the browser default serif. `--carve-font-body` and `--carve-font-heading` are unset by default (#61).
- A `{.diff}` fence with a caption gets the diff border too; the class sits on the `<figure>` then, not the `<pre>` (#64).

## [0.1.9] - 2026-10-25

### Improvements

- Checked task boxes use the success color and a checkmark. Themes can override the box fill and icon with `--carve-task-check-fill` and `--carve-task-check-icon` (#55).
- Task lists show an accent stripe for progress `[/]` and an exclamation mark for blocked `[!]`. Dropped `[-]` tasks show a dash without dimming their text, and `[_]` looks like an open task (#56).

## [0.1.8] - 2026-10-23

### Improvements

- `{.scroll}` on a fence, a captioned fence or a code include bounds a long code block at 25 lines and scrolls it; `--carve-scroll-lines` or `--carve-scroll-max-height` sets the height per block, and printing shows the whole block (#51).

## [0.1.7] - 2026-10-14

### Improvements

- A task list's `task-list` class hangs each checkbox in the marker column without `:has()`, and a done item's `data-task-state="x"` dims its text (#49).
- An ordered list written with `1)` shows its `)` delimiter, read from the engine's `data-delim`; a recipe that hides list markers keeps them hidden (#49).

## [0.1.6] - 2026-10-10

### Fixes

- A checked task box is filled, so done and open tasks are told apart; browsers grey a disabled checkbox and ignored the accent color on it (#43).
- A task in a bulleted list no longer shows a bullet in front of its checkbox; the box takes the bullet's place (#42, #44).
- A callout badge prints its item's number instead of `0` (#40, #41).

## [0.1.5] - 2026-10-09

### Fixes

- Static tab, code-group and spoiler panels no longer take the heading-section gap above them, which opened an empty strip between panels (#37).

## [0.1.4] - 2026-10-08

### Fixes

- Quote bodies use document text contrast, with a visible border, paragraph spacing and aligned attribution (#32).

## [0.1.3] - 2026-10-08

### Fixes

- An inline spoiler blurs its text. `:spoiler[text]` reached the page with no
  rule of its own: the panel rules named the class, so the word sat in running
  text fully readable (#27, #28).
- A spoiler's box, fill and padding are keyed on the panel elements rather than
  on the class alone, so the inline shape no longer takes a border and 8px of
  padding and no longer shifts the line it sits in (#25, #26).
- The four extended task states are drawn apart. `[-]`, `[_]`, `[>]` and `[?]`
  all render the same unchecked box, and the engine names the authored
  character on the item as `data-task-state`; a dropped task is now struck
  through and dimmed, and paused, deferred and maybe each outline the box
  (#29).

## [0.1.2] - 2026-10-01

### Fixes

- A tab set and a code group show a panel again. Every panel was `display: none`
  whatever the output, so both tab modes, `css` and `aria`, and the static
  render each drew an empty box. `css` is the default, so the mode a consumer
  gets without asking was affected too (#15).
- A block image renders as a block and is separated from the block after it, so
  the blank line an author writes between two images reaches the page. A figure's
  image, a gallery tile and the last child of a scroll container are excluded,
  because there the spacing belongs to the caption or to the container's own
  `gap` (#12, #13, #14).
- Two forced-colors contrast bugs are fixed. `--carve-ink-inverse` was unmapped,
  which left a code-callout badge at about 1.5:1, and `--carve-accent-soft`
  stayed a fixed wash under an already-`LinkText` `--carve-accent-ink` (#15).
- A color swatch keeps its own color under forced colors (#15).
- A revealed spoiler's title reads as a heading. The static shape carries no
  disclosure for the summary rules to reach (#15).
- A nested link, insertion or deletion inside a highlight takes the highlight's
  ink rather than its own, which no palette had paired against that wash (#18).
- An insertion, deletion or code span inside a highlight draws on the
  highlight's wash instead of painting a fill of its own, and a nested insertion
  takes an underline so it stays distinguishable. An editorial comment keeps its
  own fill, because it annotates the highlighted text rather than being part of
  it (#19).

### Improvements

- `<mark>`, `pre.diff`, `.line-block`, `.hardbreaks` and `.references` are
  styled rather than left to the user agent (#15).
- The `aria` mode and the static render are styled. A `<button>` control is
  reset so both tab modes draw the same tab set, and a static panel's label
  reads as a heading rather than as a control for a selection that cannot
  change (#15).
- Past 12 tabs the radio shape shows every panel rather than one. The positional
  rules that reveal a panel are finite, and a longer set lands where the static
  render does (#18).

## [0.1.1] - 2026-09-07

### Added

- A high-contrast preset with explicit, `prefers-contrast`, and forced-colors
  modes.
- Responsive table and gallery controls, configurable footnote and print
  styles, and behavior tests in Chromium, Firefox, and WebKit.

### Fixed

- Constrain bare block images without turning inline paragraph images into
  blocks.
- Limit gallery tile styling to direct media and media inside direct figures.

## [0.1.0] - 2026-08-27

### Added

- First release. Tokens, core constructs, extension constructs and a print
  layer for the HTML Carve renders, scoped under `.carve`.
- A coverage gate (`npm test`) that renders a fixture through
  `@markup-carve/carve` with every extension on and fails when a class or ARIA
  role the engine emits has neither a rule nor a named exemption.
- An opt-in recipes layer for trees, cards, columns, galleries, steps, margin
  notes, badges, wide and scroll containers, and table modifiers.
