# KTUI navigation reference

These are public entrypoints and source-level identifiers from [KTUI 1.2.7](https://registry.npmjs.org/@keenthemes%2fktui/1.2.7). The selector lists combine documentation and source literals, including controls and runtime-added markers. Inspect the example structure before adding an attribute. Match method parameter and event payload types to the installed package.

## Carousel

Define the logical slide index first. Check autoplay under focus, keyboard controls, drag/snap, RTL and thumbnail synchronization. [Official examples and API](https://ktui.io/docs/carousel)

- Runtime class `KTCarousel` from `@keenthemes/ktui/components/carousel`.
- Entry exports include `KTCarouselChangePayloadInterface`, `KTCarouselConfigInterface`, `KTCarouselInterface`.
- Static methods declared here include `getInstance()`, `getOrCreateInstance()`, `createInstances()`, `init()`.
- Instance methods declared here include `goTo()`, `next()`, `prev()`, `getIndex()`, `getSlideCount()`, `dispose()`.
- Markup and runtime selectors include `data-kt-carousel`, `data-kt-carousel-auto-height`, `data-kt-carousel-autoplay`, `data-kt-carousel-autoplay-interval`, `data-kt-carousel-centered`, `data-kt-carousel-current`, `data-kt-carousel-destroy-demo`, `data-kt-carousel-draggable`, `data-kt-carousel-infinite-loop`, `data-kt-carousel-item`, `data-kt-carousel-lazy`, `data-kt-carousel-next`, `data-kt-carousel-pagination`, `data-kt-carousel-pagination-active`, `data-kt-carousel-pagination-item`, `data-kt-carousel-pause-on-hover`, `data-kt-carousel-prev`, `data-kt-carousel-show-scrollbar`, `data-kt-carousel-snap`, `data-kt-carousel-thumbnail`, `data-kt-carousel-thumbnail-active`, `data-kt-carousel-thumbnails`, `data-kt-carousel-total`, `data-kt-carousel-viewport`.
- Configuration keys of `KTCarouselConfigInterface` include `autoplay`, `autoplayInterval`, `infiniteLoop`, `rtl`, `perView`, `centered`, `draggable`, `snap`, `autoHeight`, `showScrollbar`, `lazy`, `pauseOnHover`, `changeEvent`.
- Contract members of `KTCarouselChangePayloadInterface` include `index`, `prevIndex`, `userInitiated`.
- Instance contract of `KTCarouselInterface` include `goTo`, `next`, `prev`, `getIndex`, `getSlideCount`, `dispose`, `getElement`, `getOption`.

## Reparent

The node moves at a breakpoint. Check DOM ownership and event bindings after it moves. [Official examples and API](https://ktui.io/docs/reparent)

- Runtime class `KTReparent` from `@keenthemes/ktui/components/reparent`.
- Entry exports include `KTReparentConfigInterface`, `KTReparentInterface`.
- Static methods declared here include `handleResize()`, `getInstance()`, `getOrCreateInstance()`, `createInstances()`, `init()`.
- Instance methods declared here include `update()`.
- Markup and runtime selectors include `data-kt-reparent`, `data-kt-reparent-initialized`, `data-kt-reparent-mode`, `data-kt-reparent-target`.
- Configuration keys of `KTReparentConfigInterface` include `mode`, `target`.
- Instance contract of `KTReparentInterface` include `update`.

## Scrollable

Identify the actual scrolling ancestor and give the panel a resolvable height constraint. [Official examples and API](https://ktui.io/docs/scrollable)

- Runtime class `KTScrollable` from `@keenthemes/ktui/components/scrollable`.
- Entry exports include `KTScrollableConfigInterface`, `KTScrollableInterface`.
- Static methods declared here include `getInstance()`, `getOrCreateInstance()`, `createInstances()`, `handleResize()`, `init()`.
- Instance methods declared here include `update()`, `getHeight()`.
- Markup and runtime selectors include `data-kt-scrollable`, `data-kt-scrollable-dependencies`, `data-kt-scrollable-height`, `data-kt-scrollable-initialized`, `data-kt-scrollable-offset`, `data-kt-scrollable-save`, `data-kt-scrollable-wrappers`.
- Classes from `scrollable.css` include `kt-scrollable`.
- Configuration keys of `KTScrollableConfigInterface` include `save`, `dependencies`, `wrappers`, `offset`.
- Instance contract of `KTScrollableInterface` include `update`, `getHeight`.

## Scrollspy

Associate links with unique section targets in the actual scrolling container. [Official examples and API](https://ktui.io/docs/scrollspy)

- Runtime class `KTScrollspy` from `@keenthemes/ktui/components/scrollspy`.
- Entry exports include `KTScrollspyConfigInterface`, `KTScrollspyInterface`.
- Static methods declared here include `getInstance()`, `getOrCreateInstance()`, `createInstances()`, `init()`.
- Instance methods declared here include `updateAnchor()`, `isActive()`, `update()`, `scrollTo()`.
- Markup and runtime selectors include `data-kt-scrollspy`, `data-kt-scrollspy-anchor`, `data-kt-scrollspy-anchor-offset`, `data-kt-scrollspy-group`, `data-kt-scrollspy-offset`, `data-kt-scrollspy-target`.
- Literal callback event names include `activate`.
- Literal browser event names include `activate`.
- Configuration keys of `KTScrollspyConfigInterface` include `target`, `smooth`, `offset`.
- Instance contract of `KTScrollspyInterface` include `update`, `scrollTo`.

## Scrollto

Apply offset and target rules for the current scroll container and fixed header. [Official examples and API](https://ktui.io/docs/scrollto)

- Runtime class `KTScrollto` from `@keenthemes/ktui/components/scrollto`.
- Entry exports include `KTScrolltoConfigInterface`, `KTScrolltoInterface`.
- Static methods declared here include `getInstance()`, `getOrCreateInstance()`, `createInstances()`, `init()`.
- Instance methods declared here include `scroll()`.
- Markup and runtime selectors include `data-kt-scrollto`, `data-kt-scrollto-offset`, `data-kt-scrollto-parent`, `data-kt-scrollto-target`.
- Configuration keys of `KTScrolltoConfigInterface` include `smooth`, `parent`, `target`, `offset`.
- Instance contract of `KTScrolltoInterface` include `scroll`.

## Stepper

Separate visual step state from form validation and guard application navigation at the owning boundary. [Official examples and API](https://ktui.io/docs/stepper)

- Runtime class `KTStepper` from `@keenthemes/ktui/components/stepper`.
- Entry exports include `KTStepperConfigInterface`, `KTStepperInterface`.
- Static methods declared here include `getInstance()`, `getOrCreateInstance()`, `createInstances()`, `init()`.
- Instance methods declared here include `isLast()`, `isFirst()`, `go()`, `goTo()`, `goFirst()`, `goLast()`, `goNext()`, `goBack()`, `update()`, `getStep()`, `getItemElement()`, `getTotalSteps()`, `getItemElements()`.
- Markup and runtime selectors include `data-kt-stepper`, `data-kt-stepper-active-step`, `data-kt-stepper-back`, `data-kt-stepper-hidden-class`, `data-kt-stepper-item`, `data-kt-stepper-next`, `data-kt-stepper-number`.
- Literal callback event names include `change`, `changed`.
- Literal browser event names include `change`, `changed`.
- Configuration keys of `KTStepperConfigInterface` include `hiddenClass`, `activeStep`.
- Instance contract of `KTStepperInterface` include `go`.

## Sticky

Check scroll ancestry, release target and breakpoint styles. [Official examples and API](https://ktui.io/docs/sticky)

- Runtime class `KTSticky` from `@keenthemes/ktui/components/sticky`.
- Entry exports include `KTStickyConfigInterface`, `KTStickyInterface`.
- Static methods declared here include `getInstance()`, `getOrCreateInstance()`, `createInstances()`, `init()`.
- Instance methods declared here include `update()`, `isActive()`, `isRelease()`, `dispose()`.
- Markup and runtime selectors include `data-kt-sticky`, `data-kt-sticky-activate`, `data-kt-sticky-example`, `data-kt-sticky-name`, `data-kt-sticky-target`, `data-kt-sticky-wrapper`.
- Literal callback event names include `change`.
- Literal browser event names include `change`.
- Configuration keys of `KTStickyConfigInterface` include `target`, `name`, `class`, `zindex`, `top`, `middle`, `bottom`, `start`, `center`, `end`, `width`, `offset`, `reverse`, `release`, `activate`, `releaseDelay`, `activeClass`, `releaseClass`.
- Instance contract of `KTStickyInterface` include `update`.

## Theme Switch

Use one mode source and storage convention across initial paint and interactive switching. [Official examples and API](https://ktui.io/docs/theme-switch)

- Runtime class `KTThemeSwitch` from `@keenthemes/ktui/components/theme-switch`.
- Entry exports include `KTThemeSwitchConfigInterface`, `KTThemeSwitchInterface`.
- Static methods declared here include `getInstance()`, `createInstances()`, `init()`.
- Instance methods declared here include `getMode()`, `setMode()`, `dispose()`.
- Markup and runtime selectors include `data-kt-theme-switch`, `data-kt-theme-switch-mode`, `data-kt-theme-switch-set`, `data-kt-theme-switch-state`, `data-kt-theme-switch-toggle`.
- Literal callback event names include `change`, `changed`.
- Literal browser event names include `change`, `changed`.
- Configuration keys of `KTThemeSwitchConfigInterface` include `mode`.
- Instance contract of `KTThemeSwitchInterface` include `setMode`, `getMode`.
