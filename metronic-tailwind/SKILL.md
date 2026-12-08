---
name: metronic-tailwind
description: >-
  Implement, integrate, customize, migrate, or troubleshoot KeenThemes Metronic
  9 Tailwind HTML, Metronic React (Vite), standalone KTUI, or ReUI v1.
  Use for their layouts, components, plugins, asset builds, lifecycle, themes,
  dark mode, RTL, data grids, forms, and framework integrations. For Metronic
  8 Bootstrap or Metronic Next.js, route to that edition's own guides.
metadata:
  version: "1.1.0"
---

# Metronic Tailwind

## Identify the code you are changing

Inspect the manifest and lockfile, CSS entrypoint, imports and a neighboring layout or component. For a compiled HTML distribution, inspect its asset paths and the scripts that own initialization. In a monorepo, classify the affected package.

| Evidence | Follow |
| --- | --- |
| Metronic HTML assets, `core.bundle.js`, theme layout scripts, or `data-kt-*` inside a Metronic HTML integration | [Metronic HTML integration](references/metronic-html.md) and [HTML component ownership](references/metronic-html-components.md) |
| Standalone `@keenthemes/ktui` | [KTUI setup and lifecycle](references/ktui.md) and [KTUI component/API inventory](references/ktui-components/index.md) |
| Metronic React, Vite, JSX and React Router | [Metronic React](references/metronic-react.md), [React application modules](references/metronic-react-modules.md) and the [ReUI v1 component APIs](references/reui-components/index.md) |
| ReUI v1 components or `@reui` registry items | [ReUI v1 installation and patterns](references/reui-v1.md) and [component APIs by primitive family](references/reui-components/index.md) |
| Metronic Next.js or Metronic 8 Bootstrap | Identify the installed edition and open the guide linked from the [Metronic documentation hub](https://keenthemes.com/metronic/docs). |

Use the [documentation index](references/docs-index.md) to find a page for any component, plugin, integration, or guide. Use the [dependency map](references/dependencies.md) to identify the library that owns an API or asset.

## Implement with the installed version

1. Establish which component owns the behavior. In HTML, a Metronic component page may link to the full KTUI API. In React, inspect the imported local TSX component and use the ReUI v1 reference that matches its primitives and registry item.
2. Verify selectors, methods, lifecycle, option names, events, slots, props and types in the installed code or the matching docs. Treat changelogs as release boundaries. Public guides can disagree about versions, example imports or storage keys.
3. Keep the existing layout, assets, initialization path and theme conventions unless the task calls for changing them. Load only the required runtime and dependencies. For dynamic content, bind behavior after the target markup exists and reuse or dispose of instances using the API available in that version. In React, use the app's existing providers and component state.
4. Preserve semantic forms, visible focus, keyboard interaction, focus return and responsive behavior wherever affected. For theme or localization changes, inspect [theming and RTL](references/theme-rtl.md).
5. Verify the affected integration through its usual entry point when authorized. Check the browser or build evidence relevant to the change, such as asset resolution, initial render, navigation, cleanup, submission, loading and error states. Report what you verified and any version assumption that affects the result.

### Common distinctions

- HTML `KTMenu`, KTUI `KTDropdown` and KTUI `KTContextMenu` have different behavior and markup. Follow the component used by the layout.
- Plain tables, KTUI `KTDataTable`, DataTables.net and ReUI Data Grid have distinct configuration, markup and server contracts. See [table ownership](references/dependencies.md#table-ownership).
- The Metronic HTML stylesheet build and React's Vite build use different entrypoints. Derive commands from the manifest and lockfile for the selected package.
- Attribution and links to the official documentation are sufficient when writing guidance. Use commercial Metronic files from the user's licensed project or download when the task needs them.

For a component-specific request, open its family section to get the runtime class or React exports, configuration or prop keys, and relevant examples. Use the [versioned ReUI registry manifest](references/reui-components/registry.json) for auxiliary modules and declared dependencies. Search it by exact item ID, source path or export name.
