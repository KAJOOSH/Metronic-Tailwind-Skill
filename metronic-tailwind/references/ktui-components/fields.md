# KTUI fields reference

These are public entrypoints and source-level identifiers from [KTUI 1.2.7](https://registry.npmjs.org/@keenthemes%2fktui/1.2.7). The selector lists combine documentation and source literals, including controls and runtime-added markers. Inspect the example structure before adding an attribute. Match method parameter and event payload types to the installed package.

## Clipboard

Use an explicit copy source. Use cut on editable fields and report clipboard failure through the app UI. [Official examples and API](https://ktui.io/docs/clipboard)

- Runtime class `KTClipboard` from `@keenthemes/ktui/components/clipboard`.
- Entry exports include `KTClipboardConfigInterface`, `KTClipboardInterface`.
- Static methods declared here include `getInstance()`, `getOrCreateInstance()`, `createInstances()`, `init()`.
- Instance methods declared here include `dispose()`.
- Markup and runtime selectors include `data-kt-clipboard`, `data-kt-clipboard-action`, `data-kt-clipboard-target`, `data-kt-clipboard-text`.
- Configuration keys of `KTClipboardConfigInterface` include `target?`, `text?`, `action?`, `copiedClass?`, `successEvent?`, `errorEvent?`.
- Instance contract of `KTClipboardInterface` include `getOption`, `getElement`, `on`, `off`, `dispose`.

## Image Input

Distinguish showing an image, reverting preview and submitting or deleting the stored image. [Official examples and API](https://ktui.io/docs/image-input)

- Runtime class `KTImageInput` from `@keenthemes/ktui/components/image-input`.
- Entry exports include `KTImageInputConfigInterface`, `KTImageInputInterface`.
- Static methods declared here include `getInstance()`, `getOrCreateInstance()`, `createInstances()`, `init()`.
- Instance methods declared here include `isEmpty()`, `isChanged()`, `remove()`, `update()`, `setPreviewUrl()`, `getPreviewUrl()`, `getSelectedFile()`.
- Markup and runtime selectors include `data-kt-image-input`, `data-kt-image-input-hidden-class`, `data-kt-image-input-placeholder`, `data-kt-image-input-preview`, `data-kt-image-input-remove`.
- Classes from `image-input.css` include `kt-image-input`, `kt-image-input-placeholder`, `kt-image-input-preview`, `kt-image-input-remove`.
- Literal callback event names include `change`, `changed`, `remove`.
- Literal browser event names include `change`, `changed`, `remove`.
- Configuration keys of `KTImageInputConfigInterface` include `hiddenClass`.
- Instance contract of `KTImageInputInterface` include `remove`, `getSelectedFile`.

## Input Number

Use native min/max/step and confirm which events are required for app or form synchronization. [Official examples and API](https://ktui.io/docs/input-number)

- Runtime class `KTInputNumber` from `@keenthemes/ktui/components/input-number`.
- Entry exports include `KTInputNumberConfigInterface`, `KTInputNumberEventPayloadInterface`, `KTInputNumberInterface`.
- Static methods declared here include `getInstance()`, `getOrCreateInstance()`, `createInstances()`, `init()`.
- Instance methods declared here include `getNumberInput()`, `getValue()`, `dispose()`.
- Markup and runtime selectors include `data-kt-input-number`, `data-kt-input-number-decrement`, `data-kt-input-number-increment`, `data-kt-input-number-lazy`.
- Literal callback event names include `change`, `input`.
- Literal browser event names include `kt.input-number.change`, `kt.input-number.input`.
- Contract members of `KTInputNumberEventPayloadInterface` include `value`, `valueAsString`, `min?`, `max?`, `step?`.
- Instance contract of `KTInputNumberInterface` include `getNumberInput`, `getValue`, `getOption`, `getElement`, `on`, `off`, `dispose`.

## PIN Input

Use an OTP hint when appropriate, score or validate the complete value in the form, and preserve the hidden input name. [Official examples and API](https://ktui.io/docs/pin-input)

- Runtime class `KTPinInput` from `@keenthemes/ktui/components/pin-input`.
- Entry exports include `KTPinInputConfigInterface`, `KTPinInputEventPayloadInterface`, `KTPinInputInterface`.
- Static methods declared here include `getInstance()`, `getOrCreateInstance()`, `createInstances()`, `init()`.
- Instance methods declared here include `getValue()`, `setValue()`, `dispose()`.
- Markup and runtime selectors include `data-kt-pin-input`, `data-kt-pin-input-available-chars`, `data-kt-pin-input-hidden`, `data-kt-pin-input-item`, `data-kt-pin-input-lazy`, `data-kt-pin-input-name`.
- Literal callback event names include `input`.
- Literal browser event names include `kt.pin-input.change`, `kt.pin-input.complete`, `kt.pin-input.input`.
- Configuration keys of `KTPinInputConfigInterface` include `lazy?`, `availableChars?`, `name?`.
- Contract members of `KTPinInputEventPayloadInterface` include `value`, `complete`, `cellCount`, `filledCount`, `cellIndex?`.
- Instance contract of `KTPinInputInterface` include `getOption`, `getElement`, `getValue`, `setValue`, `on`, `off`, `dispose`.

## Range Slider

Keep the native range field and update its output through the matching instance API. [Official examples and API](https://ktui.io/docs/range-slider)

- Runtime class `KTRangeSlider` from `@keenthemes/ktui/components/range-slider`.
- Entry exports include `KTRangeSliderConfigInterface`, `KTRangeSliderEventPayloadInterface`, `KTRangeSliderInterface`.
- Static methods declared here include `getInstance()`, `getOrCreateInstance()`, `createInstances()`, `init()`.
- Instance methods declared here include `getRangeInput()`, `getValue()`, `dispose()`.
- Markup and runtime selectors include `data-kt-range-slider`, `data-kt-range-slider-lazy`, `data-kt-range-slider-output`.
- Runtime CSS variables include `--kt-range-fill`.
- Literal callback event names include `change`, `input`.
- Literal browser event names include `kt.range-slider.change`, `kt.range-slider.input`.
- Configuration keys of `KTRangeSliderConfigInterface` include `output?`, `lazy?`.
- Contract members of `KTRangeSliderEventPayloadInterface` include `value`, `min`, `max`, `step?`.
- Instance contract of `KTRangeSliderInterface` include `getOption`, `getElement`, `getRangeInput`, `getValue`, `on`, `off`, `dispose`.

## Rating

Choose editable or read-only display, and verify any associated form value. [Official examples and API](https://ktui.io/docs/rating)

- Runtime class `KTRating` from `@keenthemes/ktui/components/rating`.
- Entry exports include `KTRatingConfigInterface`, `KTRatingInterface`, `KTRatingSymbolType`.
- Static methods declared here include `getInstance()`, `createInstances()`, `init()`.
- Instance methods declared here include `getValue()`, `setValue()`, `dispose()`.
- Markup and runtime selectors include `data-kt-rating`, `data-kt-rating-lazy`, `data-kt-rating-max`, `data-kt-rating-name`, `data-kt-rating-readonly`, `data-kt-rating-symbol`, `data-kt-rating-value`.
- Classes from `rating.css` include `kt-rating`, `kt-rating-label`.
- Literal callback event names include `change`.
- Literal browser event names include `kt.rating.change`.
- Configuration keys of `KTRatingConfigInterface` include `value?`, `max?`, `readonly?`, `name?`, `symbol?`, `lazy?`.
- Instance contract of `KTRatingInterface` include `getValue`, `setValue`, `dispose`.

## Repeater

Keep cloned IDs and names distinct where required and initialize dynamic children that own behavior. [Official examples and API](https://ktui.io/docs/repeater)

- Runtime class `KTRepeater` from `@keenthemes/ktui/components/repeater`.
- Entry exports include `KTRepeaterConfigInterface`, `KTRepeaterInterface`.
- Static methods declared here include `getInstance()`, `getOrCreateInstance()`, `createInstances()`, `init()`.
- Instance methods declared here include `add()`, `dispose()`.
- Markup and runtime selectors include `data-kt-repeater`, `data-kt-repeater-delete`, `data-kt-repeater-limit`, `data-kt-repeater-target`, `data-kt-repeater-wrapper`.
- Literal callback event names include `add`.
- Literal browser event names include `add`.
- Configuration keys of `KTRepeaterConfigInterface` include `target`, `wrapper`, `limit`.
- Instance contract of `KTRepeaterInterface` include `add`, `getOption`, `getElement`, `on`, `off`, `dispose`.

## Toggle Password

Keep the field and value stable and give the reveal control an accessible non-submit button. [Official examples and API](https://ktui.io/docs/toggle-password)

- Runtime class `KTTogglePassword` from `@keenthemes/ktui/components/toggle-password`.
- Entry exports include `KTTogglePasswordConfigInterface`, `KTTogglePasswordInterface`.
- Static methods declared here include `getInstance()`, `getOrCreateInstance()`, `createInstances()`, `init()`.
- Instance methods declared here include `_isVisible()`, `_setVisible()`, `toggle()`, `setVisible()`, `isVisible()`.
- Markup and runtime selectors include `data-kt-toggle-password`, `data-kt-toggle-password-permanent`, `data-kt-toggle-password-trigger`.
- Literal callback event names include `toggle`, `toggled`.
- Literal browser event names include `toggle`, `toggled`.
- Configuration keys of `KTTogglePasswordConfigInterface` include `permanent?`.
- Instance contract of `KTTogglePasswordInterface` include `toggle`, `isVisible`.
