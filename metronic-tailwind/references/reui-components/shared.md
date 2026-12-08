# ReUI v1 UI Components

Match the installed files to the v1 item before reusing its API. Each entry lists the public exports and locally declared prop keys when source exposes them. The full item, dependency chain and example modules are in the [registry manifest](registry.json).

## Alert

[Official v1 component guide](https://v1.reui.io/docs/alert) · [Reviewed registry payload](https://v1.reui.io/r/alert.json)

- Declared npm dependencies include `clsx`, `tailwind-merge`, `class-variance-authority`, `lucide-react`.
- `alert.tsx` exports `Alert`, `AlertContent`, `AlertDescription`, `AlertIcon`, `AlertTitle`, `AlertToolbar`.
- `AlertProps` declares `close?`, `onClose?`.
- Example items include `alert-default`, `alert-solid`, `alert-mono`, `alert-outline`, `alert-light`, `alert-size`, `alert-extended`, `alert-actions`.

## Calendar

[Official v1 component guide](https://v1.reui.io/docs/calendar) · [Reviewed registry payload](https://v1.reui.io/r/calendar.json)

- Declared npm dependencies include `react-day-picker`, `clsx`, `tailwind-merge`, `class-variance-authority`, `lucide-react`, `radix-ui`.
- `calendar.tsx` exports `Calendar`.
- Example items include `calendar-default`, `calendar-multiple-months`.

## Card

[Official v1 component guide](https://v1.reui.io/docs/card) · [Reviewed registry payload](https://v1.reui.io/r/card.json)

- Declared npm dependencies include `clsx`, `tailwind-merge`, `class-variance-authority`.
- `card.tsx` exports `Card`, `CardContent`, `CardDescription`, `CardFooter`, `CardHeader`, `CardHeading`, `CardTable`, `CardTitle`, `CardToolbar`.
- Example items include `card-default`, `card-accent`.

## Chart

[Official v1 component guide](https://v1.reui.io/docs/chart) · [Reviewed registry payload](https://v1.reui.io/r/chart.json)

- Declared npm dependencies include `recharts@2.15.1`, `clsx`, `tailwind-merge`, `recharts`.
- `chart.tsx` exports `ChartConfig`, `ChartContainer`, `ChartLegend`, `ChartLegendContent`, `ChartStyle`, `ChartTooltip`, `ChartTooltipContent`.
- `ChartContextProps` declares `config`.
- `ChartContainer` declares `config`, `children`.
- `ChartStyle` declares `id`, `config`.
- `ChartTooltipContent` declares `hideLabel?`, `hideIndicator?`, `indicator?`, `nameKey?`, `labelKey?`.
- `ChartLegendContent` declares `hideIcon?`, `nameKey?`.
- Example items include `chart-default`.

## Code

[Official v1 component guide](https://v1.reui.io/docs/code) · [Reviewed registry payload](https://v1.reui.io/r/code.json)

- Declared npm dependencies include `radix-ui`, `clsx`, `tailwind-merge`, `class-variance-authority`, `lucide-react`.
- `code.tsx` exports `Code`, `CodeProps`, `codeVariants`.
- `CodeProps` declares `asChild?`, `showCopyButton?`, `copyText?`.
- Example items include `code-default`, `code-copy-button`, `code-variants`, `code-sizes`.

## Data Grid

[Official v1 component guide](https://v1.reui.io/docs/data-grid) · [Reviewed registry payload](https://v1.reui.io/r/data-grid.json)

- Declared npm dependencies include `@tanstack/react-table`, `clsx`, `tailwind-merge`.
- `data-grid.tsx` exports `DataGrid`, `DataGridApiFetchParams`, `DataGridApiResponse`, `DataGridContainer`, `DataGridContextProps`, `DataGridProps`, `DataGridProvider`, `DataGridRequestParams`, `useDataGrid`.
- `DataGridApiFetchParams` declares `pageIndex`, `pageSize`, `sorting?`, `filters?`, `searchQuery?`.
- `DataGridApiResponse` declares `data`, `empty`, `pagination`.
- `DataGridContextProps` declares `props`, `table`, `recordCount`, `isLoading`.
- `DataGridRequestParams` declares `pageIndex`, `pageSize`, `sorting?`, `columnFilters?`.
- `DataGridProps` declares `className?`, `table?`, `recordCount`, `children?`, `onRowClick?`, `isLoading?`, `loadingMode?`, `loadingMessage?`, `emptyMessage?`, `tableLayout?`, `tableClassNames?`.
- `DataGridProvider` declares `table`.
- `DataGridContainer` declares `children`, `className?`, `border?`.
- Example items include `data-grid-default`, `data-grid-cell-border`, `data-grid-dense`, `data-grid-light`, `data-grid-stripped`, `data-grid-auto-width`, `data-grid-row-selection`, `data-grid-expandable-row`, `data-grid-sub-data-grid`, `data-grid-column-icons`, `data-grid-sortable-columns`, `data-grid-movable-columns`, `data-grid-draggable-columns`, `data-grid-draggable-rows`, `data-grid-resizable-columns`, `data-grid-pinnable-columns`, `data-grid-sticky-header`, `data-grid-column-controls`, `data-grid-card`, `data-grid-columns-visibility`, `data-grid-skeleton`, `data-grid-crud`.
- Grid auxiliaries include `data-grid-column-filter`, `data-grid-column-header`, `data-grid-column-visibility`, `data-grid-pagination`, `data-grid-table` and the row/column DnD items. Read their file exports in the [registry manifest](registry.json).

## Drawer

[Official v1 component guide](https://v1.reui.io/docs/drawer) · [Reviewed registry payload](https://v1.reui.io/r/drawer.json)

- Declared npm dependencies include `vaul`, `clsx`, `tailwind-merge`.
- `drawer.tsx` exports `Drawer`, `DrawerClose`, `DrawerContent`, `DrawerDescription`, `DrawerFooter`, `DrawerHeader`, `DrawerOverlay`, `DrawerPortal`, `DrawerTitle`, `DrawerTrigger`.
- Example items include `drawer-default`.

## File Upload

[Official v1 component guide](https://v1.reui.io/docs/file-upload) · [Reviewed registry payload](https://v1.reui.io/r/file-upload.json)

- The root item only declares a file target. Use [the default composition](https://v1.reui.io/r/file-upload-default.json) for the upload hook and implementation.
- `use-file-upload.ts` exports `FileMetadata`, `FileUploadActions`, `FileUploadOptions`, `FileUploadState`, `FileWithPreview`, `formatBytes`, `useFileUpload`.
- `FileMetadata` declares `name`, `size`, `type`, `url`, `id`.
- `FileWithPreview` declares `file`, `id`, `preview?`.
- `FileUploadOptions` declares `maxFiles?`, `maxSize?`, `accept?`, `multiple?`, `initialFiles?`, `onFilesChange?`, `onFilesAdded?`, `onError?`.
- `FileUploadState` declares `files`, `isDragging`, `errors`.
- `FileUploadActions` declares `addFiles`, `removeFile`, `clearFiles`, `clearErrors`, `handleDragEnter`, `handleDragLeave`, `handleDragOver`, `handleDrop`, `handleFileChange`, `openFileDialog`, `getInputProps`.
- Example items include `file-upload-default`, `file-upload-avatar-upload`, `file-upload-compact-upload`, `file-upload-gallery-upload`, `file-upload-progress-upload`, `file-upload-table-upload`, `file-upload-image-upload`, `file-upload-sortable`, `file-upload-card-upload`, `file-upload-cover-upload`.

## Kanban

[Official v1 component guide](https://v1.reui.io/docs/kanban) · [Reviewed registry payload](https://v1.reui.io/r/kanban.json)

- Declared npm dependencies include `@dnd-kit/core`, `@dnd-kit/sortable`, `clsx`, `tailwind-merge`, `@dnd-kit/utilities`, `@radix-ui/react-slot`.
- `kanban.tsx` exports `Kanban`, `KanbanBoard`, `KanbanBoardProps`, `KanbanColumn`, `KanbanColumnContent`, `KanbanColumnContentProps`, `KanbanColumnHandle`, `KanbanColumnHandleProps`, `KanbanColumnProps`, `KanbanItem`, `KanbanItemHandle`, `KanbanItemHandleProps`, `KanbanItemProps`, `KanbanMoveEvent`, `KanbanOverlay`, `KanbanOverlayProps`, `KanbanRootProps`.
- `KanbanContextProps` declares `columns`, `setColumns`, `getItemId`, `columnIds`, `activeId`, `setActiveId`, `findContainer`, `isColumn`.
- `KanbanMoveEvent` declares `event`, `activeContainer`, `activeIndex`, `overContainer`, `overIndex`.
- `KanbanRootProps` declares `value`, `onValueChange`, `getItemValue`, `children`, `className?`, `onMove?`.
- `KanbanBoardProps` declares `className?`, `children`.
- `KanbanColumnProps` declares `value`, `className?`, `children`, `disabled?`.
- `KanbanColumnHandleProps` declares `asChild?`, `className?`, `children?`, `cursor?`.
- `KanbanItemProps` declares `value`, `asChild?`, `className?`, `children`, `disabled?`.
- `KanbanItemHandleProps` declares `asChild?`, `className?`, `children?`, `cursor?`.
- `KanbanColumnContentProps` declares `value`, `className?`, `children`.
- `KanbanOverlayProps` declares `className?`, `children?`.
- Example items include `kanban-default`, `kanban-overlay`.

## Kbd

[Official v1 component guide](https://v1.reui.io/docs/kbd) · [Reviewed registry payload](https://v1.reui.io/r/kbd.json)

- `kbd.tsx` exports `Kbd`, `KbdGroup`.
- Example items include `kbd-default`, `kbd-tooltip`.

## Pagination

[Official v1 component guide](https://v1.reui.io/docs/pagination) · [Reviewed registry payload](https://v1.reui.io/r/pagination.json)

- Declared npm dependencies include `clsx`, `tailwind-merge`, `lucide-react`.
- `pagination.tsx` exports `Pagination`, `PaginationContent`, `PaginationEllipsis`, `PaginationItem`.
- Example items include `pagination-default`, `pagination-icon`, `pagination-card`.

## Rating

[Official v1 component guide](https://v1.reui.io/docs/rating) · [Reviewed registry payload](https://v1.reui.io/r/rating.json)

- Declared npm dependencies include `clsx`, `tailwind-merge`, `class-variance-authority`, `lucide-react`.
- `rating.tsx` exports `Rating`.
- `Rating` declares `rating`, `maxRating?`, `showValue?`, `starClassName?`, `editable?`, `onRatingChange?`.
- Example items include `rating-default`, `rating-decimal`, `rating-show-value`, `rating-editable`, `rating-size`, `rating-statistics`.

## Resizable

[Official v1 component guide](https://v1.reui.io/docs/resizable) · [Reviewed registry payload](https://v1.reui.io/r/resizable.json)

- Declared npm dependencies include `react-resizable-panels`, `clsx`, `tailwind-merge`, `lucide-react`.
- `resizable.tsx` exports `ResizableHandle`, `ResizablePanel`, `ResizablePanelGroup`.
- `ResizableHandle` declares `withHandle?`.
- Example items include `resizable-default`, `resizable-vertical`, `resizable-handle`.

## Scrollspy

[Official v1 component guide](https://v1.reui.io/docs/scrollspy) · [Reviewed registry payload](https://v1.reui.io/r/scrollspy.json)

- `scrollspy.tsx` exports `Scrollspy`.
- `ScrollspyProps` declares `children`, `targetRef?`, `onUpdate?`, `offset?`, `smooth?`, `className?`, `dataAttribute?`, `history?`, `throttleTime?`.
- Example items include `scrollspy-default`, `scrollspy-horizontal`.

## Skeleton

[Official v1 component guide](https://v1.reui.io/docs/skeleton) · [Reviewed registry payload](https://v1.reui.io/r/skeleton.json)

- Declared npm dependencies include `clsx`, `tailwind-merge`.
- `skeleton.tsx` exports `Skeleton`.
- Example items include `skeleton-default`.

## Sonner

[Official v1 component guide](https://v1.reui.io/docs/sonner) · [Reviewed registry payload](https://v1.reui.io/r/sonner.json)

- Declared npm dependencies include `next-themes`, `sonner`.
- `sonner.tsx` exports `Toaster`.
- Example items include `sonner-default`, `sonner-variants`.

## Sortable

[Official v1 component guide](https://v1.reui.io/docs/sortable) · [Reviewed registry payload](https://v1.reui.io/r/sortable.json)

- Declared npm dependencies include `@dnd-kit/core`, `@dnd-kit/sortable`, `clsx`, `tailwind-merge`, `@dnd-kit/utilities`, `@radix-ui/react-slot`.
- `sortable.tsx` exports `Sortable`, `SortableItem`, `SortableItemHandle`, `SortableItemHandleProps`, `SortableItemProps`, `SortableRootProps`.
- `SortableRootProps` declares `value`, `onValueChange`, `getItemValue`, `children`, `className?`, `onMove?`, `strategy?`, `onDragStart?`, `onDragEnd?`.
- `SortableItemProps` declares `value`, `asChild?`, `className?`, `children`, `disabled?`.
- `SortableItemHandleProps` declares `asChild?`, `className?`, `children?`, `cursor?`.
- Example items include `sortable-default`, `sortable-grid`, `sortable-nested`.

## Stepper

[Official v1 component guide](https://v1.reui.io/docs/stepper) · [Reviewed registry payload](https://v1.reui.io/r/stepper.json)

- Declared npm dependencies include `clsx`, `tailwind-merge`.
- `stepper.tsx` exports `Stepper`, `StepperContent`, `StepperContentProps`, `StepperDescription`, `StepperIndicator`, `StepperItem`, `StepperItemProps`, `StepperNav`, `StepperPanel`, `StepperProps`, `StepperSeparator`, `StepperTitle`, `StepperTrigger`, `StepperTriggerProps`, `useStepItem`, `useStepper`.
- `StepperProps` declares `defaultValue?`, `value?`, `onValueChange?`, `orientation?`, `indicators?`.
- `StepperItemProps` declares `step`, `completed?`, `disabled?`, `loading?`.
- `StepperTriggerProps` declares `asChild?`.
- `StepperContentProps` declares `value`, `forceMount?`.
- Example items include `stepper-default`, `stepper-states`, `stepper-indicators`, `stepper-controlled`, `stepper-progress`, `stepper-title`, `stepper-title-bar`, `stepper-title-status`, `stepper-title-description`, `stepper-inline-title`, `stepper-inline-title-description`, `stepper-vertical`, `stepper-vertical-title`, `stepper-vertical-title-description`.

## Table

[Official v1 component guide](https://v1.reui.io/docs/table) · [Reviewed registry payload](https://v1.reui.io/r/table.json)

- Declared npm dependencies include `clsx`, `tailwind-merge`.
- `table.tsx` exports `Table`, `TableBody`, `TableCaption`, `TableCell`, `TableFooter`, `TableHead`, `TableHeader`, `TableRow`.
- Example items include `table-default`, `table-vertical`.

## Textarea

[Official v1 component guide](https://v1.reui.io/docs/textarea) · [Reviewed registry payload](https://v1.reui.io/r/textarea.json)

- Declared npm dependencies include `clsx`, `tailwind-merge`, `class-variance-authority`.
- `textarea.tsx` exports `Textarea`, `textareaVariants`.
- Example items include `textarea-default`, `textarea-disabled`, `textarea-readonly`, `textarea-size`, `textarea-form`.
