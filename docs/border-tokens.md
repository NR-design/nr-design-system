# Border tokens: context and usage rules

Goal: This document describes the border tokens (border width, border style and the keyboard focus ring) and the rules for using them. It is written for both people and AI agents. **Read `token-conventions.md` first.** Border color is not covered here: the `color.border.*` tokens, including the focus color, are in `color-tokens.md` (section 4, Border; rules 5 and 6). Corner rounding is in `radius-tokens.md`. Shadows are in `elevation-tokens.md`. Space and component dimensions are in `spacing-tokens.md` and `sizing-tokens.md`.

Status (2026-12-11): **target state.** Tailwind CSS v4.3.5 is installed and its built-in border, outline and ring values are the primitive tier. The semantic tokens in section 4 are **proposed** and have not been generated yet: no border token files exist. Where code or Figma disagree with this document, this document is the target.

## 1. Files

| File | Tier | Contents |
| --- | --- | --- |
| Tailwind built-in values (`border-*`, `outline-*`, `ring-*` utilities) | Primitive | Width scale `0, 1, 2, 4, 8`, outline offset scale, and the style keywords. Tailwind has no theme variables for these. **Referenced, not recreated.** |
| `tokens/semantic/border.json` | Semantic | 4 role-based tokens (section 4). All are aliases to primitive scale keys |

There is one semantic file. Border has no light and dark modes (section 6).

## 2. Format and structure

Read `token-conventions.md` first. It defines the format, naming and Tailwind integration. In short: DTCG 2025.10, dimensions are `{ "value": 2, "unit": "px" }`, `$type: dimension` is inherited from the top-level group, every semantic token has a `$description`, and the path is the identifier with no tier or mode in it. Specific to border:

- **Root groups:** two, `border-width` and `focus`. The root group sets the Tailwind namespace (`token-conventions.md`, section 5), so widths and the focus ring cannot share one root.
- **Naming:** path examples `border-width.thin` and `focus.offset`. Reference form `{border-width.thin}`.
- **Primitive paths:** semantic tokens alias a Tailwind key as `{border-width.1}`, `{outline-width.2}` or `{outline-offset.2}`. The keys are Tailwind's own numbers, none contains a dot, so the hyphen rule does not apply. The primitive paths are names for the values in section 3. No primitive file exists.
- **CSS output:**
  - `border-width.thin` becomes `--border-width-thin: 1px` and the utility `border-thin`.
  - `focus.width` and `focus.offset` become `--focus-width` and `--focus-offset`. These sit in no Tailwind namespace and make no utility of their own. One `@utility focus-ring` rule reads them, the same pattern as the typography roles (`typography-tokens.md`).

## 3. Primitive tier

Raw values only. Components and agents must not use primitive steps directly. **Use Tailwind's built-in values exactly as shipped. Do not redefine or extend them.**

Tailwind v4 defines no theme variables for border width, outline width, outline offset or ring width. The values are built into the utilities. The documented scale is `0, 1, 2, 4, 8` (px). Any other integer also compiles (`border-3` is `3px`), so the scale is enforced by convention only (rule 13).

| Key | px | Border | Divide | Outline | Outline offset | Ring |
| --- | --- | --- | --- | --- | --- | --- |
| `0` | 0 | `border-0` | `divide-x-0`, `divide-y-0` | `outline-0` | `outline-offset-0` | `ring-0` |
| `1` | 1 | `border` or `border-1` | `divide-x`, `divide-y` | `outline` or `outline-1` | `outline-offset-1` | `ring` or `ring-1` |
| `2` | 2 | `border-2` | `divide-x-2`, `divide-y-2` | `outline-2` | `outline-offset-2` | `ring-2` |
| `4` | 4 | `border-4` | `divide-x-4`, `divide-y-4` | `outline-4` | `outline-offset-4` | `ring-4` |
| `8` | 8 | `border-8` | `divide-x-8`, `divide-y-8` | `outline-8` | `outline-offset-8` | `ring-8` |

- **Bare `border`, `outline` and `ring` are 1px.** In Tailwind v4 bare `ring` is 1px (it was 3px in v3).
- **Sides.** The width scale also drives `border-t-*`, `border-r-*`, `border-b-*`, `border-l-*`, the logical sides `border-s-*` and `border-e-*`, and the axes `border-x-*` and `border-y-*`.
- **Style keywords.** Border: `border-solid`, `border-dashed`, `border-dotted`, `border-double`, `border-hidden`, `border-none`. Outline: `outline-solid`, `outline-dashed`, `outline-dotted`, `outline-double`, `outline-none`, plus `outline-hidden` (hides the outline except in forced-colors mode, where it draws a 2px transparent one). The default style is `solid`.
- **Default color is `currentcolor`.** Preflight resets every border to `0 solid`. A width class alone draws a border in the text color. `ring` and `outline` also default to `currentcolor`. Rule 2 requires an explicit color token.
- **Ring and offset.** `ring-*`, `inset-ring-*` and `ring-offset-*` are box-shadow based. They are listed because they exist, and this system does not use them (rule 7).

Source: Tailwind v4.3.5 utilities and `node_modules/tailwindcss/preflight.css`. If Tailwind is upgraded, re-check this section.

## 4. Semantic tier

Role-based aliases. **Components and agents reference only these tokens.** Tailwind has no semantic border layer, so this tier is authored for this system. **All names and values below are proposed** and can be adjusted before the files are generated. Widths are named `thin` and `thick` on purpose: names such as `default` or `strong` already mean a color in `color.border.*`, and `border-default` beside `border-border-default` would be unreadable.

### Width

| Token | Key | Value | Utility | Use |
| --- | --- | --- | --- | --- |
| `border-width.thin` | `1` | 1px | `border-thin`, `border-x-thin`, `border-s-thin`, `border-b-thin`, `divide-y-thin` | Every standard border: input, checkbox and radio outlines, card and popover edges, dividers, table rules, banners. |
| `border-width.thick` | `2` | 2px | `border-thick`, `border-b-thick`, `border-s-thick` | Emphasis that is present in every state: the active tab indicator, a selected segment, a quote or callout rule. |

### Focus ring

| Token | Key | Value | Utility | Use |
| --- | --- | --- | --- | --- |
| `focus.width` | `outline-width.2` | 2px | via `focus-ring` | Thickness of the keyboard focus ring. |
| `focus.offset` | `outline-offset.2` | 2px | via `focus-ring` | Transparent gap between the component and the ring. Required by `color.border.focus`, so the ring is measured against the surface, not the component fill. |

The ring is one composite utility. Color comes from `color.border.focus`:

```css
@utility focus-ring {
  outline-style: solid;
  outline-width: var(--focus-width);
  outline-color: var(--color-border-focus);
  outline-offset: var(--focus-offset);
}
```

Use it as `focus-visible:focus-ring`.

### Common combinations

Width and color are separate utilities and always go together (rule 2). Color utilities follow `color-tokens.md`: `color.border.strong` is `border-border-strong`.

| Element | Classes |
| --- | --- |
| Input, textarea, select, checkbox, radio outline | `border-thin border-border-strong` |
| Card, panel, popover, menu, dialog edge | `border-thin border-border-default` |
| Divider, table row rule | `border-b-thin border-border-default` or `divide-y-thin divide-border-default` |
| Disabled control | `border-thin border-border-disabled` |
| Selected or brand-emphasized edge | `border-thin border-border-brand` |
| Feedback banner | `border-thin border-feedback-<status>-border` |
| Active tab indicator | `border-b-thick border-border-brand` |
| Keyboard focus | `focus-visible:focus-ring` |

## 5. Usage rules

1. **Semantic tokens only.** Never use a primitive key (`border-2`, `outline-4`), bare `border`, `outline` or `ring`, an arbitrary value (`border-[3px]`) or a raw px value in a component.
2. **Always pair width and color.** A width class draws in `currentcolor` until a color is set. Every border takes a `color.border.*` or `feedback.*.border` token (`color-tokens.md`, rules 5 and 6). `border.default` is for dividers and decoration. Control outlines use `border.strong`, which meets 3:1.
3. **Pick width by role.** `border-width.thin` is the default. `border-width.thick` is only for emphasis that is part of the component design in every state. If a component fits neither, propose a token.
4. **Change color between states, not width.** A width change moves the layout by the difference. A selected card keeps `border-thin` and switches to `border.brand`, together with its `surface.interactive.selected` fill and a check or other non-color cue (`color-tokens.md`, rule 4).
5. **Focus.** Every focusable component uses `focus-visible:focus-ring`. Use `:focus-visible`, never `:focus`, so the ring shows for keyboard users and not on pointer clicks. The ring is an outline with `focus.offset`, so the gap is transparent and needs no knowledge of the surface color.
6. **Never remove focus without a replacement.** `outline-none` and `outline-hidden` may only be used together with `focus-ring` on the same element and state. The outline also survives forced-colors mode, where box-shadow rings do not.
7. **No ring utilities.** Do not use `ring-*`, `inset-ring-*` or `ring-offset-*` for focus or edges. Ring offset needs a color that matches the surface behind it, which changes with mode and surface. Use `border-*` for edges and `focus-ring` for focus.
8. **Style.** Solid is the default and needs no class. `border-dashed` is allowed only for drag-and-drop zones and empty-state placeholders. Do not use `dotted`, `double` or `hidden` on components. `border-0` and `border-none` are resets (removing a border where parts join), not design choices.
9. **Logical sides.** Use `border-s-*` and `border-e-*` instead of `border-l-*` and `border-r-*` so layouts follow text direction. `border-t-*`, `border-b-*`, `border-x-*` and `border-y-*` are direction-neutral.
10. **Dividers.** Use `border-b-thin` on each item, or `divide-y-thin` on the parent, with `border.default`. Chart gridlines are 1px (the value of `border-width.thin`) but use `dataviz.gridline`, not `border.default` (`color-tokens.md`, rule 19).
11. **Box model.** Tailwind sets `box-sizing: border-box`, so a border sits inside the component's height. A `size.control.md` field with a `thin` border has a content box 2px smaller. Do not add height to compensate.
12. **Corners.** A border follows the element's radius. Use a `radius.*` token with it and follow the nested-radius rules in `radius-tokens.md` (rules 4 and 5). A border does not clip content (`radius-tokens.md`, rule 7).
13. **Tailwind.** Add each width as `--border-width-<role>` (for example `--border-width-thin: 1px`). Do not redefine or clear the width scale. `--border-width-*` feeds `border-*`, the side and axis variants, and `divide-x-*` and `divide-y-*`. It does not feed `outline-*` or `ring-*`, so there are no cross-category side effects. Numeric utilities (`border-2`) and any other integer still compile, so rule 1 is enforced by convention and review, not by the build. A semantic name must not equal a bare integer key.
14. **Library components.** shadcn/ui and similar libraries emit `border`, `border-input`, `ring-[3px]`, `ring-ring/50`, `outline-ring/50` and `ring-offset-*`. Replace these with the tokens above on adoption. See `token-conventions.md`, section 7.
15. **Do not invent tokens.** See `token-conventions.md`, section 2.

## 6. Modes and density

- Border has one semantic file and no modes (see `token-conventions.md`, section 6). Widths and the focus ring geometry are identical in light and dark. The color changes by mode through `color.border.*`.
- No density mode and no responsive token values. Border width does not change at breakpoints.

## 7. Verification

Checked 2026-12-11 against the installed Tailwind v4.3.5.

- **Primitive values:** `border-0`, `border`, `border-2`, `border-4`, `border-8` compiled to 0, 1, 2, 4 and 8px. `outline-0` to `outline-8`, `outline-offset-0` to `outline-offset-8` and `ring-0` to `ring-8` compiled to the same values. `ring` compiled to 1px with `var(--tw-ring-color, currentcolor)`. `border-3` also compiled to 3px.
- **Style keywords:** `border-solid`, `-dashed`, `-dotted`, `-double`, `-hidden`, `-none` and `outline-solid`, `-dashed`, `-dotted`, `-double`, `-none`, `-hidden` all compiled. `outline-hidden` adds the forced-colors fallback.
- **Defaults:** preflight sets `border: 0 solid` on every element and defines no border color, so the color is `currentcolor`.
- **Semantic variables:** theme variables `--border-width-thin: 1px` and `--border-width-thick: 2px` produced `border-thin`, `border-thick`, `border-x-thin`, `border-s-thin`, `border-b-thick`, `divide-y-thin` and `divide-x-thick`. Each resolves through `var(--border-width-<role>)`. A color utility (`border-border-default`) compiled beside them without conflict.
- **Focus ring:** `@utility focus-ring` reading `--focus-width`, `--focus-offset` and `--color-border-focus` compiled under the `focus-visible:` variant to the four outline declarations in section 4.
- **Not verified:** the semantic token JSON, the generated CSS, the real `color.border.*` theme variables (the color theme is not generated yet, so a stand-in value was used), the focus ring in a browser, in forced-colors mode and inside `overflow-hidden` containers, and any component use. None of these exist yet.

## 8. Known gaps

- **No generated files.** `tokens/semantic/border.json` does not exist, and no `tokens/dist` output or `src/styles` theme mapping is generated. See `token-conventions.md`, section 9.
- **Semantic values are proposed.** Names and the count (4 tokens) have not been reviewed against real components.
- **Utility names double up.** `border-border-default` is correct but reads badly. It follows from the color path `color.border.default` and the rule that the root group is the namespace. Renaming the color group is a change to `color-tokens.md`.
- **Unused steps.** Widths `4` and `8` have no semantic token. Add a role when a component needs one.
- **Focus ring is clipped by `overflow-hidden`.** A ring with a 2px offset is cut off inside a scroll or clip container (menu lists, tables, carousels). An inset variant would draw on the component fill, so its contrast would have to be measured against that fill and is not decided.
- **Focus ring contrast is not re-measured.** `color-tokens.md` section 7 verifies `border.focus` against `surface.default`, `surface.subtle` and `surface.muted`. It does not cover `surface.raised` or `surface.brand-subtle`.
- **Dark edges are faint.** `border.default` is `green.900` in dark mode. It is 1.4:1 on `gray.800` (`surface.raised`) and 1.3:1 on `gray.950`. It is decorative, but it is the only separator between a dark popover and a dark card (see `elevation-tokens.md`).
- **Style is not tokenized.** Dashed borders are allowed by rule 8 only, with no token and no component list.
- **No lint enforcement.** Nothing yet blocks `border`, `border-2`, `ring-*` or arbitrary values in components.
- **No Figma variables.** A `Border Primitives` collection (the widths `0, 1, 2, 4, 8` and the offsets) and a `Border Semantic` collection need to be created from sections 3 and 4.
