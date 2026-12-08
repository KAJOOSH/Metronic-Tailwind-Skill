# KTUI style-only modules

These directories contribute CSS in [KTUI 1.2.7](https://registry.npmjs.org/@keenthemes%2fktui/1.2.7). Browser-native semantics or a separate runtime own their behavior. The full component stylesheet is shipped at `@keenthemes/ktui/styles.css`.

## Alert

Pair the visual shell with appropriate status semantics and use Dismiss for close behavior. [Documentation](https://ktui.io/docs/alert)

- `alert.css` defines `kt-alert`, `kt-alert-actions`, `kt-alert-close`, `kt-alert-content`, `kt-alert-description`, `kt-alert-destructive`, `kt-alert-icon`, `kt-alert-info`, `kt-alert-lg`, `kt-alert-light`, `kt-alert-mono`, `kt-alert-outline`, `kt-alert-primary`, `kt-alert-sm`, `kt-alert-success`, `kt-alert-title`, `kt-alert-toolbar`, `kt-alert-warning`.

## Avatar

Use image and fallback content, then layer optional badge or status indicators. [Documentation](https://ktui.io/docs/avatar)

- `avatar.css` defines `kt-avatar`, `kt-avatar-fallback`, `kt-avatar-image`, `kt-avatar-indicator`, `kt-avatar-status`, `kt-avatar-status-away`, `kt-avatar-status-busy`, `kt-avatar-status-offline`, `kt-avatar-status-online`.

## Badge

Use a separate button for a removable badge action. [Documentation](https://ktui.io/docs/badge)

- `badge.css` defines `kt-badge`, `kt-badge-btn`, `kt-badge-destructive`, `kt-badge-disabled`, `kt-badge-dot`, `kt-badge-ghost`, `kt-badge-info`, `kt-badge-lg`, `kt-badge-light`, `kt-badge-mono`, `kt-badge-outline`, `kt-badge-primary`, `kt-badge-secondary`, `kt-badge-sm`, `kt-badge-stroke`, `kt-badge-success`, `kt-badge-warning`, `kt-badge-xs`.

## Breadcrumb

Label the navigation and mark the active page. [Documentation](https://ktui.io/docs/breadcrumb)

- `breadcrumb.css` defines `kt-breadcrumb`, `kt-breadcrumb-ellipsis`, `kt-breadcrumb-item`, `kt-breadcrumb-link`, `kt-breadcrumb-page`, `kt-breadcrumb-separator`.

## Btn

Use native button/link semantics. A group can compose normal buttons without a group runtime. [Documentation](https://ktui.io/docs/button)

- `btn.css` defines `kt-btn`, `kt-btn-destructive`, `kt-btn-dim`, `kt-btn-ghost`, `kt-btn-icon`, `kt-btn-lg`, `kt-btn-mono`, `kt-btn-outline`, `kt-btn-primary`, `kt-btn-secondary`, `kt-btn-sm`.

## Card

Compose layout slots and keep loading state in the feature that loads the content. [Documentation](https://ktui.io/docs/card)

- `card.css` defines `kt-card`, `kt-card-accent`, `kt-card-border`, `kt-card-content`, `kt-card-description`, `kt-card-footer`, `kt-card-grid`, `kt-card-group`, `kt-card-header`, `kt-card-heading`, `kt-card-rounded-b`, `kt-card-rounded-t`, `kt-card-table`, `kt-card-title`, `kt-card-toolbar`, `kt-table`, `kt-table-border`, `kt-table-cell-center`.

## Checkbox

Use the native checked, disabled and indeterminate states. [Documentation](https://ktui.io/docs/checkbox)

- `checkbox.css` defines `kt-checkbox`, `kt-checkbox-lg`, `kt-checkbox-mono`, `kt-checkbox-sm`.

## Form

Use layout classes around real labels, controls and descriptions. [Documentation](https://ktui.io/docs/approach)

- `form.css` defines `kt-checkbox`, `kt-form`, `kt-form-actions`, `kt-form-control`, `kt-form-control-inline`, `kt-form-description`, `kt-form-item`, `kt-form-label`, `kt-form-message`, `kt-radio`, `kt-switch`.

## Input

The input and input-group styles span text inputs, file inputs, sizing and addons. [Documentation](https://ktui.io/docs/input)

- `input-group.css` defines `kt-btn`, `kt-btn-outline`, `kt-input`, `kt-input-addon`, `kt-input-group`, `kt-select`.
- `input.css` defines `kt-input`, `kt-input-addon`, `kt-input-addon-icon`, `kt-input-addon-lg`, `kt-input-addon-sm`, `kt-input-ghost`, `kt-input-lg`, `kt-input-sm`.

## Kbd

Use the kbd element for a displayed keyboard shortcut. [Documentation](https://ktui.io/docs/kbd)

- `kbd.css` defines `kt-kbd`, `kt-kbd-outline`, `kt-kbd-sm`, `kt-kbd-xs`.

## Label

Use a real label associated with the form control. [Documentation](https://ktui.io/docs/approach)

- `label.css` defines `kt-checkbox`, `kt-label`, `kt-label-secondary`, `kt-radio`, `kt-switch`.

## Link

Keep the href and keyboard semantics of an anchor. [Documentation](https://ktui.io/docs/link)

- `link.css` defines `kt-link`, `kt-link-dashed`, `kt-link-disabled`, `kt-link-inverse`, `kt-link-lg`, `kt-link-mono`, `kt-link-sm`, `kt-link-underline`, `kt-link-underlined`.

## Pagination

Provide page navigation and current-page state from the app or table engine. [Documentation](https://ktui.io/docs/pagination)

- `pagination.css` defines `kt-pagination`, `kt-pagination-ellipsis`, `kt-pagination-item`.

## Popover

Popover styling can be paired with the Tooltip example for behavior. [Documentation](https://ktui.io/docs/tooltip)

- `popover.css` defines `kt-popover`, `kt-popover-content`, `kt-popover-header`.

## Progress

Expose a visible and programmatic progress value when it is determinate. [Documentation](https://ktui.io/docs/progress)

- `progress.css` defines `kt-progress`, `kt-progress-destructive`, `kt-progress-indicator`, `kt-progress-info`, `kt-progress-mono`, `kt-progress-primary`, `kt-progress-success`, `kt-progress-warning`.

## Radio

Give radios the same name within a group and label individual options. [Documentation](https://ktui.io/docs/radio-group)

- `radio.css` defines `kt-radio`, `kt-radio-lg`, `kt-radio-mono`, `kt-radio-sm`.

## Separator

Use the matching orientation and visible or decorative semantics. [Documentation](https://ktui.io/docs/separator)

- `separator.css` defines `kt-separator`, `kt-separator-vertical`.

## Skeleton

Keep loading status outside decorative placeholders. [Documentation](https://ktui.io/docs/skeleton)

- `skeleton.css` defines `kt-skeleton`.

## Switch

Retain the native checkbox state and its accessible label. [Documentation](https://ktui.io/docs/switch)

- `switch.css` defines `kt-switch`, `kt-switch-lg`, `kt-switch-sm`.

## Table

Keep table semantics for display-only content and choose a separate engine if needed. [Documentation](https://ktui.io/docs/approach)

- `table.css` defines `kt-table`, `kt-table-border`, `kt-table-border-b`, `kt-table-border-e`, `kt-table-border-s`, `kt-table-border-t`, `kt-table-col`, `kt-table-col-label`, `kt-table-col-sort`, `kt-table-highlight`, `kt-table-wrapper`.

## Textarea

Use a native textarea for multiline form values and link errors to it. [Documentation](https://ktui.io/docs/textarea)

- `textarea.css` defines `kt-textarea`, `kt-textarea-lg`, `kt-textarea-sm`.

## Toggle Group

Compose the visual group around the correct checked or pressed control. [Documentation](https://ktui.io/docs/toggle-group)

- `toggle-group.css` defines `kt-btn`, `kt-toggle-group`.
