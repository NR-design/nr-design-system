# Token conventions: shared format, naming and doc template

Goal: This document holds the rules every token doc shares: tiers, primitive sources, format, naming, modes, Tailwind integration and the doc template. It is written for both people and AI agents. Read it before any `*-tokens.md`. Category docs repeat only the rules they rely on and add what is specific to their category. Where a category doc and this document disagree, fix the category doc.

Status (2026-12-29): **written.** Conventions only; no token values live here.

## 1. Token docs

Status values: **written** = values are decided and the doc is the target (token files may lag). **proposed** = the doc exists, but names and values are proposed and unreviewed. **planned** = no doc yet.

| Category | Doc | Status | Primitive source |
| --- | --- | --- | --- |
| Color | `color-tokens.md` | written | Authored |
| Typography | `typography-tokens.md` | proposed | Tailwind scale; two authored font families |
| Layout | `layout-tokens.md` | proposed | Tailwind |
| Sizing | `sizing-tokens.md` | proposed | Tailwind |
| Spacing | `spacing-tokens.md` | proposed | Tailwind |
| Radius | `radius-tokens.md` | proposed | Tailwind |
| Border | `border-tokens.md` | proposed | Tailwind |
| Elevation | `elevation-tokens.md` | proposed | Tailwind |
| Motion | `motion-tokens.md` | planned | Tailwind |
| Opacity | `opacity-tokens.md` | planned | Tailwind |

Update this table when a doc is added or its status changes.

## 2. Tiers and flow

`tokens/primitives` → `tokens/semantic` → `tokens/dist`

| Tier | Holds | Who uses it |
| --- | --- | --- |
| Primitive | Raw values, no meaning (`color.green.600`, `spacing.4`) | Semantic tokens only |
| Semantic | Purpose-named aliases to primitives (`color.action.primary.default`, `space.inset.md`) | Components and agents |
| Dist | Generated CSS variables and TS constants. Never hand-edit | The build |

- Components use semantic tokens only. Never use a primitive, a raw value, an arbitrary Tailwind value (`p-[13px]`) or a default-scale utility (`p-4`).
- **Do not invent tokens.** If no semantic token fits, say so and propose a new one. Do not use a nearby token or a primitive instead. Category docs do not restate this.
- A semantic token aliases a primitive. It holds a literal value only where DTCG aliases cannot express it (for example color with alpha). Its `$description` then names the source.

## 3. Primitive sources

| Source | Categories | Rule |
| --- | --- | --- |
| Authored | Color; typography font families only | Values are written in `tokens/primitives/<category>.json` |
| Referenced from Tailwind | Spacing, sizing, layout, radius, typography (sizes, line heights, weights, tracking), border, elevation, motion, opacity | **Reference Tailwind's default theme; do not recreate it.** Only semantic tokens are authored |

- A referenced category has no primitive file. Semantic tokens alias the Tailwind default theme directly.
- Use Tailwind's defaults exactly as shipped. Do not redefine or extend them.
- Sizing uses the spacing scale. Layout uses Tailwind breakpoints and container widths.
- The Tailwind version is stated in each category doc's Primitive section. Re-check those sections when Tailwind is upgraded.

## 4. Format

- **Standard:** W3C Design Tokens Community Group (DTCG) 2025.10.
- **Value shapes:** dimension `{ "value": 16, "unit": "px" }`. Color `{ "colorSpace": "srgb", "components": [r, g, b], "hex": "#rrggbb" }`, with optional `alpha`.
- **Aliases:** reference form is `{path}`, for example `{color.green.600}`.
- **`$type`:** set once on the top-level group of a file and inherited. Set it on a child only where it differs.
- **`$description`:** required on every semantic token. State its purpose and where it is used. For color, also state the required pairing. Where misuse is likely, end with "Do not use …" and name the token to use instead, if there is one. Optional on primitives.
- **`$extensions`:** Figma metadata sits under the `com.figma` key, in the shape Figma's own export uses (`variableId`, `scopes`). They are added once the Figma variables exist. A token with modes repeats the same `variableId` in each mode file (e.g., colors). Tools that don't recognize the key ignore it.
- **Pairing lists:** `tokens/pairings/<category>.json` lists which foreground tokens (text, icons, borders, chart marks) are valid on which backgrounds. Fills placed on other surfaces are not covered. It is plain JSON, not DTCG, so token tools must not load it as tokens. Only color has one.
  - `pairs`: each entry has a `foreground`, a `use` (`text` or `non-text`), a `minRatio` (WCAG contrast) and its `backgrounds`. Optional `hoverBackgrounds` are the surfaces where the pair also holds under the `color.surface.interactive.hover` overlay.
  - `exempt`: foregrounds with no contrast requirement, and the `reason` (`disabled` or `decorative`).
  - Tokens are full paths. A pair is listed only if it passes in every mode. Recheck the list whenever a value changes.
- **Figma variable names are not stored.** They are derived: the path below the root group, with `/` as separator (`color.surface.default` is `surface/default`). Color primitive family names are title-cased in Figma (`Green/600`, `Gray/Base`), as already used in the library.
- **Figma collections:** one per category and tier, named `<Category> Primitives` and `<Category> Semantic` (for example `Color Semantic`). Modes are set only on a semantic collection whose category has modes. A collection without modes has one, named `Value`. Primitive variables have empty scopes, so Figma’s pickers show only semantic variables. **Shadows are the exception:** Figma variables cannot hold them, so elevation is a set of Effect styles named by path (`elevation/raised`), not a variable collection.

## 5. Naming

- **The path is the identifier.** There is no separate name field. Path example: `color.action.primary.default`.
- **The root group is part of the path.** Tables in a category doc may drop the root group (`surface.default` for `color.surface.default`); the full path is the identifier.
- **No tier or mode in paths.** Tier is carried by the folder, mode by the file name (section 6).
- **Lowercase segments.** Multi-word names use a hyphen (`brand-subtle`).
- **The hyphen rule.** DTCG names cannot contain `.`. A Tailwind key with a dot uses a hyphen in the path: `spacing.0-5` is Tailwind `0.5`. `spacing.px` stays `px`.
- **Path to CSS variable.** The CSS variable is the Tailwind theme namespace plus the rest of the path, joined with `-`. The root group sets the namespace as the table shows; it is not derived. Avoid paths that flatten to the same variable (`a.b-c` and `a-b.c`). Because the root group sets the namespace, one category can have several root groups (border has `border-width` and `focus`), and a root group may map to a variable namespace outside Tailwind's own (border widths use `--border-*`).

| Tier | Token path | CSS variable | Utility example | Theme namespace |
| --- | --- | --- | --- | --- |
| Semantic | `color.surface.default` | `--color-surface-default` | `bg-surface-default` | `--color-*` |
| Primitive | `color.green.600` | `--color-green-600` | not for components | `--color-*` |
| Semantic | `space.inset.md` | `--spacing-inset-md` | `p-inset-md` | `--spacing-*` |
| Primitive | `spacing.4` | Tailwind default (`--spacing` × 4) | not for components | `--spacing` |
| Semantic | `size.control.md` | `--spacing-control-md` | `h-control-md` | `--spacing-*` |
| Semantic | `layout.page` | `--container-page` | `max-w-page` | `--container-*` |
| Primitive | `container.7xl` | `--container-7xl` | not for components | `--container-*` |
| Primitive | `breakpoint.md` | `--breakpoint-md` | `md:` variant | `--breakpoint-*` |
| Semantic (proposed) | `type.heading.2` (role, five property tokens) | none: one `@utility` rule | `type-heading-2` | none |
| Primitive | `font-family.sans` | `--font-sans` | `font-sans` (not for components) | `--font-*` |
| Primitive | `font-size.4xl`, `line-height.4xl` (paired) | `--text-4xl`, `--text-4xl--line-height` | `text-4xl` (not for components) | `--text-*` |
| Primitive | `font-weight.medium` | `--font-weight-medium` | `font-medium` (not for components) | `--font-weight-*` |
| Primitive | `tracking.normal` | `--tracking-normal` | `tracking-normal` (not for components) | `--tracking-*` |
| Semantic | `radius.control` | `--radius-control` | `rounded-control` | `--radius-*` |
| Semantic (proposed) | `elevation.raised` | `--shadow-raised` | `shadow-raised` | `--shadow-*` |
| Semantic (unconfirmed) | `motion.easing.standard` | `--ease-standard` | `ease-standard` | `--ease-*` |
| Semantic (proposed) | `border-width.thin` | `--border-thin` (outside Tailwind's namespaces) | `border-thin`, from `@utility border-*` rules | none |
| Semantic (proposed) | `focus.ring` (role, `width` and `offset`) | `--focus-ring-width`, `--focus-ring-offset` | `focus-ring`, one `@utility` rule | none |
| Semantic (unconfirmed) | opacity | none expected | numeric utilities only (`opacity-50`) | none |

Rows marked unconfirmed are provisional: the paths are examples and the Tailwind namespaces have not been checked. Each planned category's doc confirms or corrects its row when it is written.

## 6. Modes and density

- **Identical path sets across modes.** Every mode file of a category exposes the same paths. Code references one name and the theme decides the value. Check this after every change.
- **Mode in the file name.** With modes: `tokens/semantic/<category>.<mode>.json` (`color.light.json`, `color.dark.json`). With no modes: one file, `tokens/semantic/<category>.json`.
- **Primitives have no modes.** `tokens/primitives/<category>.json`.
- **Load a primitive file together with one semantic mode file.** A semantic file alone has unresolved aliases.
- **Density** (compact, comfortable) follows the same model if it is added: identical paths, the mode carried by the file name.
- **Responsive values are not tokens, with one exception.** Responsive behavior comes from Tailwind variants and each category's usage rules. Typography also has a `mobile` and a `desktop` mode file (`typography.mobile.json`, `typography.desktop.json`) with identical paths, so Figma and native can read both sizes. On web the `md:` variant inside each role's `@utility` does the switching, and components never branch on mode (see `typography-tokens.md`, section 6).
- Components never branch on mode.

## 7. Tailwind integration

- **Theme variables.** Each semantic token becomes a theme variable in its namespace (section 5). The doc states the value form, for example `calc(var(--spacing) * 4)`.
- **Reset only what you author.** For authored primitives, clear the default namespace first so off-brand values are unavailable (v4: `--color-*: initial;` before the custom definitions; keep `white`, `black`, `transparent`, `current`; fonts: `--font-*: initial;` before the two families). Referenced namespaces are not reset (section 3).
- **Namespace side effects.** A namespace feeds every utility that reads it. `--spacing-*` also feeds `w-*`, `h-*`, `size-*`, `m-*`, `gap-*` and `inset-*`, so `w-inset-md` compiles. `--container-*` also feeds `w-*` and container query variants. Use each token only for its stated purpose.
- **Defaults still compile.** Numeric utilities (`p-4`, `h-10`) and default container widths (`max-w-7xl`) still work in referenced namespaces. The semantic-only rule is enforced by convention and review, not by the build, until a lint exists.
- **No documented namespace.** Where Tailwind has no documented theme namespace for a category (border width, the focus ring), semantic tokens are `@utility` rules that read variables outside Tailwind's namespaces. Do not rely on undocumented namespaces such as `--border-width-*`, which Tailwind 4.3.5 reads but does not document.
- Pre-styled UI libraries must be checked against these rules before adoption.

## 8. Doc template

Every token doc uses this order. Headings: `# <Category> tokens: context and usage rules`, then sections numbered 1 to 8 as below. Color titles section 6 "Light and dark modes".

| Part | Content |
| --- | --- |
| Goal | One paragraph: what the doc covers, who it is for, and links to neighbouring docs. Opens by pointing to this document |
| Status | `Status (YYYY-MM-DD): **target state.**` plus whether the semantic tokens are proposed, the state of generated files, and "where code or Figma disagree with this document, this document is the target" |
| 1. Files | Table: File, Tier, Contents. Referenced primitives read "Referenced, not recreated" |
| 2. Format and structure | Pointer to this document and category specifics only: path example, reference form, primitive alias form, value shape, CSS output |
| 3. Primitive tier | Raw values or the Tailwind scale, its source and version |
| 4. Semantic tier | Tables grouped by role: Token, Step or value, Utility, Use. Color adds a Light and Dark column |
| 5. Usage rules | Numbered, starting with "Semantic tokens only". Cross-references cite doc and rule number, so do not renumber without updating citations |
| 6. Modes | Modes present or absent, per section 6 here |
| 7. Verification | See below |
| 8. Known gaps | Category-specific gaps only. Shared gaps are in section 9 here |

**Marking proposed tokens.** Proposed means names and values are unreviewed and the files are not generated.

- Doc-level: the Status line says **proposed**, and the first line of section 4 says "**All names and values below are proposed.**"
- Mixed doc: add a Status column to the table, or write "(proposed)" after the token. Do not mix without marking.
- Known gaps lists "Semantic values are proposed" with the token count.
- When a token is accepted, remove the marks and change the doc's status in section 1 here.

**Verification must contain:**

- The date and what was checked against (installed Tailwind version, contrast formula, compiled output).
- Each claim with its result: values compared, utilities compiled, contrast measured.
- The narrowest margin where a numeric threshold applies.
- A **Not verified** bullet listing what does not exist or was not checked yet.

## 9. Known gaps (shared)

- **No build tool chosen.** No CSS, Tailwind theme, Swift or Kotlin outputs are generated, and `tokens/dist` is empty.
- **No lint.** Nothing blocks primitives, numeric utilities or arbitrary values in components.
- **No automatic Figma sync.** Color variables and styles match the JSON files as of 2026-12-28, but later changes must be repeated in Figma. No other category has Figma variables yet.
- **`$description` is lost on Figma export.** Figma's native export omits it, so the JSON files stay the source of truth.
- **Empty primitive placeholder.** `tokens/primitives/typography.json` exists but holds `{}`. It will hold only the two font families.
