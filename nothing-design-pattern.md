# Optional Design Pattern: Industrial Monochrome UI

This file is an optional add-on to `AGENTS.md`. Use it only when the user or project explicitly asks for a Nothing-inspired, industrial monochrome, instrument-panel, dot-matrix, or technical Swiss typography visual direction.

Do not apply this pattern automatically to generic UI work.

## Source and license note

This guidance is adapted from the public MIT-licensed Nothing Design Skill by Dominik Martin:

- Source: <https://github.com/dominikmartn/nothing-design-skill>
- Upstream license: MIT, copyright (c) 2026 Dominik Martin

This file is not affiliated with, sponsored by, or endorsed by Nothing Technology Limited. Treat "Nothing-inspired" as an informal design reference, not as a brand claim.

## Precedence

- Project instructions, product requirements, accessibility, brand guidelines, and platform constraints override this file.
- Existing design systems, tokens, components, and accessibility patterns should be reused before new primitives are introduced.
- If this pattern conflicts with the project's `AGENTS.md`, `CLAUDE.md`, Cursor rules, Windsurf rules, or other higher-priority guidance, follow the higher-priority guidance.
- If the user asks for a different style direction, stop applying this pattern.

## Portable usage notes

- Claude Code: this file can be referenced from `CLAUDE.md`, included as a skill reference file, or adapted into a Claude `SKILL.md` with tool-specific frontmatter.
- Cursor: this file can be referenced from a project rule, or converted into a `.cursor/rules/*.mdc` rule with Cursor frontmatter.
- Windsurf: this file can be referenced from workspace guidance, or converted into a `.windsurf/rules/*.md` rule when the pattern should be discoverable by Cascade.
- Codex: this file can be referenced from `AGENTS.md`, copied into an `AGENTS.md` section, or added to Codex `project_doc_fallback_filenames` when the project intentionally wants Codex to load it as instructions.
- For any tool, keep the file optional and explicitly activated. Avoid making it an always-on global rule unless every UI in the project should use this style.

## Activation

Use this pattern when the user says or implies:

- "Nothing style"
- "Nothing-inspired"
- "industrial monochrome"
- "instrument-panel UI"
- "dot-matrix design"
- "technical Swiss typography"
- "use the optional industrial monochrome pattern"

Before major design work, confirm or infer:

- whether the design should start in dark mode or light mode
- whether external fonts may be loaded
- whether the project already has design tokens or component primitives to map into
- whether the UI must preserve an existing brand system

## Design principles

- Subtract before adding. Every visual element must earn its place.
- Let structure be the ornament. Grid, hierarchy, data, spacing, and alignment should carry the design.
- Use monochrome as the base. Red or status colors should be reserved for state, urgency, or data encoding.
- Let typography create hierarchy before reaching for borders, icons, colors, shadows, or illustrations.
- Treat dark and light modes as first-class. Do not derive one lazily from the other.
- Keep the UI precise and technical without making it hostile. Clarity matters more than theatrical minimalism.
- Prefer mechanical, instrument-like interactions over fluid, playful, or decorative interactions.

## Composition rules

Every screen should have three clear layers of importance:

- Primary: the one thing the user should notice first, such as a key metric, state, title, or control.
- Secondary: supporting context, such as labels, descriptions, nearby values, or related actions.
- Tertiary: metadata, navigation, timestamps, system state, or low-priority helper text.

Use spacing as meaning:

- 4 to 8px: items belong together.
- 16px: items are in the same group.
- 32 to 48px: a new group begins.
- 64 to 96px: a new context or major section begins.

Container strategy, from lightest to heaviest:

- spacing alone
- one divider line
- a subtle outline
- a surface card with a small background shift

Prefer the lightest container that communicates the relationship. Do not wrap the most important element in visual furniture unless the project context requires it.

## Typography

Preferred font roles:

- Display: Doto, with Space Mono as the fallback.
- Body and UI: Space Grotesk, with a strong system sans fallback.
- Data and labels: Space Mono, with the platform monospace fallback.

If external font loading is not acceptable, map these roles onto existing project fonts:

- Display: the most technical or geometric display face available.
- Body and UI: the project's primary sans-serif.
- Data and labels: the project's monospace face.

Per screen, aim for:

- at most two font families, with a third display face only for a hero moment
- at most three font sizes
- at most two font weights
- labels in small uppercase monospace when the platform supports it

Use new font sizes sparingly. First try spacing, weight, color level, or placement.

## Color tokens

Use project tokens when available. If no token system exists, these values can seed one.

Dark mode:

- background: `#000000`
- surface: `#111111`
- raised surface: `#1A1A1A`
- subtle border: `#222222`
- visible border: `#333333`
- disabled text: `#666666`
- secondary text: `#999999`
- primary text: `#E8E8E8`
- display text: `#FFFFFF`
- accent / error: `#D71921`
- success: `#4A9E5C`
- warning: `#D4A843`

Light mode:

- background: `#F5F5F5`
- surface: `#FFFFFF`
- raised surface: `#F0F0F0`
- subtle border: `#E8E8E8`
- visible border: `#CCCCCC`
- disabled text: `#999999`
- secondary text: `#666666`
- primary text: `#1A1A1A`
- display text: `#000000`
- accent / error: `#D71921`
- success: `#4A9E5C`
- warning: `#D4A843`

Color rules:

- Use grayscale for hierarchy.
- Use red as an interrupt, not decoration.
- Use success, warning, and error colors for data state when color improves interpretation.
- Apply status color to the value or indicator, not the entire row or card, unless the project pattern requires a stronger alert.
- Do not rely on color alone. Pair state with text, icons, labels, position, or pattern.

## Spacing and shape

Use an 8px spacing base unless the project already has a different scale:

- 4px: tight icon and label gaps
- 8px: compact internal spacing
- 16px: standard padding and element gaps
- 24px: group separation
- 32px: section margins
- 48px: major section breaks
- 64px and above: hero breathing room

Shape rules:

- Prefer flat surfaces.
- Prefer borders and spacing over shadows.
- Use 4 to 8px radius for technical controls.
- Use 8 to 16px radius for larger panels only when the project allows it.
- Pill shapes are acceptable for buttons, tags, switches, and segmented controls.
- Avoid cards inside cards.

## Motion and interaction

- Keep motion short and deliberate, usually 150 to 250ms for small interactions.
- Prefer opacity or color changes over large positional motion.
- Avoid spring, bounce, parallax, scroll-jacking, and decorative animation.
- Hover and active states should sharpen border, text, or fill contrast without scaling the element.
- Loading states should be textual, segmented, or instrument-like. Avoid skeleton screens when this pattern is active unless the project already depends on them.
- Use inline status text near the action when possible instead of toast-first workflows.

## Component patterns

Cards and surfaces:

- Use a subtle surface color shift or border.
- Use no shadow by default.
- Keep padding intentional: 16px for compact panels, 24px for normal panels.

Buttons:

- Primary buttons can use inverted monochrome.
- Secondary buttons should be transparent with a visible border.
- Ghost buttons should rely on text color and spacing.
- Destructive buttons should use the accent color sparingly.
- Text should be short, direct, and action-oriented.

Inputs:

- Use a visible underline or border.
- Keep labels above fields.
- Show errors near the field in text, not only as color.
- Use monospace for highly structured data input when it improves readability.

Lists and tables:

- Use dividers and spacing, not zebra striping.
- Align labels and values clearly.
- Right-align numeric values when scanning matters.
- Keep status color on the value or compact indicator.
- Avoid decorative row backgrounds unless showing selection or focus.

Navigation:

- Use compact text navigation when it fits the product.
- Show active state with text contrast plus a simple dot, underline, or bracket pattern.
- Keep touch targets accessible.

Tags and chips:

- Use outline treatments by default.
- Use uppercase monospace only when it remains readable.
- Use compact padding and clear active state.

Progress and data display:

- Prefer segmented progress bars for instrument-like feedback.
- Always pair visual indicators with numeric values or text labels.
- Use square-ended segments for a mechanical feel.
- For charts, prefer thin lines, direct labels, sparse gridlines, and minimal legends.
- Differentiate series with opacity, pattern, or line style before adding more colors.

Overlays:

- Use background contrast and borders instead of shadows.
- Keep dialogs focused and small.
- Make dismiss controls clear, keyboard-accessible, and screen-reader reachable.

States:

- Empty states should be brief and useful.
- Loading states should be clear without implying fake content.
- Error states should name what happened and what the user can do.
- Disabled states should remain readable where accessibility requires it.

## Anti-patterns when this pattern is active

- No decorative gradients in UI chrome.
- No decorative shadows or blur.
- No cute mascots, emoji UI, or unrelated illustrations.
- No multi-color icon sets.
- No filled icons unless the existing product system requires them.
- No zebra striping in tables.
- No gratuitous animation.
- No oversized rounded corners on technical surfaces.
- No red accents unless something is active, urgent, destructive, or status-bearing.

## Accessibility and responsiveness

- Preserve semantic HTML or platform-native semantics.
- Preserve keyboard navigation, focus order, and visible focus states.
- Maintain accessible contrast in both dark and light modes.
- Do not use uppercase labels where they reduce readability or localization quality.
- Do not use tiny metadata text for essential information.
- Ensure responsive layouts preserve hierarchy without clipping text or controls.
- Make touch targets at least the platform-recommended minimum size.
- Respect reduced-motion preferences where available.

## Platform mapping

Web and CSS:

- Prefer CSS custom properties or existing design tokens.
- Use `rem` for scalable type when the project expects it.
- Use `px` for small borders, radii, and pixel-precise instrument details when appropriate.
- Load external fonts explicitly, or use system fallbacks if privacy, performance, or offline behavior matters.
- Support dark and light mode through the project's existing strategy.

React and component systems:

- Map this pattern into existing components first.
- Extend tokens rather than hard-coding repeated values.
- Keep component props semantic, such as `variant="secondary"` or `tone="warning"`, rather than tied to this pattern's visual names.
- Avoid introducing a one-off design system for a single screen.

Tailwind:

- Prefer project theme tokens or CSS variables.
- Use utilities consistently, but extract repeated component patterns when duplication becomes noisy.
- Keep arbitrary values rare and intentional.

SwiftUI and native UI:

- Register bundled fonts only if the project accepts those assets.
- Map color roles into named colors or theme extensions.
- Use platform controls when accessibility or platform convention matters more than visual novelty.
- Keep dynamic type and accessibility settings working.

Generic design tools and specs:

- Name tokens by role, not by hex value.
- Provide both dark and light examples when the product supports both.
- Show states for focus, hover, disabled, loading, error, success, and empty screens.

## Review checklist

Before calling a design implementation complete:

- The pattern was explicitly requested or opted into.
- The UI has one clear primary layer, a readable secondary layer, and quiet tertiary metadata.
- Fonts are declared, loaded, or mapped to existing project fonts.
- Tokens are mapped to project conventions instead of scattered as hard-coded values.
- Dark and light behavior is intentional when both modes are supported.
- Accessibility, focus, keyboard, responsive behavior, and contrast are preserved.
- Status and error states do not rely on color alone.
- The implementation avoids unrelated design-system churn.
