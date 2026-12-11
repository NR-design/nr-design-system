# Sizing tokens: context and usage rules

Goal: This document describes the sizing tokens (component dimensions and interactive target sizes) and the rules for using them. It is written for both people and AI agents. **Read `token-conventions.md` first.** Space between and inside elements is in `spacing-tokens.md`. Breakpoints and page widths are in `layout-tokens.md`. Corner radius does not scale with control height (see `radius-tokens.md`). Borders sit inside control heights (rule 9; `border-tokens.md`).

Status (2026-11-24): **target state.** Tailwind CSS v4.3.5 is installed. Sizing primitives are the same as spacing primitives: Tailwind's default scale. The semantic tokens in section 4 are **proposed** and have not been generated yet: no sizing token files exist. Where code or Figma disagree with this document, this document is the target.

## 1. Files

| File | Tier | Contents |
| --- | --- | --- |
| Tailwind default theme (`tailwindcss/theme.css`) | Primitive | Same as spacing primitives: the `--spacing` base unit and the scale it generates. **Referenced, not recreated.** |
| `tokens/semantic/sizing.json` | Semantic | 8 role-based tokens (section 4). All are aliases to primitive scale steps |

There is one semantic file. Sizing has no light and dark modes (section 6).

## 2. Format and structure

Read `token-conventions.md` first. It defines the format, naming and Tailwind integration. In short: DTCG 2025.10, dimensions are `{ "value": 40, "unit": "px" }`, `$type: dimension` is inherited from the top-level group, every semantic token has a `$description`, and the path is the identifier with no tier or mode in it. Specific to sizing:

- **Naming:** path example `size.control.md`. Reference form `{size.control.md}`.
- **Primitive paths:** semantic tokens alias a spacing scale step as `{spacing.10}`. Half steps use a hyphen: `spacing.0-5` is Tailwind `0.5`.
- **CSS output:** each semantic token becomes a Tailwind theme variable in the `--spacing-*` namespace (section 5, rule 8). Path `size.control.md` becomes `--spacing-control-md` and the utility `h-control-md`. The value is `calc(var(--spacing) * 10)`.

## 3. Primitive tier

Raw values only. **Sizing uses the same scale as spacing. Do not redefine or extend it.** The full scale (`0`, `px`, `0.5` to `96`, base unit `--spacing: 0.25rem`) is in `spacing-tokens.md`, section 3.

**The scale drives** `size-*`, `w-*`, `h-*`, `min-w-*`, `min-h-*`, `max-w-*` (numeric steps) and `max-h-*`.

**Fractions and keywords** (`w-1/2`, `w-full`, `w-screen`, `h-dvh`, `w-auto`, `w-fit`, `w-min`, `w-max`) are layout utilities, not tokens. Use them as Tailwind defines them. Named container widths (`max-w-7xl`) are in `layout-tokens.md`.

## 4. Semantic tier

Role-based aliases. **Components and agents reference only these tokens for control, icon and target dimensions.** Tailwind has no semantic sizing layer, so this tier is authored for this system. **All names and values below are proposed.**

### Target (minimum interactive size)

| Token | Step | Value | Utility | Use |
| --- | --- | --- | --- | --- |
| `size.target.min` | `6` | 24px | `min-h-target-min` | Minimum size of any interactive target (WCAG 2.2, 2.5.8 Target Size, Minimum). |
| `size.target.touch` | `11` | 44px | `min-h-target-touch` | Recommended touch target (WCAG 2.5.5, level AAA, and common platform guidance). |

### Control (height of buttons, inputs and selects)

| Token | Step | Value | Utility | Use |
| --- | --- | --- | --- | --- |
| `size.control.sm` | `8` | 32px | `h-control-sm` | Small button, input, select. |
| `size.control.md` | `10` | 40px | `h-control-md` | Default button, input, select. |
| `size.control.lg` | `12` | 48px | `h-control-lg` | Large button, input, select. Meets `size.target.touch`. |

### Icon

| Token | Step | Value | Utility | Use |
| --- | --- | --- | --- | --- |
| `size.icon.sm` | `4` | 16px | `size-icon-sm` | Icons inside compact controls. |
| `size.icon.md` | `5` | 20px | `size-icon-md` | Default icon. |
| `size.icon.lg` | `6` | 24px | `size-icon-lg` | Standalone and large icons. |

`size.control.sm` and `size.control.md` are below `size.target.touch`. On touch interfaces, use `size.control.lg` or extend the hit area to at least 44px with padding or a pseudo-element.

## 5. Usage rules

1. **Semantic tokens only.** Never use a primitive step (`h-10`), an arbitrary value (`h-[38px]`) or a raw px or rem value for control, icon or target dimensions.
2. **Controls share heights.** Buttons, inputs and selects placed side by side use the same `size.control.*` step.
3. **Control padding is spacing.** Horizontal padding inside a control uses `space.inset.*`, and the gap between its icon and label uses `space.inline.*` (see `spacing-tokens.md`). Do not size a control by padding alone.
4. **Icons are square.** Use `size-icon-*` (width and height together). Pick the icon size to match the control: `sm` in `size.control.sm`, `md` in `size.control.md`, `md` or `lg` in `size.control.lg`.
5. **Target size.** Every interactive element is at least `size.target.min` (24 × 24px). Touch-first interfaces use `size.target.touch` (44px). Space between adjacent targets does not replace target size.
6. **Sizing tokens are not spacing.** Do not use `size.*` tokens for padding, margin or gap.
7. **Other dimensions.** Where no token fits (images, avatars, charts, illustrations), size with Tailwind fractions and keywords (rule in section 3) or propose a new token. Do not use arbitrary pixel values.
8. **Tailwind.** Do not redefine `--spacing` or the default scale. Add each semantic token to the theme as `--spacing-<group>-<size>` (for example `--spacing-control-md: calc(var(--spacing) * 10)`). See `token-conventions.md`, section 7. Two consequences:
   - The `--spacing-*` namespace feeds every sizing and spacing utility, so `p-control-md` and `gap-icon-sm` also compile. Use each token only for its stated purpose.
   - Numeric utilities (`h-10`) still compile, so rule 1 is enforced by convention and review, not by the build.
9. **Borders are inside the height.** Tailwind sets `box-sizing: border-box`, so a `border-thin` on a `size.control.*` element is part of its height and does not add to it. Do not add height or padding to compensate (`border-tokens.md`, rule 9).
10. **Do not invent tokens.** See `token-conventions.md`, section 2.

## 6. Modes and density

- Sizing has one semantic file and no modes (see `token-conventions.md`, section 6). Light and dark use identical values.
- No density mode (see `token-conventions.md`, section 6). `size.control.*` already offers three heights.
- No responsive token values. Sizing tokens do not change at breakpoints (see `layout-tokens.md`, rule 3).

## 7. Verification

Checked 2026-11-24 against the installed Tailwind v4.3.5.

- **Primitive values:** the scale is arithmetic from `--spacing: 0.25rem`. See `spacing-tokens.md`, section 7.
- **Semantic variables:** compiling theme variables `--spacing-control-md`, `--spacing-icon-md` and `--spacing-target-min` produced `h-control-md`, `size-icon-md` and `min-h-target-min` as expected.
- **Not verified:** the semantic token JSON, the generated CSS, target sizes in real components and any component use. None of these exist yet.

## 8. Known gaps

- **No generated files.** `tokens/semantic/sizing.json` does not exist, and no `tokens/dist` output or `src/styles` theme mapping is generated. See `token-conventions.md`, section 9.
- **Semantic values are proposed.** Names, steps and the count (8 tokens) have not been reviewed against real components.
- **Partial coverage.** Only controls, icons and target sizes are tokenized. Avatars, badges, thumbnails, checkboxes, switches and similar components have no token yet.
- **No line-height or text pairing.** The relationship between control heights and the typography tokens is not defined.
- **No lint enforcement.** Nothing yet blocks numeric utilities (`h-10`) or arbitrary values in components.
- **No Figma variables.** A `Sizing Semantic` collection needs to be created from section 4. It aliases the `Spacing Primitives` collection.
