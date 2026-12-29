# CLAUDE.md

## Purpose
NR Design System: a React + TypeScript component library built on headless
primitives (Base UI or Radix), styled with shadcn/ui patterns and Tailwind,
driven by W3C DTCG design tokens.

## Structure
```
.
├── tokens/
│   ├── primitives/        # Authored raw DTCG values (color; typography font families only). Other categories reference Tailwind
│   ├── semantic/          # Purpose-named aliases that reference primitives
│   ├── pairings/          # Valid foreground/background pairs with contrast targets (not token files)
│   └── dist/              # GENERATED CSS vars + TS constants — never hand-edit
├── src/
│   ├── components/
│   │   ├── ui/            # Core building blocks on headless primitives, shadcn/ui-styled
│   │   ├── extended/      # Wrappers around single-purpose libs (Sonner, Vaul, cmdk, NumberFlow)
│   │   └── motion/        # Animated / showcase components
│   ├── styles/            # Global CSS + Tailwind theme variable mappings
│   └── lib/               # Utilities (e.g. class-name merging)
├── docs/                  # Component docs and usage guidelines
├── index.html             # Vite dev playground entry
├── package.json           # Dependencies and scripts
├── vite.config.ts         # Vite + React + Tailwind v4 plugin
├── tsconfig.json          # TypeScript config (app + node)
├── CLAUDE.md
└── README.md
```

`src/main.tsx` and `src/App.tsx` are the dev playground only. They are not
part of the published library. `src/styles/globals.css` is the Tailwind v4
entry (`@import "tailwindcss"`).

## Token flow
`tokens/primitives` → `tokens/semantic` → `tokens/dist`

1. **Primitives** hold raw values only (e.g. `color.green.100`).
2. **Semantic** tokens alias primitives by intent (e.g. `color.action.primary.default → {color.green.100}`).
   Components consume semantic tokens, never primitives directly.
3. **Dist** is build output (CSS custom properties + TS constants). Regenerate; don't edit.

`src/styles/` maps the generated CSS vars into the Tailwind theme.

Spacing, sizing, layout, radius, typography, border and elevation primitives (scale, breakpoints,
container widths, corner radii, font sizes, weights, tracking, border and outline widths, shadows)
reference Tailwind's default theme; only the two font families are authored. Don't recreate them; only semantic tokens
are authored. Token docs live in `docs/` (`token-conventions.md`,
`color-tokens.md`, `spacing-tokens.md`, `sizing-tokens.md`,
`layout-tokens.md`, `radius-tokens.md`, `border-tokens.md`, `elevation-tokens.md`,
`typography-tokens.md`). `token-conventions.md` holds the shared format, naming
and Tailwind rules and the doc template.

## Import rules
- `extended/` and `motion/` may import from `ui/`.
- `ui/` must never import from `extended/` or `motion/`.
- `extended/` and `motion/` do not import from each other.
- Any component folder may import from `src/lib/`; `src/lib/` imports no components.

## Rules
- New files go in an existing directory above; structure changes require
  updating this file first.
- Token docs follow `docs/token-conventions.md`. Update it first if a
  shared convention changes.
- Don't add dependencies without asking.
