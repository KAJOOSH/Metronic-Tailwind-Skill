# Metronic React module and component routing

The public Vite documentation describes the starter kit shell, the application modules below and the ReUI v1 component foundation. File names shown here are entry points evidenced in the public guides. Demo editions can move or split these modules. When a project is available, determine its exact internal inventory from its imports and route tree. This reference remains usable without the licensed Metronic download.

## Application shell

| Area | Entry points and components | What to trace |
| --- | --- | --- |
| Bootstrap | `App.tsx`, Vite entry and package manifest | CSS root, settings, auth, locale, React Query and router provider order. [Setup](https://docs.keenthemes.com/metronic-react/getting-started/installation) |
| Routing | `src/routing/app-routing.tsx`, `app-routing-setup.tsx`, `useRoutes`, `useProgress`, nested routes and `Outlet` | Route group, layout, dynamic params, auth guard, fallback and navigation state. [Routing](https://docs.keenthemes.com/metronic-react/guides/routing) |
| Starter layout | `src/components/layouts/` or `src/layouts/`, layout-level context | Header, sidebar menu, sidebar header, toolbar, breadcrumb, desktop and mobile mega menus, footer and main content. Reuse the current layout's slots and breakpoints. [Starter kits](https://docs.keenthemes.com/metronic-react/getting-started/starter-kits) |
| Dashboard layout | Demo1, Demo2 and Demo3 layouts in the guide, including vertical and top navigation patterns | Confirm the selected layout and its own menu config, viewport hooks and settings. Add pages within its nested layout and content wrapper. [Layouts](https://docs.keenthemes.com/metronic-react/guides/layouts) |
| Auth or branded auth shell | `src/layouts/auth`, `src/layouts/auth-branded` or the included auth layout equivalents | Use a public auth route group, preserve return-to navigation, and reuse its label, focus and brand conventions. [Layouts](https://docs.keenthemes.com/metronic-react/guides/layouts) |
| Error shell | `src/errors/error-routing.tsx`, Error Layout, 404 and 500 pages | Keep route misses, app errors, and data fetch failures at their appropriate boundaries. [Routing](https://docs.keenthemes.com/metronic-react/guides/routing) |
| Pages | `src/pages`, feature exports, route declarations and sidebar menu config | Add the page component, optional barrel export, intended route group and navigation entry. Keep the public and protected layouts consistent. [Adding a page](https://docs.keenthemes.com/metronic-react/guides/adding-new-page) |
| Shared UI | `src/components/ui` and shared components | Inspect the local exports and JSX prop types. Use the [ReUI v1 family references](reui-components/index.md) for all documented shared, Radix, Base UI and animated components. |

## Providers and hooks

| Module | Documented contracts |
| --- | --- |
| Auth provider and context | `AuthProvider`, `useAuthContext` or the installed auth hook. Track current user, session recovery, loading, login, registration, logout, reset flow, verification and profile. [Authentication](https://docs.keenthemes.com/metronic-react/guides/authentication) |
| Supabase adapter | `src/auth/adapters/supabase-adapter.ts`, `src/auth/providers/supabase-provider.tsx`, `auth-routes.tsx`, `auth-routing.tsx` and `require-auth.tsx`. Keep the gateway, context, shell and protected routes aligned. [Authentication](https://docs.keenthemes.com/metronic-react/guides/authentication) |
| Custom auth and user management | The guide describes replacing the adapter/provider, removing obsolete Supabase integration, and reviewing the user-management module and pages. Authorize data operations in the service or backend. Preserve routes, auth redirects and UI states that the replacement still uses. [Custom auth](https://docs.keenthemes.com/metronic-react/guides/custom-auth) |
| Settings provider | `useSettings` and the layout's stored settings. Check the setting key and actions that control sidebar, layout or other persisted state. [Providers](https://docs.keenthemes.com/metronic-react/guides/providers) |
| Theme provider | `useTheme`, configured theme mode and resolved light/dark mode. Keep Tailwind's dark selector and chart/image variants aligned. [Dark mode](https://docs.keenthemes.com/metronic-react/guides/dark-mode) |
| Locale and direction | `I18nProvider`, `useLanguage` or `useLang` depending on the project, `useIntl`, message catalogs and Language Selector. Check the root direction and nested or portalled controls. [Internationalization](https://docs.keenthemes.com/metronic-react/guides/internationalization) · [RTL](https://docs.keenthemes.com/metronic-react/guides/rtl) |
| Query and data providers | `QueryProvider`/`QueryClientProvider`, `useQuery` and `useMutation`. Follow app query keys, invalidation, loading and retry contracts. Retain the source-of-truth data model when adding a grid. [Providers](https://docs.keenthemes.com/metronic-react/guides/providers) |
| Document and tooltip providers | `HelmetProvider` and `TooltipsProvider` appear in the provider guide. Confirm where document metadata and shared overlay delay are configured. [Providers](https://docs.keenthemes.com/metronic-react/guides/providers) |
| Viewport and document hooks | `useViewport`, `useIsMobile`, `useScrollPosition`, `useBodyClass` and `useMounted`. Reuse the local cleanup and rendering conventions. [Hooks](https://docs.keenthemes.com/metronic-react/guides/hooks) |
| Interaction hooks | `useCopyToClipboard`, `useMenu` and `useSliderInput`. Check actual options, controlled state and browser behavior against local code. [Hooks](https://docs.keenthemes.com/metronic-react/guides/hooks) |
| Deploy and assets | `vite.config.ts`, `VITE_BASE_URL` where present, router basename and static host SPA fallback. [Deployment](https://docs.keenthemes.com/metronic-react/guides/deployment) |

## Public concept modules

These are Vite application examples linked from the [Metronic React changelog](https://docs.keenthemes.com/metronic-react/getting-started/changelog). Start with the concept's domain components and route or feature boundary, then follow the local ReUI imports for the primitive APIs.

| Concept | Component responsibilities to locate |
| --- | --- |
| [AI](https://keenthemes.com/metronic/concepts/vite/ai) | Conversation navigation, prompt input, message rendering and request state. |
| [Calendar](https://keenthemes.com/metronic/concepts/vite/calendar) | Calendar views, date/date-range state, event details, editing and timezone or locale behavior. |
| [CRM](https://keenthemes.com/metronic/concepts/vite/crm-app) | Domain lists or pipelines, record detail, filters and record actions. |
| [Mail](https://keenthemes.com/metronic/concepts/vite/mail) | Mailbox navigation, list/detail split, thread state and compose actions. |
| [Real estate](https://keenthemes.com/metronic/concepts/vite/real-estate) | Listing state, search and filters, card/detail presentation and asset handling. |
| [Store inventory](https://keenthemes.com/metronic/concepts/vite/store-inventory) | Catalog or stock data, tables, filtering, row actions and detail/edit forms. |
| [To-do](https://keenthemes.com/metronic/concepts/vite/todo) | Item list or board ordering, task filters, forms and persistence. |

The starter-kit guide describes an earlier set of 14 layouts. The React changelog links public previews for layouts 1–39 across releases. Match the user's starter kit and use its specific layout files. The [first public layout](https://keenthemes.com/metronic/starter-kits/vite/layout-1) and the [later layout 39](https://keenthemes.com/metronic/starter-kits/vite/layout-39) use the same published preview URL scheme.

## Exact local edition lookup

If asked about every internal module in a licensed project, build the local inventory across source roots and workspaces. Include route-only or lazy components as well as exported components. Track each page to its routes, layout, providers, domain features and shared UI. Search exports, aliases and generated route manifests before assuming unused-looking components are absent. Identify app-owned widgets separately from local copies of ReUI primitives. For API work, read the local JSX prop types, implementation and any inherited primitive contract. The public guides cannot establish which licensed demo files or local modifications a given checkout includes.
