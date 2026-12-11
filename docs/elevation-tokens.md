# Elevation tokens: context and usage rules

Goal: This document describes the elevation tokens (shadows that show how far a surface sits above the page) and the rules for using them. It is written for both people and AI agents. **Read `token-conventions.md` first.** Elevation works with surface color and borders: surface fills are in `color-tokens.md` (section 4, Surface), edges and the border width are in `border-tokens.md`, and corner rounding is in `radius-tokens.md`.

Status (2026-12-11): **target state.** Tailwind CSS v4.3.5 is installed and its default theme is the primitive tier. The semantic tokens in section 4 are **proposed** and have not been generated yet: no elevation token files exist. Where code or Figma disagree with this document, this document is the target.

## 1. Files

| File | Tier | Contents |
| --- | --- | --- |
| Tailwind default theme (`tailwindcss/theme.css`) | Primitive | The box-shadow scale (`--shadow-2xs` to `--shadow-2xl`), the inset shadow scale (`--inset-shadow-2xs` to `--inset-shadow-sm`) and the drop shadow scale (`--drop-shadow-xs` to `--drop-shadow-2xl`). **Referenced, not recreated.** |
| `tokens/semantic/elevation.json` | Semantic | 5 role-based tokens (section 4). All are aliases to box-shadow scale steps |

There is one semantic file. Elevation has no light and dark modes (section 6).

## 2. Format and structure

Read `token-conventions.md` first. It defines the format, naming and Tailwind integration. In short: DTCG 2025.10, `$type: shadow` is inherited from the top-level group, every semantic token has a `$description`, and the path is the identifier with no tier or mode in it. Specific to elevation:

- **Naming:** path example `elevation.raised`. Reference form `{elevation.raised}`.
- **Primitive paths:** semantic tokens alias a Tailwind box-shadow step as `{shadow.sm}`. Keys are Tailwind's own (`2xs`, `xs`, `sm`, `md`, `lg`, `xl`, `2xl`). Inset and drop shadows would be `{inset-shadow.xs}` and `{drop-shadow.md}`. No key contains a dot.
- **Value shape:** a DTCG shadow is `{ color, offsetX, offsetY, blur, spread }`, or an array of these for two layers. Tailwind's values are one or two layers of black at 5% to 25% alpha, so each fits that shape. The alias means the value is never written out in the semantic file.
- **CSS output:** each semantic token becomes a Tailwind theme variable in the `--shadow-*` namespace (section 5, rule 10). Path `elevation.raised` becomes `--shadow-raised` and the utility `shadow-raised`. The value references the primitive variable: `var(--shadow-sm)`.

## 3. Primitive tier

Raw values only. Components and agents must not use primitive steps directly. **Use Tailwind's default scales exactly as shipped. Do not redefine or extend them.**

### Box shadow (`shadow-*`)

| Key | Value | Utility |
| --- | --- | --- |
| `2xs` | `0 1px rgb(0 0 0 / 0.05)` | `shadow-2xs` |
| `xs` | `0 1px 2px 0 rgb(0 0 0 / 0.05)` | `shadow-xs` |
| `sm` | `0 1px 3px 0 rgb(0 0 0 / 0.1), 0 1px 2px -1px rgb(0 0 0 / 0.1)` | `shadow-sm` |
| `md` | `0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1)` | `shadow-md` |
| `lg` | `0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1)` | `shadow-lg` |
| `xl` | `0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1)` | `shadow-xl` |
| `2xl` | `0 25px 50px -12px rgb(0 0 0 / 0.25)` | `shadow-2xl` |

### Inset shadow (`inset-shadow-*`)

| Key | Value | Utility |
| --- | --- | --- |
| `2xs` | `inset 0 1px rgb(0 0 0 / 0.05)` | `inset-shadow-2xs` |
| `xs` | `inset 0 1px 1px rgb(0 0 0 / 0.05)` | `inset-shadow-xs` |
| `sm` | `inset 0 2px 4px rgb(0 0 0 / 0.05)` | `inset-shadow-sm` |

### Drop shadow (`drop-shadow-*`, a filter that follows the element's shape)

| Key | Value | Utility |
| --- | --- | --- |
| `xs` | `0 1px 1px rgb(0 0 0 / 0.05)` | `drop-shadow-xs` |
| `sm` | `0 1px 2px rgb(0 0 0 / 0.15)` | `drop-shadow-sm` |
| `md` | `0 3px 3px rgb(0 0 0 / 0.12)` | `drop-shadow-md` |
| `lg` | `0 4px 4px rgb(0 0 0 / 0.15)` | `drop-shadow-lg` |
| `xl` | `0 9px 7px rgb(0 0 0 / 0.1)` | `drop-shadow-xl` |
| `2xl` | `0 25px 25px rgb(0 0 0 / 0.15)` | `drop-shadow-2xl` |

- **`shadow-none` is a keyword, not a theme variable.** It compiles to `0 0 #0000`.
- **Bare `shadow` and `shadow-inner` are not part of the scale.** They read the deprecated `--shadow` and `--shadow-inner` variables. Do not use them, and do not define those variables.
- **Text shadow is not elevation.** `--text-shadow-2xs` to `--text-shadow-lg` exist in the theme and are out of scope here.
- **Every Tailwind shadow is black at 5% to 25% alpha.** This matters in dark mode (section 6).

Source: `node_modules/tailwindcss/theme.css`, Tailwind v4.3.5. If Tailwind is upgraded, re-check this section.

## 4. Semantic tier

Role-based aliases. **Components and agents reference only these tokens.** Tailwind has no semantic shadow layer, so this tier is authored for this system. **All names and values below are proposed** and can be adjusted before the files are generated. Elevation is grouped by what is being lifted, not by size, so there is no `elevation.md`. Roles follow `radius-tokens.md`. Each table row shows the primitive key the token resolves to, the utility, the surface and edge it is paired with, and what it is for.

| Token | Key | Utility | Pair with | Use |
| --- | --- | --- | --- | --- |
| `elevation.control` | `xs` | `shadow-control` | The control's own fill | Small parts that sit on a control track: switch and slider thumbs, the selected segment of a segmented control. |
| `elevation.raised` | `sm` | `shadow-raised` | `surface.raised`, `border-thin border-border-default` | Cards, panels and alerts that sit above the page. |
| `elevation.raised-hover` | `md` | `shadow-raised-hover` | `surface.interactive.hover` fill, same edge as `raised` | Hover state of interactive cards and tiles only, applied as `hover:shadow-raised-hover` on an element that has `shadow-raised`. |
| `elevation.overlay` | `md` | `shadow-overlay` | `surface.raised`, `border-thin border-border-default` | Floating layers: popovers, dropdown and select menus, hover cards, toasts. |
| `elevation.modal` | `xl` | `shadow-modal` | `surface.raised`, `border-thin border-border-default`, `surface.scrim` behind | Dialogs, sheets, drawers and the command palette. |

Flat is the default and has no token. Buttons are separated by fill, not by shadow (as in Material 3), and take no elevation. Tooltips are flat too: `surface.inverse` separates them, so they need no shadow or edge. The steps `2xs`, `lg` and `2xl` have no semantic token (section 8).

## 5. Usage rules

1. **Semantic tokens only.** Never use a primitive step (`shadow-md`), bare `shadow`, `shadow-inner`, a drop or inset shadow (`drop-shadow-*`, `inset-shadow-*`), an arbitrary value (`shadow-[0_2px_8px_black]`) or a raw shadow in a component.
2. **Pick by role.** Choose the token for what the element is (card, menu, dialog), not for how strong the shadow should look. Do not pick a higher token for emphasis. If a component fits no role, propose a token.
3. **Always pair with an edge and the right surface.** `raised`, `overlay` and `modal` use `surface.raised` and a `border-thin border-border-default` edge, in both modes and without branching on mode (`color-tokens.md`, rule 8). `color-tokens.md` states the edge for light mode only. Components cannot branch on mode, so this document requires it in both, and that line should be updated to match. Shadow alone does not separate a surface from the page (section 7).
4. **Shadow is decoration.** Never rely on it to identify a control or a boundary. Inputs and other controls use `border.strong` (`color-tokens.md`, rule 5).
5. **Flat is the default.** `shadow-none` is only a reset, for example to remove the shadow of a flat card variant or a disabled raised element. It is not a design choice and has no token.
6. **Hover lift is for interactive cards and tiles only.** A clickable card or tile uses `shadow-raised` and `hover:shadow-raised-hover`. Nothing else lifts on hover: other states use fill tokens (`surface.interactive.*`). The lift is paired with the `surface.interactive.hover` fill and never replaces it, because hover does not exist on touch and Tailwind applies `hover:` only where the device supports it. Press and keyboard focus do not change elevation (focus uses `focus-ring`). `raised-hover` is a state of `raised`, so a card keeps its role. Do not use `elevation.overlay` for it.
7. **One role, one level.** A floating layer keeps its own token wherever it opens. A select menu inside a dialog is `elevation.overlay`, not `modal`. Stacking order is set by `z-index`, which is not covered here (section 8).
8. **No colored shadows.** Do not use `shadow-<color>` utilities. They have no effect on semantic tokens, because the token value is read through `var()` and Tailwind only recolors a literal value. Tokens are black with alpha.
9. **Clipping and shape.** A box-shadow is clipped by `overflow-hidden` on an ancestor: put the shadow on the outer element and `overflow-hidden` on an inner one (`radius-tokens.md`, rule 7). A box-shadow follows the element's `radius.*` token but cannot follow a popover arrow. No token exists for the filter-based `drop-shadow-*` (section 8), so do not use it directly.
10. **Tailwind.** Add each semantic token to the theme as `--shadow-<role>` (for example `--shadow-raised: var(--shadow-sm)`). Do not redefine the default scale, do not clear the namespace with `--shadow-*: initial`, and do not define `--shadow` or `--shadow-inner`. Two consequences:
    - The `--shadow-*` namespace feeds only the `shadow-*` size utilities. `inset-shadow-*` and `drop-shadow-*` have their own namespaces, so there are no cross-category side effects.
    - Numeric-scale utilities (`shadow-md`) still compile, so rule 1 is enforced by convention and review, not by the build.
11. **No collisions.** A semantic name must not equal a Tailwind key (`2xs` to `2xl`, `inner`, `none`). `elevation.md` as a semantic token would override `--shadow-md` and silently change every `shadow-md`.
12. **Library components.** shadcn/ui and similar libraries emit `shadow-xs`, `shadow-sm`, `shadow-md` and `shadow-lg` on buttons, inputs, cards, popovers and toasts. Replace these with the semantic tokens on adoption. Buttons and inputs lose their shadow. See `token-conventions.md`, section 7.
13. **Do not invent tokens.** See `token-conventions.md`, section 2.

## 6. Modes and density

- Elevation has one semantic file and no modes (see `token-conventions.md`, section 6). Light and dark use the same aliases.
- **In dark mode the shadow is nearly invisible.** Tailwind shadows are black at low alpha, and a dark page is already almost black (section 7). Depth in dark mode comes from the surface step (`surface.raised` is `gray.800` on a `gray.950` page, 1.8:1) and the `border.default` edge, not from the shadow. This is why rule 3 requires the edge and the same classes in both modes.
- If this proves too weak, the supported fix is a `tokens/semantic/elevation.dark.json` file with the same paths and stronger aliases (for example `overlay` to `lg`), per `token-conventions.md`, section 6. It is not proposed now.
- No density mode and no responsive token values. Elevation does not change at breakpoints.

## 7. Verification

Checked 2026-12-11 against the installed Tailwind v4.3.5.

- **Primitive values:** the box, inset and drop shadow values in section 3 match `node_modules/tailwindcss/theme.css` line for line. `shadow-none` compiled to `0 0 #0000`. The deprecated `--shadow` and `--shadow-inner` appear only in the theme's `Deprecated` block.
- **Semantic variables:** theme variables `--shadow-control: var(--shadow-xs)`, `--shadow-raised: var(--shadow-sm)`, `--shadow-overlay: var(--shadow-md)` and `--shadow-modal: var(--shadow-xl)` produced `shadow-control`, `shadow-raised`, `shadow-overlay` and `shadow-modal`, and `--shadow-raised-hover: var(--shadow-md)` produced `hover:shadow-raised-hover`, which compiles inside `@media (hover: hover)`. Each sets `--tw-shadow: var(--shadow-<key>)` and composes with the ring and inset layers in one `box-shadow`. `shadow-raised/20` and `shadow-black/20` compiled but only set `--tw-shadow-color` and `--tw-shadow-alpha`, which the token value never reads (rule 8).
- **Shadow visibility (WCAG contrast formula).** The shadow is approximated as black at its two layers' combined alpha, which is an upper bound (the real blur is fainter at the edge). Contrast is the page color against the page color darkened by that shadow:

| Step | Combined alpha | Light (`surface.default` `#f7f7f7`) | Dark (`surface.default` `#1b1b1b`) |
| --- | --- | --- | --- |
| `xs` | 0.05 | 1.11 | 1.01 |
| `sm` | 0.19 | 1.56 | 1.05 |
| `md` | 0.19 | 1.56 | 1.05 |
| `xl` | 0.19 | 1.56 | 1.05 |

- **Narrowest margin:** in dark mode no step reaches 1.1:1 against the page, even at the upper bound. For reference `2xl` (0.25) reaches 1.07. This is why rule 3 and section 6 do not depend on the shadow.
- **Edge and surface pairs used by rule 3:** light `surface.raised` (white) on `surface.default` is 1.07:1 (`color-tokens.md`, section 8). Dark `surface.raised` (`gray.800`) on `surface.default` (`gray.950`) is 1.8:1. `border.default` is 1.25:1 on `gray.50` and 1.34:1 on white in light mode, and 1.39:1 on `gray.800` in dark mode. These are decorative, not required to reach 3:1.
- **Not verified:** the semantic token JSON, the generated CSS, the real `surface.*` and `border.default` theme variables (not generated yet), the shadows in a browser on real components, and any component use. None of these exist yet.

## 8. Known gaps

- **No generated files.** `tokens/semantic/elevation.json` does not exist, and no `tokens/dist` output or `src/styles` theme mapping is generated. See `token-conventions.md`, section 9.
- **Semantic values are proposed.** Names, keys and the count (5 tokens) have not been reviewed against real components. Expect adjustments once components use them.
- **Dark edges are faint.** Shadows barely show on dark surfaces (section 7). A dark popover on a dark card has the same fill (`surface.raised` and `surface.muted` are both `gray.800`, `color-tokens.md`, section 8), so only the `border.default` edge separates them: 1.4:1 on `gray.800` and 1.3:1 on `gray.950`. It is decorative, but it carries the separation. Decide whether to add a dark elevation file (section 6) or a separate dark raised surface step.
- **No tokens for inset or drop shadows.** `inset-shadow-*` (wells, pressed fields) and `drop-shadow-*` (popover arrows, shapes that are not rectangles) have no role yet. Add one when a component needs it.
- **Unused steps.** `2xs`, `lg` and `2xl` have no semantic token. A toast may need `lg` if `overlay` looks too weak. Add a role rather than using the primitive.
- **Hover transition is undefined.** Lift needs an animated `box-shadow` change, but motion tokens are planned and do not exist. Until they do, no transition is specified.
- **Toasts share `overlay`.** They also share `radius.overlay`. They sit above popovers in practice, and that is handled by `z-index`.
- **No z-index tokens.** Stacking order is not a token category. See `token-conventions.md`.
- **No component mapping.** Which role each component takes is stated only as examples in section 4.
- **No lint enforcement.** Nothing yet blocks `shadow-md`, bare `shadow` or arbitrary values in components.
- **No Figma variables.** Figma variables cannot hold shadows. Elevation needs Effect styles named by path (`elevation/raised`) built from section 3. `token-conventions.md`, section 4 describes variable collections only and needs a note for this.
