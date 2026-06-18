# Tokyo Night Transparent — color palette

Zed themes accept **hex only** (`#rgb`/`#rgba`/`#rrggbb`/`#rrggbbaa`) and have **no**
named-color / variable mechanism, so colors are inlined as hex in the theme JSON.
This file is the source-of-truth legend.

## Base palette (Tokyo Night by Enkia)

| name | hex |
|---|---|
| background | `#1a1b26` |
| background dark | `#16161e` |
| background highlight | `#292e42` |
| selection | `#3b4261` |
| comment / muted | `#565f89` |
| foreground | `#c0caf5` |
| red | `#f7768e` |
| orange | `#ff9e64` |
| yellow | `#e0af68` |
| green | `#9ece6a` |
| teal | `#73daca` |
| cyan | `#2ac3de` |
| blue | `#7aa2f7` |
| purple | `#9d7cd8` |
| magenta | `#bb9af7` |
| light blue | `#89ddff` |

## Syntax

| element | hex | notes |
|---|---|---|
| keyword | `#9d7cd8` italic | control, declaration, import |
| function / method | `#7aa2f7` | |
| type / class | `#2ac3de` | |
| constant / boolean | `#ff9e64` | |
| string | `#9ece6a` | |
| string escape / regex | `#73daca` | |
| number | `#ff9e64` | |
| operator / punctuation | `#89ddff` | |
| comment | `#565f89` italic | |
| property / member | `#73daca` | |
| variable | `#c0caf5` | |
| variable.parameter | `#e0af68` italic | |
| namespace | `#e0af68` italic | |
| tag (html) | `#f7768e` | |
| title | `#7aa2f7` bold | markdown |

## Transparency

Window tint `#1a1b2699` (`background`, `status_bar`, `title_bar`); editor/panels/tab-bar
transparent `#00000000`; menus/popovers solid `#1a1b26`; borders `#00000000`.
Driven by `background.appearance: "blurred"`.
