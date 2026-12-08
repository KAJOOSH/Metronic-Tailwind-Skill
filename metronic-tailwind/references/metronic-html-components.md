# Metronic Tailwind HTML components

This reference covers the 52 public HTML component pages and their implementation owners. Use the link on each row for the Metronic page. For delegated components, use the [KTUI runtime inventory](ktui-components/index.md) or [style inventory](ktui-components/styles.md) for methods, configuration keys, selectors, events and CSS classes. A component name in a demo does not imply a matching runtime constructor.

## Base components

| Component | Owner and integration |
| --- | --- |
| [Accordion](https://keenthemes.com/metronic/tailwind/docs/components/accordion) | `KTAccordion`. Use distinct header and panel relationships. Choose single or multiple open behavior. |
| [Alert](https://keenthemes.com/metronic/tailwind/docs/components/alert) | KTUI Alert styles. Compose Dismiss if the alert must be closable. |
| [Avatar](https://keenthemes.com/metronic/tailwind/docs/components/avatar) | KTUI Avatar styles. Compose fallback, grouped people, presence and badge variants. |
| [Badge](https://keenthemes.com/metronic/tailwind/docs/components/badge) | KTUI Badge styles. Use labels for status and native actions for removals. |
| [Kbd](https://keenthemes.com/metronic/tailwind/docs/components/kbd) | KTUI Kbd styles for key labels. Keyboard shortcuts themselves belong to the app. |
| [Button](https://keenthemes.com/metronic/tailwind/docs/components/button) | KTUI Button styles on native buttons or links. Declare the button's form type. |
| [Button Group](https://keenthemes.com/metronic/tailwind/docs/components/button-group) | Grouped Button markup. Use Toggle Group or a native choice control when the group also needs selection state. |
| [Card](https://keenthemes.com/metronic/tailwind/docs/components/card) | KTUI Card styles and layout. The application owns card data and actions. |
| [Carousel](https://keenthemes.com/metronic/tailwind/docs/components/carousel) | `KTCarousel`. Pick slide layout, controls, navigation, thumbnails and autoplay settings from the matching example. |
| [Collapse](https://keenthemes.com/metronic/tailwind/docs/components/collapse) | `KTCollapse` for a single show/hide region and its state changes. |
| [DataTable](https://keenthemes.com/metronic/tailwind/docs/components/datatable) | `KTDataTable`. Configure local/remote data and stable keys before pagination, filters, selection or column locking. |
| [Dismiss](https://keenthemes.com/metronic/tailwind/docs/components/dismiss) | `KTDismiss`. Choose whether to hide or remove a target. |
| [Drawer](https://keenthemes.com/metronic/tailwind/docs/components/drawer) | `KTDrawer` for screen-edge overlays. Check responsive direction, scroll, backdrop and focus. |
| [Dropdown](https://keenthemes.com/metronic/tailwind/docs/components/dropdown) | `KTDropdown` for a trigger and floating menu. Check offset, placement and scroll containers. |
| [Link](https://keenthemes.com/metronic/tailwind/docs/components/link) | KTUI Link styles on a semantic navigation or download link. |
| [Modal](https://keenthemes.com/metronic/tailwind/docs/components/modal) | `KTModal`. Preserve unique triggers, accessible dialog labelling, initial focus, close controls and focus return. |
| [Progress](https://keenthemes.com/metronic/tailwind/docs/components/progress) | KTUI Progress presentation. Keep the visual value and programmatic progress in sync. |
| [Rating](https://keenthemes.com/metronic/tailwind/docs/components/rating) | Metronic displays decimal, integer and input variants. `KTRating` owns editable KTUI behavior where configured. |
| [Reparent](https://keenthemes.com/metronic/tailwind/docs/components/reparent) | `KTReparent` moves an existing node. Check both container state and event bindings after resize. |
| [Advanced Select](https://keenthemes.com/metronic/tailwind/docs/components/select) | `KTSelect`. Preserve the underlying field value and name for tags, remote values and templates. |
| [Scrollable](https://keenthemes.com/metronic/tailwind/docs/components/scrollable) | `KTScrollable` with a constrained container. Check fixed headers and overlays that clip the panel. |
| [Separator](https://keenthemes.com/metronic/tailwind/docs/components/separator) | KTUI Separator styles for orientation, inset and embedded labels. |
| [Skeleton](https://keenthemes.com/metronic/tailwind/docs/components/skeleton) | KTUI Skeleton styles. Match the size and shape of loaded content. |
| [Table](https://keenthemes.com/metronic/tailwind/docs/components/table) | Native table markup with KTUI Table styles. Use the DataTable guide when adding interactive behavior. |
| [Theme Switch](https://keenthemes.com/metronic/tailwind/docs/components/theme-switch) | `KTThemeSwitch`. Keep the switch and initial script on the same mode preference. |
| [Toggle](https://keenthemes.com/metronic/tailwind/docs/components/toggle) | `KTToggle` for visibility and appearance behavior on a targeted element. |
| [Toast](https://keenthemes.com/metronic/tailwind/docs/components/toast) | `KTToast` for notifications, optional actions, placement, timing and live announcements. |
| [Tooltip](https://keenthemes.com/metronic/tailwind/docs/components/tooltip) | `KTTooltip` for a trigger and content. Follow the rich-content example for popover styling. |

## Navigation

| Component | Owner and integration |
| --- | --- |
| [Menu](https://keenthemes.com/metronic/tailwind/docs/components/menu) | Metronic `KTMenu`. Menu nodes can be links, accordion or dropdown items. See the [wrapper notes](#metronic-runtime-extensions). |
| [Breadcrumb](https://keenthemes.com/metronic/tailwind/docs/components/breadcrumb) | KTUI Breadcrumb styles. The router or server renders the hierarchy and current location. |
| [Pagination](https://keenthemes.com/metronic/tailwind/docs/components/pagination) | KTUI Pagination styles with app-owned page state or native links. |
| [Scrollspy](https://keenthemes.com/metronic/tailwind/docs/components/scrollspy) | `KTScrollspy` tracks which section is visible. Use the same scroll context as the sections. |
| [Scrollto](https://keenthemes.com/metronic/tailwind/docs/components/scrollto) | `KTScrollto` moves to a target. Account for fixed headers and actual scroll context. |
| [Stepper](https://keenthemes.com/metronic/tailwind/docs/components/stepper) | `KTStepper` handles navigation and display. The app owns step validation and submission. |
| [Sticky](https://keenthemes.com/metronic/tailwind/docs/components/sticky) | `KTSticky`. Check the actual scroll parent, offset and release target. |
| [Tabs](https://keenthemes.com/metronic/tailwind/docs/components/tabs) | `KTTabs`. Match each trigger to a panel. Use a button element where the installed programmatic API expects one. |

## Forms

| Component | Owner and integration |
| --- | --- |
| [Date Picker](https://keenthemes.com/metronic/tailwind/docs/components/date-picker) | Metronic `KTDatePicker` wrapper for date/time selection and popup placement. |
| [Color Picker](https://keenthemes.com/metronic/tailwind/docs/components/color-picker) | Metronic `KTColorPicker` wrapper. Choose the supported output color format and alpha handling. |
| [Drag and Drop](https://keenthemes.com/metronic/tailwind/docs/components/sortable) | Metronic `KTSortable` for reordering, grouped lists and nesting. |
| [Checkbox](https://keenthemes.com/metronic/tailwind/docs/components/checkbox) | Native checkbox plus KTUI styles. Set indeterminate on the DOM property when required. |
| [File Input](https://keenthemes.com/metronic/tailwind/docs/components/file-input) | Native file input with KTUI field styles. Keep server-side validation separate from browser file filtering. |
| [Image Input](https://keenthemes.com/metronic/tailwind/docs/components/image-input) | `KTImageInput` handles previews and removal controls. The form owns the actual file submission. |
| [PIN Input](https://keenthemes.com/metronic/tailwind/docs/components/pin-input) | `KTPinInput` handles cells, paste and a combined form value. |
| [Input](https://keenthemes.com/metronic/tailwind/docs/components/input) | KTUI input styles on the suitable native field. Keep the label, disabled state and validation associated. |
| [Input Group](https://keenthemes.com/metronic/tailwind/docs/components/input-group) | KTUI combined field/addon styles. Preserve control names and supplemental descriptions. |
| [Radio](https://keenthemes.com/metronic/tailwind/docs/components/radio) | Native same-name radio items with KTUI styles. |
| [Repeater](https://keenthemes.com/metronic/tailwind/docs/components/repeater) | `KTRepeater` clones form entries and removes them. Scope generated keys and bind any nested widgets. |
| [Switch](https://keenthemes.com/metronic/tailwind/docs/components/switch) | Checkbox-based KTUI Switch appearance. Keep the actual checked state synchronized. |
| [Slider](https://keenthemes.com/metronic/tailwind/docs/components/slider) | Native range and, when needed, `KTRangeSlider` with output and track fill. Use the maintained [range-slider guide](https://ktui.io/docs/range-slider) for implementation. |
| [Textarea](https://keenthemes.com/metronic/tailwind/docs/components/textarea) | Native multiline control styled by KTUI. Maintain label, read-only and validation states. |
| [Toggle Password](https://keenthemes.com/metronic/tailwind/docs/components/toggle-password) | `KTTogglePassword` controls visibility while retaining the same submitted value. |
| [Toggle Group](https://keenthemes.com/metronic/tailwind/docs/components/toggle-group) | KTUI group styling. Use native or application-owned selected state. |

## Metronic runtime extensions

- **Menu.** Start with `data-kt-menu`. Inspect the active demo for `data-kt-menu-item-toggle` and `data-kt-menu-item-trigger`, and match the requested placement, offset, overflow and breakpoint behavior. The [Menu API](https://keenthemes.com/metronic/tailwind/docs/components/menu#methods) is separate from KTUI Dropdown and Context Menu.
- **Date Picker.** Start with `data-kt-date-picker` for inline/popup behavior. Choose input mode, selected date format, selected value(s), range, time, first weekday, locale and bounds independently. The [programmatic example](https://keenthemes.com/metronic/tailwind/docs/components/date-picker#api-interaction) shows the calendar and selected-date APIs. The option names belong to the Metronic wrapper.
- **Color Picker.** Start with `data-kt-color-picker`. Check its input mode, swatches, theme and default color settings. Read the selected format through the documented [color API](https://keenthemes.com/metronic/tailwind/docs/components/color-picker#api-interaction).
- **Sortable.** Start with `data-kt-sortable` for the wrapper. Add handles, groups or nested lists only where used. Save the new ordering on the documented completion event, using item IDs. Check the [options and events](https://keenthemes.com/metronic/tailwind/docs/components/sortable#api-events) against the installed package.

All nine documented plugin integrations are covered in [Metronic HTML extensions](metronic-html.md#metronic-owned-examples-and-extensions). When a project has licensed demo-specific widgets outside this public catalog, follow the active layout's imports and locally exposed component contracts.
