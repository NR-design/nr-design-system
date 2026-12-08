# Typography tokens: context and usage rules

Goal: This document describes the typography token files and the rules for using them. It is written for both people and AI agents. **Read `token-conventions.md` first.** It is the typography counterpart to `color-tokens.md` and `spacing-tokens.md`. Sizes use Tailwind's default type scale. Breakpoints are in `layout-tokens.md`. Spacing around text is in `spacing-tokens.md`.

Status (2026-12-07): **target state.** Tailwind CSS v4.3.5 is the primitive tier for sizes, line heights, weights and tracking. Only the two font families are authored. The semantic tokens in section 4 are **proposed** and have not been generated: no semantic font file exists, `tokens/primitives/typography.json` is `{}`, and the Figma text styles are not bound to variables. Where code or Figma disagree with this document, this document is the target.

## 1. Files

| File | Tier | Contents |
| --- | --- | --- |
| Tailwind default theme (`tailwindcss/theme.css`) | Primitive | Sizes with paired line heights, weights, tracking. **Referenced, not recreated.** |
| `tokens/primitives/typography.json` | Primitive | Two authored tokens: `font-family.sans` and `font-family.display`. Nothing else |
| `tokens/semantic/typography.mobile.json` | Semantic | 12 roles × 5 properties = 60 tokens, mobile values |
| `tokens/semantic/typography.desktop.json` | Semantic | The same 60 paths, values from `md` (768px) up |

Typography has one set of primitives and two semantic mode files (section 6). Until a build tool exists, the `@theme` block in `src/styles/globals.css` is the source for the family values and `typography.json` mirrors it for Figma and native.

## 2. Format and structure

Read `token-conventions.md` first. It defines the format, naming and Tailwind integration. In short: DTCG 2025.10, dimensions are `{ "value": 16, "unit": "px" }`, `$type` is set once on the top-level group, every semantic token has a `$description`, and the path is the identifier with no tier or mode in it. Specific to typography:

- **Naming:** path example `type.heading.2.font-size`. Reference form `{type.heading.2.font-size}`. A role is a group of five property tokens: `font-family`, `font-size`, `font-weight`, `line-height`, `letter-spacing`. This is a choice, not a DTCG requirement, and it does not use the DTCG `typography` composite type. Figma binds variables per property, and line heights are stored as px values to match explicit native line heights. The composite would give one token per role (12 instead of 60) at the cost of that mapping.
- **`$type`:** `dimension` is set once on the `type` group and inherited. `font-family` and `font-weight` override it with `fontFamily` and `fontWeight`.
- **Primitive paths:** semantic tokens alias `{font-family.display}`, `{font-size.4xl}`, `{line-height.4xl}`, `{font-weight.medium}` and `{tracking.normal}`. `{line-height.4xl}` is the line height Tailwind pairs with the 4xl size (`--text-4xl--line-height`), not the `leading-*` scale.
- **CSS output:** roles are not theme variables. Each role is one `@utility` rule named `type-<role>` that applies the family, weight and size step with `@apply`, with the larger size behind `md:`. For example, `@utility type-heading-2 { @apply font-display font-normal text-2xl md:text-4xl; }`. `display` and `heading.1` also add `leading-tight` for mobile, and `eyebrow` adds `uppercase` and `tracking-widest`. Text transform has no token, so `uppercase` lives only in the utility. The families are theme variables, `--font-sans` and `--font-display` in the `--font-*` namespace, defined in `@theme` after `--font-*: initial;`.
- **Units:** tokens store px. The web build converts to rem (1rem = 16px). No Swift or Kotlin outputs are generated yet. Native values map 1:1 (px to pt on iOS, px to sp on Android), and some will need explicit native values.

## 3. Primitive tier

Raw values only. Components and agents must not use these directly. **Use Tailwind's defaults exactly as shipped. The only authored values are the two families.**

### Families (authored)

| Token | CSS variable | Value | Use |
| --- | --- | --- | --- |
| `font-family.sans` | `--font-sans` | `"Montserrat"`, then `ui-sans-serif, system-ui, sans-serif` and the emoji fonts | Replaces Tailwind's default `--font-sans`. UI and body text |
| `font-family.display` | `--font-display` | `"Abel"`, then `ui-sans-serif, system-ui, sans-serif` | New family. Display and headings |

Both come from Google Fonts. Load Montserrat at weights 400, 500 and 600 and Abel at 400 only, with `display=swap`. **Abel ships only in Regular (400)**, so Abel roles never use bold. The `--font-*` namespace is cleared first, so Tailwind's `font-serif` and `font-mono` utilities are unavailable. `code` and `pre` fall back to preflight's monospace stack.

### Sizes with line heights (Tailwind)

Written as size/line-height in px. Tailwind stores rem and a unitless line-height ratio: `--text-4xl: 2.25rem` and `--text-4xl--line-height: calc(2.5 / 2.25)`.

| Step | size/line-height (px) | Ratio | | Step | size/line-height (px) | Ratio |
| --- | --- | --- | --- | --- | --- | --- |
| `xs` | 12/16 | 1.333 | | `4xl` | 36/40 | 1.111 |
| `sm` | 14/20 | 1.429 | | `5xl` | 48/48 | 1 |
| `base` | 16/24 | 1.5 | | `6xl` | 60/60 | 1 |
| `lg` | 18/28 | 1.556 | | `7xl` | 72/72 | 1 |
| `xl` | 20/28 | 1.4 | | `8xl`, `9xl` | 96/96, 128/128 | 1 |
| `2xl` | 24/32 | 1.333 | | | | |
| `3xl` | 30/36 | 1.2 | | | | |

Steps `5xl` and up have line-height 1. Roles use `xs` to `6xl`. `7xl` to `9xl` are unused.

### Weights (Tailwind)

| Step | Value | Used |
| --- | --- | --- |
| `thin` / `extralight` / `light` | 100 / 200 / 300 | No |
| `normal` | 400 | **Yes** |
| `medium` | 500 | **Yes**, `eyebrow` only |
| `semibold`  | 600  | **Yes** |
| `bold` / `extrabold` / `black`                                            | 700 / 800 / 900                        | No   |

### Tracking (Tailwind)

| Step | Value | Used |
| --- | --- | --- |
| `tighter` / `tight` | -0.05em / -0.025em | No |
| `normal` | 0em | **Yes**, every role except `eyebrow` (explicit, so Figma has a variable to bind) |
| `wide` / `wider` | 0.025em / 0.05em | No |
| `widest` | 0.1em | **Yes**, `eyebrow` only |

Tailwind's `leading-*` scale (tight 1.25, snug 1.375, normal 1.5, relaxed 1.625, loose 2) is not a token set. Only `tight` (1.25) is used, by `display` and `heading.1` at `md` and up.

Source: `node_modules/tailwindcss/theme.css`, Tailwind v4.3.5. If Tailwind is upgraded, re-check this section.

## 4. Semantic tier

Role-based compositions of Tailwind steps. **Components and agents reference only these roles**, as `type-*` utilities. Tailwind has no semantic type layer, so this tier is authored for this system. **All names and values below are proposed** and can be adjusted before the files are generated.

### Roles

Each role is a family, a weight and a size step per breakpoint. Tracking is `normal` except on `eyebrow`. Line height is the step's paired default, except `display` and `heading.1` on mobile, which use `leading-tight` (1.25).

| Token | Utility | Family, weight | Mobile | `md` and up (768px) | Use |
| --- | --- | --- | --- | --- | --- |
| `type.display` | `type-display` | Abel 400 | `4xl` 36/40 | `6xl` 60/60 | Hero statement, one per page. May wrap on mobile. |
| `type.heading.1` | `type-heading-1` | Abel 400 | `3xl` 30/36 | `5xl` 48/48 | Page title (`h1`), one per page. May wrap on mobile. |
| `type.heading.2` | `type-heading-2` | Abel 400 | `2xl` 24/32 | `4xl` 36/40 | Section heading (`h2`). |
| `type.heading.3` | `type-heading-3` | Abel 400 | `xl` 20/28 | `3xl` 30/36 | Subsection heading (`h3`). |
| `type.heading.4` | `type-heading-4` | Abel 400 | `lg` 18/28 | `2xl` 24/32 | Minor heading (`h4`). |
| `type.title` | `type-title` | Montserrat 600 | `xl` 20/28 | `xl` 20/28 | Titles of cards, dialogs, list items and other UI containers. |
| `type.body.lg` | `type-body-lg` | Montserrat 400 | `lg` 18/28 | `lg` 18/28 | Intro paragraph under a page title. |
| `type.body.default` | `type-body` | Montserrat 400 | `base` 16/24 | `base` 16/24 | Default running text. |
| `type.body.sm` | `type-body-sm` | Montserrat 400 | `sm` 14/20 | `sm` 14/20 | Secondary text, descriptions inside compact UI. |
| `type.label` | `type-label` | Montserrat 600 | `sm` 14/20 | `sm` 14/20 | Form labels, buttons, tabs, navigation links. |
| `type.caption` | `type-caption` | Montserrat 600 | `xs` 12/16 | `xs` 12/16 | Captions, metadata, timestamps, helper and error text. |
| `type.eyebrow` | `type-eyebrow` | Montserrat 500, uppercase, `tracking-widest` | `xs` 12/16 | `xs` 12/16 | Small section tag above a heading. |

**Responsive rule:** `display` and `heading.1` to `heading.4` are two Tailwind steps smaller on mobile. Every other role is identical at all sizes. Mobile is the unprefixed default and `md:` switches to the larger step. `display` and `heading.1` may wrap on mobile, so they use `leading-tight` (1.25) there: 36/45 and 30/38. On desktop they are single-line and keep the paired line height of 1. `heading.2` to `heading.4` keep the paired line height on both sizes, since `leading-tight` would barely change them.

`type.body.default` is the only role whose utility drops its last segment (`type-body`, not `type-body-default`).

### Overlaps

Intentional, but the first place to merge if the set feels large:

- `title`, `heading.3` on mobile and `body.lg` are all near 18–20px and differ by family and weight.
- `label` and `body.sm` share `sm` and differ only by weight.
- `heading.4` on desktop (24/32) sits close to `title` (20/28). It is kept for `h4`.
- `eyebrow` and `caption` share `xs` and differ by weight, tracking and case.

## 5. Usage rules

1. **Semantic tokens only.** Never use a primitive step (`text-2xl`, `font-medium`, `tracking-wide`, `leading-tight`), an arbitrary value (`text-[17px]`) or a raw px or rem value in a component. Use a `type-*` utility.
2. **One role per text element.** Do not combine two `type-*` utilities. Do not override a role's size, weight or family with other utilities. If a role does not fit, propose a new one.
3. **Choose by purpose.** Pick the role from the Use column, not by how big the text should look. Heading levels follow document structure: `h1` to `h4` in order, one `h1` per page. Choose the tag for the outline, then use the role for that level. Never choose a tag for its size.
4. **Display and heading use Abel; everything else uses Montserrat.** Do not set a family on a component. The role carries it.
5. **Weights are 400 and 600, plus 500 for `eyebrow` only.** Abel is 400 only. Never add `font-bold`, `font-semibold` or `<strong>` styling to an Abel role. Emphasis inside text needs a new role, not a raw weight.
6. **Responsive comes from the role.** Components do not add `md:` to a text size. The role already steps up at `md`. Only `display` and `heading` change size, and only `display` and `heading.1` change leading.
7. **Spacing is separate.** Space around text uses spacing tokens (`spacing-tokens.md`). Do not use `leading-*` or `tracking-*` to space blocks.
8. **Tailwind.** Do not redefine the default size, weight or tracking scales. Clear `--font-*`, define the two families in `@theme` and each role as an `@utility` using `@apply` (section 2). See `token-conventions.md`, section 7. Raw utilities (`text-lg`) still compile, so rule 1 is enforced by convention and review, not by the build.
9. **Do not invent tokens.** See `token-conventions.md`, section 2.

## 6. Modes and density

- Typography has **two semantic mode files, `mobile` and `desktop`**, carried by the file name (`typography.mobile.json`, `typography.desktop.json`). Both expose identical paths and differ only in the size and line-height of `display` and `heading.1` to `heading.4`.
- In Figma these become one `Typography Semantic` collection with **Mobile** and **Desktop** modes, and one `Typography Primitives` collection with no modes.
- The modes describe the two sizes a role takes. On web they are not switched at runtime: the `md:` variant in each `@utility` does that, and components never branch on mode. Native and Figma read the mode files.
- **This extends `token-conventions.md` section 6**, which says responsive values are not tokens and names light and dark as the mode example. That section now carries the typography exception.
- **Check after every change:** both mode files expose identical paths, and each role's step in the mode files equals the step in its `@utility` (mobile unprefixed, desktop after `md:`), and the mobile line heights of `display` (45px) and `heading.1` (38px) match `leading-tight`.
- No density mode.

## 7. Verification

Checked 2026-12-07 against Tailwind v4.3.5. The repo has no `node_modules`, so v4.3.5 (the version in `package.json`) and `@tailwindcss/cli` 4.3.5 were installed in a scratch directory outside the repo.

- **Primitive values:** the sizes, paired line heights, weights, tracking and `leading-*` values in section 3 match `theme.css` exactly. `5xl` to `9xl` have `--text-*--line-height: 1`. `--breakpoint-md` is `48rem` (768px).
- **Font namespace reset:** `--font-*: initial` followed by `--font-sans` and `--font-display` compiles. `font-serif` and `font-mono` emit nothing. `code, kbd, samp, pre` keep preflight's monospace fallback.
- **Utilities compiled:** `@theme` with the two families and `@utility` rules using `@apply font-display font-normal text-4xl md:text-6xl` compile to `font-family: var(--font-display)`, `font-size: var(--text-4xl)` with `line-height: var(--tw-leading, var(--text-4xl--line-height))`, and a `@media (width >= 48rem)` block with `--text-6xl`. Unprefixed `leading-tight` sets `--tw-leading: var(--leading-tight)` on the element, and the `md:text-6xl` rule reads `var(--tw-leading, ...)`, so without a reset desktop keeps 1.25. Adding `md:leading-none` in the same rule emits `--tw-leading: 1; line-height: 1` in a later `md` block, which gives line-height 1 on desktop.
- **`--text-*: initial`:** with `@utility` roles using `@apply text-4xl`, compilation fails with `Cannot apply unknown utility class text-4xl`.
- **Not verified:** the semantic and primitive JSON, any generated CSS or constants, loading of Montserrat and Abel from Google Fonts, how Abel and Montserrat render at these sizes and line heights, the DTCG 2025.10 `typography` composite definition (including the type of `lineHeight`), the mobile line heights on real text, and the native values on a device. None of these exist yet.

## 8. Known gaps

- **No generated files.** `tokens/semantic/typography.mobile.json`, `typography.desktop.json` and the `typography.json` primitive file do not exist, and no `tokens/dist` output is generated. The `@theme` and `@utility` rules are not in `src/styles/globals.css` yet. See `token-conventions.md`, section 9.
- **Semantic values are proposed.** 12 roles, 60 tokens per mode file, and all names and steps are unreviewed against real components.
- **`leading-tight` is a ratio, the tokens are px.** The mobile line heights of `display` (45px) and `heading.1` (38px, rounded from 37.5) are authored as computed values, not aliases. Check them against `leading-tight` after any size change. `display` should be checked visually with Abel's descenders.
- **Roles are not DTCG composites.** Roles are property groups, not DTCG `typography` composites, so tools expecting the composite do not read them as one text style.
- **No Figma variables.** `Typography Primitives` and `Typography Semantic` collections need to be created from sections 3 and 4, and 12 text styles created and bound to them.
- **Native not defined.** No Swift or Kotlin output exists. Abel is Regular only, so native must not request bold or it will be synthesized. Fonts are bundled with the app, not fetched.
- **`--text-*` is not cleared.** `--text-*: initial;` would break `@apply text-4xl` in the roles (verified) and force the Tailwind scale to be recreated here, which `token-conventions.md` section 3 forbids. Raw sizes such as `text-sm` therefore still compile in components, and rule 1 stays a convention and review rule.
- **Two sources for the families.** `@theme` is the source and `typography.json` mirrors it until a build generates the theme from the tokens.
- **Fonts are not self-hosted.** The Google Fonts dependency adds a third-party request and a flash of fallback text. Self-hosting is a later decision.
