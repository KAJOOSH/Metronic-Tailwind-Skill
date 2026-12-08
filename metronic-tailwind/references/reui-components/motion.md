# ReUI v1 Animated Components

Match the installed files to the v1 item before reusing its API. Each entry lists the public exports and locally declared prop keys when source exposes them. The full item, dependency chain and example modules are in the [registry manifest](registry.json).

## Avatar Group

[Official v1 component guide](https://v1.reui.io/docs/avatar-group) · [Reviewed registry payload](https://v1.reui.io/r/avatar-group.json)

- Declared npm dependencies include `motion`.
- `avatar-group.tsx` exports `AvatarGroup`, `AvatarGroupItem`, `AvatarGroupTooltip`.
- `AvatarGroupProps` declares `children`, `className?`, `tooltipClassName?`, `animation?`.
- `AvatarGroupItemProps` declares `children`, `className?`, `tooltipClassName?`, `animation?`.
- `AvatarGroupTooltipProps` declares `children`, `className?`.
- Example items include `avatar-group-default`, `avatar-group-flip-animation`.

## Counting Number

[Official v1 component guide](https://v1.reui.io/docs/counting-number) · [Reviewed registry payload](https://v1.reui.io/r/counting-number.json)

- Declared npm dependencies include `motion`.
- `counting-number.tsx` exports `CountingNumber`.
- `CountingNumberProps` declares `from?`, `to?`, `duration?`, `delay?`, `className?`, `startOnView?`, `once?`, `inViewMargin?`, `onComplete?`, `format?`.
- Example items include `counting-number-default`, `counting-number-decimal`, `counting-number-format`.

## GitHub Button

[Official v1 component guide](https://v1.reui.io/docs/github-button) · [Reviewed registry payload](https://v1.reui.io/r/github-button.json)

- Declared npm dependencies include `motion`, `class-variance-authority`, `lucide-react`.
- `github-button.tsx` exports `GithubButton`, `GithubButtonProps`, `githubButtonVariants`.
- `GithubButtonProps` declares `roundStars?`, `fixedWidth?`, `initialStars?`, `starsClass?`, `targetStars?`, `animationDuration?`, `animationDelay?`, `autoAnimate?`, `onAnimationComplete?`, `showGithubIcon?`, `showStarIcon?`, `separator?`, `filled?`, `repoUrl?`, `label?`, `useInViewTrigger?`, `inViewOptions?`, `transition?`.
- Example items include `github-button-default`, `github-button-outline`, `github-button-separator`, `github-button-sizes`.

## Gradient Background

[Official v1 component guide](https://v1.reui.io/docs/gradient-background) · [Reviewed registry payload](https://v1.reui.io/r/gradient-background.json)

- Declared npm dependencies include `motion`.
- `gradient-background.tsx` exports `GradientBackground`, `GradientBackgroundProps`.
- `GradientBackgroundProps` declares `transition?`.
- Example items include `gradient-background-default`, `gradient-background-dark`.

## Grid Background

[Official v1 component guide](https://v1.reui.io/docs/grid-background) · [Reviewed registry payload](https://v1.reui.io/r/grid-background.json)

- Declared npm dependencies include `motion`.
- `grid-background.tsx` exports `GridBackground`, `GridBackgroundProps`.
- `GridBackgroundProps` declares `children?`, `gridSize?`, `colors?`, `beams?`.
- Example items include `grid-background-default`, `grid-background-hero`.

## Hover Background

[Official v1 component guide](https://v1.reui.io/docs/hover-background) · [Reviewed registry payload](https://v1.reui.io/r/hover-background.json)

- Declared npm dependencies include `motion`.
- `hover-background.tsx` exports `HoverBackground`, `HoverBackgroundProps`.
- `HoverBackgroundProps` declares `objectCount?`, `children?`, `colors?`.
- Example items include `hover-background-default`, `hover-background-dark`.

## Marquee

[Official v1 component guide](https://v1.reui.io/docs/marquee) · [Reviewed registry payload](https://v1.reui.io/r/marquee.json)

- `marquee.tsx` exports `Marquee`.
- `MarqueeProps` declares `className?`, `reverse?`, `pauseOnHover?`, `children`, `vertical?`, `repeat?`, `autoFill?`, `ariaLabel?`, `ariaLive?`, `ariaRole?`.
- Example items include `marquee-default`, `marquee-vertical`, `marquee-3d`.

## Shimmering Text

[Official v1 component guide](https://v1.reui.io/docs/shimmering-text) · [Reviewed registry payload](https://v1.reui.io/r/shimmering-text.json)

- Declared npm dependencies include `motion`.
- `shimmering-text.tsx` exports `ShimmeringText`.
- `ShimmeringTextProps` declares `text`, `duration?`, `delay?`, `repeat?`, `repeatDelay?`, `className?`, `startOnView?`, `once?`, `inViewMargin?`, `spread?`, `color?`, `shimmerColor?`.
- Example items include `shimmering-text-default`, `shimmering-text-color`.

## Sliding Number

[Official v1 component guide](https://v1.reui.io/docs/sliding-number) · [Reviewed registry payload](https://v1.reui.io/r/sliding-number.json)

- Declared npm dependencies include `framer-motion`.
- `sliding-number.tsx` exports `SlidingNumber`.
- `SlidingNumberProps` declares `from`, `to`, `duration?`, `delay?`, `startOnView?`, `once?`, `className?`, `onComplete?`, `digitHeight?`.
- Example items include `sliding-number-default`, `sliding-number-slider`.

## SVG Text

[Official v1 component guide](https://v1.reui.io/docs/svg-text) · [Reviewed registry payload](https://v1.reui.io/r/svg-text.json)

- `svg-text.tsx` exports `SvgText`, `SvgTextProps`.
- `SvgTextProps` declares `svg`, `children`, `className?`, `fontSize?`, `fontWeight?`, `as?`.
- Example items include `svg-text-default`.

## Text Reveal

[Official v1 component guide](https://v1.reui.io/docs/text-reveal) · [Reviewed registry payload](https://v1.reui.io/r/text-reveal.json)

- Declared npm dependencies include `motion`.
- `text-reveal.tsx` exports `TextReveal`.
- `TextRevealProps` declares `children`, `variant?`, `className?`, `style?`, `delay?`, `duration?`, `staggerDelay?`, `once?`, `startOnView?`, `wordLevel?`, `onComplete?`.
- Example items include `text-reveal-default`, `text-reveal-slide-variants`, `text-reveal-scale`, `text-reveal-blur`, `text-reveal-typewriter`, `text-reveal-wave`, `text-reveal-stagger`, `text-reveal-rotate`, `text-reveal-elastic`, `text-reveal-neon-glow`, `text-reveal-fire`.

## Typing Text

[Official v1 component guide](https://v1.reui.io/docs/typing-text) · [Reviewed registry payload](https://v1.reui.io/r/typing-text.json)

- Declared npm dependencies include `motion`.
- `typing-text.tsx` exports `TypingText`.
- `TypingTextProps` declares `text?`, `texts?`, `speed?`, `delay?`, `showCursor?`, `cursor?`, `cursorClassName?`, `loop?`, `pauseDuration?`, `className?`, `onComplete?`, `startOnView?`, `once?`, `animation?`, `inViewMargin?`.
- Example items include `typing-text-default`, `typing-text-loop`, `typing-text-fast`, `typing-text-slow`, `typing-text-no-cursor`.

## Video Text

[Official v1 component guide](https://v1.reui.io/docs/video-text) · [Reviewed registry payload](https://v1.reui.io/r/video-text.json)

- `video-text.tsx` exports `VideoText`, `VideoTextProps`.
- `VideoTextProps` declares `src`, `children`, `className?`, `autoPlay?`, `muted?`, `loop?`, `preload?`, `fontSize?`, `fontWeight?`, `as?`, `onPlay?`, `onPause?`, `onEnded?`.
- Example items include `video-text-default`.

## Word Rotate

[Official v1 component guide](https://v1.reui.io/docs/word-rotate) · [Reviewed registry payload](https://v1.reui.io/r/word-rotate.json)

- Declared npm dependencies include `motion`.
- `word-rotate.tsx` exports `WordRotate`.
- `WordRotateProps` declares `words`, `duration?`, `animationStyle?`, `loop?`, `pauseDuration?`, `className?`, `containerClassName?`, `startOnView?`, `once?`, `inViewMargin?`.
- Example items include `word-rotate-default`, `word-rotate-slide`, `word-rotate-flip`, `word-rotate-scale`.
