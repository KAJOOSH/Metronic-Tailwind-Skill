# KTUI data reference

These are public entrypoints and source-level identifiers from [KTUI 1.2.7](https://registry.npmjs.org/@keenthemes%2fktui/1.2.7). The selector lists combine documentation and source literals, including controls and runtime-added markers. Inspect the example structure before adding an attribute. Match method parameter and event payload types to the installed package.

## DataTable

Pick local or remote data ownership. Define stable column keys and row IDs before adding state, filters, locks and bulk actions. [Official examples and API](https://ktui.io/docs/datatable)

- Runtime class `KTDataTable` from `@keenthemes/ktui/components/datatable`.
- Entry exports include `KTDataTableSortOrderInterface`, `KTDataTableDataInterface`, `KTDataTableState`, `KTDataTableInterface`, `KTDataTableResponseDataInterface`, `KTDataTableConfigInterface`, `KTDataTableColumnFilterTypeInterface`, `KTDataTableColumnFilterInterface`, `KTDataTableTextFilterInterface`, `KTDataTableNumericFilterInterface`, `KTDataTableDateRangeFilterInterface`, `KTDataTableCheckConfigInterface`, `KTDataTableCheckInterface`, `KTDataTableCheckChangePayloadInterface`, `KTDataTableLockedRowsConfigInterface`, `KTDataTableLockedColumnsConfigInterface`, `KTDataTableLockedLayoutConfigInterface`, `KTDataTableLayoutPluginContextInterface`, `KTDataTableLayoutPluginInterface`.
- Static methods declared here include `createInstances()`, `getInstance()`, `init()`, `reinit()`.
- Instance methods declared here include `getState()`, `sort()`, `goPage()`, `setPageSize()`, `reload()`, `redraw()`, `showSpinner()`, `hideSpinner()`, `setFilter()`, `dispose()`, `search()`, `isChecked()`, `toggle()`, `check()`, `uncheck()`, `getChecked()`, `refreshCheckboxes()`, `update()`.
- Markup and runtime selectors include `data-kt-datatable`, `data-kt-datatable-bulk-action`, `data-kt-datatable-check`, `data-kt-datatable-column`, `data-kt-datatable-column-sort`, `data-kt-datatable-column-width`, `data-kt-datatable-info`, `data-kt-datatable-info-empty`, `data-kt-datatable-initialized`, `data-kt-datatable-page-size`, `data-kt-datatable-pagination`, `data-kt-datatable-row-check`, `data-kt-datatable-search`, `data-kt-datatable-size`, `data-kt-datatable-spinner`, `data-kt-datatable-state-namespace`, `data-kt-datatable-state-save`, `data-kt-datatable-table`.
- Classes from `datatable.css` include `kt-datatable-info`, `kt-datatable-length`, `kt-datatable-loading`, `kt-datatable-locked-cell`, `kt-datatable-locked-header`, `kt-datatable-locked-header-section`, `kt-datatable-locked-layout`, `kt-datatable-locked-layout-separate`, `kt-datatable-locked-left`, `kt-datatable-locked-right`, `kt-datatable-overlay`, `kt-datatable-pagination`, `kt-datatable-pagination-button`, `kt-datatable-pagination-more`, `kt-datatable-pagination-next`, `kt-datatable-pagination-prev`, `kt-datatable-toolbar`.
- Literal callback event names include `change`, `changed`, `checked`, `unchecked`.
- The event adapter prefixes table DOM events with `kt.datatable.`. For example, `update` maps to `kt.datatable.update`. Include provider errors and checkbox events when wiring state updates. See the [event API](https://ktui.io/docs/datatable#events).
- Instance contract of `KTDataTableInterface` include `sort`, `goPage`, `reload`, `setPageSize`, `showSpinner`, `hideSpinner`, `redraw`, `search`, `setFilter`, `getState`, `dispose`, `isChecked`, `toggle`, `check`, `uncheck`, `getChecked`, `refreshCheckboxes`, `update`.
- Contract members of `KTDataTableResponseDataInterface` include `data`, `totalCount`.
- Configuration keys of `KTDataTableLockedRowsConfigInterface` include `top?`, `bottom?`.
- Configuration keys of `KTDataTableLockedColumnsConfigInterface` include `left?`, `right?`.
- Configuration keys of `KTDataTableLockedLayoutConfigInterface` include `stickyHeader?`, `stickyRows?`, `stickyColumns?`.
- Contract members of `KTDataTableLayoutPluginContextInterface` include `rootElement`, `tableElement`, `theadElement`, `tbodyElement`, `config`.
- Contract members of `KTDataTableLayoutPluginInterface` include `beforeDraw?`, `afterDraw?`, `dispose?`.
- Configuration keys of `KTDataTableConfigInterface` include `requestMethod?`, `requestHeaders?`, `requestCredentials?`, `apiEndpoint?`, `mapResponse?`, `mapRequest?`, `pageSize?`, `pageMore?`, `pageMoreLimit?`, `stateSave?`, `stateNamespace?`, `pageSizes?`, `columns?`, `infoEmpty?`, `info?`, `loading?`, `sort?`, `search?`, `pagination?`, `attributes?`, `checkbox?`, `tableLayout?`, `lockedLayout?`, `layoutPlugin?`, `_state?`, `_data?`, `loadingClass?`.
- Contract members of `KTDataTableTextFilterInterface` include `column`, `type`, `value`.
- Contract members of `KTDataTableNumericFilterInterface` include `column`, `type`, `value`.
- Contract members of `KTDataTableDateRangeFilterInterface` include `column`, `type`, `value`.
- Configuration keys of `KTDataTableCheckConfigInterface` include `target`, `checkedClass`.
- Contract members of `KTDataTableCheckInterface` include `toggle`, `check`, `uncheck`, `isChecked`, `getChecked`.
- Contract members of `KTDataTableCheckChangePayloadInterface` include `cancel?`.

Internal source modules in this component directory:

- `datatable-checkbox.ts`
- `datatable-column-utils.ts`
- `datatable-contracts.ts`
- `datatable-defaults.ts`
- `datatable-layout-plugin.ts`
- `datatable-local-provider.ts`
- `datatable-pagination-renderer.ts`
- `datatable-registry.ts`
- `datatable-remote-provider.ts`
- `datatable-search-handler.ts`
- `datatable-sort.ts`
- `datatable-spinner.ts`
- `datatable-state-persistence.ts`
- `datatable-state-store.ts`
- `datatable-table-renderer.ts`
- `datatable-utils.ts`
- `datatable.ts`
- `index.ts`
- `types.ts`

## Select

Treat the native select as the form contract. Check search, tags, remote values, templates and placement separately. [Official examples and API](https://ktui.io/docs/select)

- Runtime class `KTSelect` from `@keenthemes/ktui/components/select`.
- Entry exports include `KTSelectRemote`, `KTSelectCombobox`, `KTSelectSearch`, `KTSelectTags`, `KTSelectDropdown`, `filterOptions`, `FocusManager`, `EventManager`, `TypeToSearchBuffer`, `KTSelectConfigInterface`, `KTSelectOption`.
- Static methods declared here include `config()`, `createInstances()`, `init()`, `getInstance()`, `getOrCreateInstance()`.
- Instance methods declared here include `getElement()`, `openDropdown()`, `closeDropdown()`, `updateDropdownPosition()`, `updateSelectedOptionDisplay()`, `clearSelection()`, `deselectOption()`, `setSelectedOptions()`, `selectFocusedOption()`, `getSearchInput()`, `getSelectedOptions()`, `getValue()`, `getConfig()`, `getOptionsElement()`, `getDropdownElement()`, `getValueDisplayElement()`, `getWrapperElement()`, `showAllOptions()`, `enableMultiSelect()`, `disableMultiSelect()`, `toggleSelection()`, `dispose()`, `enable()`, `disable()`, `update()`, `reload()`, `refresh()`, `isDropdownOpen()`, `getSelectedOptionsText()`, `renderDisplayTemplateForSelected()`, `getDisplayElement()`, `updateSelectAllButtonState()`, `destroy()`.
- Markup and runtime selectors include `data-kt-modal`, `data-kt-select`, `data-kt-select-clear-button`, `data-kt-select-close-on-enter`, `data-kt-select-close-on-other-open`, `data-kt-select-combobox`, `data-kt-select-combobox-values`, `data-kt-select-config`, `data-kt-select-data-field-text`, `data-kt-select-data-field-value`, `data-kt-select-data-url`, `data-kt-select-debug`, `data-kt-select-disabled`, `data-kt-select-dispatch-global-events`, `data-kt-select-display`, `data-kt-select-dropdown`, `data-kt-select-dropdown-container`, `data-kt-select-dropdown-zindex`, `data-kt-select-enable-search`, `data-kt-select-initialized`, `data-kt-select-load-more`, `data-kt-select-max-selections`, `data-kt-select-multiple`, `data-kt-select-option`, `data-kt-select-options`, `data-kt-select-placeholder`, `data-kt-select-pre-selected`, `data-kt-select-read-demo`, `data-kt-select-remote`, `data-kt-select-remove-button`, `data-kt-select-search`, `data-kt-select-search-autofocus`, `data-kt-select-search-debounce`, `data-kt-select-search-empty`, `data-kt-select-search-min-length`, `data-kt-select-search-param`, `data-kt-select-search-placeholder`, `data-kt-select-select-all`, `data-kt-select-selected-count`, `data-kt-select-tag`, `data-kt-select-tags`, `data-kt-select-value`, `data-kt-select-wrapper`, `data-kt-text-container`.
- Classes from `select.css` include `kt-input`, `kt-select`, `kt-select-arrow`, `kt-select-display`, `kt-select-dropdown`, `kt-select-group`, `kt-select-group-header`, `kt-select-label`, `kt-select-lg`, `kt-select-loading`, `kt-select-option`, `kt-select-option-text`, `kt-select-options`, `kt-select-placeholder`, `kt-select-search`, `kt-select-search-empty`, `kt-select-select-all`, `kt-select-select-all-button`, `kt-select-selected-count`, `kt-select-sm`, `kt-select-tag`, `kt-select-tag-remove`, `kt-select-wrapper`.
- Literal callback event names include `change`, `close`, `disabled`, `enabled`, `refreshed`, `refreshError`, `reloadComplete`, `reloadError`, `reloadStart`, `show`, `updated`, `updateError`.
- Literal browser event names include `change`, `close`, `disabled`, `dropdown.close`, `dropdown.show`, `enabled`, `refreshError`, `refreshed`, `reloadComplete`, `reloadError`, `reloadStart`, `remoteSearchEnd`, `remoteSearchStart`, `show`, `updateError`, `updated`.
- Configuration keys of `KTSelectConfigInterface` include `loadMoreText?`, `debug?`, `placeholder?`, `allowClear?`, `multiple?`, `maxSelections?`, `disabled?`, `isRequired?`, `enableSearch?`, `searchEmpty?`, `searchPlaceholder?`, `searchAutofocus?`, `searchMinLength?`, `searchMaxItems?`, `searchDebounce?`, `searchParam?`, `clearSearchOnClose?`, `closeOnEnter?`, `selectAllText?`, `clearAllText?`, `enableSelectAll?`, `showSelectedCount?`, `selectedCountText?`, `renderSelected?`, `label?`, `height`, `items?`, `isLoading?`, `onFetch?`, `remote?`, `dataUrl?`, `apiDataProperty?`, `remoteErrorMessage?`, `dataValueField?`, `dataFieldText?`, `pagination?`, `paginationLimit?`, `paginationPageParam?`, `paginationLimitParam?`, `paginationTotalParam?`, `dropdownZindex?`, `dropdownContainer?`, `dropdownPlacement?`, `dropdownFlip?`, `dropdownPreventOverflow?`, `dropdownStrategy?`, `dropdownWidth?`, `closeOnOtherOpen?`, `dispatchGlobalEvents?`, `dropdownClass?`, `displayClass?`, `optionsClass?`, `searchClass?`, `searchEmptyClass?`, `loadingClass?`, `tagClass?`, `loadMoreClass?`, `wrapperClass?`, `errorClass?`, `tags?`, `combobox?`, `maxSelection?`, `placeholderClass?`, `placeholderTemplate?`, `displaySeparator?`, `displayTemplate?`, `displayMaxSelected?`, `optionTemplate?`, `optionClass?`, `tagTemplate?`, `dropdownTemplate?`, `searchEmptyTemplate?`, `templates?`, `config?`, `optionsConfig?`.
- Contract members of `KTSelectOption` include `id`, `title`, `selected?`, `disabled?`.
- Contract members of `KTSelectOption` include `id`, `title`, `selected?`, `disabled?`.

Internal source modules in this component directory:

- `combobox.ts`
- `config.ts`
- `dropdown.ts`
- `index.ts`
- `option.ts`
- `remote.ts`
- `search.ts`
- `select.ts`
- `tags.ts`
- `templates.ts`
- `types.ts`
- `utils.ts`
