# Design system

Read this before making anything visual: a docs site page, an example page, a diagram, a banner or an HTML report. Copy a value from here instead of picking a new one.

## Sources

| What                                 | Source                                                                                                                  |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| Logos and icons (current)            | [openjs-foundation/artwork](https://github.com/openjs-foundation/artwork/tree/main/projects/webpack)                    |
| Color palette, usage notes, old logo | [webpack/media](https://github.com/webpack/media)                                                                       |
| Docs site colors, light and dark     | [`theme.css`](https://github.com/webpack/webpack.js.org/blob/main/src/styles/theme.css) in webpack.js.org               |
| Docs site palette names, breakpoints | [`tailwind.css`](https://github.com/webpack/webpack.js.org/blob/main/src/styles/tailwind.css) in webpack.js.org         |
| Name and logo rules                  | [OpenJS Foundation Trademark Policy](https://trademark-policy.openjsf.org): neither is covered by webpack's MIT license |

When this file and a source disagree, the source wins: fix this file.

## Colors

The [brand palette](https://github.com/webpack/media/blob/master/design/webpack-palette.png), with the docs site's name for each color:

| Color     | Name       | Contrast on white |
| --------- | ---------- | ----------------- |
| `#8dd6f9` | `blue-200` | 1.60              |
| `#1d78c1` | `blue-400` | 4.66              |
| `#465e69` | `blue-600` | 6.85              |
| `#2b3a42` | `blue-800` | 11.75             |
| `#ffffff` | `white`    | 1.00              |
| `#f2f2f2` | `gray-100` | 1.12              |
| `#dedede` | `gray-200` | 1.35              |
| `#999999` | `gray-300` | 2.85              |
| `#666666` | `gray-500` | 5.74              |
| `#535353` | `gray-600` | 7.69              |
| `#333333` | `gray-700` | 12.63             |

- **Text needs a contrast of at least 4.5** (WCAG AA). `blue-200` and `gray-300` fail it on white: use them for shapes and for text on dark backgrounds.
- **The logo's blues differ slightly from the palette** (`#8ed6fb` and `#1c78c0`). Use the logo files as they are; never recolor them.

Links and dark mode on the docs site:

| Use        | Light     | Dark      |
| ---------- | --------- | --------- |
| Link       | `#1d78c1` | `#69a8ee` |
| Link hover | `#144f80` | `#82b7f6` |
| Heading    | `#32434a` | `#9ab3c0` |
| Background | `#ffffff` | `#121212` |

## Logo

| Background  | File in `openjs-foundation/artwork`                                            |
| ----------- | ------------------------------------------------------------------------------ |
| Light       | `webpack-logo-horizontal-color.svg`, `webpack-logo-stacked-color.svg`          |
| Dark        | the same names ending in `-dark_background.svg`                                |
| Small space | `webpack-icon-color.svg`; prefer the logo with its text wherever there is room |

- Leave empty space around the logo, about twice the size of the blue cube.
- Write the name as "webpack", in lowercase. A capital W is allowed at the start of a sentence.

## Fonts

| Use           | Font             | Fallback     |
| ------------- | ---------------- | ------------ |
| Logo          | Geomanist Medium |              |
| Docs body     | Source Sans Pro  | `sans-serif` |
| Docs headings | Source Serif Pro | `serif`      |
| Docs code     | Source Code Pro  | `monospace`  |
