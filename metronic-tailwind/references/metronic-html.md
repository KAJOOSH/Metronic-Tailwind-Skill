# Metronic Tailwind HTML

## Distribution and assets

- Identify the demo, HTML distribution and version first. The docs describe source under `src/core`, `src/app`, `src/css` and `src/vendors`, with compiled pages under `dist/html` and assets under `dist/assets`. Some starter kits serve the compiled folder directly. Choose the licensed source package when a change requires rebuilding. [File structure](https://keenthemes.com/metronic/tailwind/docs/getting-started/file-structure)
- Use the project's existing package manager and scripts. The HTML demo documents `build` for the full build, `build:js`, `build:css`, `build:css:watch` and `build:prod`. Confirm each script in the installed package before invoking it. Tailwind CLI takes `src/css/styles.css` to `dist/assets/css/styles.css`. Webpack builds `core.bundle.js` and the layout or page bundles. `webpack.vendors.js` copies or bundles vendor files. If moving the output, align the CSS destination, JS/vendor destinations and served base path. [Installation](https://keenthemes.com/metronic/tailwind/docs/getting-started/installation) · [Webpack](https://keenthemes.com/metronic/tailwind/docs/customization/webpack)
- Use the demo's head and footer as the asset contract. Vendor CSS that the theme overrides precedes the core stylesheet. The core script, KTUI bundle, optional vendor scripts and page/layout scripts must be available in the order the installed demo expects. Avoid loading an npm copy in a module when an equivalent global bundle already owns the same elements. [JavaScript](https://keenthemes.com/metronic/tailwind/docs/customization/javascript)
- For partial builds, include actual template and vendor class sources in Tailwind. A missing utility or variant in production often points to an omitted source or a class assembled from strings. Rebuild the generated CSS from the source entry. [Optimization](https://keenthemes.com/metronic/tailwind/docs/customization/optimization)

## Layouts and lifecycle

- Start with a layout or empty page for the chosen demo. Keep required wrappers, layout classes, sidebar and header IDs, and initialization while replacing page content. Where one app uses several demos, scope layout JS, CSS and navigation to the active demo. [Starter kits](https://keenthemes.com/metronic/tailwind/docs/getting-started/starter-kits) · [Multi-demo](https://keenthemes.com/metronic/tailwind/docs/getting-started/multi-demo)
- The HTML core and KTUI have different responsibilities. A global render may use `KTDom.ready` and `KTComponents.init()`, while a starter kit can expose a differently named core export from its SPA entrypoint. Inspect the actual exports and layout initializer before binding either one. For route changes or partial renders, wait for the new DOM, initialize the needed components, and preserve persisted component instances. [Metronic JavaScript](https://keenthemes.com/metronic/tailwind/docs/customization/javascript) · [KTUI JavaScript](https://ktui.io/docs/javascript)
- Typical unresponsive-component checks in order are missing bundle, markup/target mismatch, initialization timing, stale references after replacement, then duplicate listeners. For overlays, also inspect clipping ancestors, backdrop placement and z-index. Check the visible state after a second navigation as well as a fresh load.

| Integration | Where the implementation differs |
| --- | --- |
| [Vue](https://keenthemes.com/metronic/tailwind/docs/getting-started/integration/vue) | The guide copies theme source and media, imports styles and KTUI, and wires core plus demo layout. Wait for mounted DOM or the router view's next update before initializing DOM components. |
| [Angular](https://keenthemes.com/metronic/tailwind/docs/getting-started/integration/angular) | Current guide serves compiled assets from `public/assets` and registers them in Angular configuration. For component-local initialization, inspect `ngAfterViewInit` and the actual globals. |
| [Laravel](https://keenthemes.com/metronic/tailwind/docs/getting-started/integration/laravel) | Preserve Blade partials, layout structure, Laravel asset URLs, and the division between Vite app files and prebuilt theme assets. |
| [Laravel Livewire](https://keenthemes.com/metronic/tailwind/docs/getting-started/integration/laravel-livewire) | Inspect persisted elements and the installed Livewire and KTUI navigation hooks. A current KTUI build can handle navigation automatically. Use a single owner and initialize missing instances for affected fragments. |
| [ASP.NET Core](https://keenthemes.com/metronic/tailwind/docs/getting-started/integration/asp.net-core) | Combine static asset serving from `wwwroot` with Razor layouts and synchronized CSS, JS and vendor build destinations. |
| [Blazor Server](https://keenthemes.com/metronic/tailwind/docs/getting-started/integration/blazor-server) | Load assets through the host layout. Invoke browser initialization through interop after interactive render when the changed DOM exists. Guard against repeated initialization across renders. |
| [Flask](https://keenthemes.com/metronic/tailwind/docs/getting-started/integration/flask) | The guide uses an application factory, blueprints, Jinja layouts and shared partials. Resolve theme assets through the configured static endpoint. |
| [Django](https://keenthemes.com/metronic/tailwind/docs/getting-started/integration/django) | Follow the chosen settings, templates and URL split. Use Django static paths and keep static collection consistent with deployed files. |
| [Symfony](https://keenthemes.com/metronic/tailwind/docs/getting-started/integration/symfony) | Follow the existing AssetMapper or asset pipeline, Twig partials, and separate layout-specific navigation and wrappers. |
| [Rails](https://keenthemes.com/metronic/tailwind/docs/getting-started/integration/rails) | Resolve theme assets through the Rails asset pipeline and its production precompilation. Initialize replaced markup after navigation when the app uses Turbo. |

[Composer](https://keenthemes.com/metronic/tailwind/docs/composer) is a separate Metronic tool for assembling reusable HTML and generating static pages. Use its preparation, configuration and generation steps only for a project that already uses it or requests it.

## Metronic-owned examples and extensions

| Feature | Implementation cue |
| --- | --- |
| [Menu](https://keenthemes.com/metronic/tailwind/docs/components/menu) | Use `KTMenu` for the documented nested navigation. Select accordion or dropdown items by the intended interaction. Verify activation, placement, trigger, offset, overflow and modal integration against the chosen example. |
| [Date Picker](https://keenthemes.com/metronic/tailwind/docs/components/date-picker) | Follow `KTDatePicker` markup and the selected mode. Check selection versus display format, locale, date bounds, time behavior and the app's date/time serialization. Use the modal example for placement problems. |
| [Color Picker](https://keenthemes.com/metronic/tailwind/docs/components/color-picker) | Follow `KTColorPicker` for input mode, swatches and output format. Verify alpha handling if converting or persisting values. |
| [Sortable](https://keenthemes.com/metronic/tailwind/docs/components/sortable) | Use the installed `KTSortable` wrapper, with handles, shared groups or nested lists as required. Persist order by stable IDs and use the documented event for completed reorder. |
| [Rating](https://keenthemes.com/metronic/tailwind/docs/components/rating) | Match the Metronic display or input variant. Consult [KTUI Rating](https://ktui.io/docs/rating) when the task needs the interactive API. |
| [KeenIcons](https://keenthemes.com/metronic/tailwind/docs/plugins/keenicons) | Use the existing icon style family and stylesheet/font assets. Add an accessible name to icon-only actions. |
| [ApexCharts](https://keenthemes.com/metronic/tailwind/docs/plugins/apexcharts) | Load chart assets first. Match the chart-type example and update or destroy the instance with its host. |
| [Clipboard](https://keenthemes.com/metronic/tailwind/docs/plugins/clipboard) | Current HTML examples use `KTClipboard`. Check the installed version for legacy Clipboard.js when maintaining an older build. Cut is for editable fields. |
| [FullCalendar](https://keenthemes.com/metronic/tailwind/docs/plugins/fullcalendar) | Use its own view, event and interaction APIs. Keep app event persistence and any detail modal outside the calendar's internal state. |
| [TinyMCE](https://keenthemes.com/metronic/tailwind/docs/plugins/tinymce) | Include the editor and required skin/plugins. Synchronize editor content with form submission and remove the instance before replacing its host. |
| [Dropzone](https://keenthemes.com/metronic/tailwind/docs/plugins/dropzone) | Pick manual or automatic upload. Match the actual endpoint, headers, field name, server validation and preview lifecycle. |
| [Canvas Confetti](https://keenthemes.com/metronic/tailwind/docs/plugins/canvas-confetti) | Load the browser script only where used, respect reduced motion and avoid continuous effects after navigation. |
| [Leaflet](https://keenthemes.com/metronic/tailwind/docs/plugins/leaflet) | Reserve map height, preserve tile attribution, and update size after its container becomes visible. Use bundled Esri support only where the project needs it. |
| [DataTables.net](https://keenthemes.com/metronic/tailwind/docs/plugins/datatables-net) | Initialize the DataTables library directly with the theme's stylesheet. Match its server protocol and load FixedHeader separately if used. |

Use the [52-component Metronic HTML reference](metronic-html-components.md) for the owner and implementation details of every public component page. Use the [official license guide](https://keenthemes.com/metronic/tailwind/docs/getting-started/license) for questions about distribution of the commercial theme.
