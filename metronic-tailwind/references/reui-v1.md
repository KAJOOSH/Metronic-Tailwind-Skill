# ReUI v1

Use [v1.reui.io](https://v1.reui.io/docs) for the generation linked by [Metronic React](https://docs.keenthemes.com/metronic-react/getting-started/components). Inspect a project's local components and registry config first. It can contain customized copies or have moved to another ReUI generation. Match the repository's React, Tailwind, shadcn aliases and existing primitive family.

## Select or add a component

1. Search the local UI folder and neighboring imports. Reuse local code where its props and behavior cover the task. ReUI uses copy-in components, so the version actually used is often the source in the app rather than an entry called `reui` in the lockfile.
2. Locate the component in the [ReUI v1 component APIs](reui-components/index.md). Choose among shared components, Radix UI patterns, Base UI variants and Motion examples. Base UI variants frequently have a `base-*` item ID and their own slots and event props.
3. Open the v1 component page and identify the exact CLI or manual installation item. The default preview and variant examples can be separate registry items. Before adding one, inspect its JSON, npm dependencies, registry dependencies, file targets and aliases. Use the app's package manager and retain local modifications to shared helpers or UI files.
4. For a v1 workflow, keep registry resolution version-specific. The v1 registry guide still shows `https://reui.io/r/{name}.json`. The live v1 host serves v1 items at `https://v1.reui.io/r/{name}.json`. The current unversioned host can return different implementations or lack older item IDs. Some v1 items also embed absolute unversioned URLs in `registryDependencies`. A scoped v1 alias only controls names resolved through the alias. Inspect the dependency chain and use existing local dependencies or the matching v1 files through the manual workflow when it would mix generations. [Registry guide](https://v1.reui.io/docs/registry) · [v1 Data Grid item](https://v1.reui.io/r/data-grid.json) · [Current Data Grid item](https://reui.io/r/data-grid.json)
5. Compose through the local exports and source types. Preserve controlled/uncontrolled state conventions, render/slot APIs, proper labels, first focus and focus return, and the theme used by portalled content.

The v1 [installation guide](https://v1.reui.io/docs/installation) covers Tailwind 4, animation CSS, fonts, icon options and Base UI portal isolation. Add only the dependencies required by the chosen registry item and version. The v1 [MCP guide](https://v1.reui.io/docs/mcp) describes shadcn's optional registry workflow through MCP. Local source, component pages and item JSON can provide the necessary details without MCP.

## Implementation patterns

| Need | Use |
| --- | --- |
| [Data Grid](https://v1.reui.io/docs/data-grid) | The grid composes a TanStack Table v8 instance. Establish the data model, column IDs, row IDs and controlled state first. Choose client row models or server-driven sorting, filtering and pagination in line with the data flow. Check empty/loading behavior, selection across pages, table layout, locking/pinning, resize and DnD before wiring optional controls. |
| [Table](https://v1.reui.io/docs/table) | Use regular table markup and styling for display-only data. Add a grid only if managed interactions are needed. |
| [Radix Combobox example](https://v1.reui.io/docs/combobox) | The v1 page composes Popover and Command. Adapt the correct single, multi-select or form pattern. |
| [Base Combobox](https://v1.reui.io/docs/base-combobox) and [Base Autocomplete](https://v1.reui.io/docs/base-autocomplete) | Use the variant whose underlying Base UI value, filter and keyboard model match the task. Keep remote loading and selection state explicit. |
| [Form](https://v1.reui.io/docs/form) | Preserve field identity, accessible errors and submission behavior. Follow the project's React Hook Form and validation setup when present. |
| [File Upload](https://v1.reui.io/docs/file-upload) | The examples handle file selection and presentation. Connect actual upload, failure, progress and validation to the app's endpoint and data model. |
| [Sortable](https://v1.reui.io/docs/sortable) and [Kanban](https://v1.reui.io/docs/kanban) | Keep stable IDs, keyboard behavior and application persistence. Inspect the item's drag-and-drop dependencies and event contract. |
| [Calendar](https://v1.reui.io/docs/calendar) and [Date Picker](https://v1.reui.io/docs/date-picker) | Separate display locale, app value serialization and selection mode. Preserve trigger semantics and the correct nested overlay behavior. |
| [Filters](https://v1.reui.io/docs/filters) | Map the UI's fields and operators to the data source explicitly. Reset or preserve paging in accordance with the dataset being shown. |
| [Charts](https://v1.reui.io/docs/chart) | Inspect the local Recharts wrapper and chart tokens. Metronic apps may also have an independent ApexCharts integration. |
| Animation | Use the specific Motion example, with reduced motion and readable static content. Scope effects to the host component and preserve cleanup. |

Use [theming and RTL](theme-rtl.md) for semantic variables, dark mode and direction. Review [ReUI v1 changelog](https://v1.reui.io/docs/changelog) for release behavior and [ReUI v1 references](https://v1.reui.io/docs/references) for upstream libraries.
