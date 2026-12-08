# Dependency and API ownership

## Editions and update sources

| Surface | Dependency to look for | Version evidence |
| --- | --- | --- |
| Metronic 9 Tailwind HTML | Tailwind CSS, Metronic HTML core, KTUI styles and JavaScript. The source distribution builds assets with Tailwind CLI and Webpack. | Lockfile, installed theme/bundle and the [HTML changelog](https://keenthemes.com/metronic/tailwind/docs/changelog). The [HTML reference table](https://keenthemes.com/metronic/tailwind/docs/getting-started/references) includes older dependency pins. |
| Standalone KTUI | `@keenthemes/ktui`. KTUI 1.2.7 declares Popper as its runtime npm dependency. Tailwind is the styling foundation and Lucide appears in examples. | [Versioned npm metadata](https://registry.npmjs.org/@keenthemes%2fktui/1.2.7) · [KTUI references](https://ktui.io/docs/references) · [KTUI changelog](https://ktui.io/docs/changelog) |
| Metronic React | React, TypeScript, Vite, Tailwind, React Router and ReUI, with Radix primitives in the documented Metronic React UI. | Installed lockfile, component imports, [components guide](https://docs.keenthemes.com/metronic-react/getting-started/components) and [React references](https://docs.keenthemes.com/metronic-react/getting-started/references). |
| ReUI v1 | Source files copied via shadcn registry or manually. Dependencies vary per item and variant. Includes shared, Radix, Base UI and animated components. | Item JSON, local imports and [v1 changelog](https://v1.reui.io/docs/changelog). [Resolve v1 items](reui-v1.md#select-or-add-a-component). |
| Metronic Next.js | Separate React/App Router edition with ReUI. Determine the version, auth/database integration, and server/client split from the Next.js project. | [Metronic Next.js docs](https://docs.keenthemes.com/metronic-nextjs) |
| Metronic 8 and older HTML | Identify Bootstrap-based Metronic 8 or historical Tailwind HTML before applying current APIs. | [Metronic edition selector](https://keenthemes.com/metronic/docs) · [Historical HTML docs](https://keenthemes.com/metronic/tailwind/docs-legacy/) |

## HTML feature dependencies

- Metronic HTML [Date Picker](https://keenthemes.com/metronic/tailwind/docs/components/date-picker), [Color Picker](https://keenthemes.com/metronic/tailwind/docs/components/color-picker) and [Sortable](https://keenthemes.com/metronic/tailwind/docs/components/sortable) respectively refer to [Vanilla Calendar Pro](https://vanilla-calendar.pro/), [Pickr](https://github.com/Simonwep/pickr) and [SortableJS](https://sortablejs.github.io/Sortable/). Follow Metronic's wrapper for bundled DOM/API behavior, then consult the installed upstream library when changing underlying configuration.
- Optional vendor integrations include ApexCharts, FullCalendar, TinyMCE, Dropzone, Canvas Confetti, Leaflet with optional Esri helpers, DataTables.net with optional jQuery/FixedHeader depending on the integration, and KeenIcons. The vendor build also documents Prism.js. Use the actual asset list in `webpack.vendors.js` and the [plugin pages](docs-index.md#metronic-tailwind-html). Load a plugin only for pages that need it.
- The HTML wrappers and [HTML changelog](https://keenthemes.com/metronic/tailwind/docs/changelog) identify when behavior moved to KTUI. Current Clipboard markup uses `KTClipboard`. A legacy installation may still use Clipboard.js.

## React features and registry dependencies

| Area | Inspect when the feature uses it |
| --- | --- |
| Styling and icons | Tailwind CSS, CVA, clsx, tailwind-merge, tw-animate-css, Lucide React and optional Remix Icons. Components can ship a shared `cn` helper. Preserve the app's local implementation. |
| Primitives | ReUI v1 items can use `radix-ui`, granular Radix packages, or `@base-ui-components/react`. Verify package and prop names against the v1 item and local source before borrowing code from newer Base UI or ReUI docs. |
| State and requests | TanStack Query for cached server state and Axios where the app uses it. React Router owns route state. |
| Auth | Supabase in the documented Metronic React setup, with adapter replacement described in the [custom-auth guide](https://docs.keenthemes.com/metronic-react/guides/custom-auth). Match the project's real auth and backend. |
| Localization and appearance | React Intl and the theme provider (the React dark-mode guide references next-themes). ReUI v1 documents Radix DirectionProvider for Radix RTL behavior. |
| Forms and command controls | React Hook Form, Zod or Yup, cmdk, and react-phone-number-input where the chosen implementation requires them. |
| Tables, filters and charting | TanStack Table for ReUI Data Grid. Check whether a chart uses Recharts or ApexCharts and which theme/option format corresponds to it. |
| Dragging, animation and layout | dnd-kit, Motion or framer-motion, Embla Carousel, react-resizable-panels, Vaul and Headless Tree, according to the selected item. |
| Date and notifications | React DayPicker and date-fns where required by calendar code. Check whether notifications use Sonner or the selected primitive's own toast. |

Use the [ReUI v1 catalog](reui-catalog.md) for individual registry item IDs and the [v1 credits](https://v1.reui.io/docs/references) for additional upstream docs. Registry dependencies can be absolute URLs, so inspect their generation independently of the direct item's alias. Determine transitive npm version pins from the project's resolved lockfile.

## Table ownership

| If the project uses | Follow |
| --- | --- |
| Native HTML or JSX table | Keep ordinary table markup and the app's theme classes. |
| HTML root with `data-kt-datatable` | [KTUI DataTable](https://ktui.io/docs/datatable). Confirm page size, state, sort, filter and data contracts for local or remote mode. |
| `DataTable` constructor or DataTables.net assets | [Metronic DataTables.net integration](https://keenthemes.com/metronic/tailwind/docs/plugins/datatables-net). Confirm its own server protocol, ordering and redraw behavior. |
| React `DataGrid` using a TanStack table instance | [ReUI v1 Data Grid](https://v1.reui.io/docs/data-grid). Follow the local component props and TanStack controlled state. |
