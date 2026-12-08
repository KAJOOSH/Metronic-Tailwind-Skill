# KTUI 1.2.7 component and module inventory

The [KTUI documentation](https://ktui.io/docs) and [released npm package](https://registry.npmjs.org/@keenthemes%2fktui/1.2.7) have different boundaries. This inventory covers the entire 51-directory component tree of the release, including 29 runtime entries and 22 style-only directories. The public documentation entries are all reachable through the linked references and the [site index](../docs-index.md#ktui).

## Runtime references

- [Overlays and disclosure](overlays.md) includes Accordion, Collapse, Context Menu, Dismiss, Drawer, Dropdown, Modal, Tabs, Toast, Toggle and Tooltip.
- [Navigation and page behavior](navigation.md) includes Carousel, Reparent, Scrollable, Scrollspy, Scrollto, Stepper, Sticky and Theme Switch.
- [Fields and feedback](fields.md) includes Clipboard, Image Input, Input Number, PIN Input, Range Slider, Rating, Repeater and Toggle Password.
- [DataTable and Select](data.md) includes typed contracts, controls, events and internal modules.
- [Style-only components](styles.md) covers all 22 CSS-only modules, including Form, Label, Popover and Table, which have no dedicated sidebar entry.

## Shared runtime

Helpers and the base component are implementation modules. Use the supported package entrypoints and public classes for imports. Read these symbols when diagnosing configuration, events or instance ownership.

- `components/component.ts` contains `KTComponent` and `dispose`, `on`, `off`, `getOption`, `getElement`. Its instance callbacks and browser events are separate subscription channels.
- The root package has core, full-init and legacy paths. The verified 1.2.7 core also registers a browser-only Livewire navigation hook. Check whether a framework integration already owns that event.
- The historical [Slider](https://ktui.io/docs/slider) page and [Range Slider](fields.md#range-slider) have different coverage. Use the latter for runtime options and examples.
