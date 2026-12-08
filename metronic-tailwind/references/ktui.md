# KTUI runtime and component patterns

## Installation and ownership

- For standalone KTUI, install the scoped package `@keenthemes/ktui` in a working Tailwind project. The npm package publishes `@keenthemes/ktui/styles.css`. Resolve it through the CSS build the project uses. The installation guide's relative unscoped CSS path can differ from the installed package. The HTML Metronic theme already supplies its own CSS integration and typically a bundled global KTUI script. [Installation](https://ktui.io/docs/installation) · [Package manifest](https://github.com/keenthemes/ktui/blob/main/package.json)
- Start with the semantic `kt-*` classes for appearance. Add the page-specific `data-kt-*` attributes and target markup to opt into interaction. CSS-only components such as button, badge, separator and skeleton can render without a JS instance. Active integrations may also have app-owned callbacks and state. [Approach](https://ktui.io/docs/approach)

| Runtime mode | Use |
| --- | --- |
| Global UMD, `dist/ktui.min.js` | The distribution's browser globals and automatic discovery. Appropriate for static HTML already using that bundle. |
| `@keenthemes/ktui/components/<name>` | Import the specific runtime class and initialize it once its markup exists. Verify the available public subpath. |
| `@keenthemes/ktui/core` | Import several classes without opting into automatic initialization on document ready. Version 1.2.7 still registers a browser-side Livewire navigation hook. |
| `@keenthemes/ktui/init-all` | Explicit full-library initialization. Use the export or entrypoint documented for the installed version. |
| `@keenthemes/ktui` | Legacy-compatible root mode with automatic initialization. Keep it when the application relies on that behavior. |

The public import modes were introduced in KTUI 1.2.4. TypeScript examples in older Metronic guides can use source paths. Prefer the installed public exports, use type-only imports for configuration and interfaces, and narrow queried elements and remote payloads before use. [JavaScript](https://ktui.io/docs/javascript) · [TypeScript](https://ktui.io/docs/typescript) · [Changelog](https://ktui.io/docs/changelog)

## Binding and debugging

1. Copy only the needed structure from the relevant page. Confirm the trigger is inside the expected root or points at a unique target. Options, selector attributes, utilities and event subscriptions are component-specific.
2. Choose declarative initialization or manual ownership for a given element. If creating an instance manually, follow the component's lazy or opt-out convention and use its supported instance lookup. Where present, `getInstance` retrieves an existing instance and `getOrCreateInstance` can reuse or construct one. Each component's documentation controls which methods are available.
3. In an SPA or SSR integration, initialize only in the browser after the new DOM mounts. When nodes are replaced, dispose of instances or listeners owned by those nodes using their documented lifecycle. Broad initialization via `KTComponents.init()` is appropriate when intentionally scanning the whole document. Targeted calls reduce duplicate work on route transitions. Check Livewire behavior against the bundled version and existing persistence hooks.
4. For interactions that render but fail after navigation, inspect the instance, its original root, event registration and replaced targets. For clipping or incorrect placement check direction, the scroll container and overlay stacking. Use the exact documented configuration for the owning component.

## Complex components

### DataTable

Identify local HTML/data mode versus remote mode. Use the correct table root, headers, column identifiers and the matching controls for row selection, paging, info and size. For remote mode inspect the installed request and response config before wiring a server. Keep pagination, sort, search and filter semantics consistent with the dataset being shown. Use unique state namespaces per table where persistence is enabled. Choose deliberate selection semantics when the visible page changes, especially with remote data or bulk actions. Reuse an existing instance for reload and reconcile loading, error and empty states. Use text/safe nodes for untrusted cell values when supplying custom renderers. For locked columns and rows, fixed layout, multi-row headers or programmatic control, check the feature release and follow its own example. [DataTable](https://ktui.io/docs/datatable) · [Changelog](https://ktui.io/docs/changelog)

### Advanced Select

Keep the underlying field, accessible label, native form name and original selected values in sync with the enhanced UI. Choose the supported single, multiple or tags mode, and follow the version's documented search and remote options. Match remote search field names and value/label mapping to the real response. Follow the modal example for dropdown container, placement and z-index. Check keyboard navigation and any app listeners against the installed event API. For custom templates use safe text or sanitized content with user-controlled values. [Select](https://ktui.io/docs/select)

### Forms and feedback

| Feature | Integration cue |
| --- | --- |
| [Pin Input](https://ktui.io/docs/pin-input) | Keep the cell inputs keyboard- and paste-friendly. Use the component's named hidden input for full-value form submission when needed. Use a valid mobile input mode and add an OTP hint where appropriate. |
| [Input Number](https://ktui.io/docs/input-number) | Keep the native numeric field and bounds. Choose wrapper or input root and wire optional decrement/increment buttons within the documented structure. |
| [Range Slider](https://ktui.io/docs/range-slider) | Use the native single-thumb range input. Match min/max/step, connect optional value output, and use the component API to keep output and track fill synchronized. |
| [Image Input](https://ktui.io/docs/image-input) | Separate client preview, removal/revert and the actual submitted file. Preserve multipart submission and server-side validation. |
| [Repeater](https://ktui.io/docs/repeater) | Wire add, template and delete targets. Initialize newly added fields that need behavior and keep IDs and field names appropriate to the form. |
| [Rating](https://ktui.io/docs/rating) | Choose editable or read-only behavior, keep any input and visual score in sync, and use the documented event for changes. |
| [Clipboard](https://ktui.io/docs/clipboard) | Use a known source and target. Keep failure feedback and handle cut only on editable inputs. |
| [Toast](https://ktui.io/docs/toast) | Use the existing notification conventions. Check progress, dismissal, action/cancel, timing and accessibility options as needed. |
| [Toggle Password](https://ktui.io/docs/toggle-password) | Preserve the input name and value when toggling visibility. Keep the action accessible and use a non-submit button inside forms. |

### Overlays, navigation and layout

- [Modal](https://ktui.io/docs/modal) and [Drawer](https://ktui.io/docs/drawer) have distinct backdrop, scrolling, focus and placement patterns. Use the component's supported trigger and close controls. Preserve labels, keyboard dismissal, and focus return.
- [Dropdown](https://ktui.io/docs/dropdown), [Context Menu](https://ktui.io/docs/context-menu) and [Tooltip](https://ktui.io/docs/tooltip) differ in the events and roots that open them. Verify clipping and focus for nested menus or placement inside another overlay.
- [Tabs](https://ktui.io/docs/tabs), [Accordion](https://ktui.io/docs/accordion), [Collapse](https://ktui.io/docs/collapse) and [Stepper](https://ktui.io/docs/stepper) maintain different active state. For programmatic selection use the documented argument types and synchronize the actual visible panel.
- [Scrollable](https://ktui.io/docs/scrollable), [Scrollspy](https://ktui.io/docs/scrollspy), [Scrollto](https://ktui.io/docs/scrollto) and [Sticky](https://ktui.io/docs/sticky) need the correct scroll container. [Reparent](https://ktui.io/docs/reparent) moves existing DOM at breakpoints, so check which component owns the element before introducing framework rerenders. [Carousel](https://ktui.io/docs/carousel) supports keyboard, drag, snap, thumbnails, autoplay and RTL through its own markup and options.

Find all 29 runtime entries, their methods, configuration keys, selectors, events, and the 22 style-only modules in the [KTUI component and module inventory](ktui-components/index.md). The [public documentation index](docs-index.md#ktui) links the official examples. For feature availability use the [KTUI changelog](https://ktui.io/docs/changelog) and installed package.
