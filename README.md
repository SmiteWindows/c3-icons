# C3 Icons

A Zed icon theme for C3 projects.

## Icons

- `.c3` and `.c3i` files use the C3 mark.
- `project.json` files in a C3 project reuse the C3 mark.
- Generic file, folder, open-folder, and chevron icons are included for the focused theme.

## Layout

```text
extension.toml
icon_themes/
  c3-icons.json
icons/
  c3.svg
  file.svg
  folder.svg
  folder-open.svg
  chevron-right.svg
  chevron-down.svg
```

## Install as a dev extension

1. In Zed, run `zed: install dev extension`.
2. Select this repository directory (`c3-icons`).
3. Open the icon theme selector and choose **C3 Icons Dark** or **C3 Icons Light**.

## Notes

- This extension provides icons only; it does not provide a language server or grammar.
- The bundled SVGs are original simple glyphs inspired by the C3 wordmark.
- Before publishing, replace `repository` in `extension.toml` with the real repository URL.
