# ReUI v1 Base UI Components

Match the installed files to the v1 item before reusing its API. Each entry lists the public exports and locally declared prop keys when source exposes them. The full item, dependency chain and example modules are in the [registry manifest](registry.json).

## Accordion

[Official v1 component guide](https://v1.reui.io/docs/base-accordion) · [Reviewed registry payload](https://v1.reui.io/r/base-accordion.json)

- Declared npm dependencies include `@base-ui-components/react`, `clsx`, `tailwind-merge`, `class-variance-authority`, `lucide-react`.
- `base-accordion.tsx` exports `Accordion`, `AccordionHeader`, `AccordionItem`, `AccordionPanel`, `AccordionTrigger`.
- `AccordionRootProps` declares `indicator?`.
- Example items include `base-accordion-default`, `base-accordion-outline`, `base-accordion-solid`, `base-accordion-indicator`, `base-accordion-nested`.

## Alert Dialog

[Official v1 component guide](https://v1.reui.io/docs/base-alert-dialog) · [Reviewed registry payload](https://v1.reui.io/r/base-alert-dialog.json)

- Declared npm dependencies include `@base-ui-components/react`, `clsx`, `tailwind-merge`, `class-variance-authority`, `lucide-react`.
- `base-alert-dialog.tsx` exports `AlertDialog`, `AlertDialogAction`, `AlertDialogBackdrop`, `AlertDialogClose`, `AlertDialogContent`, `AlertDialogDescription`, `AlertDialogFooter`, `AlertDialogHeader`, `AlertDialogPortal`, `AlertDialogTitle`, `AlertDialogTrigger`.
- `AlertDialogContent` declares `showDismissButton?`, `showBackdrop?`.
- Example items include `base-alert-dialog-default`, `base-alert-dialog-destructive`, `base-alert-dialog-dismiss`, `base-alert-dialog-no-backdrop`.

## Autocomplete

[Official v1 component guide](https://v1.reui.io/docs/base-autocomplete) · [Reviewed registry payload](https://v1.reui.io/r/base-autocomplete.json)

- Declared npm dependencies include `@base-ui-components/react`, `clsx`, `tailwind-merge`, `class-variance-authority`, `lucide-react`.
- `base-autocomplete.tsx` exports `Autocomplete`, `AutocompleteArrow`, `AutocompleteBackdrop`, `AutocompleteClear`, `AutocompleteCollection`, `AutocompleteContent`, `AutocompleteContentProps`, `AutocompleteControl`, `AutocompleteEmpty`, `AutocompleteGroup`, `AutocompleteGroupLabel`, `AutocompleteIcon`, `AutocompleteInput`, `AutocompleteItem`, `AutocompleteList`, `AutocompletePopup`, `AutocompletePortal`, `AutocompletePositioner`, `AutocompleteRow`, `AutocompleteSeparator`, `AutocompleteStatus`, `AutocompleteTrigger`, `AutocompleteValue`.
- `AutocompleteContentProps` declares `align?`, `sideOffset?`, `alignOffset?`, `side?`, `showBackdrop?`.
- Example items include `base-autocomplete-default`, `base-autocomplete-auto-highlight`, `base-autocomplete-clear-button`, `base-autocomplete-grouped`, `base-autocomplete-async-search`, `base-autocomplete-size`, `base-autocomplete-form`.

## Avatar

[Official v1 component guide](https://v1.reui.io/docs/base-avatar) · [Reviewed registry payload](https://v1.reui.io/r/base-avatar.json)

- Declared npm dependencies include `@base-ui-components/react`, `clsx`, `tailwind-merge`, `class-variance-authority`.
- `base-avatar.tsx` exports `Avatar`, `AvatarFallback`, `AvatarImage`, `AvatarIndicator`, `AvatarStatus`, `avatarStatusVariants`.
- Example items include `base-avatar-default`, `base-avatar-fallback`, `base-avatar-indicator`, `base-avatar-status`, `base-avatar-badge`, `base-avatar-size`, `base-avatar-group`, `base-avatar-users`.

## Badge

[Official v1 component guide](https://v1.reui.io/docs/base-badge) · [Reviewed registry payload](https://v1.reui.io/r/base-badge.json)

- Declared npm dependencies include `@base-ui-components/react`, `clsx`, `tailwind-merge`, `class-variance-authority`.
- `base-badge.tsx` exports `Badge`, `BadgeButton`, `BadgeButtonProps`, `BadgeDot`, `BadgeDotProps`, `BadgeProps`, `badgeVariants`.
- `BadgeProps` declares `asChild?`, `dotClassName?`, `disabled?`.
- `BadgeButtonProps` declares `asChild?`.
- Example items include `base-badge-default`, `base-badge-outline`, `base-badge-light`, `base-badge-ghost`, `base-badge-disabled`, `base-badge-size`, `base-badge-circle`, `base-badge-square`, `base-badge-with-icon`, `base-badge-with-dot`, `base-badge-remove-button`, `base-badge-as-child`.

## Breadcrumb

[Official v1 component guide](https://v1.reui.io/docs/base-breadcrumb) · [Reviewed registry payload](https://v1.reui.io/r/base-breadcrumb.json)

- Declared npm dependencies include `@base-ui-components/react`, `clsx`, `tailwind-merge`, `lucide-react`.
- `base-breadcrumb.tsx` exports `Breadcrumb`, `BreadcrumbEllipsis`, `BreadcrumbItem`, `BreadcrumbLink`, `BreadcrumbLinkProps`, `BreadcrumbList`, `BreadcrumbPage`, `BreadcrumbSeparator`.
- `BreadcrumbLinkProps` declares `asChild?`.
- Example items include `base-breadcrumb-default`, `base-breadcrumb-icon`, `base-breadcrumb-separator`, `base-breadcrumb-card`.

## Button

[Official v1 component guide](https://v1.reui.io/docs/base-button) · [Reviewed registry payload](https://v1.reui.io/r/base-button.json)

- Declared npm dependencies include `@base-ui-components/react`, `clsx`, `tailwind-merge`, `class-variance-authority`, `lucide-react`.
- `base-button.tsx` exports `Button`, `ButtonArrow`, `ButtonProps`, `buttonVariants`.
- `ButtonProps` declares `selected?`, `asChild?`.
- `ButtonArrowProps` declares `icon?`.
- Example items include `base-button-default`, `base-button-secondary`, `base-button-mono`, `base-button-destructive`, `base-button-outline`, `base-button-dashed`, `base-button-ghost`, `base-button-with-icon`, `base-button-as-input`, `base-button-icon`, `base-button-loading`, `base-button-badge`, `base-button-size`, `base-button-link`, `base-button-full-width`, `base-button-disabled`.

## Checkbox

[Official v1 component guide](https://v1.reui.io/docs/base-checkbox) · [Reviewed registry payload](https://v1.reui.io/r/base-checkbox-default.json)

- Declared npm dependencies include `clsx`, `tailwind-merge`, `@base-ui-components/react`, `class-variance-authority`, `lucide-react`.
- `base-checkbox.tsx` exports `Checkbox`, `checkboxVariants`.
- Example items include `base-checkbox-default`, `checkbox`, `base-checkbox-checked`, `base-checkbox-disabled`, `base-checkbox-indeterminate`, `base-checkbox-size`, `base-checkbox-form`.

## Collapsible

[Official v1 component guide](https://v1.reui.io/docs/base-collapsible) · [Reviewed registry payload](https://v1.reui.io/r/base-collapsible.json)

- Declared npm dependencies include `@base-ui-components/react`, `clsx`, `tailwind-merge`.
- `base-collapsible.tsx` exports `Collapsible`, `CollapsiblePanel`, `CollapsibleTrigger`.
- `CollapsibleTrigger` declares `asChild?`.
- Example items include `base-collapsible-default`, `base-collapsible-card`.

## Combobox

[Official v1 component guide](https://v1.reui.io/docs/base-combobox) · [Reviewed registry payload](https://v1.reui.io/r/base-combobox.json)

- Declared npm dependencies include `@base-ui-components/react`, `clsx`, `tailwind-merge`, `class-variance-authority`, `lucide-react`.
- `base-combobox.tsx` exports `Combobox`, `ComboboxArrow`, `ComboboxBackdrop`, `ComboboxChip`, `ComboboxChipRemove`, `ComboboxChips`, `ComboboxClear`, `ComboboxCollection`, `ComboboxContent`, `ComboboxControl`, `ComboboxEmpty`, `ComboboxGroup`, `ComboboxGroupLabel`, `ComboboxIcon`, `ComboboxInput`, `ComboboxItem`, `ComboboxItemIndicator`, `ComboboxList`, `ComboboxPopup`, `ComboboxPortal`, `ComboboxPositioner`, `ComboboxRow`, `ComboboxSeparator`, `ComboboxStatus`, `ComboboxTrigger`, `ComboboxValue`.
- `ComboboxContent` declares `align?`, `sideOffset?`, `alignOffset?`, `anchor?`, `side?`, `showBackdrop?`.
- Example items include `base-combobox-default`, `base-combobox-multi-select`, `base-combobox-external-tags`, `base-combobox-popup-input`, `base-combobox-grouped`, `base-combobox-creatable`, `base-combobox-size`, `base-combobox-form`.

## Context Menu

[Official v1 component guide](https://v1.reui.io/docs/base-context-menu) · [Reviewed registry payload](https://v1.reui.io/r/base-context-menu-default.json)

- Declared npm dependencies include `@base-ui-components/react`, `lucide-react`.
- `base-context-menu.tsx` exports `ContextMenu`, `ContextMenuCheckboxItem`, `ContextMenuContent`, `ContextMenuGroup`, `ContextMenuGroupLabel`, `ContextMenuItem`, `ContextMenuPortal`, `ContextMenuPositioner`, `ContextMenuRadioGroup`, `ContextMenuRadioItem`, `ContextMenuSeparator`, `ContextMenuShortcut`, `ContextMenuSub`, `ContextMenuSubContent`, `ContextMenuSubPopup`, `ContextMenuSubTrigger`, `ContextMenuTrigger`.
- `ContextMenuSubTrigger` declares `inset?`.
- `ContextMenuSubContent` declares `align?`, `sideOffset?`, `alignOffset?`, `side?`, `anchor?`.
- `ContextMenuContent` declares `align?`, `sideOffset?`, `alignOffset?`, `side?`, `anchor?`.
- `ContextMenuItem` declares `inset?`, `variant?`.
- `ContextMenuGroupLabel` declares `inset?`.
- Example items include `base-context-menu-default`, `context-menu`.

## Dialog

[Official v1 component guide](https://v1.reui.io/docs/base-dialog) · [Reviewed registry payload](https://v1.reui.io/r/base-dialog.json)

- Declared npm dependencies include `@base-ui-components/react`, `clsx`, `tailwind-merge`, `class-variance-authority`, `lucide-react`.
- `base-dialog.tsx` exports `Dialog`, `DialogAction`, `DialogBackdrop`, `DialogBody`, `DialogClose`, `DialogContent`, `DialogContentProps`, `DialogDescription`, `DialogFooter`, `DialogHeader`, `DialogPortal`, `DialogTitle`, `DialogTrigger`.
- `DialogContentProps` declares `showDismissButton?`, `showBackdrop?`, `fullscreen?`.
- Example items include `base-dialog-default`, `base-dialog-scroll`, `base-dialog-no-overlay`, `base-dialog-fullscreen`.

## Input

[Official v1 component guide](https://v1.reui.io/docs/base-input) · [Reviewed registry payload](https://v1.reui.io/r/base-input-default.json)

- Declared npm dependencies include `clsx`, `tailwind-merge`, `@base-ui-components/react`, `class-variance-authority`.
- `base-input.tsx` exports `Input`, `InputAddon`, `inputAddonVariants`, `InputGroup`, `inputVariants`, `InputWrapper`.
- Example items include `base-input-default`, `input`, `base-input-disabled`, `base-input-readonly`, `base-input-addon`, `base-input-icon`, `base-input-file`, `base-input-date`, `base-input-time`, `base-input-date-time`, `base-input-copy-to-clipboard`, `base-input-clear-button`, `base-input-size`, `base-input-form`.

## Menu

[Official v1 component guide](https://v1.reui.io/docs/base-menu) · [Reviewed registry payload](https://v1.reui.io/r/base-menu.json)

- Declared npm dependencies include `@base-ui-components/react`, `clsx`, `tailwind-merge`, `lucide-react`.
- `base-menu.tsx` exports `Menu`, `MenuArrow`, `MenuBackdrop`, `MenuCheckboxItem`, `MenuCheckboxItemIndicator`, `MenuContent`, `MenuGroup`, `MenuGroupLabel`, `MenuItem`, `MenuPopup`, `MenuPortal`, `MenuPositioner`, `MenuRadioGroup`, `MenuRadioItem`, `MenuRadioItemIndicator`, `MenuSeparator`, `MenuShortcut`, `MenuSubmenuRoot`, `MenuSubmenuTrigger`, `MenuTrigger`.
- `MenuContent` declares `align?`, `sideOffset?`, `alignOffset?`, `anchor?`, `side?`, `showBackdrop?`.
- `MenuItem` declares `inset?`, `variant?`.
- `MenuGroupLabel` declares `inset?`.
- `MenuSubmenuTrigger` declares `inset?`.
- Example items include `base-menu-default`, `base-menu-nested`, `base-menu-checkbox`, `base-menu-radio-group`.

## Menubar

[Official v1 component guide](https://v1.reui.io/docs/base-menubar) · [Reviewed registry payload](https://v1.reui.io/r/base-menubar.json)

- Declared npm dependencies include `@base-ui-components/react`, `lucide-react`.
- `base-menubar.tsx` exports `Menubar`, `MenubarCheckboxItem`, `MenubarContent`, `MenubarGroup`, `MenubarItem`, `MenubarLabel`, `MenubarMenu`, `MenubarPopup`, `MenubarPortal`, `MenubarPositioner`, `MenubarRadioGroup`, `MenubarRadioItem`, `MenubarSeparator`, `MenubarShortcut`, `MenubarSub`, `MenubarSubTrigger`, `MenubarTrigger`.
- `MenubarContent` declares `align?`, `sideOffset?`, `alignOffset?`, `anchor?`, `side?`, `showBackdrop?`.
- `MenubarItem` declares `inset?`, `variant?`.
- `MenubarLabel` declares `inset?`.
- `MenubarSubTrigger` declares `inset?`.
- Example items include `base-menubar-default`.

## Meter

[Official v1 component guide](https://v1.reui.io/docs/base-meter) · [Reviewed registry payload](https://v1.reui.io/r/base-meter-default.json)

- Declared npm dependencies include `clsx`, `tailwind-merge`, `@base-ui-components/react`.
- `base-meter.tsx` exports `Meter`, `MeterLabel`, `MeterValue`.
- Example items include `base-meter-default`, `meter`.

## Navigation Menu

[Official v1 component guide](https://v1.reui.io/docs/base-navigation-menu) · [Reviewed registry payload](https://v1.reui.io/r/base-navigation-menu.json)

- Declared npm dependencies include `@base-ui-components/react`, `clsx`, `tailwind-merge`, `class-variance-authority`, `lucide-react`.
- `base-navigation-menu.tsx` exports `NavigationMenu`, `NavigationMenuArrow`, `NavigationMenuContent`, `NavigationMenuItem`, `NavigationMenuLink`, `NavigationMenuList`, `NavigationMenuPopup`, `NavigationMenuPortal`, `NavigationMenuPositioner`, `NavigationMenuTrigger`, `navigationMenuTriggerStyle`, `NavigationMenuViewport`.
- Example items include `base-navigation-menu-default`, `base-navigation-menu-with-arrow`.

## Number Field

[Official v1 component guide](https://v1.reui.io/docs/base-number-field) · [Reviewed registry payload](https://v1.reui.io/r/base-number-field-default.json)

- Declared npm dependencies include `clsx`, `tailwind-merge`, `@base-ui-components/react`, `class-variance-authority`, `lucide-react`.
- `base-number-field.tsx` exports `NumberField`, `NumberFieldScrubArea`.
- Example items include `base-number-field-default`, `number-field`, `base-number-field-size`.

## Phone Input

[Official v1 component guide](https://v1.reui.io/docs/base-phone-input) · [Reviewed registry payload](https://v1.reui.io/r/base-phone-input.json)

- Declared npm dependencies include `react-phone-number-input`, `clsx`, `tailwind-merge`, `@base-ui-components/react`, `class-variance-authority`, `lucide-react`.
- `base-phone-input.tsx` exports `PhoneInput`.
- `PhoneInputProps` declares `onChange?`, `variant?`, `popupClassName?`, `scrollAreaClassName?`.
- `CountrySelectProps` declares `disabled?`, `value`, `options`, `onChange`.
- Example items include `base-phone-input-default`, `base-phone-input-size`, `base-phone-input-form`.

## Popover

[Official v1 component guide](https://v1.reui.io/docs/base-popover) · [Reviewed registry payload](https://v1.reui.io/r/base-popover.json)

- Declared npm dependencies include `@base-ui-components/react`.
- `base-popover.tsx` exports `Popover`, `PopoverAnchor`, `PopoverContent`, `PopoverContentProps`, `PopoverPositioner`, `PopoverTrigger`.
- `PopoverContentProps` declares `align?`, `sideOffset?`, `alignOffset?`, `side?`, `showArrow?`.
- Example items include `base-popover-default`, `base-popover-without-arrow`, `base-popover-position`.

## Preview Card

[Official v1 component guide](https://v1.reui.io/docs/base-preview-card) · [Reviewed registry payload](https://v1.reui.io/r/base-preview-card.json)

- Declared npm dependencies include `@base-ui-components/react`, `clsx`, `tailwind-merge`.
- `base-preview-card.tsx` exports `PreviewCard`, `PreviewCardContent`, `PreviewCardTrigger`.
- `PreviewCardContent` declares `align?`, `sideOffset?`, `side?`, `alignOffset?`, `showArrow?`.
- Example items include `base-preview-card-default`.

## Progress

[Official v1 component guide](https://v1.reui.io/docs/base-progress) · [Reviewed registry payload](https://v1.reui.io/r/base-progress.json)

- Declared npm dependencies include `@base-ui-components/react`, `clsx`, `tailwind-merge`.
- `base-progress.tsx` exports `Progress`, `ProgressValue`.
- Example items include `base-progress-default`, `base-progress-status`, `base-progress-sizes`, `base-progress-colors`, `base-progress-animated`.

## Radio Group

[Official v1 component guide](https://v1.reui.io/docs/base-radio-group) · [Reviewed registry payload](https://v1.reui.io/r/base-radio-group.json)

- Declared npm dependencies include `@base-ui-components/react`, `clsx`, `tailwind-merge`, `class-variance-authority`, `lucide-react`.
- `base-radio-group.tsx` exports `RadioGroup`, `RadioGroupItem`.
- `RadioGroup` declares `size?`.
- Example items include `base-radio-group-default`, `base-radio-group-checked`, `base-radio-group-disabled`, `base-radio-group-size`, `base-radio-group-form`.

## Scroll Area

[Official v1 component guide](https://v1.reui.io/docs/base-scroll-area) · [Reviewed registry payload](https://v1.reui.io/r/base-scroll-area-default.json)

- Declared npm dependencies include `clsx`, `tailwind-merge`, `@base-ui-components/react`, `class-variance-authority`, `lucide-react`.
- `base-scroll-area.tsx` exports `ScrollArea`, `ScrollBar`.
- Example items include `base-scroll-area-default`, `scroll-area`.

## Select

[Official v1 component guide](https://v1.reui.io/docs/base-select) · [Reviewed registry payload](https://v1.reui.io/r/base-select.json)

- Declared npm dependencies include `@base-ui-components/react`, `class-variance-authority`, `lucide-react`.
- `base-select.tsx` exports `Select`, `SelectClear`, `SelectContent`, `SelectGroup`, `SelectIndicator`, `SelectItem`, `SelectLabel`, `SelectSeparator`, `SelectTrigger`, `SelectTriggerProps`, `SelectValue`.
- `Select` declares `indicatorPosition?`, `indicatorVisibility?`, `indicator?`, `icon?`.
- `SelectValue` declares `placeholder?`.
- `SelectContent` declares `sideOffset?`, `side?`, `align?`, `alignOffset?`, `position?`.
- Example items include `base-select-default`, `base-select-indicator-position`, `base-select-clear`, `base-select-group`, `base-select-multiple`, `base-select-size`, `base-select-disabled`, `base-select-disabled-option`, `base-select-status`, `base-select-icon`, `base-select-custom-indicator`, `base-select-avatar`, `base-select-badge`, `base-select-scroll`, `base-select-form`.

## Separator

[Official v1 component guide](https://v1.reui.io/docs/base-separator) · [Reviewed registry payload](https://v1.reui.io/r/base-separator.json)

- Declared npm dependencies include `@base-ui-components/react`, `clsx`, `tailwind-merge`.
- `base-separator.tsx` exports `Separator`.
- Example items include `base-separator-default`.

## Sheet

[Official v1 component guide](https://v1.reui.io/docs/base-sheet) · [Reviewed registry payload](https://v1.reui.io/r/base-sheet-default.json)

- Declared npm dependencies include `clsx`, `tailwind-merge`, `@base-ui-components/react`, `class-variance-authority`, `lucide-react`.
- `base-sheet.tsx` exports `Sheet`, `SheetAction`, `SheetBody`, `SheetClose`, `SheetContent`, `SheetDescription`, `SheetFooter`, `SheetHeader`, `SheetTitle`, `SheetTrigger`.
- `SheetContent` declares `side?`.
- Example items include `base-sheet-default`, `sheet`, `base-sheet-side`, `base-sheet-scroll`.

## Slider

[Official v1 component guide](https://v1.reui.io/docs/base-slider) · [Reviewed registry payload](https://v1.reui.io/r/base-slider.json)

- Declared npm dependencies include `@base-ui-components/react`, `clsx`, `tailwind-merge`, `class-variance-authority`.
- `base-slider.tsx` exports `Slider`, `SliderThumb`.
- `Slider` declares `showTooltip?`, `tooltipContent?`, `tooltipVariant?`.
- Example items include `base-slider-default`, `base-slider-range`, `base-slider-input`, `base-slider-tooltip`, `base-slider-ticks`, `base-slider-labels`, `base-slider-rating`, `base-slider-form`, `base-slider-vertical`.

## Switch

[Official v1 component guide](https://v1.reui.io/docs/base-switch) · [Reviewed registry payload](https://v1.reui.io/r/base-switch-default.json)

- Declared npm dependencies include `clsx`, `tailwind-merge`, `class-variance-authority`, `@base-ui-components/react`.
- `base-switch.tsx` exports `Switch`, `SwitchThumb`, `switchVariants`.
- Example items include `base-switch-default`, `switch`, `base-switch-disabled`, `base-switch-size`, `base-switch-icon`, `base-switch-form`.

## Tabs

[Official v1 component guide](https://v1.reui.io/docs/base-tabs) · [Reviewed registry payload](https://v1.reui.io/r/base-tabs.json)

- Declared npm dependencies include `@base-ui-components/react`, `clsx`, `tailwind-merge`, `class-variance-authority`.
- `base-tabs.tsx` exports `Tabs`, `TabsContent`, `TabsList`, `TabsTrigger`.
- Example items include `base-tabs-default`, `base-tabs-button`, `base-tabs-line`, `base-tabs-pill`, `base-tabs-icon`, `base-tabs-badge`, `base-tabs-vertical`, `base-tabs-size-xs`, `base-tabs-size-sm`, `base-tabs-size-md`, `base-tabs-size-lg`, `base-tabs-disabled`.

## Toast

[Official v1 component guide](https://v1.reui.io/docs/base-toast) · [Reviewed registry payload](https://v1.reui.io/r/base-toast.json)

- Declared npm dependencies include `@base-ui-components/react`, `clsx`, `tailwind-merge`, `class-variance-authority`, `lucide-react`.
- `base-toast.tsx` exports `ToastPosition`, `ToastProvider`, `ToastSwipeDirection`, `ToastTimeout`, `ToastType`.
- `ToastProviderProps` declares `position?`, `timeout?`, `swipeDirection?`, `limit?`, `showCloseButton?`.
- `ToastListProps` declares `position`, `swipeDirection?`, `showCloseButton`.
- `use-toast.ts` exports `toastManager`, `useToast`.
- Example items include `base-toast-default`, `base-toast-positions`, `base-toast-close`, `base-toast-type`, `base-toast-custom`, `base-toast-promise`.

## Toggle

[Official v1 component guide](https://v1.reui.io/docs/base-toggle) · [Reviewed registry payload](https://v1.reui.io/r/base-toggle.json)

- Declared npm dependencies include `@base-ui-components/react`, `clsx`, `tailwind-merge`, `class-variance-authority`.
- `base-toggle.tsx` exports `Toggle`, `toggleVariants`.
- Example items include `base-toggle-default`, `base-toggle-text`, `base-toggle-outline`, `base-toggle-size`.

## Toggle Group

[Official v1 component guide](https://v1.reui.io/docs/base-toggle-group) · [Reviewed registry payload](https://v1.reui.io/r/base-toggle-group.json)

- Declared npm dependencies include `@base-ui-components/react`, `clsx`, `tailwind-merge`, `class-variance-authority`.
- `base-toggle-group.tsx` exports `ToggleGroup`, `ToggleGroupItem`.
- `ToggleGroupItem` declares `value`.
- Example items include `base-toggle-group-default`, `base-toggle-group-single`, `base-toggle-group-outline`, `base-toggle-group-size`.

## Toolbar

[Official v1 component guide](https://v1.reui.io/docs/base-toolbar) · [Reviewed registry payload](https://v1.reui.io/r/base-toolbar.json)

- Declared npm dependencies include `@base-ui-components/react`, `clsx`, `tailwind-merge`, `class-variance-authority`, `lucide-react`.
- `base-toolbar.tsx` exports `Toolbar`, `ToolbarButton`, `ToolbarGroup`, `ToolbarInput`, `ToolbarLink`, `ToolbarSeparator`.
- Example items include `base-toolbar-default`.

## Tooltip

[Official v1 component guide](https://v1.reui.io/docs/base-tooltip) · [Reviewed registry payload](https://v1.reui.io/r/base-tooltip.json)

- Declared npm dependencies include `@base-ui-components/react`, `class-variance-authority`.
- `base-tooltip.tsx` exports `Tooltip`, `TooltipArrow`, `TooltipArrowProps`, `TooltipContent`, `TooltipContentProps`, `TooltipProvider`, `TooltipTrigger`, `tooltipVariants`.
- `TooltipContentProps` declares `sideOffset?`, `side?`, `align?`, `alignOffset?`, `showArrow?`.
- Example items include `base-tooltip-default`, `base-tooltip-light`, `base-tooltip-side`, `base-tooltip-without-arrow`.
