# Metronic React (Vite)

The React distribution is a TypeScript SPA with React Router, Tailwind and ReUI components. Work in the downloaded React project or existing checkout. Verify the app's package versions and structure first. The installation guide, dependency table and current product landing page can describe different Vite or template releases. [Introduction](https://docs.keenthemes.com/metronic-react) · [Installation](https://docs.keenthemes.com/metronic-react/getting-started/installation) · [References](https://docs.keenthemes.com/metronic-react/getting-started/references)

## Setup, layout and routing

1. Locate the Vite app, its lockfile, CSS entry and `.env.example`. Use the existing package manager and scripts. Where the app uses `npm run dev` and `npm run build`, check their definitions and resolve dependency conflicts against the lockfile. Confirm the installed Vite release's Node requirement.
2. Locate the existing page and layout in `src/pages`, `src/layouts` and `src/routing` or their equivalents. Follow the active layout's header, sidebar, content container, body classes and nested rendering. Use the starter kit or demo already selected in the project.
3. Add the page component and export using neighboring files as examples. Register its route under the right layout and protected or public route group. Add navigation in the menu's existing config and preserve route metadata, active state and breadcrumbs where they exist.
4. Use the application's React Router APIs for internal links, dynamic params and navigation. If the route is protected, confirm the authentication guard and its redirect behavior for signed-out and reloaded sessions.

[Starter kits](https://docs.keenthemes.com/metronic-react/getting-started/starter-kits) · [Adding a page](https://docs.keenthemes.com/metronic-react/guides/adding-new-page) · [Layouts](https://docs.keenthemes.com/metronic-react/guides/layouts) · [Routing](https://docs.keenthemes.com/metronic-react/guides/routing)

## Providers, data and authentication

- Inspect the root composition in `App.tsx` and the provider files. The docs describe auth, settings, theme, i18n, tooltips, query state and router context. Keep hooks beneath the providers they consume and create shared instances such as the query client at a stable boundary. [Providers](https://docs.keenthemes.com/metronic-react/guides/providers)
- Prefer the project's query keys, error handling and invalidation patterns for data. Reuse an existing component under `src/components/ui` before adding a registry item. Read the actual TSX exports and types to determine the component props and primitive family. [Components](https://docs.keenthemes.com/metronic-react/getting-started/components) · [ReUI v1](reui-v1.md)
- The documented auth integration uses a Supabase adapter and auth context. Check `src/auth` and the project environment. Preserve session restoration, sign-out, password recovery, callback routes, and access checks on the server or data layer. Only browser-safe configuration belongs in `VITE_*` variables. [Authentication](https://docs.keenthemes.com/metronic-react/guides/authentication)
- For custom auth, inventory the active provider, adapter, routes and user-management dependencies before replacing them. Move dependent hooks and guards to the new provider with equivalent behavior. Remove old modules only after checking callers and only when removal is in scope. [Custom auth](https://docs.keenthemes.com/metronic-react/guides/custom-auth)
- Reuse documented project hooks for viewport/mobile, scroll, body classes, copy, menu and slider behavior where their present signatures fit. For DOM hooks, check listener cleanup and the first render. [Hooks](https://docs.keenthemes.com/metronic-react/guides/hooks)

## Locale, direction and dark mode

Use the existing React Intl message catalogs and the i18n provider for the selected locale. Match the app's `useLanguage()` implementation when setting direction or rendering conditional icons. Verify portal-based controls and nested layouts in RTL. Use the theme provider and resolved mode for theme-dependent images, and use semantic CSS tokens for normal controls. [Internationalization](https://docs.keenthemes.com/metronic-react/guides/internationalization) · [RTL](https://docs.keenthemes.com/metronic-react/guides/rtl) · [Dark mode](https://docs.keenthemes.com/metronic-react/guides/dark-mode) · [Theming and RTL](theme-rtl.md)

## Deployment

Coordinate the Vite build base, React Router basename and host fallback for deep SPA links. For a subpath deploy, verify a direct visit and refresh at a nested route as well as assets loaded from that route. If the config reads a value documented as `VITE_BASE_URL`, inspect how that config gets environment variables during evaluation. Values in Vite environment files may need to be read with Vite's `loadEnv` in the config, while already-exported shell variables can be read from `process.env`. Rebuild when changing the base path. [Deployment](https://docs.keenthemes.com/metronic-react/guides/deployment) · [Vite config](https://vite.dev/config/)

Use the [React documentation index](docs-index.md#metronic-react) for all 17 pages, the [React changelog](https://docs.keenthemes.com/metronic-react/getting-started/changelog) for version history, and the [dependency map](dependencies.md) for supporting libraries.
