# MIN-03 — Cover / Start viewport-fit

Status: Implemented as a normative LCR Framework rule in this repository's starter documentation. This rule applies only to Home/Start covers; internal pages may scroll when their content requires it.

## Requirement

The Home/Start cover must fit the visible browser viewport in normal, maximized, and fullscreen (F11) states. It must recalculate when the viewport changes, including mobile browser chrome and orientation changes.

At supported viewports, the Home/Start route must satisfy:

- `document.documentElement.scrollWidth <= document.documentElement.clientWidth`
- `document.documentElement.scrollHeight <= document.documentElement.clientHeight`
- Equivalent inequalities for `document.body`
- No essential title, explanation, primary action, navigation or focus target is clipped or overlapped.
- No scrollbar hiding is used as a substitute for fitting content.
- Native zoom, keyboard focus, screen readers and F11 remain available.

Use fluid dimensions, `100dvh` with safe-area insets, compact/reflowing layouts, and a one-column fallback for narrow or short viewports. Secondary decorative content may reduce or collapse while essential content remains available.

## Scope

This rule is specific to the Home/Start cover. Research forms, results, settings and long internal content may retain normal scrolling.

## Acceptance test ID

`MIN03-COVER-VIEWPORT-FIT-001`

Required representative scenarios: 320x568, 390x844, 768x1024, 1024x768, 1280x720, 1366x768 and 1920x1080 CSS pixels; portrait/landscape where applicable; desktop zoom 100%, 125%, 150% and 200%; normal window, maximized and F11.

For each scenario, record the viewport, zoom, orientation, scrollWidth/clientWidth, scrollHeight/clientHeight, visual clipping/overlap, and whether internal pages still scroll when needed.

## Implementation guidance

Do not use global `overflow: hidden` to mask overflow. Apply cover-only containment and layout sizing. Preserve safe-area padding with `env(safe-area-inset-*)`. Document any unsupported exceptional viewport instead of claiming universal coverage.
