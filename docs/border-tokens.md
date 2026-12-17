# Border tokens: context and usage rules

Goal: This document describes the border tokens (border width, border style and the keyboard focus ring) and the rules for using them. It is written for both people and AI agents. **Read `token-conventions.md` first.** Border color is not covered here: the `color.border.*` tokens, including the focus color, are in `color-tokens.md` (section 4, Border; rules 5 and 6). Corner rounding is in `radius-tokens.md`. Shadows are in `elevation-tokens.md`. Space and component dimensions are in `spacing-tokens.md` and `sizing-tokens.md`.

Status (2026-12-11): **target state.** Tailwind CSS v4.3.5 is installed and its built-in border, outline and ring values are the primitive tier. The semantic tokens in section 4 are **proposed** and have not been generated yet: no border token files exist. Where code or Figma disagree with this document, this document is the target.

## 1. Files

| File | Tier | Contents |
| --- | --- | --- |
| Tailwind built-in values (`border-*`, `outline-*` utilities) | Primitive | Width scale `0, 1, 2, 4, 8`, outline offset scale, and the style keywords. Tailwind has no theme variables for these. **Referenced, not recreated.** |
| `tokens/semantic/border.json` | Semantic | 4 role-based tokens (section 4). All are aliases to primitive scale keys |

There is one semantic file. Border has no light and dark modes (section 6).

## 2. Format and structure

Read `token-conventions.md` first. It defines the format, naming and Tailwind integration. In short: DTCG 2025.10, dimensions are `{ "value": 2, "unit": "px" }`, `$type: dimension` is inherited from the top-level group, every semantic token has a `$description`, and the path is the identifier with no tier or mode in it. Specific to border:

- **Root groups:** two, `border-width` and `focus`. The root group sets the CSS variable namespace (`token-conventions.md`, section 5), so widths and the focus ring cannot share one root.
- **Naming:** path examples `border-width.thin` and `focus.ring.offset`. Reference form `{border-width.thin}`. `focus.ring` is a role, a group of two property tokens (`width`, `offset`), the same choice as the typography roles (`typography-tokens.md`, section 2). Its color is not a property: the utility reads `color.border.focus`, because color is mode-specific and border has no modes.
- **Primitive paths:** semantic tokens alias a Tailwind key as `{border-width.1}`, `{outline-width.2}` or `{outline-offset.2}`. The keys are Tailwind's own numbers, none contains a dot, so the hyphen rule does not apply. The primitive paths are names for the values in section 3. No primitive file exists.
- **CSS output:**
  - `border-width.thin` becomes `--border-thin: 1px`. The utilities (`border-thin`, `border-b-thin`) are `@utility` rules that read it (section 4). The path keeps `width` (as in `focus.ring.width`), but the variable is `--border-<role>` and not `--border-width-<role>` on purpose: Tailwind 4.3.5 builds `border-*` utilities from `--border-width-*` although its docs do not list that namespace, and this system does not rely on that.
  - `focus.ring.width` and `focus.ring.offset` become `--focus-ring-width` and `--focus-ring-offset`. These sit in no Tailwind namespace and make no utility of their own. The role is one `@utility focus-ring` rule (`focus.ring` with the dot as a hyphen) that reads them, the same pattern as the typography `type-<role>` utilities.

## 3. Primitive tier

Raw values only. Components and agents must not use primitive steps directly. **Use Tailwind's built-in values exactly as shipped. Do not redefine or extend them.**

Tailwind v4 defines no theme variables for border width, outline width, outline offset or ring width. The values are built into the utilities. The documented scale is `0, 1, 2, 4, 8` (px). Any other integer also compiles (`border-3` is `3px`), so the scale is enforced by convention only (rule 11).

| Key | px | Border | Divide | Outline | Outline offset |
| --- | --- | --- | --- | --- | --- |
| `0` | 0 | `border-0` | `divide-x-0`, `divide-y-0` | `outline-0` | `outline-offset-0` |
| `1` | 1 | `border` or `border-1` | `divide-x`, `divide-y` | `outline` or `outline-1` | `outline-offset-1` |
| `2` | 2 | `border-2` | `divide-x-2`, `divide-y-2` | `outline-2` | `outline-offset-2` |
| `4` | 4 | `border-4` | `divide-x-4`, `divide-y-4` | `outline-4` | `outline-offset-4` |
| `8` | 8 | `border-8` | `divide-x-8`, `divide-y-8` | `outline-8` | `outline-offset-8` |

- **Bare `border` and `outline` are 1px.**
- **Sides.** The width scale also drives `border-t-*`, `border-r-*`, `border-b-*`, `border-l-*`, the logical sides `border-s-*` and `border-e-*`, and the axes `border-x-*` and `border-y-*`.
- **Style keywords.** Border: `border-solid`, `border-dashed`, `border-dotted`, `border-double`, `border-hidden`, `border-none`. Outline: `outline-solid`, `outline-dashed`, `outline-dotted`, `outline-double`, `outline-none`, plus `outline-hidden` (hides the outline except in forced-colors mode, where it draws a 2px transparent one). The default style is `solid`.
- **`--border-width-*` is undocumented.** Tailwind 4.3.5 turns variables in that namespace into `border-*` utilities, but its theme documentation does not list it. Do not define it (rule 11).
- **Default color is `currentcolor`.** Preflight resets every border to `0 solid`. A width class alone draws a border in the text color. `outline` also defaults to `currentcolor`. Rule 2 requires an explicit color token.
- **Rings.** `ring-*`, `inset-ring-*` and `ring-offset-*` also exist. They are box-shadow based and this system does not use them (rule 6).

Source: Tailwind v4.3.5 utilities and `node_modules/tailwindcss/preflight.css`. If Tailwind is upgraded, re-check this section.

## 4. Semantic tier

Role-based aliases. **Components and agents reference only these tokens.** Tailwind has no semantic border layer, so this tier is authored for this system. **All names and values below are proposed** and can be adjusted before the files are generated. Widths are named `thin` and `thick` on purpose: names such as `default` or `strong` already mean a color in `color.border.*`, and `border-default` beside `border-border-default` would be unreadable.

### Width

| Token | Key | Value | Utility | Use |
| --- | --- | --- | --- | --- |
| `border-width.thin` | `1` | 1px | `border-thin`, `border-x-thin`, `border-y-thin`, `border-t-thin`, `border-b-thin`, `border-l-thin`, `border-r-thin`, `border-s-thin`, `border-e-thin` | Every standard border: input, checkbox and radio outlines, card and popover edges, dividers, table rules, banners. |
| `border-width.thick` | `2` | 2px | `border-thick`, `border-x-thick`, `border-y-thick`, `border-t-thick`, `border-b-thick`, `border-l-thick`, `border-r-thick`, `border-s-thick`, `border-e-thick` | Emphasis that is part of the component design: the active tab indicator, a selected segment, a callout rule. Reserve the width in every state (rule 4). |

Each side is one functional `@utility` rule that reads the token variables by name (`--value(--border-*)`), so `border-thin`, `border-b-thick` and so on come from these nine rules:

```css
@utility border-*   { border-width: --value(--border-*); }
@utility border-x-* { border-inline-width: --value(--border-*); }
@utility border-y-* { border-block-width: --value(--border-*); }
@utility border-t-* { border-top-width: --value(--border-*); }
@utility border-b-* { border-bottom-width: --value(--border-*); }
@utility border-l-* { border-left-width: --value(--border-*); }
@utility border-r-* { border-right-width: --value(--border-*); }
@utility border-s-* { border-inline-start-width: --value(--border-*); }
@utility border-e-* { border-inline-end-width: --value(--border-*); }
```

The physical sides `border-l-*` and `border-r-*` exist, but rule 10 prefers the logical `border-s-*` and `border-e-*`. There is no `divide-*` rule (rule 8). The utilities set only the width. The solid style comes from preflight (`border: 0 solid`).

### Focus ring

| Token | Key | Value | Utility | Use |
| --- | --- | --- | --- | --- |
| `focus.ring.width` | `outline-width.2` | 2px | via `focus-ring` | Width of the keyboard focus ring. |
| `focus.ring.offset` | `outline-offset.2` | 2px | via `focus-ring` | Transparent gap between the component and the ring. Required by `color.border.focus`, so the ring is measured against the surface, not the component fill. |

The `focus.ring` role is applied by one utility, `focus-ring`. Color comes from `color.border.focus`:

```css
@utility focus-ring {
  outline-style: solid;
  outline-width: var(--focus-ring-width);
  outline-color: var(--color-border-focus);
  outline-offset: var(--focus-ring-offset);
}
```

Use it as `focus-visible:focus-ring`.

## 5. Usage rules

1. **Semantic tokens only.** Never use a primitive key (`border-2`, `outline-4`), bare `border`, `outline` or `ring`, an arbitrary value (`border-[3px]`) or a raw px value in a component.
2. **Always pair width and color.** A width class draws in `currentcolor` until a color is set. Every component border takes a `color.border.*` or `feedback.*.border` token (`color-tokens.md`, rules 5 and 6). `border.default` is for dividers and decoration. Control outlines use `border.strong`, which meets 3:1.
3. **Pick width by role.** `border-width.thin` is the default. `border-width.thick` is only for emphasis that is part of the component design. If a component fits neither, propose a token.
4. **Reserve width in every state.** A width change moves the layout by the difference. Where a state adds a border, the other states keep the same width in `border-transparent` (an inactive tab has `border-b-thick border-transparent`). Where a state only needs a different look, change the color: a selected card keeps `border-thin` and switches to `border.brand`, together with its `surface.interactive.selected` fill and a check or other non-color cue (`color-tokens.md`, rule 4).
5. **Focus.** Every focusable component uses `focus-visible:focus-ring`. Use `:focus-visible`, never `:focus`, so the ring shows for keyboard users and not on pointer clicks. The ring is an outline with `focus.ring.offset`, so the gap is transparent and needs no knowledge of the surface color.
6. **No rings, and never remove focus without a replacement.** Do not use `ring-*`, `inset-ring-*` or `ring-offset-*` for focus or edges: ring offset needs a color that matches the surface behind it, which changes with mode and surface. Use `border-*` for edges and `focus-ring` for focus. `outline-none` and `outline-hidden` may only be used together with `focus-ring` on the same element and state. The outline also survives forced-colors mode, where box-shadow rings do not.
7. **Style.** Solid is the default and needs no class. `border-dashed` is allowed only for drag-and-drop zones and empty-state placeholders. Do not use `dotted`, `double` or `hidden` on components. `border-0`, its side variants (`border-b-0`, as in `last:border-b-0`) and `border-none` are resets (removing a border where parts join), not design choices.
8. **Dividers.** Use `border-b-thin` on each item, with `border.default`, and `last:border-b-0` to drop the last rule. There is no `divide-y-thin` utility. Chart gridlines are 1px (the value of `border-width.thin`) but use `dataviz.gridline`, not `border.default` (`color-tokens.md`, rule 19).
9. **Box model.** Tailwind sets `box-sizing: border-box`, so a border sits inside the component's height. A `size.control.md` field with a `thin` border has a content box 2px smaller. Do not add height to compensate.
10. **Sides and corners.** Prefer the logical sides `border-s-*` and `border-e-*` to `border-l-*` and `border-r-*` so layouts follow text direction. Use `border-l-*` or `border-r-*` only where the side is physical and must not flip in right-to-left text, such as a border against a fixed screen edge. `border-t-*`, `border-b-*`, `border-x-*` and `border-y-*` are direction-neutral. A border follows the element's radius: use a `radius.*` token with it and follow the nested-radius rules in `radius-tokens.md` (rules 4 and 5). A border does not clip content (`radius-tokens.md`, rule 7).
11. **Tailwind.** Define each width as `--border-<role>` in `@theme` (for example `--border-thin: 1px`) and keep the nine `@utility` rules in section 4. Do not define `--border-width-*`: Tailwind would also build utilities from it, which duplicates the rules. Do not redefine the built-in width scale. The `@utility` rules read only the `--border-*` variables, so the outline and ring utilities are unaffected. Numeric utilities (`border-2`) and any other integer still compile, so rule 1 is enforced by convention and review, not by the build. A semantic name must not equal a bare integer key.
12. **Library components.** shadcn/ui and similar libraries emit `border`, `border-input`, `ring-[3px]`, `ring-ring/50`, `outline-ring/50` and `ring-offset-*`. Replace these with the tokens above on adoption. See `token-conventions.md`, section 7.
13. **Do not invent tokens.** See `token-conventions.md`, section 2.

## 6. Modes and density

- Border has one semantic file and no modes (see `token-conventions.md`, section 6). Widths and the focus ring geometry are identical in light and dark. The color changes by mode through `color.border.*`.
- No density mode and no responsive token values. Border width does not change at breakpoints.

## 7. Verification

Checked 2026-12-11 against the installed Tailwind v4.3.5.

- **Primitive values:** `border-0`, `border`, `border-2`, `border-4`, `border-8` compiled to 0, 1, 2, 4 and 8px. `outline-0` to `outline-8`, `outline-offset-0` to `outline-offset-8` and `ring-0` to `ring-8` compiled to the same values. `ring` compiled to 1px with `var(--tw-ring-color, currentcolor)`. `border-3` also compiled to 3px.
- **Style keywords:** `border-solid`, `-dashed`, `-dotted`, `-double`, `-hidden`, `-none` and `outline-solid`, `-dashed`, `-dotted`, `-double`, `-none`, `-hidden` all compiled. `outline-hidden` adds the forced-colors fallback.
- **Defaults:** preflight sets `border: 0 solid` on every element and defines no border color, so the color is `currentcolor`.
- **Semantic variables:** theme variables `--border-thin: 1px` and `--border-thick: 2px` with the nine `@utility` rules produced `border-thin`, `border-thick`, `border-x-thin`, `border-y-thick`, `border-t-thin`, `border-b-thick`, `border-l-thin`, `border-r-thick`, `border-s-thin` and `border-e-thick`, each as `<side>-width: var(--border-<role>)` once, with no duplicate rules. `border-b-foo` and `border-foo` did not compile. `border`, `border-2`, `border-b-2`, `border-0`, `border-dashed`, `border-transparent`, `border-border-default` and `hover:border-thick` still compiled as before. Defining `--border-width-thin` instead produced `border-thin` from Tailwind itself, which is why that namespace is not used. `--border-thin` alone produced no utility, so `--border-*` is safe.
- **Focus ring:** `@utility focus-ring` reading `--focus-ring-width`, `--focus-ring-offset` and `--color-border-focus` compiled under the `focus-visible:` variant to the four outline declarations in section 4.
- **Tailwind-upgrade check.** `@utility` and `--value()` are documented Tailwind v4 features, so the width rules do not depend on an undocumented namespace. After a Tailwind upgrade, recompile the nine rules in section 4 with `border-thin`, `border-b-thick`, `border-l-thin`, `border-s-thin`, `border-2` and `border-dashed`. Each must still emit one rule, and `border-foo` must not compile.
- **Not verified:** the semantic token JSON, the generated CSS, the real `color.border.*` theme variables (the color theme is not generated yet, so a stand-in value was used), the focus ring in a browser, in forced-colors mode and inside `overflow-hidden` containers, and any component use. None of these exist yet.

## 8. Known gaps

- **No generated files.** `tokens/semantic/border.json` does not exist, and no `tokens/dist` output or `src/styles` theme mapping is generated. See `token-conventions.md`, section 9.
- **Semantic values are proposed.** Names and the count (4 tokens) have not been reviewed against real components.
- **Utility names double up.** `border-border-default` is correct but reads badly. It follows from the color path `color.border.default` and the rule that the root group is the namespace. Renaming the color group is a change to `color-tokens.md`.
- **Nine rules to maintain.** One `@utility` per side. A new side or a `divide-*` utility needs its own rule.
- **Unused steps.** Widths `4` and `8` have no semantic token. Add a role when a component needs one.
- **Focus ring is clipped by `overflow-hidden`.** A ring with a 2px offset is cut off inside a scroll or clip container (menu lists, tables, carousels). An inset variant would draw on the component fill, so its contrast would have to be measured against that fill and is not decided.
- **Focus ring contrast is not re-measured.** `color-tokens.md` section 7 verifies `border.focus` against `surface.default`, `surface.subtle` and `surface.muted`. It does not cover `surface.raised` or `surface.brand-subtle`.
- **Dark edges are faint.** `border.default` is a decorative edge but the main separator on dark raised surfaces. See `elevation-tokens.md`, section 8.
- **Style is not tokenized.** Dashed borders are allowed by rule 7 only, with no token and no component list.
- **No lint enforcement.** Nothing yet blocks `border`, `border-2`, `ring-*` or arbitrary values in components.
- **No Figma variables.** A `Border Primitives` collection (the widths `0, 1, 2, 4, 8` and the offsets) and a `Border Semantic` collection need to be created from sections 3 and 4.
