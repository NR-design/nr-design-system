# Radius tokens: context and usage rules

Goal: This document describes the radius tokens (corner rounding) and the rules for using them. It is written for both people and AI agents. **Read `token-conventions.md` first.** Radius sits beside the other referenced categories: space between and inside elements is in `spacing-tokens.md`, component dimensions are in `sizing-tokens.md`, and breakpoints and page widths are in `layout-tokens.md`. Border width and style are not covered here (`border-tokens.md`, planned).

Status (2026-12-03): **target state.** Tailwind CSS v4.3.5 is installed and its default theme is the primitive tier. The semantic tokens in section 4 are **proposed** and have not been generated yet: no radius token files exist. Where code or Figma disagree with this document, this document is the target.

## 1. Files

| File | Tier | Contents |
| --- | --- | --- |
| Tailwind default theme (`tailwindcss/theme.css`) | Primitive | The radius scale (`--radius-xs` to `--radius-4xl`) plus the `none` and `full` keywords. **Referenced, not recreated.** |
| `tokens/semantic/radius.json` | Semantic | 7 role-based tokens (section 4). All are aliases to primitive scale steps, except `radius.button` and `radius.pill`, which hold the `full` keyword value |

There is one semantic file. Radius has no light and dark modes (section 6).

## 2. Format and structure

Read `token-conventions.md` first. It defines the format, naming and Tailwind integration. In short: DTCG 2025.10, dimensions are `{ "value": 6, "unit": "px" }`, `$type: dimension` is inherited from the top-level group, every semantic token has a `$description`, and the path is the identifier with no tier or mode in it. Specific to radius:

- **Naming:** path example `radius.control`. Reference form `{radius.control}`.
- **Primitive paths:** semantic tokens alias a Tailwind scale key as `{radius.md}`. Keys are Tailwind's own (`xs`, `sm`, `md`, `lg`, `xl`, `2xl`, `3xl`, `4xl`, `none`, `full`). None contains a dot, so the hyphen rule does not apply.
- **CSS output:** each semantic token becomes a Tailwind theme variable in the `--radius-*` namespace (section 5, rule 9). Path `radius.control` becomes `--radius-control` and the utility `rounded-control`. The value references the primitive variable: `var(--radius-md)`.

## 3. Primitive tier

Raw values only. Components and agents must not use primitive steps directly. **Use Tailwind's default scale exactly as shipped. Do not redefine or extend it.**

| Key | rem | px | Utility (primitive, not for components) |
| --- | --- | --- | --- |
| `none` | 0 | 0 | `rounded-none` |
| `xs` | 0.125 | 2 | `rounded-xs` |
| `sm` | 0.25 | 4 | `rounded-sm` |
| `md` | 0.375 | 6 | `rounded-md` |
| `lg` | 0.5 | 8 | `rounded-lg` |
| `xl` | 0.75 | 12 | `rounded-xl` |
| `2xl` | 1 | 16 | `rounded-2xl` |
| `3xl` | 1.5 | 24 | `rounded-3xl` |
| `4xl` | 2 | 32 | `rounded-4xl` |
| `full` | n/a | n/a | `rounded-full` |

- **`none` and `full` are keywords, not theme variables.** `rounded-none` is `border-radius: 0`. `rounded-full` is `calc(infinity * 1px)`, which always yields a fully rounded end (a circle on a square element, a pill on a rectangle).
- **Bare `rounded` is not part of the scale.** It is a hardcoded `0.25rem` and reads the deprecated `--radius` variable. Do not use it, and do not define `--radius`.
- **The same scale drives** `rounded`, `rounded-t-*`, `rounded-r-*`, `rounded-b-*`, `rounded-l-*`, the logical sides (`rounded-s-*`, `rounded-e-*`) and the single corners (`rounded-tl-*`, `rounded-ss-*`, `rounded-se-*`, `rounded-ee-*`, `rounded-es-*` and the other physical corners). Nothing else reads the `--radius-*` namespace.

Source: `node_modules/tailwindcss/theme.css`, Tailwind v4.3.5. If Tailwind is upgraded, re-check this section.

## 4. Semantic tier

Role-based aliases. **Components and agents reference only these tokens.** Tailwind has no semantic radius layer, so this tier is authored for this system. **All names and values below are proposed** and can be adjusted before the files are generated. Radius is grouped by what is being rounded, not by size, so there is no `radius.md`. Each table shows the primitive key the token resolves to, its value, the utility, and what it is for.

| Token | Key | Value | Utility | Use |
| --- | --- | --- | --- | --- |
| `radius.item` | `sm` | 4px | `rounded-item` | Items inside a larger surface: menu and select items, list rows, tabs, checkboxes. |
| `radius.control` | `md` | 6px | `rounded-control` | Inputs, selects, textareas and other fields sized by `size.control.*`. Not buttons (use `radius.button`). |
| `radius.overlay` | `lg` | 8px | `rounded-overlay` | Floating layers: popovers, dropdown menus, tooltips, toasts. |
| `radius.surface` | `xl` | 12px | `rounded-surface` | Cards, panels, dialogs, sheets, alerts. |
| `radius.tile` | `2xl` | 16px | `rounded-tile` | Bento tiles, feature panels, large media containers. |
| `radius.button` | `full` | fully rounded | `rounded-button` | Buttons (all variants, as in Material 3) and icon buttons. Same value as `radius.pill`, kept separate so button shape can change without touching other pills. |
| `radius.pill` | `full` | fully rounded | `rounded-pill` | Badges, chips, avatars, switch tracks and thumbs, progress bars. |

For partial corners use the side and corner variants with the same token: `rounded-t-surface` (top of a card header image), `rounded-s-control` (start side of a joined control), `rounded-ee-overlay`.

## 5. Usage rules

1. **Semantic tokens only.** Never use a primitive key (`rounded-md`), a keyword (`rounded-full`, `rounded-none` for a shape that has a role), bare `rounded`, an arbitrary value (`rounded-[10px]`) or a raw px or rem value in a component.
2. **Pick by role.** Choose the token for what the element is (control, surface, overlay), not for how round it should look. If a component fits no role, propose a token.
3. **Square corners.** `rounded-none` is allowed only to remove rounding where parts join, for example the inner edges of a button group or a full-bleed image meeting a card edge. It is a reset, not a design choice. Components that are meant to be square need no radius class.
4. **Nested radius.** An element inside a rounded container uses the same token or a smaller one, never a larger one. For concentric corners the inner radius is the outer radius minus the padding between them. With whole tokens, step down one role: a `radius.control` inside a `radius.surface` with `space.inset.xs` padding looks concentric, because 12px − 8px = 4px is close to `radius.item`. Where padding is 12px or more, the inner element may be square-cornered or use `radius.item`.
5. **Matching joined parts.** A control and its adjacent parts (a select trigger and its dropdown, a segmented button group) share one radius token on their outer corners and `rounded-none` on the joined edges. Buttons are fully rounded (`radius.button`), so a button next to an input is a separate element with `space.inline.*` between them, not a joined part.
6. **Logical corners.** Use the logical variants (`rounded-s-*`, `rounded-e-*`, `rounded-ss-*`, `rounded-se-*`, `rounded-es-*`, `rounded-ee-*`) instead of left and right (`rounded-l-*`, `rounded-r-*`) so layouts follow text direction. Top and bottom (`rounded-t-*`, `rounded-b-*`) are direction-neutral.
7. **Clipping.** Rounding does not clip content. When a child fills a rounded container (an image in a card), put `overflow-hidden` on the container, or round the child's matching corners with the same token.
8. **Radius is not size or space.** Do not use `size.*` or `space.*` tokens to round a corner, and do not use `radius.*` tokens for width, height, padding or gap. Radius does not scale with control height: `radius.control` is the same on `size.control.sm` and `size.control.lg`.
9. **Tailwind.** Do not redefine the default scale, do not clear the namespace with `--radius-*: initial`, and do not define `--radius` (deprecated, and it would not be a scale). Add each semantic token to the theme as `--radius-<role>` (for example `--radius-control: var(--radius-md)`). `--radius-button` and `--radius-pill` are the literals: `calc(infinity * 1px)`, because `full` is a keyword and has no variable to reference. See `token-conventions.md`, section 7. Two consequences:
   - The `--radius-*` namespace feeds only `rounded-*` utilities, so unlike spacing there are no cross-category side effects.
   - Numeric-scale utilities (`rounded-md`) still compile, so rule 1 is enforced by convention and review, not by the build.
10. **No collisions.** A semantic name must not equal a Tailwind scale key (`xs` to `4xl`, `none`, `full`). `radius.md` as a semantic token would override `--radius-md` and silently change every `rounded-md`.
11. **Library components.** shadcn/ui and similar libraries emit `rounded-md`, `rounded-lg` and `rounded-xl` and may define a `--radius` base variable. Replace these with the semantic tokens on adoption. See `token-conventions.md`, section 7.
12. **Do not invent tokens.** See `token-conventions.md`, section 2.

## 6. Modes and density

- Radius has one semantic file and no modes (see `token-conventions.md`, section 6). Light and dark use identical values.
- No density mode and no responsive token values (see `token-conventions.md`, section 6). Radius does not change at breakpoints.

## 7. Verification

Checked 2026-12-03 against the installed Tailwind v4.3.5.

- **Primitive values:** `--radius-xs` to `--radius-4xl` in section 3 match `node_modules/tailwindcss/theme.css` (0.125rem to 2rem). `rounded-none` compiled to `border-radius: 0` and `rounded-full` to `calc(infinity * 1px)`.
- **Bare `rounded`:** compiled to the hardcoded `0.25rem`. The deprecated `--radius: 0.25rem` is the only `--radius` entry in the theme.
- **Semantic variables:** compiling theme variables `--radius-control: var(--radius-md)`, `--radius-surface: var(--radius-xl)` and `--radius-pill: calc(infinity * 1px)` and `--radius-button: calc(infinity * 1px)` produced `rounded-control`, `rounded-surface`, `rounded-pill`, `rounded-button`, `rounded-t-surface`, `rounded-s-control`, `rounded-ss-control` and `rounded-s-button` as expected. Each resolves through `var(--radius-<role>)`.
- **Not verified:** the semantic token JSON, the generated CSS, the nested-radius guidance in real components and any component use. None of these exist yet.

## 8. Known gaps

- **No generated files.** `tokens/semantic/radius.json` does not exist, and no `tokens/dist` output or `src/styles` theme mapping is generated. See `token-conventions.md`, section 9.
- **Semantic values are proposed.** Names, keys and the count (7 tokens) have not been reviewed against real components. Expect adjustments once components use them.
- **`radius.button` and `radius.pill` cannot be DTCG dimensions.** `full` is `calc(infinity * 1px)`, which a `{ "value", "unit" }` dimension cannot express. The token build needs a special case for these two tokens, or it is authored as a literal with a `$description` naming the source.
- **Buttons and fields differ in shape.** Buttons are `radius.button` and inputs are `radius.control` (6px), so a button and an input of equal height sit side by side with different corners. This follows Material 3 (full buttons, 4px fields). If it looks wrong in real layouts, raise `radius.control` or add a field role.
- **Unused steps.** `xs` (2px), `3xl` (24px) and `4xl` (32px) have no semantic token. Add a role when a component needs one rather than using the primitive.
- **No component mapping.** Which role each component takes (for example a checkbox as `item`, a toast as `overlay`) is stated only as examples in section 4.
- **No lint enforcement.** Nothing yet blocks `rounded-md`, bare `rounded` or arbitrary values in components.
- **No Figma variables.** A `Radius Primitives` collection (the Tailwind scale) and a `Radius Semantic` collection need to be created from sections 3 and 4.
