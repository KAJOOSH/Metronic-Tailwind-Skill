# KTUI overlays reference

These are public entrypoints and source-level identifiers from [KTUI 1.2.7](https://registry.npmjs.org/@keenthemes%2fktui/1.2.7). The selector lists combine documentation and source literals, including controls and runtime-added markers. Inspect the example structure before adding an attribute. Match method parameter and event payload types to the installed package.

## Accordion

Decide whether sibling panels can stay open and keep headings, triggers and content IDs aligned. [Official examples and API](https://ktui.io/docs/accordion)

- Runtime class `KTAccordion` from `@keenthemes/ktui/components/accordion`.
- Entry exports include `KTAccordionConfigInterface`, `KTAccordionInterface`.
- Static methods declared here include `getInstance()`, `getOrCreateInstance()`, `createInstances()`, `init()`.
- Instance methods declared here include `show()`, `hide()`, `toggle()`.
- Markup and runtime selectors include `data-kt-accordion`, `data-kt-accordion-expand-all`, `data-kt-accordion-hidden-class`, `data-kt-accordion-initialized`, `data-kt-accordion-item`, `data-kt-accordion-toggle`.
- Classes from `accordion-menu.css` include `kt-accordion-menu`, `kt-accordion-menu-content`, `kt-accordion-menu-indicator`, `kt-accordion-menu-item`, `kt-accordion-menu-link`, `kt-accordion-menu-sub`, `kt-accordion-menu-toggle`.
- Classes from `accordion.css` include `kt-accordion`, `kt-accordion-content`, `kt-accordion-indicator`, `kt-accordion-indicator-off`, `kt-accordion-indicator-on`, `kt-accordion-item`, `kt-accordion-outline`, `kt-accordion-title`, `kt-accordion-toggle`, `kt-accordion-wrapper`.
- Literal callback event names include `hidden`, `hide`, `show`, `shown`, `toggle`.
- Literal browser event names include `hidden`, `hide`, `show`, `shown`, `toggle`.
- Configuration keys of `KTAccordionConfigInterface` include `hiddenClass`, `activeClass`, `expandAll`.
- Instance contract of `KTAccordionInterface` include `show`, `hide`, `toggle`.

## Collapse

Model one revealed panel and keep trigger state synchronized on programmatic changes. [Official examples and API](https://ktui.io/docs/collapse)

- Runtime class `KTCollapse` from `@keenthemes/ktui/components/collapse`.
- Entry exports include `KTCollapseConfigInterface`, `KTCollapseInterface`.
- Static methods declared here include `getInstance()`, `getOrCreateInstance()`, `createInstances()`, `init()`.
- Instance methods declared here include `expand()`, `collapse()`, `isOpen()`.
- Markup and runtime selectors include `data-kt-collapse`, `data-kt-collapse-active-class`, `data-kt-collapse-hidden-class`.
- Literal callback event names include `collapse`, `collapsed`, `expand`, `expanded`, `toggle`.
- Literal browser event names include `collapse`, `collapsed`, `expand`, `expanded`, `toggle`.
- Configuration keys of `KTCollapseConfigInterface` include `hiddenClass`, `activeClass`, `target`.
- Instance contract of `KTCollapseInterface` include `collapse`, `expand`, `isOpen`.

## Context Menu

Bind each target explicitly. Check context-menu keyboard activation, disabled items and submenu focus. [Official examples and API](https://ktui.io/docs/context-menu)

- Runtime class `KTContextMenu` from `@keenthemes/ktui/components/context-menu`.
- Entry exports include `KTContextMenuConfigInterface`, `KTContextMenuInterface`.
- Static methods declared here include `getElement()`, `getInstance()`, `getOrCreateInstance()`, `update()`, `hide()`, `handleOpen()`, `handleToggle()`, `handleClickAway()`, `handleKeyboard()`, `handleDismiss()`, `initHandlers()`, `createInstances()`, `init()`, `reinit()`.
- Instance methods declared here include `showAt()`, `showAtEvent()`, `hide()`, `toggleAtEvent()`, `isOpen()`, `getMenuElement()`, `getTargetElement()`.
- Markup and runtime selectors include `data-kt-context-menu`, `data-kt-context-menu-dismiss`, `data-kt-context-menu-initialized`, `data-kt-context-menu-keyboard`, `data-kt-context-menu-menu`, `data-kt-context-menu-permanent`, `data-kt-context-menu-placement`, `data-kt-context-menu-placement-rtl`, `data-kt-context-menu-target`, `data-kt-context-menu-toggle`, `data-kt-context-menu-trigger`, `data-kt-context-menu-zindex`, `data-kt-dropdown-dismiss`.
- Classes from `context-menu.css` include `kt-context-menu`, `kt-context-menu-link`, `kt-context-menu-separator`, `kt-context-menu-sub`, `kt-context-menu-toggle`.
- Literal callback event names include `hidden`, `hide`, `show`, `shown`.
- Literal browser event names include `hidden`, `hide`, `show`, `shown`.
- Configuration keys of `KTContextMenuConfigInterface` include `zindex`, `keyboard`, `permanent`, `dismiss`, `placement`, `placementRtl`, `offset`, `offsetRtl`, `hiddenClass`, `container`, `preventNativeMenu`, `flip`, `overflow`.
- Instance contract of `KTContextMenuInterface` include `showAt`, `showAtEvent`, `hide`, `toggleAtEvent`, `isOpen`, `getMenuElement`, `getTargetElement`.

## Dismiss

Choose hide or removal based on whether an element may be shown again. [Official examples and API](https://ktui.io/docs/dismiss)

- Runtime class `KTDismiss` from `@keenthemes/ktui/components/dismiss`.
- Entry exports include `KTDismissConfigInterface`, `KTDismissInterface`.
- Static methods declared here include `getInstance()`, `getOrCreateInstance()`, `createInstances()`, `init()`.
- Instance methods declared here include `getTargetElement()`, `dismiss()`.
- Markup and runtime selectors include `data-kt-dismiss`, `data-kt-dismiss-interrupt`, `data-kt-dismiss-mode`.
- Literal callback event names include `dismiss`, `dismissed`.
- Literal browser event names include `dismiss`, `dismissed`.
- Configuration keys of `KTDismissConfigInterface` include `hiddenClass`, `target`, `interrupt`, `mode?`.
- Instance contract of `KTDismissInterface` include `dismiss`.

## Drawer

Check responsive direction, scroll locking, focus return and whether backdrop clicks should close. [Official examples and API](https://ktui.io/docs/drawer)

- Runtime class `KTDrawer` from `@keenthemes/ktui/components/drawer`.
- Entry exports include `KTDrawerConfigInterface`, `KTDrawerInterface`.
- Static methods declared here include `getElement()`, `waitForElement()`, `getInstance()`, `getOrCreateInstance()`, `hide()`, `handleResize()`, `handleToggle()`, `handleDismiss()`, `handleClickAway()`, `handleKeyword()`, `createInstances()`, `init()`, `reinit()`.
- Instance methods declared here include `toggle()`, `show()`, `hide()`, `update()`, `getRelatedTarget()`, `isOpen()`, `isEnabled()`.
- Markup and runtime selectors include `data-kt-drawer`, `data-kt-drawer-backdrop`, `data-kt-drawer-backdrop-static`, `data-kt-drawer-class`, `data-kt-drawer-disable-scroll`, `data-kt-drawer-dismiss`, `data-kt-drawer-focus`, `data-kt-drawer-hide`, `data-kt-drawer-initialized`, `data-kt-drawer-original-parent-id`, `data-kt-drawer-toggle`, `data-kt-drawer-zindex`.
- Classes from `drawer.css` include `kt-drawer`, `kt-drawer-backdrop`, `kt-drawer-bottom`, `kt-drawer-close`, `kt-drawer-content`, `kt-drawer-end`, `kt-drawer-footer`, `kt-drawer-header`, `kt-drawer-start`, `kt-drawer-title`, `kt-drawer-top`.
- Literal callback event names include `hidden`, `hide`, `show`, `shown`, `toggle`.
- Literal browser event names include `hidden`, `hide`, `show`, `shown`, `toggle`.
- Configuration keys of `KTDrawerConfigInterface` include `enable?`, `class`, `zindex?`, `shownClass`, `hiddenClass`, `backdrop`, `backdropClass`, `backdropStatic`, `keyboard`, `disableScroll`, `persistent`, `focus`, `container`, `keepInPlaceWithin?`.
- Instance contract of `KTDrawerInterface` include `show`, `hide`, `toggle`.

## Dropdown

Keep trigger and menu in the expected structure and verify nested placement inside scroll and overlay containers. [Official examples and API](https://ktui.io/docs/dropdown)

- Runtime class `KTDropdown` from `@keenthemes/ktui/components/dropdown`.
- Entry exports include `KTDropdownConfigInterface`, `KTDropdownInterface`.
- Static methods declared here include `getElement()`, `getInstance()`, `getOrCreateInstance()`, `update()`, `hide()`, `handleClickAway()`, `handleKeyboard()`, `handleMouseover()`, `handleMouseout()`, `handleClick()`, `handleDismiss()`, `initHandlers()`, `createInstances()`, `init()`, `reinit()`.
- Instance methods declared here include `click()`, `mouseover()`, `mouseout()`, `show()`, `hide()`, `toggle()`, `getToggleElement()`, `getContentElement()`, `isPermanent()`, `disable()`, `enable()`, `isOpen()`.
- Markup and runtime selectors include `data-kt-dropdown`, `data-kt-dropdown-dismiss`, `data-kt-dropdown-hover-timeout`, `data-kt-dropdown-initialized`, `data-kt-dropdown-item`, `data-kt-dropdown-menu`, `data-kt-dropdown-offset`, `data-kt-dropdown-permanent`, `data-kt-dropdown-placement`, `data-kt-dropdown-toggle`, `data-kt-dropdown-trigger`, `data-kt-dropdown-zindex`.
- Classes from `dropdown-menu.css` include `kt-dropdown-menu`, `kt-dropdown-menu-indicator`, `kt-dropdown-menu-link`, `kt-dropdown-menu-separator`, `kt-dropdown-menu-sub`, `kt-dropdown-menu-toggle`.
- Classes from `dropdown.css` include `kt-dropdown`, `kt-dropdown-body`, `kt-dropdown-header`.
- Literal callback event names include `hidden`, `hide`, `show`, `shown`.
- Literal browser event names include `hidden`, `hide`, `show`, `shown`.
- Configuration keys of `KTDropdownConfigInterface` include `zindex`, `hoverTimeout`, `keyboard`, `permanent`, `dismiss`, `placement`, `placementRtl`, `attach`, `offset`, `offsetRtl`, `trigger`, `hiddenClass`, `container`.
- Instance contract of `KTDropdownInterface` include `disable`, `enable`, `show`, `hide`.

## Modal

Pair trigger and content IDs, label the dialog, and follow the documented backdrop, focus and scroll pattern. [Official examples and API](https://ktui.io/docs/modal)

- Runtime class `KTModal` from `@keenthemes/ktui/components/modal`.
- Entry exports include `KTModalConfigInterface`, `KTModalInterface`.
- Static methods declared here include `getInstance()`, `getOrCreateInstance()`, `hide()`, `handleToggle()`, `handleDismiss()`, `handleClickAway()`, `handleKeyword()`, `createInstances()`, `init()`.
- Instance methods declared here include `toggle()`, `show()`, `hide()`, `getTargetElement()`, `isOpen()`.
- Markup and runtime selectors include `data-kt-modal`, `data-kt-modal-autofocus`, `data-kt-modal-backdrop`, `data-kt-modal-backdrop-static`, `data-kt-modal-disable-scroll`, `data-kt-modal-dismiss`, `data-kt-modal-initialized`, `data-kt-modal-input-focus`, `data-kt-modal-persistent`, `data-kt-modal-toggle`, `data-kt-modal-zindex`, `data-kt-select-dropdown`.
- Classes from `modal.css` include `kt-modal`, `kt-modal-backdrop`, `kt-modal-body`, `kt-modal-center`, `kt-modal-close`, `kt-modal-content`, `kt-modal-dialog`, `kt-modal-fit`, `kt-modal-footer`, `kt-modal-header`, `kt-modal-title`.
- Literal callback event names include `hidden`, `hide`, `show`, `shown`, `toggle`.
- Literal browser event names include `hidden`, `hide`, `show`, `shown`, `toggle`.
- Configuration keys of `KTModalConfigInterface` include `zindex?`, `backdrop`, `backdropClass`, `backdropStatic`, `keyboard`, `disableScroll`, `persistent`, `focus`, `hiddenClass`.
- Instance contract of `KTModalInterface` include `show`, `hide`, `toggle`.

## Tabs

Match the chosen trigger element and associated panel, including for programmatic activation. [Official examples and API](https://ktui.io/docs/tabs)

- Runtime class `KTTabs` from `@keenthemes/ktui/components/tabs`.
- Entry exports include `KTTabsConfigInterface`, `KTTabsInterface`.
- Static methods declared here include `keyboardArrow()`, `keyboardJump()`, `handleAccessibility()`, `getInstance()`, `getOrCreateInstance()`, `createInstances()`, `init()`.
- Instance methods declared here include `isShown()`, `show()`.
- Markup and runtime selectors include `data-kt-dropdown-initialized`, `data-kt-dropdown-toggle`, `data-kt-menu-initialized`, `data-kt-menu-toggle`, `data-kt-tab-toggle`, `data-kt-tabs`, `data-kt-tabs-hidden-class`, `data-kt-tabs-target`.
- Classes from `tabs.css` include `kt-tab-toggle`, `kt-tabs`, `kt-tabs-line`.
- Literal callback event names include `show`, `shown`.
- Literal browser event names include `show`, `shown`.
- Configuration keys of `KTTabsConfigInterface` include `hiddenClass`.
- Instance contract of `KTTabsInterface` include `show`, `isShown`.

## Toast

Pick a per-app notification pattern and check action, timing, max toast count, pause and live announcements. [Official examples and API](https://ktui.io/docs/toast)

- Runtime class `KTToast` from `@keenthemes/ktui/components/toast`.
- Entry exports include `KTToastConfigInterface`, `KTToastInterface`.
- Static methods declared here include `getContent()`, `update()`, `config()`, `show()`, `clearAll()`, `close()`, `init()`.
- Markup and runtime selectors include `data-kt-toast-action`, `data-kt-toast-cancel`, `data-kt-toast-dismiss`, `data-kt-toast-id`, `data-kt-toast-progress`.
- Classes from `toast.css` include `kt-toast`, `kt-toast-bottom-center`, `kt-toast-bottom-end`, `kt-toast-bottom-start`, `kt-toast-container`, `kt-toast-middle-center`, `kt-toast-middle-end`, `kt-toast-middle-start`, `kt-toast-progress`, `kt-toast-top-center`, `kt-toast-top-end`, `kt-toast-top-start`.
- Configuration keys of `KTToastConfigInterface` include `classNames?`, `position?`, `duration?`, `className?`, `maxToasts?`, `offset?`, `message?`, `description?`, `icon?`, `action?`, `cancel?`, `dismiss?`, `variant?`, `appearance?`, `size?`, `important?`, `onAutoClose?`, `onDismiss?`, `closeButton?`, `style?`, `invert?`, `role?`, `id?`, `progress?`.
- Instance contract of `KTToastInterface` include `dispose`.

## Toggle

Confirm the target selector and whether toggling affects visibility or a class. [Official examples and API](https://ktui.io/docs/toggle)

- Runtime class `KTToggle` from `@keenthemes/ktui/components/toggle`.
- Entry exports include `KTToggleConfigInterface`, `KTToggleInterface`.
- Static methods declared here include `getInstance()`, `getOrCreateInstance()`, `createInstances()`, `init()`.
- Instance methods declared here include `dispose()`, `_isActive()`, `toggle()`, `update()`, `isActive()`.
- Markup and runtime selectors include `data-kt-toggle`, `data-kt-toggle-attribute`, `data-kt-toggle-class`.
- Literal callback event names include `toggle`, `toggled`.
- Literal browser event names include `toggle`, `toggled`.
- Configuration keys of `KTToggleConfigInterface` include `target?`, `activeClass?`, `class?`, `removeClass?`, `attribute?`.
- Instance contract of `KTToggleInterface` include `toggle`, `update`, `isActive`.

## Tooltip

Use the documented content root, reference target and trigger. Check focus accessibility as well as hover. [Official examples and API](https://ktui.io/docs/tooltip)

- Runtime class `KTTooltip` from `@keenthemes/ktui/components/tooltip`.
- Entry exports include `KTTooltipConfigInterface`, `KTTooltipInterface`.
- Static methods declared here include `initHandlers()`, `getInstance()`, `getOrCreateInstance()`, `createInstances()`, `init()`.
- Instance methods declared here include `show()`, `hide()`, `toggle()`, `getContentElement()`, `isOpen()`, `getTriggerOption()`, `isPermanent()`.
- Markup and runtime selectors include `data-kt-tooltip`, `data-kt-tooltip-content`, `data-kt-tooltip-delay-hide`, `data-kt-tooltip-delay-show`, `data-kt-tooltip-hidden-class`, `data-kt-tooltip-initialized`, `data-kt-tooltip-offset`, `data-kt-tooltip-permanent`, `data-kt-tooltip-placement`, `data-kt-tooltip-trigger`.
- Classes from `tooltip.css` include `kt-tooltip`, `kt-tooltip-light`.
- Literal callback event names include `hidden`, `hide`, `show`, `shown`, `toggle`.
- Literal browser event names include `hidden`, `hide`, `show`, `shown`, `toggle`.
- Configuration keys of `KTTooltipConfigInterface` include `hiddenClass`, `target`, `trigger`, `container`, `placement`, `placementRtl`, `strategy`, `permanent`, `offset`, `offsetRtl`, `delayShow`, `delayHide`, `zindex`.
- Instance contract of `KTTooltipInterface` include `show`, `hide`, `toggle`.
