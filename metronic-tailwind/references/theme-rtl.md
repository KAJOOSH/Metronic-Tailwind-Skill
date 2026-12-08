# Theming, dark mode and RTL

## Semantic theme tokens

Trace component classes to the actual imported CSS and semantic tokens. Preserve background/foreground pairs such as `primary`/`primary-foreground` and `card`/`card-foreground`. Set intended values in light and dark scopes. In Tailwind 4 use the project's supported token mapping, commonly `@theme inline` for semantic utilities that read CSS variables. Define brand tokens at the theme layer when the change should apply across components. Use local overrides for component-specific variants.

Metronic HTML uses KTUI-compatible theme variables and a Tailwind entry stylesheet that imports theme config and styles. Review its palette, typography, spacing, shadows, z-index, border widths and screens before changing foundation values. The React/Vite project and ReUI v1 use their own CSS imports, shadcn-style tokens and variant classes. Follow the active app's theme rather than adding another full preset.

[Metronic theming](https://keenthemes.com/metronic/tailwind/docs/customization/theming) · [KTUI theming](https://ktui.io/docs/theming) · [ReUI v1 theming](https://v1.reui.io/docs/theming)

## First paint and dark mode

- For HTML, use the app's early theme setup, root attributes and `light`, `dark` or `system` value. Resolve the saved preference or system value before first paint. The Metronic and KTUI examples show different local-storage keys (`kt-theme` and `theme`). Inspect the installed initializer and switch so they read and write the same key. Verify initial load, live switching, reload and system changes if supported. [Metronic dark mode](https://keenthemes.com/metronic/tailwind/docs/customization/dark-mode) · [KTUI dark mode](https://ktui.io/docs/dark-mode) · [KTUI Theme Switch](https://ktui.io/docs/theme-switch)
- For Metronic React, use the existing provider and resolved theme when an image or chart genuinely needs a different asset. Keep the root class and CSS dark variant aligned. For ReUI v1 integrate into the app's existing theme provider or root class. Avoid competing initializers or theme-dependent markup that changes only after hydration. [React dark mode](https://docs.keenthemes.com/metronic-react/guides/dark-mode) · [ReUI v1 dark mode](https://v1.reui.io/docs/dark-mode)
- Check hover, focus, selected, disabled, overlay and error states in both schemes. Charts, editors, map popups and embedded content may require their own token bridge or documented update hooks.

## Direction and Persian interfaces

- Set the document language and direction for the current locale. For a Persian page the usual root attributes are `lang="fa" dir="rtl"`. Use logical styles like `ps-*`, `pe-*`, `text-start` and `border-s` where the side follows writing direction. Use `rtl:` only where actual behavior or placement changes.
- On the React side, keep document direction and the existing localization provider in sync with the installed primitives. The ReUI v1 Radix direction guide uses `DirectionProvider` from `@radix-ui/react-direction`. Follow the local Base UI component contract for Base UI variants. Check dialogs, popovers, menus and other portalled elements in both orientations.
- Mirror semantic directions (such as forward or back arrows) where appropriate. Preserve the intended direction of URLs, phone numbers, technical identifiers and mixed-script text. Check the active Persian font, long labels, and narrow layouts. Calendar locale, calendar system and translation are separate concerns.

[Metronic HTML RTL](https://keenthemes.com/metronic/tailwind/docs/customization/rtl) · [KTUI RTL](https://ktui.io/docs/rtl) · [Metronic React RTL](https://docs.keenthemes.com/metronic-react/guides/rtl) · [ReUI v1 RTL](https://v1.reui.io/docs/rtl)
