# ReUI v1 Radix UI Components

Match the installed files to the v1 item before reusing its API. Each entry lists the public exports and locally declared prop keys when source exposes them. The full item, dependency chain and example modules are in the [registry manifest](registry.json).

## Accordion

[Official v1 component guide](https://v1.reui.io/docs/accordion) · [Reviewed registry payload](https://v1.reui.io/r/accordion.json)

- Declared npm dependencies include `radix-ui`, `clsx`, `tailwind-merge`, `class-variance-authority`, `lucide-react`.
- `accordion.tsx` exports `Accordion`, `AccordionContent`, `AccordionItem`, `AccordionTrigger`.
- `Accordion` declares `indicator?`.
- Example items include `accordion-default`, `accordion-outline`, `accordion-solid`, `accordion-indicator`, `accordion-nested`.

## Accordion Menu

[Official v1 component guide](https://v1.reui.io/docs/accordion-menu) · [Reviewed registry payload](https://v1.reui.io/r/accordion-menu.json)

- Declared npm dependencies include `radix-ui`, `class-variance-authority`, `lucide-react`.
- `accordion-menu.tsx` exports `AccordionMenu`, `AccordionMenuClassNames`, `AccordionMenuGroup`, `AccordionMenuIndicator`, `AccordionMenuItem`, `AccordionMenuLabel`, `AccordionMenuSeparator`, `AccordionMenuSub`, `AccordionMenuSubContent`, `AccordionMenuSubTrigger`.
- `AccordionMenuClassNames` declares `root?`, `group?`, `label?`, `separator?`, `item?`, `sub?`, `subTrigger?`, `subContent?`, `subWrapper?`, `indicator?`.
- `AccordionMenuProps` declares `selectedValue?`, `matchPath?`, `classNames?`, `onItemClick?`.
- `AccordionMenuSubContentProps` declares `parentValue`.
- `AccordionMenuItem` declares `onClick?`.
- Example items include `accordion-menu-default`, `accordion-menu-states`, `accordion-menu-sub-menu`, `accordion-menu-multi-expand`, `accordion-menu-multi-level`, `accordion-menu-router`.

## Alert Dialog

[Official v1 component guide](https://v1.reui.io/docs/alert-dialog) · [Reviewed registry payload](https://v1.reui.io/r/alert-dialog.json)

- Declared npm dependencies include `radix-ui`, `clsx`, `tailwind-merge`, `class-variance-authority`, `lucide-react`.
- `alert-dialog.tsx` exports `AlertDialog`, `AlertDialogAction`, `AlertDialogCancel`, `AlertDialogContent`, `AlertDialogDescription`, `AlertDialogFooter`, `AlertDialogHeader`, `AlertDialogOverlay`, `AlertDialogPortal`, `AlertDialogTitle`, `AlertDialogTrigger`.
- Example items include `alert-dialog-default`, `alert-dialog-destructive`.

## Avatar

[Official v1 component guide](https://v1.reui.io/docs/avatar) · [Reviewed registry payload](https://v1.reui.io/r/avatar.json)

- Declared npm dependencies include `radix-ui`, `clsx`, `tailwind-merge`, `class-variance-authority`.
- `avatar.tsx` exports `Avatar`, `AvatarFallback`, `AvatarImage`, `AvatarIndicator`, `AvatarStatus`, `avatarStatusVariants`.
- Example items include `avatar-default`, `avatar-fallback`, `avatar-indicator`, `avatar-status`, `avatar-badge`, `avatar-size`, `avatar-group`, `avatar-users`.

## Badge

[Official v1 component guide](https://v1.reui.io/docs/badge) · [Reviewed registry payload](https://v1.reui.io/r/badge.json)

- Declared npm dependencies include `radix-ui`, `clsx`, `tailwind-merge`, `class-variance-authority`.
- `badge.tsx` exports `Badge`, `BadgeButton`, `BadgeButtonProps`, `BadgeDot`, `BadgeDotProps`, `BadgeProps`, `badgeVariants`.
- `BadgeProps` declares `asChild?`, `dotClassName?`, `disabled?`.
- `BadgeButtonProps` declares `asChild?`.
- `Badge` declares `asChild?`.
- `BadgeButton` declares `asChild?`.
- Example items include `badge-default`, `badge-light`, `badge-outline`, `badge-circle`, `badge-with-dot`, `badge-with-icon`, `badge-remove-button`, `badge-square`, `badge-size`, `badge-as-child`, `badge-disabled`.

## Breadcrumb

[Official v1 component guide](https://v1.reui.io/docs/breadcrumb) · [Reviewed registry payload](https://v1.reui.io/r/breadcrumb.json)

- Declared npm dependencies include `radix-ui`, `clsx`, `tailwind-merge`, `lucide-react`.
- `breadcrumb.tsx` exports `Breadcrumb`, `BreadcrumbEllipsis`, `BreadcrumbItem`, `BreadcrumbLink`, `BreadcrumbList`, `BreadcrumbPage`, `BreadcrumbSeparator`.
- `Breadcrumb` declares `separator?`.
- `BreadcrumbLink` declares `asChild?`.
- Example items include `breadcrumb-default`, `breadcrumb-icon`, `breadcrumb-separator`, `breadcrumb-dropdown`, `breadcrumb-card`.

## Button

[Official v1 component guide](https://v1.reui.io/docs/button) · [Reviewed registry payload](https://v1.reui.io/r/button.json)

- Declared npm dependencies include `radix-ui`, `class-variance-authority`, `lucide-react`.
- `button.tsx` exports `Button`, `ButtonArrow`, `buttonVariants`.
- `ButtonArrowProps` declares `icon?`.
- `Button` declares `selected?`, `asChild?`.
- Example items include `button-default`, `button-secondary`, `button-mono`, `button-destructive`, `button-outline`, `button-dashed`, `button-ghost`, `button-with-icon`, `button-as-input`, `button-icon`, `button-loading`, `button-badge`, `button-size`, `button-radius-full`, `button-link`, `button-full-width`, `button-disabled`.

## Carousel

[Official v1 component guide](https://v1.reui.io/docs/carousel) · [Reviewed registry payload](https://v1.reui.io/r/carousel.json)

- Declared npm dependencies include `embla-carousel-react`, `class-variance-authority`, `lucide-react`, `radix-ui`.
- `carousel.tsx` exports `Carousel`, `CarouselApi`, `CarouselContent`, `CarouselItem`, `CarouselNext`, `CarouselPrevious`.
- `CarouselProps` declares `opts?`, `plugins?`, `orientation?`, `setApi?`.
- `CarouselContextProps` declares `carouselRef`, `api`, `scrollPrev`, `scrollNext`, `canScrollPrev`, `canScrollNext`.
- Example items include `carousel-default`, `carousel-sizes`, `carousel-spacing`, `carousel-orientation`.

## Checkbox

[Official v1 component guide](https://v1.reui.io/docs/checkbox) · [Reviewed registry payload](https://v1.reui.io/r/checkbox.json)

- Declared npm dependencies include `radix-ui`, `clsx`, `tailwind-merge`, `class-variance-authority`, `lucide-react`.
- `checkbox.tsx` exports `Checkbox`.
- Example items include `checkbox-default`, `checkbox-checked`, `checkbox-disabled`, `checkbox-indeterminate`, `checkbox-size`, `checkbox-form`.

## Collapsible

[Official v1 component guide](https://v1.reui.io/docs/collapsible) · [Reviewed registry payload](https://v1.reui.io/r/collapsible.json)

- Declared npm dependencies include `radix-ui`, `clsx`, `tailwind-merge`.
- `collapsible.tsx` exports `Collapsible`, `CollapsibleContent`, `CollapsibleTrigger`.
- Example items include `collapsible-default`, `collapsible-card`.

## Combobox

[Official v1 component guide](https://v1.reui.io/docs/combobox) · [Reviewed registry payload](https://v1.reui.io/r/combobox-default.json)

- Declared npm dependencies include `clsx`, `tailwind-merge`, `class-variance-authority`, `lucide-react`, `radix-ui`, `@radix-ui/react-dialog`, `cmdk`.
- `command.tsx` exports `Command`, `CommandCheck`, `CommandDialog`, `CommandEmpty`, `CommandGroup`, `CommandInput`, `CommandItem`, `CommandList`, `CommandSeparator`, `CommandShortcut`.
- `CommandDialogProps` declares `className?`.
- `ButtonArrowProps` declares `icon?`.
- `popover.tsx` exports `Popover`, `PopoverAnchor`, `PopoverContent`, `PopoverTrigger`.
- Example items include `combobox-default`, `combobox-group`, `combobox-disabled-option`, `combobox-indicator-position`, `combobox-custom-indicator`, `combobox-add-option`, `combobox-icon`, `combobox-status`, `combobox-country`, `combobox-timezone`, `combobox-phone-number`, `combobox-badge`, `combobox-user`, `combobox-multiple-default`, `combobox-multiple-user`, `combobox-multiple-expandable`, `combobox-multiple-count-label`, `combobox-form`.

## Command

[Official v1 component guide](https://v1.reui.io/docs/command) · [Reviewed registry payload](https://v1.reui.io/r/command.json)

- Declared npm dependencies include `cmdk@1.1.1`, `clsx`, `tailwind-merge`, `class-variance-authority`, `lucide-react`, `radix-ui`, `@radix-ui/react-dialog`, `cmdk`.
- `command.tsx` exports `Command`, `CommandCheck`, `CommandDialog`, `CommandEmpty`, `CommandGroup`, `CommandInput`, `CommandItem`, `CommandList`, `CommandSeparator`, `CommandShortcut`.
- `CommandDialogProps` declares `className?`.
- `ButtonArrowProps` declares `icon?`.
- Example items include `command-default`, `command-dialog`.

## Context Menu

[Official v1 component guide](https://v1.reui.io/docs/context-menu) · [Reviewed registry payload](https://v1.reui.io/r/context-menu.json)

- Declared npm dependencies include `@radix-ui/react-context-menu`, `lucide-react`.
- `context-menu.tsx` exports `ContextMenu`, `ContextMenuCheckboxItem`, `ContextMenuContent`, `ContextMenuGroup`, `ContextMenuItem`, `ContextMenuLabel`, `ContextMenuPortal`, `ContextMenuRadioGroup`, `ContextMenuRadioItem`, `ContextMenuSeparator`, `ContextMenuShortcut`, `ContextMenuSub`, `ContextMenuSubContent`, `ContextMenuSubTrigger`, `ContextMenuTrigger`.
- `ContextMenuSubTrigger` declares `inset?`.
- `ContextMenuItem` declares `inset?`, `variant?`.
- `ContextMenuLabel` declares `inset?`.
- Example items include `context-menu-default`.

## Date Picker

[Official v1 component guide](https://v1.reui.io/docs/date-picker) · [Reviewed registry payload](https://v1.reui.io/r/date-picker-default.json)

- Declared npm dependencies include `date-fns`, `class-variance-authority`, `lucide-react`, `radix-ui`, `clsx`, `tailwind-merge`, `react-day-picker`.
- `calendar.tsx` exports `Calendar`.
- `popover.tsx` exports `Popover`, `PopoverAnchor`, `PopoverContent`, `PopoverTrigger`.
- Example items include `date-picker-default`, `date-picker-date-time`, `date-picker-range`, `date-picker-presets`, `date-picker-form`.

## Dialog

[Official v1 component guide](https://v1.reui.io/docs/dialog) · [Reviewed registry payload](https://v1.reui.io/r/dialog.json)

- Declared npm dependencies include `radix-ui`, `clsx`, `tailwind-merge`, `class-variance-authority`, `lucide-react`.
- `dialog.tsx` exports `default`, `Dialog`, `DialogBody`, `DialogClose`, `DialogContent`, `DialogDescription`, `DialogFooter`, `DialogHeader`, `DialogOverlay`, `DialogPortal`, `DialogTitle`, `DialogTrigger`.
- `DialogContent` declares `showCloseButton?`, `overlay?`.
- Example items include `dialog-default`, `dialog-no-overlay`, `dialog-scrollable`, `dialog-fullscreen`.

## Dropdown Menu

[Official v1 component guide](https://v1.reui.io/docs/dropdown-menu) · [Reviewed registry payload](https://v1.reui.io/r/dropdown-menu.json)

- Declared npm dependencies include `radix-ui`, `clsx`, `tailwind-merge`, `lucide-react`.
- `dropdown-menu.tsx` exports `DropdownMenu`, `DropdownMenuCheckboxItem`, `DropdownMenuContent`, `DropdownMenuGroup`, `DropdownMenuItem`, `DropdownMenuLabel`, `DropdownMenuPortal`, `DropdownMenuRadioGroup`, `DropdownMenuRadioItem`, `DropdownMenuSeparator`, `DropdownMenuShortcut`, `DropdownMenuSub`, `DropdownMenuSubContent`, `DropdownMenuSubTrigger`, `DropdownMenuTrigger`.
- `DropdownMenuSubTrigger` declares `inset?`.
- `DropdownMenuItem` declares `inset?`, `variant?`.
- `DropdownMenuLabel` declares `inset?`.
- Example items include `dropdown-menu-default`, `dropdown-menu-checkbox`, `dropdown-menu-radio-group`.

## Filters

[Official v1 component guide](https://v1.reui.io/docs/filters) · [Reviewed registry payload](https://v1.reui.io/r/filters.json)

- Declared npm dependencies include `clsx`, `tailwind-merge`, `class-variance-authority`, `lucide-react`, `radix-ui`, `@radix-ui/react-dialog`, `cmdk`, `@radix-ui/react-tooltip`.
- `filters.tsx` exports `createFilter`, `createFilterGroup`, `CustomRendererProps`, `DEFAULT_I18N`, `DEFAULT_OPERATORS`, `Filter`, `FilterFieldConfig`, `FilterFieldGroup`, `FilterFieldsConfig`, `FilterGroup`, `FilterI18nConfig`, `FilterOperator`, `FilterOption`, `Filters`, `FiltersContent`.
- `FilterI18nConfig` declares `addFilter`, `searchFields`, `noFieldsFound`, `noResultsFound`, `select`, `true`, `false`, `min`, `max`, `to`, `typeAndPressEnter`, `selected`, `selectedCount`, `percent`, `defaultCurrency`, `defaultColor`, `addFilterTitle`, `operators`, `placeholders`, `helpers`, `validation`.
- `FilterRemoveButtonProps` declares `icon?`.
- `FilterOption` declares `value`, `label`, `icon?`, `metadata?`.
- `FilterOperator` declares `value`, `label`, `supportsMultiple?`.
- `CustomRendererProps` declares `field`, `values`, `onChange`, `operator`.
- `FilterFieldGroup` declares `group?`, `fields`.
- `FilterFieldConfig` declares `key?`, `label?`, `icon?`, `type?`, `group?`, `fields?`, `options?`, `operators?`, `customRenderer?`, `customValueRenderer?`, `placeholder?`, `searchable?`, `maxSelections?`, `min?`, `max?`, `step?`, `prefix?`, `suffix?`, `pattern?`, `validation?`, `allowCustomValues?`, `className?`, `popoverContentClassName?`, `selectedOptionsClassName?`, `groupLabel?`, `onLabel?`, `offLabel?`, `onInputChange?`, `defaultOperator?`, `value?`, `onValueChange?`.
- `FilterOperatorDropdownProps` declares `field`, `operator`, `values`, `onChange`.
- `FilterValueSelectorProps` declares `field`, `values`, `onChange`, `operator`.
- `SelectOptionsPopoverProps` declares `field`, `values`, `onChange`, `onClose?`, `showBackButton?`, `onBack?`, `inline?`.
- `Filter` declares `id`, `field`, `operator`, `values`.
- `FilterGroup` declares `id`, `label?`, `filters`, `fields`.
- `FiltersContentProps` declares `filters`, `fields`, `onChange`.
- `FiltersProps` declares `filters`, `fields`, `onChange`, `className?`, `showAddButton?`, `addButtonText?`, `addButtonIcon?`, `addButtonClassName?`, `addButton?`, `variant?`, `size?`, `radius?`, `i18n?`, `showSearchInput?`, `cursorPointer?`, `trigger?`, `allowMultiple?`, `popoverContentClassName?`.
- Example items include `filters-default`, `filters-debug`, `filters-add-button`, `filters-solid-style`, `filters-radius-full`, `filters-size`, `filters-custom`, `filters-data-grid`, `filters-async`, `filters-nuqs`, `filters-internationalization`.

## Form

[Official v1 component guide](https://v1.reui.io/docs/form) · [Reviewed registry payload](https://v1.reui.io/r/form.json)

- Declared npm dependencies include `radix-ui`, `react-hook-form`, `clsx`, `tailwind-merge`, `class-variance-authority`, `@radix-ui/react-slot`.
- `form.tsx` exports `Form`, `FormControl`, `FormDescription`, `FormField`, `FormItem`, `FormLabel`, `FormMessage`, `useFormField`.
- Example items include `form-default`.

## Hover Card

[Official v1 component guide](https://v1.reui.io/docs/hover-card) · [Reviewed registry payload](https://v1.reui.io/r/hover-card.json)

- Declared npm dependencies include `clsx`, `tailwind-merge`, `@radix-ui/react-hover-card`.
- `hover-card.tsx` exports `HoverCard`, `HoverCardContent`, `HoverCardTrigger`.
- Example items include `hover-card-default`.

## Input

[Official v1 component guide](https://v1.reui.io/docs/input) · [Reviewed registry payload](https://v1.reui.io/r/input.json)

- Declared npm dependencies include `clsx`, `tailwind-merge`, `class-variance-authority`.
- `input.tsx` exports `Input`, `InputAddon`, `inputAddonVariants`, `InputGroup`, `inputVariants`, `InputWrapper`.
- Example items include `input-default`, `input-disabled`, `input-readonly`, `input-addon`, `input-icon`, `input-file`, `input-date`, `input-time`, `input-date-time`, `input-copy-to-clipboard`, `input-clear-button`, `input-size`, `input-form`.

## Label

[Official v1 component guide](https://v1.reui.io/docs/label) · [Reviewed registry payload](https://v1.reui.io/r/label.json)

- Declared npm dependencies include `radix-ui`, `clsx`, `tailwind-merge`, `class-variance-authority`.
- `label.tsx` exports `Label`.
- Example items include `label-default`.

## Menubar

[Official v1 component guide](https://v1.reui.io/docs/menubar) · [Reviewed registry payload](https://v1.reui.io/r/menubar.json)

- Declared npm dependencies include `radix-ui`, `clsx`, `tailwind-merge`, `lucide-react`.
- `menubar.tsx` exports `Menubar`, `MenubarCheckboxItem`, `MenubarContent`, `MenubarGroup`, `MenubarItem`, `MenubarLabel`, `MenubarMenu`, `MenubarPortal`, `MenubarRadioGroup`, `MenubarRadioItem`, `MenubarSeparator`, `MenubarShortcut`, `MenubarSub`, `MenubarSubContent`, `MenubarSubTrigger`, `MenubarTrigger`.
- `MenubarSubTrigger` declares `inset?`.
- `MenubarItem` declares `inset?`.
- `MenubarLabel` declares `inset?`.
- Example items include `menubar-default`.

## Navigation Menu

[Official v1 component guide](https://v1.reui.io/docs/navigation-menu) · [Reviewed registry payload](https://v1.reui.io/r/navigation-menu.json)

- Declared npm dependencies include `radix-ui`, `clsx`, `tailwind-merge`, `class-variance-authority`, `lucide-react`.
- `navigation-menu.tsx` exports `NavigationMenu`, `NavigationMenuContent`, `NavigationMenuIndicator`, `NavigationMenuItem`, `NavigationMenuLink`, `NavigationMenuList`, `NavigationMenuTrigger`, `navigationMenuTriggerStyle`, `NavigationMenuViewport`.
- `NavigationMenu` declares `viewport?`.
- Example items include `navigation-menu-default`.

## Popover

[Official v1 component guide](https://v1.reui.io/docs/popover) · [Reviewed registry payload](https://v1.reui.io/r/popover.json)

- Declared npm dependencies include `radix-ui`, `clsx`, `tailwind-merge`.
- `popover.tsx` exports `Popover`, `PopoverAnchor`, `PopoverContent`, `PopoverTrigger`.
- Example items include `popover-default`.

## Progress

[Official v1 component guide](https://v1.reui.io/docs/progress) · [Reviewed registry payload](https://v1.reui.io/r/progress.json)

- Declared npm dependencies include `radix-ui`, `clsx`, `tailwind-merge`.
- `progress.tsx` exports `Progress`, `ProgressCircle`, `ProgressRadial`.
- `Progress` declares `indicatorClassName?`.
- `ProgressCircle` declares `value?`, `size?`, `strokeWidth?`, `indicatorClassName?`, `trackClassName?`, `children?`.
- `ProgressRadial` declares `value?`, `size?`, `strokeWidth?`, `startAngle?`, `indicatorClassName?`, `trackClassName?`, `endAngle?`, `showLabel?`, `children?`.
- Example items include `progress-default`, `progress-status`, `progress-circle`, `progress-radial`, `progress-spinner`.

## Radio Group

[Official v1 component guide](https://v1.reui.io/docs/radio-group) · [Reviewed registry payload](https://v1.reui.io/r/radio-group.json)

- Declared npm dependencies include `radix-ui`, `clsx`, `tailwind-merge`, `class-variance-authority`, `lucide-react`.
- `radio-group.tsx` exports `RadioGroup`, `RadioGroupItem`.
- Example items include `radio-group-default`, `radio-group-disabled`, `radio-group-size`, `radio-group-form`.

## Scroll Area

[Official v1 component guide](https://v1.reui.io/docs/scroll-area) · [Reviewed registry payload](https://v1.reui.io/r/scroll-area.json)

- Declared npm dependencies include `radix-ui`, `clsx`, `tailwind-merge`.
- `scroll-area.tsx` exports `ScrollArea`, `ScrollBar`.
- `ScrollArea` declares `viewportRef?`, `viewportClassName?`.
- Example items include `scroll-area-default`.

## Select

[Official v1 component guide](https://v1.reui.io/docs/select) · [Reviewed registry payload](https://v1.reui.io/r/select.json)

- Declared npm dependencies include `radix-ui`, `clsx`, `tailwind-merge`, `class-variance-authority`, `lucide-react`.
- `select.tsx` exports `Select`, `SelectContent`, `SelectGroup`, `SelectIndicator`, `SelectItem`, `SelectLabel`, `SelectScrollDownButton`, `SelectScrollUpButton`, `SelectSeparator`, `SelectTrigger`, `SelectTriggerProps`, `SelectValue`.
- `Select` declares `indicatorPosition?`, `indicatorVisibility?`, `indicator?`.
- Example items include `select-default`, `select-group`, `select-disabled`, `select-disabled-option`, `select-size`, `select-indicator-position`, `select-custom-indicator`, `select-icon`, `select-status`, `select-badge`, `select-avatar`, `select-form`.

## Separator

[Official v1 component guide](https://v1.reui.io/docs/separator) · [Reviewed registry payload](https://v1.reui.io/r/separator.json)

- Declared npm dependencies include `radix-ui`, `clsx`, `tailwind-merge`.
- `separator.tsx` exports `Separator`.
- Example items include `separator-default`.

## Sheet

[Official v1 component guide](https://v1.reui.io/docs/sheet) · [Reviewed registry payload](https://v1.reui.io/r/sheet.json)

- Declared npm dependencies include `radix-ui`, `clsx`, `tailwind-merge`, `class-variance-authority`, `lucide-react`.
- `sheet.tsx` exports `Sheet`, `SheetBody`, `SheetClose`, `SheetContent`, `SheetDescription`, `SheetFooter`, `SheetHeader`, `SheetOverlay`, `SheetPortal`, `SheetTitle`, `SheetTrigger`.
- `SheetContentProps` declares `overlay?`, `close?`.
- Example items include `sheet-default`, `sheet-scrollable`, `sheet-side`.

## Slider

[Official v1 component guide](https://v1.reui.io/docs/slider) · [Reviewed registry payload](https://v1.reui.io/r/slider.json)

- Declared npm dependencies include `radix-ui`, `clsx`, `tailwind-merge`.
- `slider.tsx` exports `Slider`, `SliderThumb`.
- Example items include `slider-default`, `slider-range`, `slider-tooltip`, `slider-input`, `slider-form`.

## Sortable

See the [shared Sortable reference](shared.md#sortable).

## Switch

[Official v1 component guide](https://v1.reui.io/docs/switch) · [Reviewed registry payload](https://v1.reui.io/r/switch.json)

- Declared npm dependencies include `radix-ui`, `clsx`, `tailwind-merge`, `class-variance-authority`.
- `switch.tsx` exports `Switch`, `SwitchIndicator`, `SwitchWrapper`.
- `SwitchWrapper` declares `permanent?`.
- `Switch` declares `thumbClassName?`.
- Example items include `switch-default`, `switch-disabled`, `switch-square`, `switch-size`, `switch-indicator`, `switch-icon`, `switch-button`, `switch-advanced-label`, `switch-form`.

## Table

See the [shared Table reference](shared.md#table).

## Tabs

[Official v1 component guide](https://v1.reui.io/docs/tabs) · [Reviewed registry payload](https://v1.reui.io/r/tabs.json)

- Declared npm dependencies include `radix-ui`, `clsx`, `tailwind-merge`, `class-variance-authority`.
- `tabs.tsx` exports `Tabs`, `TabsContent`, `TabsList`, `TabsTrigger`.
- Example items include `tabs-default`, `tabs-icon`, `tabs-badge`, `tabs-button`, `tabs-pill`, `tabs-line`, `tabs-vertical`, `tabs-size-lg`, `tabs-size-md`, `tabs-size-sm`, `tabs-size-xs`, `tabs-disabled`.

## Toggle

[Official v1 component guide](https://v1.reui.io/docs/toggle) · [Reviewed registry payload](https://v1.reui.io/r/toggle.json)

- Declared npm dependencies include `radix-ui`, `clsx`, `tailwind-merge`, `class-variance-authority`.
- `toggle.tsx` exports `Toggle`, `toggleVariants`.
- Example items include `toggle-default`, `toggle-text`, `toggle-outline`, `toggle-size`.

## Toggle Group

[Official v1 component guide](https://v1.reui.io/docs/toggle-group) · [Reviewed registry payload](https://v1.reui.io/r/toggle-group.json)

- Declared npm dependencies include `radix-ui`, `clsx`, `tailwind-merge`, `class-variance-authority`.
- `toggle-group.tsx` exports `ToggleGroup`, `ToggleGroupItem`.
- Example items include `toggle-group-default`, `toggle-group-single`, `toggle-group-outline`, `toggle-group-size`.

## Tooltip

[Official v1 component guide](https://v1.reui.io/docs/tooltip) · [Reviewed registry payload](https://v1.reui.io/r/tooltip.json)

- Declared npm dependencies include `@radix-ui/react-tooltip`.
- `tooltip.tsx` exports `Tooltip`, `TooltipContent`, `TooltipProvider`, `TooltipTrigger`.
- Example items include `tooltip-default`, `tooltip-side`.

## Tree

[Official v1 component guide](https://v1.reui.io/docs/tree) · [Reviewed registry payload](https://v1.reui.io/r/tree.json)

- Declared npm dependencies include `@headless-tree/core`, `radix-ui`, `clsx`, `tailwind-merge`, `lucide-react`.
- `tree.tsx` exports `Tree`, `TreeDragLine`, `TreeItem`, `TreeItemLabel`.
- `TreeProps` declares `indent?`, `tree?`, `toggleIconType?`.
- `TreeItemProps` declares `item`, `indent?`, `asChild?`.
- `TreeItemLabelProps` declares `item?`.
- Example items include `tree-default`, `tree-line`, `tree-icon`, `tree-plus-minus`.
