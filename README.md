# C3 Icons

A Zed icon theme that overrides only C3-related file icons. All other file
types are left to Zed's built-in default icon theme.

## Included mappings

- `.c3` files
- `.c3i` files
- C3 `project.json` files

No non-C3 language, media, archive, or configuration file mappings are
defined here. When the active C3 theme does not recognize a file, Zed falls
back to its default icon theme for that file.

## Layout

```text
extension.toml
icon_themes/
  c3-icons.json
icons/
  c3.svg
  folder.svg
  folder-open.svg
  chevron-right.svg
  chevron-down.svg
```

## Icon source

The C3 file icon is adapted from the MIT-licensed official favicon in
[`c3lang/c3-web`](https://github.com/c3lang/c3-web/blob/main/docs/assets/favicon.svg).
See [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for attribution and license terms.

## Install as a dev extension

1. In Zed, run `zed: install dev extension`.
2. Select this repository directory (`c3-icons`).
3. Open the icon theme selector and choose **C3 Icons Dark** or **C3 Icons Light**.

## Notes

- This extension provides icons only; it does not provide a language server or grammar.
- The theme intentionally does not define a `default` file icon, so unmatched files use Zed's default fallback.
- Before publishing, replace `repository` in `extension.toml` with the real repository URL.
