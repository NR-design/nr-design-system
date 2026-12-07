# Typography tokens: context and usage rules

Goal: This document describes the typography token files and the rules for using them. It is written for both people and AI agents. **Read `token-conventions.md` first.** It is the typography counterpart to `color-tokens.md` and `spacing-tokens.md` and follows the same tier model (primitive → semantic). Sizes use Tailwind's default type scale. Breakpoints are in `layout-tokens.md`. Spacing around text is in `spacing-tokens.md`.

Status (2026-12-07): **proposed.** Tailwind CSS v4.3.5 is the primitive tier for sizes, line heights, weights and tracking. Only the two font families are authored. The semantic tokens in section 4 are **proposed** and have not been generated: no semantic font file exists, `tokens/primitives/typography.json` is `{}`, and the Figma text styles are not bound to variables. Where code or Figma disagree with this document, this document is the target.

Figma source: *Nick's Design System*, node `590:2193` (15 text styles, none bound to variables). Those styles are the input to this document only. Their names, structure and values are not kept (see section 4, "Figma styles to Tailwind steps").

## 1. Files

| File | Tier | Contents |
| --- | --- | --- |
| Tailwind default theme (`tailwindcss/theme.css`) | Primitive | Sizes with paired line heights, weights, tracking. **Referenced, not recreated.** |
| `tokens/primitives/typography.json` | Primitive | Two authored tokens: `font-family.sans` and `font-family.display`. Nothing else |
| `tokens/semantic/typography.mobile.json` | Semantic | 11 roles × 5 properties = 55 tokens, mobile values |
| `tokens/semantic/typography.desktop.json` | Semantic | The same 55 paths, values from `md` (768px) up |
| `src/styles/globals.css` | Build | `@theme` for the two families and one `@utility` per role (section 4) |

Typography has one set of primitives and two semantic mode files (section 6).

## 2. Format and structure

Read `token-conventions.md` first. It defines the format, naming and Tailwind integration. In short: DTCG 2025.10, dimensions are `{ "value": 16, "unit": "px" }`, `$type` is set once on the top-level group, every semantic token has a `$description`, and the path is the identifier with no tier or mode in it. Specific to typography:

- **Naming:** path example `type.heading.2.font-size`. Reference form `{type.heading.2.font-size}`. A role is a group of five property tokens: `font-family`, `font-size`, `font-weight`, `line-height`, `letter-spacing`. This is not the DTCG `typography` composite type, for two reasons: Figma binds variables per property, and a line height here is a px dimension, not a unitless ratio.
- **Primitive paths:** semantic tokens alias `{font-family.display}`, `{font-size.4xl}`, `{line-height.4xl}`, `{font-weight.medium}` and `{tracking.normal}`. `{line-height.4xl}` is the line height Tailwind pairs with the 4xl size (`--text-4xl--line-height`), not the `leading-*` scale.
- **CSS output:** roles are not theme variables. Each role is one `@utility` rule named `type-<role>` (section 4). Primitive families become `--font-sans` and `--font-display` in the `--font-*` namespace.
- **Units:** tokens store px. The web build converts to rem (1rem = 16px). Native uses the same numbers (section 4, "Native mapping").

## 3. Primitive tier

Raw values only. Components and agents must not use these directly. **Use Tailwind's defaults exactly as shipped. The only authored values are the two families.**

### Families (authored)

| Token | CSS variable | Value | Use |
| --- | --- | --- | --- |
| `font-family.sans` | `--font-sans` | `"Montserrat"`, then Tailwind's default sans fallbacks | Replaces Tailwind's default `--font-sans`. UI and body text |
| `font-family.display` | `--font-display` | `"Abel"`, then `ui-sans-serif, system-ui, sans-serif` | New family. Display and headings |

Both come from Google Fonts. Load Montserrat at weights 400 and 500 and Abel at 400 only, with `display=swap`. **Abel ships only in Regular (400)**, so Abel roles never use bold. Tailwind's default `--font-serif` and `--font-mono` are left as shipped.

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
| `medium` | 500 | **Yes** |
| `semibold` / `bold` / `extrabold` / `black` | 600 / 700 / 800 / 900 | No |

### Tracking (Tailwind)

| Step | Value | Used |
| --- | --- | --- |
| `tighter` / `tight` | -0.05em / -0.025em | No |
| `normal` | 0em | **Yes**, every role (explicit, so Figma has a variable to bind) |
| `wide` / `wider` / `widest` | 0.025em / 0.05em / 0.1em | No (see proposals) |

Tailwind's `leading-*` scale (tight 1.25, snug 1.375, normal 1.5, relaxed 1.625, loose 2) is not a token set. It is only used if a proposal below is accepted.

Source: `node_modules/tailwindcss/theme.css`, Tailwind v4.3.5. If Tailwind is upgraded, re-check this section.

## 4. Semantic tier

Role-based compositions of Tailwind steps. **Components and agents reference only these roles**, as `type-*` utilities. Tailwind has no semantic type layer, so this tier is authored for this system. **All names and values below are proposed** and can be adjusted before the files are generated.

### Roles

Each role is a family, a weight and a size step per breakpoint. Tracking is `normal` on every role. Line height is the step's paired default.

| Role | Utility | Family | Weight | Mobile | `md` and up (768px) |
| --- | --- | --- | --- | --- | --- |
| `type.display` | `type-display` | Abel | 400 | `4xl` 36/40 | `6xl` 60/60 |
| `type.heading.1` | `type-heading-1` | Abel | 400 | `3xl` 30/36 | `5xl` 48/48 |
| `type.heading.2` | `type-heading-2` | Abel | 400 | `2xl` 24/32 | `4xl` 36/40 |
| `type.heading.3` | `type-heading-3` | Abel | 400 | `xl` 20/28 | `3xl` 30/36 |
| `type.heading.4` | `type-heading-4` | Abel | 400 | `lg` 18/28 | `2xl` 24/32 |
| `type.title` | `type-title` | Montserrat | 500 | `xl` 20/28 | `xl` 20/28 |
| `type.body.lg` | `type-body-lg` | Montserrat | 400 | `lg` 18/28 | `lg` 18/28 |
| `type.body.default` | `type-body` | Montserrat | 400 | `base` 16/24 | `base` 16/24 |
| `type.body.sm` | `type-body-sm` | Montserrat | 400 | `sm` 14/20 | `sm` 14/20 |
| `type.label` | `type-label` | Montserrat | 500 | `sm` 14/20 | `sm` 14/20 |
| `type.caption` | `type-caption` | Montserrat | 500 | `xs` 12/16 | `xs` 12/16 |

**Responsive rule:** `display` and `heading/1` to `heading/4` are two Tailwind steps smaller on mobile. Every other role is identical at all sizes. Mobile is the unprefixed default and `md:` switches to the larger step.

`type.body.default` is the only role whose utility drops its last segment (`type-body`, not `type-body-default`).

### Use

| Role | Use |
| --- | --- |
| `display` | Hero statement, one per page. |
| `heading/1` to `heading/4` | Page title and section headings, matching `h1` to `h4`. Choose by hierarchy, not by size wanted. |
| `title` | Titles of cards, dialogs, list items and other UI containers. |
| `body/lg` | Intro paragraph under a page title. |
| `body` | Default running text. |
| `body/sm` | Secondary text, descriptions inside compact UI. |
| `label` | Form labels, buttons, tabs, navigation links. |
| `caption` | Captions, metadata, timestamps, helper and error text. |

### DTCG form

`tokens/semantic/typography.mobile.json` (excerpt). `typography.desktop.json` has the same paths and differs only in the size and line-height aliases of `display` and `heading`.

```json
{
  "type": {
    "$type": "dimension",
    "heading": {
      "2": {
        "font-family": {
          "$type": "fontFamily",
          "$value": "{font-family.display}",
          "$description": "Section heading (h2). Abel has one weight, so never bold."
        },
        "font-size": {
          "$value": "{font-size.2xl}",
          "$description": "Mobile: 2xl (24px). Desktop file: 4xl (36px)."
        },
        "font-weight": {
          "$type": "fontWeight",
          "$value": "{font-weight.normal}",
          "$description": "Abel ships only in Regular."
        },
        "line-height": {
          "$value": "{line-height.2xl}",
          "$description": "Paired with font-size. Mobile: 32px. Desktop file: 40px."
        },
        "letter-spacing": {
          "$value": "{tracking.normal}",
          "$description": "No tracking."
        }
      }
    }
  }
}
```

In `typography.desktop.json` the same two tokens read `"{font-size.4xl}"` and `"{line-height.4xl}"`. The primitive tokens they alias (`{font-size.2xl}` and so on) are Tailwind values with no file, as in `spacing-tokens.md`. Each `$description` in the real file states the role's purpose and both mode values.

### Figma styles to Tailwind steps

For reference only. Nearest Tailwind step to each current Figma style. The roles above are not derived from this table.

| Figma style | Figma | Nearest step | Difference |
| --- | --- | --- | --- |
| display/lg | Abel 57/64 | `6xl` 60/60 | +3 size, -4 line |
| display/md | Abel 45/52 | `5xl` 48/48 | +3, -4 |
| display/sm | Abel 36/44 | `4xl` 36/40 | 0, -4 |
| headline/lg | Abel 32/40 | `3xl` 30/36 | -2, -4 |
| headline/md | Abel 28/36 | `3xl` 30/36 | +2, 0 |
| headline/sm | Abel 24/32 | `2xl` 24/32 | exact |
| title/lg | Montserrat 400 22/28 | `xl` 20/28 | -2, 0 |
| title/md | Montserrat 500 16/24 | `base` 16/24 | exact |
| title/sm | Montserrat 500 14/20 | `sm` 14/20 | exact |
| label/lg, md, sm | Montserrat 500 14/20, 12/16, 11/16 | `sm`, `xs`, `xs` | exact, exact, +1 |
| body/Large, Medium, Small | Montserrat 400 16/24, 14/20, 12/16 | `base`, `sm`, `xs` | exact |

Things that change from Figma:

- **Tracking 1% is dropped.** Tailwind has no 0.01em step. The nearest are `normal` (0) and `wide` (0.025em). Roles use `normal`.
- **Body steps up.** The old body/Large (16/24) is now `body`. The new `body/lg` is `lg` 18/28, which has no Figma equivalent. Old Medium becomes `body/sm`. Old Small becomes `caption`, which is weight 500.
- **Display and `heading/1` get tighter on desktop**, because `5xl` and `6xl` have line-height 1 against 52–64 in Figma.

### Implementation: Tailwind v4

Add to `src/styles/globals.css`. The `@theme` block holds the families only. Sizes, weights and tracking come from the default theme.

```css
@theme {
  --font-sans: "Montserrat", ui-sans-serif, system-ui, sans-serif,
    "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji";
  --font-display: "Abel", ui-sans-serif, system-ui, sans-serif;
}

/* Mobile is the default. md (768px) switches to the larger step. */
@utility type-display {
  @apply font-display font-normal text-4xl md:text-6xl;
}
@utility type-heading-1 {
  @apply font-display font-normal text-3xl md:text-5xl;
}
@utility type-heading-2 {
  @apply font-display font-normal text-2xl md:text-4xl;
}
@utility type-heading-3 {
  @apply font-display font-normal text-xl md:text-3xl;
}
@utility type-heading-4 {
  @apply font-display font-normal text-lg md:text-2xl;
}

/* Same at every size. */
@utility type-title {
  @apply font-sans font-medium text-xl;
}
@utility type-body-lg {
  @apply font-sans font-normal text-lg;
}
@utility type-body {
  @apply font-sans font-normal text-base;
}
@utility type-body-sm {
  @apply font-sans font-normal text-sm;
}
@utility type-label {
  @apply font-sans font-medium text-sm;
}
@utility type-caption {
  @apply font-sans font-medium text-xs;
}
```

- `text-*` sets both font size and its paired line height, so no `leading-*` is needed. Tracking is Tailwind's default (0), so no `tracking-*` is applied.
- A `leading-*` utility inside the same `@utility` wins over the paired line height whatever the order, because `text-*` reads `var(--tw-leading, <paired>)`.
- Components use `type-*` utilities only. `text-2xl`, `font-medium` and the like still compile (section 5, rule 8).
- The `@utility` rules and the mode files must name the same steps. Section 7 lists the check.

**Optional: remove unused default sizes.** Two ways, with different trade-offs.

1. **`--text-*: initial;` (not recommended).** It clears every size, so `@apply text-4xl` inside the `@utility` rules fails to compile (`Cannot apply unknown utility class text-4xl`). To use it you must redeclare `xs` to `6xl` with values and line heights. That recreates the Tailwind scale in this repo, which `token-conventions.md` section 3 forbids, and any drift from Tailwind's values goes unnoticed. The gain is that `text-sm` and the other raw sizes stop compiling in components, so rule 1 is enforced by the build. That gain is lost to the maintenance cost.
2. **Reset only the unused steps (recommended if wanted).** Remove `7xl`, `8xl` and `9xl` and their line heights one by one:

   ```css
   @theme {
     --text-7xl: initial;
     --text-7xl--line-height: initial;
     --text-8xl: initial;
     --text-8xl--line-height: initial;
     --text-9xl: initial;
     --text-9xl--line-height: initial;
   }
   ```

   The steps in use keep Tailwind's values and the roles compile. The trade-off is that the CSS is only marginally smaller, and a future role needing a larger step must remove its reset line first.

Neither option stops `text-sm` from compiling inside components. That stays a convention and review rule until a lint exists (section 8).

### Native mapping

- **Units.** Token px values map 1:1: 1px = 1pt on iOS and 1px = 1sp on Android. Convert only on web (rem). Use sp and Dynamic Type or font scaling on native so text scales with user settings.
- **Modes.** Native phone builds use the Mobile file. The Desktop file is for iPad, Mac and web. Native has no `md:` variant.
- **Line height must be explicit.** The ratio in Tailwind is a web convenience. Native takes the px value from `line-height`. This matters most for `5xl` and `6xl`, whose ratio is 1: the line height is the same as the font size (48/48 and 60/60), and it must be set explicitly because native default line heights are larger than that. The same applies if a proposal below changes a line height.
- **Weights.** 400 maps to Regular and 500 to Medium (`FontWeight.Medium` on Android, `.medium` on iOS). Abel is Regular only: do not request bold, because native will synthesize it.
- **Fonts.** Bundle Montserrat (400, 500) and Abel (400) with the app. There is no Google Fonts fetch on native.

### Proposals

**These are proposals, not decisions.** None are in the tables or code above.

1. **Leading on `display` and `heading/1` only: add `md:leading-tight` to `heading/1`, leave `display` alone.**
   - Only the desktop steps `5xl` (`heading/1`) and `6xl` (`display`) have line-height 1. `heading/2` and `heading/3` never reach a size with line-height 1: `4xl` is 1.11 and `3xl` is 1.2.
   - `leading-tight` is 1.25, so on `heading/2` and `heading/3` it would loosen the default, not fix it. Do not add it there.
   - On `heading/1` desktop it gives 48/60, near Figma's headline ratio of 1.25. On `display` it gives 60/75, much looser than Figma's 57/64 (1.12). Tailwind has nothing between 1 and 1.25.
   - Suggest: add it to `heading/1` (`md:leading-tight`) because headings often wrap. Leave `display` at line-height 1 (short, one or two lines) and check it visually, with Abel's descenders in particular. If `display` wraps in practice, add the same.
   - If accepted, `typography.desktop.json` needs a `line-height` of 60px for `heading/1` and the native line height follows.
2. **Caption tracking: keep `tracking-normal`.** Montserrat is already wide-set, so `tracking-wide` (0.025em, 0.3px at 12px) adds little at caption size. Reconsider only for an all-caps variant (see 3).
3. **Possible additions and removals for a portfolio site.**
   - **Add `eyebrow` (optional).** A small uppercase section tag above a heading is common on portfolio pages. Montserrat 500, `xs`, `tracking-widest`, uppercase. This is the one place wide tracking pays off. Add it only if the designs use it.
   - **Consider dropping `heading/4`.** Portfolio pages rarely go four heading levels deep, and on desktop it (24/32) sits close to `title` (20/28). Keep it if the components need `h4`.
   - **Overlap to be aware of, not remove.** `title`, `heading/3` on mobile and `body/lg` are all near 18–20px and differ by family and weight. `label` and `body/sm` share `sm` and differ only by weight. These are intentional pairs, but they are the first place to merge if the set feels large.
   - **Not needed:** a mono or code role (no code on a portfolio page, and `font-mono` is available if that changes), and a separate `link` role (link style is color and underline, not size).

## 5. Usage rules

1. **Semantic roles only.** Never use a primitive step (`text-2xl`, `font-medium`, `tracking-wide`, `leading-tight`), an arbitrary value (`text-[17px]`) or a raw px or rem value in a component. Use a `type-*` utility.
2. **One role per text element.** Do not combine two `type-*` utilities. Do not override a role's size, weight or family with other utilities. If a role does not fit, propose a new one.
3. **Choose by purpose.** Pick the role from the Use table, not by how big the text should look. Heading levels follow document structure: `h1` to `h4` in order, one `h1` per page, and style never decides the tag. Style a lower-level heading with its role, not the level that looks right.
4. **Display and heading use Abel; everything else uses Montserrat.** Do not set a family on a component. The role carries it.
5. **Weights are 400 and 500 only.** Abel is 400 only. Never add `font-bold`, `font-semibold` or `<strong>` styling to an Abel role. Emphasis inside text needs a new role, not a raw weight.
6. **Responsive comes from the role.** Components do not add `md:` to a text size. The role already steps up at `md`. Only `display` and `heading` change size.
7. **Spacing is separate.** Space around text uses spacing tokens (`spacing-tokens.md`). Do not use `leading-*` or `tracking-*` to space blocks.
8. **Tailwind.** Do not redefine the default size, weight or tracking scales. Define the two families in `@theme` and each role as an `@utility` using `@apply` (section 4). See `token-conventions.md`, section 7. Raw utilities (`text-lg`) still compile, so rule 1 is enforced by convention and review, not by the build.
9. **Do not invent tokens.** See `token-conventions.md`, section 2.

## 6. Modes and density

- Typography has **two semantic mode files, `mobile` and `desktop`**, carried by the file name (`typography.mobile.json`, `typography.desktop.json`). Both expose identical paths and differ only in the size and line-height of `display` and `heading/1` to `heading/4`.
- In Figma these become one `Typography Semantic` collection with **Mobile** and **Desktop** modes, and one `Typography Primitives` collection with no modes.
- The modes describe the two sizes a role takes. On web they are not switched at runtime: the `md:` variant in each `@utility` does that, and components never branch on mode. Native and Figma read the mode files.
- **This departs from `token-conventions.md` section 6**, which says responsive values are not tokens and lists light and dark as the example. Section 6 there must be updated before this document is accepted (section 8).
- No density mode.

## 7. Verification

Checked 2026-12-07 against Tailwind v4.3.5. The repo has no `node_modules`, so v4.3.5 (the version in `package.json`) and `@tailwindcss/cli` 4.3.5 were installed in a scratch directory outside the repo.

- **Primitive values:** the sizes, paired line heights, weights, tracking and `leading-*` values in section 3 match `theme.css` exactly. `5xl` to `9xl` have `--text-*--line-height: 1`. `--breakpoint-md` is `48rem` (768px).
- **Prompt versus defaults:** nothing in the brief conflicted with the defaults. Tailwind also defines `8xl` and `9xl` (unused here). The default `--font-sans` is a system stack with emoji fallbacks, which the new `--font-sans` keeps as its tail.
- **Utilities compiled:** `@theme` with the two families and `@utility` rules using `@apply font-display font-normal text-4xl md:text-6xl` compile to `font-family: var(--font-display)`, `font-size: var(--text-4xl)` with `line-height: var(--tw-leading, var(--text-4xl--line-height))`, and a `@media (width >= 48rem)` block with `--text-6xl`. `@apply md:leading-tight` in the same rule emits `line-height: var(--leading-tight)` in the `md` block and wins over the paired line height.
- **`--text-*: initial`:** with the families and roles above, compilation fails with `Cannot apply unknown utility class text-4xl`.
- **Partial reset:** resetting `--text-7xl`, `--text-8xl`, `--text-9xl` and their line heights compiles, removes them from the output, and keeps `5xl` and `6xl`.
- **Check on generation:** every path exists in both mode files, and each role's step in the mode files equals the step in its `@utility` (mobile unprefixed, desktop after `md:`).
- **Not verified:** the semantic and primitive JSON, any generated CSS or constants, loading of Montserrat and Abel from Google Fonts, how Abel and Montserrat render at these sizes and line heights, the line-height proposal on real text, and the native mapping on a device. None of these exist yet. The Figma values are taken from the brief and were not re-read from the file.

## 8. Known gaps

- **No generated files.** `tokens/semantic/typography.mobile.json`, `typography.desktop.json` and the `typography.json` primitive file do not exist, and no `tokens/dist` output is generated. The `@theme` and `@utility` rules are not in `src/styles/globals.css` yet. See `token-conventions.md`, section 9.
- **Semantic values are proposed.** 11 roles, 55 tokens per mode file, and all names and steps are unreviewed against real components.
- **Conventions need updating.** `token-conventions.md` must change before this doc is accepted: the Typography row (planned, Authored) must become this doc's status, with Tailwind-referenced primitives and two authored families; the unconfirmed `type.size.body` / `--text-body` and `type.family.sans` rows no longer apply (roles are `@utility` rules, not theme variables); and section 6 must allow a `mobile` / `desktop` mode pair. `CLAUDE.md` should list `typography-tokens.md` among the token docs.
- **Line-height ratio lives only in the Tailwind pair.** `5xl` and `6xl` render at line-height 1 unless the leading proposal is accepted. Native needs explicit values.
- **`$description` and DTCG typography type.** Roles are property groups, not DTCG `typography` composites, so tools expecting the composite do not read them as one text style.
- **Tracking 1% from Figma is dropped.** Tailwind has no matching step.
- **Raw utilities still compile.** Nothing blocks `text-lg`, `font-bold` or arbitrary values in components, and no lint exists.
- **No Figma variables.** `Typography Primitives` and `Typography Semantic` collections need to be created from sections 3 and 4, and the 15 current text styles replaced with 11 styles bound to them.
- **Fonts are not self-hosted.** The Google Fonts dependency adds a third-party request and a flash of fallback text. Self-hosting is a later decision.
