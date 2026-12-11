# Portfolio Design System

> Working reference for people and AI assistants contributing to this site. This documents the current implementation; it is not a redesign brief. Update it when the code changes, and treat the code as authoritative where this document is explicitly marked as a current-state description.

## Product and design intent

This is Junyan Li's personal product-design portfolio. It should quickly communicate product-design capability, make selected work easy to discover, and provide a clear route to contact and résumé information.

Current visual direction: editorial, high-contrast, playful minimalism. The default Solaris theme uses a dark/light neutral foundation with warm orange accents; the optional Neobrutalism theme adds a grid, hard borders/shadows, and poster-style display type. The themes currently share content and layout; they are visual variants, not separate component systems.

## Stack and source of truth

- Static site generated with Jekyll and Liquid templates.
- Semantic HTML, Sass/CSS custom properties, and vanilla JavaScript.
- GSAP, ScrollTrigger, ScrollSmoother, and Typed.js power selected motion and interactions.
- Theme selection is applied using `data-theme="minimal-<theme>"` on the root element and persisted in `localStorage`.
- Main design tokens are in `_sass/_variables.scss`; theme-specific rules are in `_sass/_neobrutalism.scss` and the stylesheets that import them. The built stylesheet is generated from `assets/css/style.scss`.
- Shared page chrome lives in `_includes/`; page markup lives in `index.html` and `pages/`.

When implementing a change, inspect the current source before relying on this summary. Do not edit generated `_site/` output unless the deployment process explicitly requires it.

## Shared system rules

1. Keep information hierarchy, content semantics, component behavior, and accessibility consistent across themes. Themes may change visual expression, not meaning or usability.
2. Prefer existing CSS custom properties and shared component selectors. Do not add one-off values or theme-specific selector patches when an existing token or reusable pattern can express the change.
3. Preserve semantic HTML, keyboard access, visible focus, meaningful image alternatives, responsive behavior, and reduced-motion preferences.
4. Motion is decorative, not required to understand or operate the site. Respect `prefers-reduced-motion` for every new animation, not only the typing effect.
5. Avoid adding dependencies for effects that can be implemented with the existing stack. Keep pages fast and usable without animation.
6. Keep source content and generated output concerns separate. Validate using the project’s Jekyll build/preview workflow.

## Current token inventory

These tokens are implemented in `_sass/_variables.scss`. This inventory describes what exists today; it does not imply every token is currently used consistently.

### Base colors

- `--color-neutral-0`: `#fcfcfc`
- `--color-neutral-300`: `#d2d2d2`
- `--color-neutral-700`: `#9e9e9e`
- `--color-neutral-900`: `#1f1f1f`
- Text roles: `--text-color-default`, `--text-color-inverted`, `--text-color-secondary`
- Borders/dividers: `--border-default`, `--border-low-vis`, `--border-inverted`, `--divider-line`, `--divider-line-inverted`
- Card roles: `--surface-card`, `--card-border`, `--card-shadow` (consumed by `.card`; theme overrides live at the root selector).

**Known follow-up:** `--text-color-secondary` currently references `--color-neutral-400`, which is not defined in the token file. Resolve this before relying on that role.

### Theme-specific colors and effects

- Solaris: `--solar` (`#ff5b29`), `--flare` (`#ff9721`), `--solar-gradient`.
- Neobrutalism: `--neobrutalism-wht`, `--grid-size`, `--grid-color`, `--grid-line-weight`, `--grid-bg`, `--miami-blue`, `--pastel-blue`, `--shadow-header`, `--shadow-default`, `--font-poster`.
- Project-specific gradients: `--drill-gradient`, `--fileworks-gradient`, `--bfhr-gradient`.

Project identity colors should remain scoped to project artwork/cards; they are not automatically global brand accents.

### Typography

- Body and heading sizes: `--text-size-body`, `--text-size-subtitle`, `--text-size-h1` through `--text-size-h5`.
- Weights: `--text-weight-thin`, `--text-weight-regular`, `--text-weight-semibold`, `--text-weight-bold`, `--text-weight-black`.
- Leading: `--text-line-height-regular`, `--text-line-height-heading`.
- Mulish is the primary site typeface; Archivo is available as the Neobrutalism poster/display face.
- Font files are self-hosted under `assets/fonts/`.

### Spacing and sizing

- Spacing scale: `--space-0`, `--space-1`–`--space-6`, `--space-8`, `--space-10`, `--space-12`, `--space-16`, `--space-20`, `--space-24`.
- Semantic spacing: `--space-inline-page`, `--space-section-y`, `--space-card-padding`, `--space-stack-sm`, `--space-stack-md`, `--space-stack-lg`, `--space-gap-inline`, and `--edge-inset`.
- Viewport bounds: `--min-screen-width`, `--max-screen-width`.

### Motion

- Existing motion tokens include `--header-transition-duration`, `--header-transition-ease`, `--button-transform-normal`, `--button-transform-hover`, and `--button-transition`.
- Existing motion includes typed hero text, tab transitions, card filtering, cursor movement, smooth scrolling, and scroll-triggered effects. Do not assume every effect is appropriate for every future theme.

## Theme contract

Four selectable themes are a future goal. At present only Solaris and Neobrutalism are implemented. Do not document or invent specifications for the two future themes until their visual direction is decided.

Each theme should provide values for a shared set of semantic roles. Currently implemented card roles are `--surface-card`, `--card-border`, and `--card-shadow`; Solaris defaults them to transparent/no border/no shadow, while Neobrutalism maps them to a light surface, the default border, and the theme's hard shadow. The `.card` component consumes these roles without theme-specific styling.

Other component-level exceptions still exist and should be migrated incrementally; do not claim the whole theme system is token-only yet. Avoid broad visual changes in unrelated work.

The wider semantic role set to build toward includes:

- page background and primary/secondary surfaces
- primary, secondary, and muted text
- accent and interactive states
- border color/width/style
- card and header shadow
- typography roles (body and display)
- focus treatment
- motion intensity/duration where visual motion varies

Components should consume shared roles rather than target a theme name. A theme should be implemented primarily by overriding role values under its root selector. Theme-specific exceptions should be rare, explained, and recorded here. Preserve readable contrast and visible focus in every theme.

## Component signatures and block rules

These signatures describe existing HTML patterns, not a request to add new pages now. Preserve their semantics and required fields when editing. Keep visual styling in shared component rules and semantic tokens; don't introduce theme-specific component selectors when a token role can express the variation.

### Project card (current markup contract)

```html
<div class="card" data-tags="<space-separated-filter-tags>">
  <div class="lightbox <project-specific-background-class>">
    <img src="<relative-url-to-project-image>" alt="<accurate-image-description>">
  </div>
  <div class="overview">
    <h3><project-name></h3>
    <h4><one-sentence-project-outcome-or-summary></h4>
    <p><domain> | <platform></p>
  </div>
</div>
```

- `data-tags` must be present; use an empty string when no filter tags apply. Every visible filter needs matching tags on the intended cards.
- Alt text must describe that card's actual image; do not reuse placeholder descriptions across unrelated projects.
- `.card` consumes `--surface-card`, `--card-border`, and `--card-shadow`. Theme variants override these roles; component markup does not encode theme names.
- Project-specific artwork/background styling remains separate from global theme roles.

### Theme token rule

```css
/* Shared component */
.card { background-color: var(--surface-card); border: var(--card-border); box-shadow: var(--card-shadow); }

/* Theme values belong on the root theme selector */
html[data-theme="minimal-neobrutalism"] { /* semantic role overrides */ }
```

For future blocks/components, document the stable HTML/MDX signature, required content/props, accessibility behavior, and token roles here before asking AI tools to author repeated instances. Allow bespoke page compositions where project storytelling needs them rather than forcing every case study into one structure.

## Current component and interaction patterns

- **Site header/navigation:** shared include; responsive menu button, theme selector, About/Works navigation, résumé link.
- **Hero:** introductory heading and role statement, rotating/clickable descriptor tabs, prompt to continue to case studies.
- **Project card:** image/cover, project name, short summary, category/context. Keep alternative text accurate to the specific image and ensure filters match project metadata.
- **Project filters:** All and Web are currently shown; only include a filter when project tags are populated and useful.
- **About sections:** biography, skills, education, certifications, personal interests.
- **Footer:** contact and social links.
- **Theme selector:** selectable theme persists across visits; add new options only when the matching theme styles are implemented and tested.

This is an inventory, not an instruction to redesign or add project pages now.

## Accessibility and responsive requirements

- Keep one clear page-level `h1` and a logical heading hierarchy.
- Provide a skip link and meaningful navigation labels; controls must be keyboard-operable and expose their state.
- Use accurate alt text for informative images; use empty alt text for decorative imagery.
- Ensure text, controls, and focus indicators remain distinguishable in every theme.
- Keep content readable at narrow widths and zoom; do not rely on hover or animation for essential information.
- Honor `prefers-reduced-motion`; provide usable non-animated fallbacks.

## AI-assisted contribution checklist

Before changing styles or components:

1. Read this document and inspect the relevant Sass/HTML/JS source; confirm token names rather than guessing.
2. Reuse an existing token/component pattern. If a new token is necessary, choose a semantic name and update this document.
3. Keep theme rules scoped to token overrides wherever practical; avoid selector-specific styling patches that only work in one theme.
4. Preserve all theme variants, responsive layouts, keyboard interaction, and reduced-motion behavior.
5. Run `bundle exec jekyll build` (or the repo’s documented local preview command) and inspect the changed page in the browser at mobile and desktop widths and in every implemented theme.
6. Summarize the changed design decisions and any new/changed tokens so this reference can stay accurate.

## Known gaps / future work

- Only two themes currently exist; the other two are future work.
- Card appearance now uses semantic roles (`--surface-card`, `--card-border`, `--card-shadow`). Other theme styles still include component-level exceptions; migrate them incrementally and verify that visuals remain stable.
- Tokens and documentation are not yet mechanically linted; this document is guidance, not an enforcement mechanism.
- Future case studies may use different content structures. Do not force them into a single rigid page composition; share visual primitives where appropriate while allowing project-specific storytelling.
