# Saving a style

A style is a look the user approved, stored so another film with a different subject can wear it.

1. `studio save-style <style> <film> <sec> <sec> <sec>` using times that show the character, the setting and an action. It prints the new style's folder, called `<dir>` below.
2. Fill in every heading of `<dir>/STYLE.md` with values read from the source: real colours, sizes and timings.
3. Write `<dir>/parts.blood`: the reusable pieces (character, props, scenery) as functions, with film-specific times and positions turned into parameters. First lines: a comment, then `namespace bloodshot.FILM`. It joins the kit's `draw.blood`, so leave out helpers that file already has, and keep names clear of `main.blood`'s.
4. Prove it: `studio new style_test --style <style>`, draw one part from it, `studio check style_test`, view a still. Then delete the `style_test` folders you just made in `films/`, `work/` and `engine/src/examples/studies/`.

Done when the still matches `frames.jpg` in look and STYLE.md has no blank heading.

Using a style: read its STYLE.md, open `frames.jpg`, reuse its parts, and design a new story and composition.
