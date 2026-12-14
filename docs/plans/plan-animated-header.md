# Animated header

Date: 2026-11-14
Status: Mosaic selected and installed. Browser visual checks remain open. Real data and tooltips were abandoned and removed.

## Short description

Use Mosaic as the site header. Adam selected alternative 03 and approved installation with the existing height, its 24-second loop, and pause/resume controls. Keep all six alternatives at `/header-demos/`.

Installed header requirements:

- Give each 32-column, six-row section its own tile pattern and animation offset. Keep those differences fixed across reloads. Crop the long strip to the screen width instead of stretching it. Switch tiles on and off without fading. Hidden tiles and gaps show a fixed `#111827` background in both themes.
- Use a dummy 1990-2021 series with six two-month rows, Jan-Feb through Nov-Dec. Repeat the same data across the strip; keep the section visibility patterns different.
- Use fixed period baselines of 8, 10, 12, 14, 16, and 18°C. Vary temperatures by year and period. Compute colours from temperature minus the period baseline, not from column position or a separate white tint.
- Use 64 discrete states in a continuous 24-second cycle. Do not reset to an empty strip.
- Keep every value illustrative. Fetch no climate records or projections. Show no axis, legend, labels, or tooltips.

Installed header settings:

- Put the strip above the navigation on pages that use the shared base layout. Let the strip scroll out of view. Keep the navigation sticky at the top.
- Use the same `#111827` background for the navbar and Mosaic in both themes. Keep the page theme unchanged.
- Use the full page width and a height of 120 CSS pixels, or 80 CSS pixels below 768 pixels wide. Scale the strip uniformly by height, then crop it. Do not regenerate tile geometry on resize.
- Repeat the 24-second mosaic cycle while playback is permitted. Allow pause and resume.
- On devices with a fine pointer and hover, show Pause on Mosaic hover or keyboard focus. Keep Pause visible if any coarse pointer is available, including touch-and-mouse devices.
- Across the site, show navbar icons with text from 768 pixels wide and icons only below that width. Remove hover expansion, movement, and shadows. Keep all four controls available.
- Start playback on each eligible page. Do not read or write session storage. Keep direct fragment links static.
- Reuse the Mosaic SVG from `header-demo-art.html` at Hugo build time. Normal pages load the installed controller and its shared geometry module, not the comparison controller.
- Render a static pattern before JavaScript runs. Keep it visible if JavaScript is disabled, the script fails, or required APIs are absent.
- Pause for reduced motion, print, hidden tabs, off-screen placement, and page navigation. Keep elapsed time and manual pause state.

## Steps

- [x] Inspect the reference source and the local layout.
- [x] Inspect the Economist image and record the dummy-data requirement.
- [x] Review the plan against the current layout and resolve the technical gaps.
- [x] Confirm the proposed defaults and get approval to implement.
- [x] Add the strip to the shared layout.
- [x] Render the static SVG bands in Hugo.
- [x] Add the JavaScript entry point and reveal controls.
- [x] Replace the session limit with a continuous ten-second loop.
- [x] Replace the grey fade with a discrete reveal over a transparent background.
- [x] Add the comparison route and page layout.
- [x] Add six static SVG alternatives.
- [x] Add independent controls and slow, continuous motion.
- [x] Check rendered pages, geometry, loop boundaries, and playback logic.
- [x] Ask Adam to select a design before replacing the installed header.
- [x] Install Mosaic and remove the obsolete band-reveal code.
- [x] Check all 64 Mosaic states against the comparison renderer.
- [x] Move Mosaic above the navbar and keep the navbar sticky.
- [x] Keep the installed Mosaic background dark in both themes.
- [x] Match the navbar background to Mosaic in both themes.
- [x] Map the six Mosaic rows to two-month periods within each dummy year.
- [x] Generate stronger tile shades from increasing dummy temperatures in Hugo.
- [x] Check all 192 tiles and confirm that the other five previews are unchanged.
- [x] Repeat square tiles across a long strip and crop it without stretching.
- [x] Check repeat gaps, screen-size geometry, unchanged colours, and playback.
- [x] Share the section path generator between the installed and comparison controllers.
- [x] Give all 32 sections fixed pattern and timing offsets.
- [x] Check section differences through all 64 states and test playback controls.
- [x] Replace navbar hover expansion with width-based labels across the site.
- [x] Show Pause on hover or keyboard focus, with a visible touch-device control.
- [x] Check shared navbar markup, theme switching, and served Pause CSS.
- [x] Define varying dummy temperatures and period baselines.
- [x] Generate colours from the same temperature changes shown in tooltips.
- [x] Add pointer, touch, and keyboard inspection with temporary playback pauses.
- [x] Check data, colours, hit detection, tooltip dismissal, and playback integration.
- [x] Keep tooltips clear of Pause and retain button access during inspection.
- [x] Check placement across viewport sizes and pointer/keyboard Pause activation.
- [x] Create and check a real 1850-2100 data file (abandoned and deleted).
- [x] Remove tooltips and the real-data file. Keep synthetic data.
- [x] Check markup, CSS, served modules, and playback after the removal.
- [x] Remove template whitespace from the artwork partial.
- [ ] Check the appearance, accessibility, and resource use in browsers.
- [x] Update this plan as the last implementation step.

Mosaic is selected and installed. Node and rendered HTML checks are complete. Browser checks remain open.

## Mosaic promotion

Adam selected Mosaic and approved replacement of the site header. He then approved placement above the navbar and two-month temperature rows. Keep the navbar sticky and retain the 120/80-pixel heights. Keep the other five comparison previews unchanged.

- `layouts/partials/header-animation.html`: Call the existing Mosaic artwork partial. Keep the decorative wrapper and native control. Use compact `Pause` and `Resume` text with full accessible labels.
- `static/js/header-animation.js`: Update the section paths with the shared geometry function. Keep a 24-second cycle with 64 states.
- `assets/css/main.css`: Remove the initial clip and print clip override. Keep responsive sizing, theme-aware controls, focus styles, and print control hiding.
- Schedule one timeout for the next 375-millisecond state boundary. Use `performance.now()` to preserve the remaining fraction of a step across pauses. Cancel the timer whenever playback is blocked. Do not run a frame loop.
- Keep `Motion off` controls in place for reduced motion, with `aria-disabled="true"`. Ignore activation. If reduced motion is turned off, resume only if not manually paused.
- Keep static artwork for direct fragment links and unsupported APIs. A script download failure must not hide the pattern.
- Retain all comparison assets, but do not load their controller or CSS on normal pages. Share the existing SVG partial and the `header-mosaic.js` geometry module.

```javascript
function initHeaderAnimation(root, { durationMs = 24000, steps = 64 } = {}) {}
```

## Navbar and Pause controls

- Adam approved the navbar change across the site and the Pause visibility rule.
- In `layouts/_default/baseof.html` and `layouts/partials/dark-mode-toggle.html`, use `sr-only md:not-sr-only` labels. Show text from the existing 768-pixel Tailwind breakpoint. Keep labels available to screen readers below that width.
- Remove `group-hover` width changes, hover movement, hover shadows, and `transition-all` from navbar controls. Keep colour feedback, add visible keyboard outlines, and keep icon targets at least 44 pixels wide and high.
- Keep the Source link available at narrow widths. Give the home link an accessible name. Let the theme button use its selected Go Light or Go Dark text as its name; hide decorative theme icons from assistive technology.
- Put both theme labels in one responsive wrapper. Keep their IDs and the existing theme JavaScript unchanged.
- In `assets/css/main.css`, hide the installed Pause control with opacity and pointer-event rules only for fine pointers with hover. Exclude `:focus-visible` from the hiding rule. Reveal the control when Mosaic is hovered.
- Add a later coarse-pointer rule so touch devices, including hybrid devices, keep the control visible. Keep the control in the keyboard tab order. Do not add a fade or JavaScript sizing for these controls.
- Keep print hiding, unsupported-API fallbacks, reduced motion, and playback logic unchanged. Leave content-grouping buttons and floating page controls unchanged.

## Temperature data and colours

- Adam approved varying dummy temperatures and using the numbers to drive colours. These stay after the removal of tooltips.
- Keep data in `layouts/partials/header-demo-art.html`. Use 1990-2021 as the implementation default, with six two-month rows. The same 32-year data series repeats across sections; a given year and period always has the same values.
- Use the former six temperatures, 8 through 18°C, as fixed period baselines. These are dummy references, not averages from a historical baseline period.
- Store 32 year changes in tenths of a degree. Include an overall warming trend and cooler years within that trend. Add a period offset of `row - 2` tenths, then add the result to the period baseline.
- Interpolate the nine existing swatches across a fixed -2 to +2°C change scale. Blue means below baseline, neutral means zero change, and red means above baseline. Equal changes must produce equal colours, regardless of year or absolute temperature.
- Remove the old column-index colour selection and white-tint strength calculation from Mosaic. Emit opaque RGB fills in Hugo. The tiles have no data attributes.
- Keep geometry and visibility timing unchanged. Update only the Mosaic comparison description; retain the other five artworks.

## Real temperature data (abandoned)

- Adam requested real data from 1850 to 2100: HadCRUT5 observations, then the IPCC AR6 SSP2-4.5 projection, in one hand-editable JSON file.
- The file was created and checked against the sources. Integration needed a 251-column strip, a new colour scale, about 1500 tiles, and a visible data credit for the licences. The projection also gave equal values in all six rows of each future year.
- Adam then abandoned real data. `assets/climate-temperatures.json` was deleted. The header keeps the synthetic 1990-2021 series.

## Square inspection (removed)

- Tooltips showed the year, period, temperature, baseline, and change for a square. They supported hover, touch, and keyboard input, paused playback, and avoided the Pause control.
- Adam removed tooltips with the real-data work. The shared module contains only `createSectionPath`. The Mosaic art is decorative again: `aria-hidden="true"`, no tab stop, and `pointer-events: none`.

## Square repeating strip

- Adam approved a long repeating strip, cropped at the screen edges. Do not stretch the tiles or generate a new column count for each screen width. Use the data-derived colours specified above.
- In `layouts/partials/header-demo-art.html`, use one SVG pattern containing the existing 192 tiles. Make each tile 26 by 26 units, on a 30-unit grid. Use four-unit gaps, including at repeat boundaries.
- Reuse the 960-by-200-unit colour pattern across 32 section paths in the 30720-by-200-unit strip. Keep 192 static tile definitions. Update the 32 section paths, not thousands of separate tile elements.
- Use `preserveAspectRatio="xMinYMid meet"`, `width: auto`, `max-width: none`, and `height: 100%`. Keep the art container's `overflow: hidden`. Apply these sizing rules to the installed header and only the Mosaic comparison.
- Keep the installed 120/80-pixel heights and comparison 180/120-pixel heights. All six rows remain visible. Do not add a resize observer or horizontal movement.
- At a height of 120 pixels, the finite strip is 18432 pixels wide. At 80 pixels, it is 12288 pixels wide. The container shows only the portion that fits.
- Check pattern redraw, clipping, and resource use in a browser. Geometry calculations do not verify browser painting.

## Distinct sections

- Adam approved a different pattern and animation offset for each 32-column section. Keep the same palette and six square rows. Do not select new random values on reload.
- Use `static/js/header-mosaic.js` as a shared ES module. Its pure `createSectionPath` function returns the visible-cell path for one section. Both controllers import this function. Remove the old duplicated visibility calculations.
- Use a time-phase offset of `section * 2.4` radians and a row-pattern offset of `section * 0.37` radians. Keep the existing wave coefficients and threshold. Section zero retains its previous pattern.
- In Hugo, render 32 initial paths with the same formula. Translate each by `section * 960` units and fill it from the shared data-derived colour pattern. Each path covers whole 30-unit cells; the paint supplies the inset 26-unit squares and gaps.
- Keep all 192 colour definitions visible inside the pattern resource. Change only the section paths during playback. Use one existing timer for the installed header, not a timer per section.
- Load both controllers with `type="module"`. Module loading is deferred. If scripts or the shared module cannot load, keep the distinct server-rendered sections and hidden controls.
- Keep sizing, cropping, reduced motion, pause/resume, print handling, and page visibility rules unchanged. Add no directory, package, or build step.

```javascript
export function createSectionPath(section, phase = 0) {}
```

## Comparison page (retained)

Adam approved the comparison page and requested a sixth design based on the reference's moving pattern. All six remain available. Mosaic is now selected. The installed header shares its SVG partial; the other comparison assets stay separate.

### Designs

- **01 Silk:** Fine vertical ribbons bend slowly. Use a 36-second cycle.
- **02 Tide:** Rounded bands rise and fall in a travelling wave. Use a 24-second cycle.
- **03 Mosaic:** Each column is a dummy year with six two-month rows. Colours encode change from the period baseline. Each section has fixed pattern and timing offsets. Use a 24-second cycle with 64 discrete states and no fades.
- **04 Lens:** Straight stripe boundaries expand and contract. Use a 32-second cycle.
- **05 Contours:** Nine solid-colour curves form a layered landscape. Use a 40-second cycle.
- **06 Organic:** Coloured pools move, change shape, and merge. Use a 48-second cycle. Mix blue and red shapes across the scene; the colours do not encode years.

The reference uses WebGL metaball fields. The comparison uses original SVG shapes and a blur-and-alpha-threshold filter for merging pools. Do not copy the reference shader or claim an exact visual match.

### Files and entry points

- `content/header-demos.md`: Add the `/header-demos/` route. Set `layout: header-demos`, `hide_header_animation_flag: true`, and `math: false`.
- `layouts/_default/header-demos.html`: Render six labelled previews, anchor links, descriptions, durations, and native pause controls. Load comparison assets only here.
- `layouts/_default/baseof.html`: Skip the installed strip only when `hide_header_animation_flag` is true. Keep normal pages unchanged.
- `layouts/partials/header-demo-art.html`: Render all six SVG compositions from the same nine base swatches. Derive Mosaic colours from dummy temperature changes against period baselines. Provide a visible static design without JavaScript.
- `assets/css/header-demos.css`: Add scoped layout, light/dark control styles, focus indicators, and print styles. Keep the art background transparent. Use 180-pixel previews, or 120 pixels below 768 pixels wide.
- `static/js/header-demos.js`: Bind shapes to motion functions and manage playback.
- `static/js/header-mosaic.js`: Share section-path geometry between the installed and comparison controllers.

```javascript
function initHeaderDemos(root, { frameIntervalMs = 1000 / 30 } = {}) {}
function createHeaderDemo(root) {}
function createDemoRenderer(kind, svg) {}
```

### Playback and accessibility

- Use one shared animation-frame callback. Update geometry at most 30 times per second. Cancel the callback when no preview can play.
- Track viewport intersection and manual pause separately for each preview. Pause in hidden tabs, during print, and on `pagehide`. Recheck playback on `pageshow`.
- Preserve elapsed time and manual pause through automatic stops. Do not advance time while paused. Do not use storage.
- Keep colour fills fixed. Use closed sine/cosine motion so the loop does not reset to a blank frame. Mosaic changes discretely; the other designs change shape continuously.
- When reduced motion is enabled, show a static frame and label controls `Motion off` with `aria-disabled="true"`. Ignore activation and keep focus in place. If reduced motion is turned off, resume only previews that are not manually paused.
- Without required motion APIs, leave server-rendered SVG visible and playback controls hidden. Mark all six artworks decorative with `aria-hidden="true"`. Hide controls in print.
- Use no dependency, data request, WebGL context, or new directory. The SVG filter cost and visible loop quality still need browser checks.

## Initial implementation specification (historical)

The following six sections record earlier designs. The current requirements above and the decision register supersede the grey cover, timeline bands, clip-path reveal, and restrictions on comparison-page motion.

### 1. Confirm the design

Adam requested full implementation on 2026-11-14. Use the proposed nine-colour palette. Adam then approved a continuous ten-second loop with a grey reset. This replaces the one-start-per-session rule. Keep pause/resume and reduced-motion support.

Review the straight bands and reveal first. Do not add hover effects, pointer interaction, or continuous distortion. The reference website's rendered motion has not been reviewed.

### 2. Add the strip to the shared layout

Change only these site files:

- `layouts/_default/baseof.html` - call the new partial after `</header>` and before the `main` block.
- `layouts/partials/header-animation.html` - add the SVG, cover, control, and deferred script reference.
- `assets/css/main.css` - add component styles.
- `static/js/header-animation.js` - add playback controls.

The two new files use existing directories. No prerequisite refactor is needed.

The layout call is:

```go-html-template
{{ partial "header-animation.html" . }}
{{ block "main" . }}{{ end }}
```

The partial must contain:

- A positioned container with reserved responsive height, `width: 100%`, and `data-pagefind-ignore`. Do not use `100vw`.
- A clipped decorative layer with the complete SVG and grey cover. Set `aria-hidden="true"`; give the SVG `focusable="false"`.
- A native `type="button"` pause control outside the decorative layer. Hide it with the HTML `hidden` attribute until playback is ready.
- One deferred script reference to `/js/header-animation.js`.

Keep the control inside the reserved strip height. Give it an opaque background, visible focus, and a target of at least 44 by 44 CSS pixels. Do not clip its focus ring. The decorative layer must not receive pointer events.

Use ordinary CSS scoped to this component. The site loads Tailwind from a CDN and minifies `main.css` through Hugo. Do not add a build step or change navigation offsets.

### 3. Render the static SVG bands

Render the complete pattern at Hugo build time. JavaScript must not create bands or calculate colours.

Partial stub:

```go-html-template
{{/* Illustrative dummy values, not observed temperatures or projections. */}}
{{ $values := slice -0.9 -0.7 -0.95 }}
{{ if ne (len $values) 71 }}{{ errorf "header-animation: want 71 values, got %d" (len $values) }}{{ end }}
{{ $palette := slice "#08306b" "#2171b5" "#6baed6" "#c6dbef" "#f7f7f7" "#fcbba1" "#fb6a4a" "#cb181d" "#67000d" }}
<div class="header-animation" data-pagefind-ignore>
  <div class="header-animation-art" aria-hidden="true">
    <svg viewBox="0 0 350 1" preserveAspectRatio="none" shape-rendering="crispEdges" focusable="false">
      {{ range $i, $v := $values }}
      {{/* x and width follow the band rules below */}}
      <rect x="" width="" height="1" fill="{{ index $palette (int (math.Round (mul (add $v 1) 4))) }}" />
      {{ end }}
    </svg>
    <div class="header-animation-cover"></div>
  </div>
  <button type="button" class="header-animation-control" hidden>Pause header animation</button>
</div>
<script src="/js/header-animation.js" defer></script>
```

Use the nine swatches shown above. These are the selected implementation palette, not an exact colour sample from the reference image.

CSS stub:

```css
.header-animation { position: relative; width: 100%; height: 120px; --header-grey: #d1d5db; }
.dark .header-animation { --header-grey: #374151; }
@media (max-width: 767px) { .header-animation { height: 80px; } }
.header-animation-art { position: absolute; inset: 0; overflow: hidden; pointer-events: none; }
.header-animation-art svg { display: block; width: 100%; height: 100%; }
.header-animation-cover {
  display: none;
  position: absolute; top: 0; left: 0;
  width: calc(100% + 32px); height: 100%;
  background: linear-gradient(to right, transparent 0, var(--header-grey) 32px);
  transform: translateX(-32px);
}
@media screen and (scripting: enabled) and (prefers-reduced-motion: no-preference) {
  .header-animation:not([data-complete]) .header-animation-cover { display: block; }
}
@media print {
  .header-animation-cover, .header-animation-control { display: none !important; }
}
```

Keep one hardcoded Hugo `slice` of 71 unitless values in the partial. The values represent 1750, 1755, and each following five-year point through 2100. Derive each year from its index. Use values from `-1` to `1`, with local reversals around an overall blue-to-red progression. Do not generate random values.

Add this template comment above the values: `Illustrative dummy values, not observed temperatures or projections.` Do not describe them as climate measurements or forecasts.

Use nine fixed blue-to-pale-to-red colour swatches. Map a value to the palette index with `round((value + 1) * 4)`. Nine swatches put each swatch over a value range of 0.25. Small local changes then give the same colour, and neighbouring bands merge. Choose values so that most neighbouring samples map to different indices, or use more swatches (see Open questions). Keep the palette unchanged during playback and across themes. Only the neutral grey and control colours need light and dark variants under `.dark`, as in `main.css`.

Use `viewBox="0 0 350 1"` and `preserveAspectRatio="none"`. Position each sample at `year - 1750`. Use the midpoint between samples for band boundaries:

- The first band covers `0` to `2.5`.
- Each interior band is five units wide.
- The last band covers `347.5` to `350`.

This fills the width without clipping the last year.

Adjacent rectangles with `preserveAspectRatio="none"` show anti-aliased hairlines between bands. To prevent this, set `shape-rendering="crispEdges"` on the SVG. Also make each rectangle except the last 0.1 units wider, so that it overlaps the next one. Check for seams at narrow widths.

Validate only the sample count with `errorf`. A value outside `-1` to `1` gives an index outside the palette, and Hugo `index` then fails the build. Do not clamp. A range check in the same template that holds the values gives little more protection.

Do not add data files, ingestion code, or a general data-replacement interface. Keep data and rendering in this partial. Keep playback independent of the data. Write original SVG and JavaScript; do not copy artwork or reference-site code.

### 4. Add the entry point and reveal controls

Use plain JavaScript and existing formatting conventions. Start with the entry point, then its helpers. Entry point and predicate stubs:

```javascript
function initHeaderAnimation(root, { durationMs = 10000 } = {}) {}
function canPlayHeaderAnimation({ completeFlag, manualPauseFlag, onScreenFlag, tabHiddenFlag }) {}
```

`onScreenFlag` comes from `IntersectionObserver`. `tabHiddenFlag` comes from `document.hidden`. Names such as `visibleFlag` and `hiddenFlag` look like opposites, but they describe different things.

Keep the playback predicate free of DOM access. Keep state, animation handles, and event handlers inside the component. Initialise the root once. Do not put state on `window` or add a component framework.

**Reveal mechanism**

Use a grey cover instead of a CSS mask. It gives the same fixed-band reveal through a standard `transform` animation:

- Position the cover at the top left of the decorative layer, with full height and width `calc(100% + 32px)`.
- Set its background to `linear-gradient(to right, transparent 0, var(--header-grey) 32px)`.
- At the start, use `transform: translateX(-32px)`. The transparent edge is outside the strip, so the strip is fully grey.
- Animate to `transform: translateX(calc(100% - 32px))`. The cover's left edge then meets the strip's right edge, so every band is visible.
- Use the Web Animations API with a 10,000 millisecond duration, linear easing, `iterations: Infinity`, and `fill: 'both'`. Reset to grey at each cycle boundary, with no delay.
- Create and pause the animation in the same task. Play it only after the checks below pass.
- If reduced motion becomes enabled, mark the root complete and hide the cover before cancelling the animation. Do not add a timer, JavaScript frame loop, or finish-event restart handler.

The percentage transform follows the cover width. Resize must not recreate the animation. The bands never move. Browser checks must confirm smooth motion; do not assume that the API guarantees compositor-only rendering.

**Initial render and static fallback**

The base CSS shows the complete SVG and hides the cover. Show the initial grey cover only inside `@media screen and (scripting: enabled) and (prefers-reduced-motion: no-preference)`, and only while the root is not complete.

- Disabled JavaScript, reduced motion, and an unsupported `scripting` media query leave the pattern visible without motion.
- Print CSS hides the cover and control regardless of playback state.
- Before animation, check the media queries, `Element.prototype.animate`, and `IntersectionObserver`. If a required API is absent, mark the root complete and show no control.
- On a URL with a fragment, show the complete pattern. Do not compete with initial heading navigation or wait for its scroll to settle.
- If the component script fails to load while scripting is enabled, the strip stays grey and the control stays hidden. Do not add a watchdog for this decorative feature.
- A static fallback page can briefly show grey before the deferred script marks the root complete. Do not add a blocking head script to remove this flash.

**Repeat rule**

- Repeat the reveal continuously while playback is permitted. Reset to grey at each ten-second cycle boundary.
- Do not read or write session storage. Ignore any existing `header-animation-seen-v1` key; no storage cleanup is needed.
- On the same document, resume a paused loop from its current time. On a new document, start from grey unless a static fallback applies.
- Do not transfer progress or manual pause state between documents.

**Playback rules**

Apply these rules in order:

1. If reduced motion is enabled, finish immediately. If it becomes enabled during playback or pause, finish immediately. Turning it off later must not restart this document's reveal.
2. If complete, never play again.
3. If manually paused, off screen, or in a hidden tab, pause without resetting `currentTime`.
4. Otherwise, play or resume. An automatic visibility change must not clear a manual pause.

Start with `onScreenFlag` false. Use `IntersectionObserver` to establish viewport intersection and `visibilitychange` for tab visibility. Pause in hidden tabs so playback time does not advance while the reader is away. On `pagehide`, pause the animation. On `pageshow`, check the playback rules again. A page restored from the back-forward cache must keep its progress and manual pause state.

Disconnect the observer and remove playback listeners when reduced motion stops the loop. The site uses document navigation; do not add a general disposal API or an SPA lifecycle.

**Control and focus rules**

Use the labels `Pause header animation` and `Resume header animation`. Make Enter and Space work through the native button. A ten-second automatic animation needs a pause, stop, or hide mechanism; reduced-motion support is not a substitute.

If reduced motion stops the loop while the button has focus, keep the button in place. Set its label to `Animation complete`, set `aria-disabled="true"`, and ignore activation. Hide it when focus leaves. Do not set native `disabled`, move focus, or remove the focused element. If it is not focused, hide it immediately. Do not announce frame-by-frame progress.

### 5. Check and tune

Use the existing Hugo server at `http://host.docker.internal:1313/` from this container. It is reachable during implementation. Do not start a server or run `make`.

Use a focused browser session after implementation. Do not add permanent browser-test infrastructure. Target current stable Chrome, Firefox, and Safari, including iOS Safari where available. Record exact versions and untested browsers; do not claim support from source checks alone.

Use these acceptance checks:

- **Rendering and layout**
  - Check home, a blog post, a lesson with a table of contents, and about.
  - Check 320-pixel mobile width, both sides of the 768-pixel breakpoint, and desktop.
  - Confirm 71 bands cover the SVG, with blue at the left, red at the right, and local colour variation.
  - Confirm no content shift, horizontal overflow, visible band seams, or clipped focus rings.
  - Check navigation, theme controls, heading links, sticky sidebars, and direct links to article headings.
- **Reveal**
  - Confirm playback starts even if the old `header-animation-seen-v1` key exists.
  - Watch at least three cycles. Confirm a fully grey start, a soft edge moving right, and a grey reset every ten seconds of active playback.
  - Resize and change theme during playback and pause. Neither action may reset progress or move the timeline.
  - Review the strip height and grey reset between cycles with Adam.
- **Pause and navigation**
  - Pause, hide the tab, return, and scroll away and back. The manual pause must remain set.
  - Repeat without manual pause. Playback must resume from the saved time.
  - Navigate away, reload, and open another same-tab page. Each new eligible document must start playback. Use Back to check that a cached document resumes from its saved time and keeps manual pause.
  - Load an article at a deep heading. Show the static pattern without changing the target scroll position.
- **Accessibility and fallback**
  - Test keyboard operation, visible focus, and completion while the button is focused.
  - Test reduced motion at load and changes in both directions while running and paused.
  - Disable JavaScript: show the complete SVG and no control. Separately block the component script: show grey and no control.
  - Test unavailable storage: playback must still work. Test unavailable animation APIs: show complete colours and no control.
  - Check print preview during playback: show the full pattern and no control.
- **Resources**
  - Confirm no active component animation while paused, off screen, hidden, or complete.
  - Confirm observers and playback listeners are released when reduced motion stops the loop.
  - Confirm no new console errors, dependencies, third-party requests, or climate-data requests.

Run `node --check static/js/header-animation.js`. Inspect the rendered HTML from the existing server to check the template output. Compare the static colours with the Economist image, then review a recording or the live reveal with Adam. Record browser and visual checks that could not run.

### 6. Update the plan

As the last implementation step, mark completed tasks, record approved decisions, and add verification results to the logbook. Do not mark visual checks complete from source inspection alone.

## Open questions

- [x] Where does this plan go? Keep `docs/plans/plan-animated-header.md`. Adam confirmed that old plans in `ai/` must stay untouched. Do not move this plan to the normal date-based path.
- [x] Is implementation authorised? Yes. Adam requested full implementation on 2026-11-14. This supersedes the earlier review-only approval.
- [x] What drives the colours? Adam approved varying dummy temperatures and data-derived colours. Use change from the period baseline, with no historical records or forecasts.
- [x] What do the Mosaic rows mean? Jan-Feb through Nov-Dec, top to bottom. Each period has a fixed dummy baseline. Colour encodes the change, not the absolute temperature.
- [x] What is the installed visual direction? A long Mosaic strip with different patterns in its 32-column sections. Reuse 192 temperature-shaded colour definitions over a fixed `#111827` background in both themes.
- [x] Is the comparison page approved? Yes. Adam approved five alternatives and requested a sixth with slow organic motion. Use the palette as colours, not timeline data, for the organic design.
- [x] Is the scope reduced to home-only, a reveal of 5 seconds or less, and pure CSS? No. Adam chose to keep the current scope on 2026-11-14. See the decision register.
- [x] Is placement on all pages that use the shared base layout approved? Yes, through the full implementation request.
- [x] Are the 120 and 80 pixel heights approved? Yes, through the full implementation request. Visual review remains open.
- [x] Is the 24-second Mosaic cycle with pause and resume approved? Yes. Adam approved it when selecting Mosaic for the site header.
- [x] Must playback repeat? Yes. The installed Mosaic and the comparison alternatives repeat without a blank reset.
- [x] Are the static fallback choices approved? Yes, through the full implementation request.
- [x] Which palette? Use the nine proposed swatches as the implementation default. Do not use the unverified sixteen-colour alternative.
- [x] Which alternative should become the site header? Adam selected 03 Mosaic and authorised installation.
- [x] How should tiles stay square? Adam approved a long strip cropped to the viewport, not stretching or responsive column generation.
- [x] Must sections repeat exactly? No. Adam approved distinct section patterns and timing offsets that stay fixed across reloads.
- [x] Are simpler navbar buttons approved across the site? Yes. Adam approved icons with text on wide pages and icons only on narrow pages, without hover expansion.
- [x] How should Pause appear? Adam approved Mosaic hover or keyboard focus, with a visible control on touch devices.
- [x] Should the temperature tints change? Adam approved numbers driving colours. Replace white tinting with interpolation through the existing diverging palette.
- [x] Which years and baselines are used? Implementation defaults: 1990-2021 and period baselines of 8, 10, 12, 14, 16, and 18°C. Label all values illustrative. The year series repeats across sections.
- [ ] Does Adam accept the installed appearance, size, speed, and light/dark presentation? Review in a browser.
- [x] Use real data? No. Adam abandoned real data and tooltips. Keep the synthetic series. The questions below record the abandoned work.
- [x] Where does the real data come from? HadCRUT5 observations, then the IPCC AR6 SPM.8 projection. Both use the 1850-1900 baseline after conversion.
- [x] How is the data stored? One hand-editable JSON file in `assets/`. No download step or build step. This avoids a new `data/` directory.
- [x] (Abandoned) Which scenario? Default: SSP2-4.5, the intermediate scenario. Alternatives: SSP1-2.6, SSP3-7.0, or more than one scenario in the file.
- [x] (Abandoned) Do projected rows vary? Default: no. All six values in a projected year are equal. Synthetic variability, as in the IPCC Synthesis Report stripes, is not data.
- [x] (Abandoned) Is the projection offset at the join? Default: no offset. The step is visible in 2026.
- [x] (Abandoned) Which layout? Recommended: one column per year, with the current year at the screen centre. Alternatives: start at 1850 on the left, or repeat the 251-year strip.
- [x] (Abandoned) Which colour centre? Recommended: 1850-1900. Alternative: 1961-1990 (+0.37°C), similar to warming stripes.
- [x] (Abandoned) Where is the credit? Recommended: a footer line linked to a new section on the About page.

Mosaic promotion is approved. Keep the other alternatives on the comparison page.

## Logbook

### 2026-11-14

- Read the reference HTML, JavaScript, and stylesheet.
- Read the local base layout, home layout, single-page layout, theme control, sidebars, stylesheet, Hugo configuration, and build instructions.
- Confirmed there is no existing plan for this feature in the discovered plan files.
- Confirmed that `static/js/`, `layouts/partials/`, and `assets/css/` already exist.
- The local server did not respond on port 1313. Did not start a server or run a browser session.
- Created this plan only. Did not change site files or old plans.
- Viewed `economist-climatecover-600_zMQwiBa-1142211084.jpg` after Adam supplied the path.
- Replaced the emerald design with the requested climate colour progression and grey-to-colour reveal.
- Recorded Adam's instruction to use hardcoded dummy data. Deferred all real-data and forecast work.
- Proposed SVG and a reveal mask instead of WebGL for the simpler first version. Site implementation is still not started.

#### Plan review

- Moved SVG rendering to Hugo and replaced the mask with a grey-cover transform. Checked the band and cover geometry arithmetically.
- Defined the session, pause, reduced-motion, focus, and fallback rules. Checked MDN and W3C references.
- Changed only this plan. Did not run a build, start a server, or run visual tests.

#### Critique

- Checked the plan claims against `baseof.html`, `single.html`, and `main.css`. They are correct. The server on port 1313 still did not respond.
- Found that the 10-second duration and all-page scope cause most of the complexity. Recorded the home-only, pure-CSS alternative. Adam kept the current scope.
- Added the seam fix, the palette risk, count-only validation, clearer flag names, the hidden-tab reason, and partial and CSS stubs.
- Split the approval question into one checkbox for each decision. Removed repeated approval statements.

#### Implementation

- Adam requested full implementation. Used the proposed placement, heights, duration, session rule, and fallbacks. Selected the proposed nine-colour palette.
- Added `layouts/partials/header-animation.html` after the shared navigation in `layouts/_default/baseof.html`.
- Added 71 fixed dummy values and build-time SVG rendering. All 70 adjacent pairs use different palette indices. The first and last bands end at 0 and 350. Each band except the last has the planned 0.1-unit overlap.
- Added component styles to `assets/css/main.css`. Added light and dark grey, a keyboard focus indicator, responsive heights, and print rules.
- Added `static/js/header-animation.js`. Implemented session storage, pause and resume, viewport and tab visibility checks, reduced motion, fragment fallback, `pagehide`, focus retention, and listener cleanup.
- Added a finished-state check so a late visibility or control event cannot restart the reveal before its finish event runs.
- Changed only the four planned site files and this plan. Added no directory, dependency, data request, test infrastructure, or build step. Did not run a server, `make`, or Git commands.

#### Verification

- Existing server: `http://host.docker.internal:1313/`, Hugo `0.157.0` from its rendered generator tag.
- JavaScript runtime: Node `v22.23.5`. `node --check static/js/header-animation.js` passed.
- Live Hugo HTML checks passed for `/`, `/blog/kw-vs-kwh/`, `/lessons/time/`, and `/about/`. Each has one strip, 71 bands, correct midpoint geometry, nine colours, the hidden native button, and one deferred component script.
- The served minified CSS contains the responsive, scripting, reduced-motion, focus, and print rules. The served JavaScript matches the source file.
- An inline Node test suite passed 22 mock DOM/API checks. These cover initialisation, all 16 playback predicate combinations, manual and automatic pause, session marking, storage failures, missing APIs, fragment fallback, reduced-motion changes, focus retention, completion, `pagehide`, and listener cleanup.
- Three additional mock tests passed for the finished-state guard: visibility change, intersection change, and button activation cannot restart a finished animation.
- Cover geometry checks passed at widths 320, 767, 768, and 1440. These were arithmetic checks, not browser layout checks.
- Source review found no component fetch, timer, frame loop, dependency, or client-side band generation. The supplied image was viewed; the rendered strip has not been compared with it in a browser.

#### Checks still required

- No browser runner is available in this container, and this session exposes no browser MCP tool. Chrome, Firefox, Safari, and iOS Safari were not tested. No browser versions can be recorded.
- Check the live layout at mobile, breakpoint, and desktop widths. Check seams, overflow, layout shift, focus rings, navigation, sticky sidebars, and heading links.
- Check the installed Mosaic at 120/80 pixels and all six comparison designs. Check cycle boundaries, resize, theme changes, and the organic SVG filter. Do not assume compositor-only rendering.
- Check real keyboard operation, hidden tabs, scrolling, navigation, reload, and back-forward cache restoration. Mock tests do not verify browser event timing.
- Check disabled JavaScript, a blocked script, print preview, and real reduced-motion changes. Check the browser console and network log for new errors or requests.
- Adam selected Mosaic. Review its installed height, colours, motion, and cycle boundaries. No browser recording or installed-layout verification is available yet.
- Updated this plan as the last implementation step. Left the browser verification step open.

#### Continuous loop revision

- Adam could not trigger another reveal and requested continuous playback. He approved the proposed ten-second loop with a grey reset, pause/resume, and reduced-motion support.
- Changed only `static/js/header-animation.js` and this plan. Removed the storage key, storage checks, first-start flag, and one-shot finish handling.
- Set `iterations: Infinity`. The browser repeats the same animation; no timer or JavaScript frame loop was added.
- Changed `pagehide` to pause. Added a `pageshow` check so back-forward cache restoration can resume without clearing manual pause.
- Kept fragment fallback, reduced-motion behaviour, focus retention, and listener cleanup.
- `node --check static/js/header-animation.js` passed. The existing server serves the updated script. Source checks found no session storage use, timer, or frame loop.
- Seventeen inline mock DOM/API checks passed. They cover infinite-cycle configuration, storage independence, new-document playback, manual and automatic pause, page restoration, reduced motion, focus retention, static fallbacks, and all sixteen playback predicate combinations.
- Browser checks remain open. The mock tests do not verify the visible cycle reset or actual back-forward cache behaviour.
- Updated this plan as the last implementation step.

#### Discrete reveal revision

- Adam approved a whole-band reveal with no fade and no separate background colour.
- Removed the grey cover from `layouts/partials/header-animation.html` and its styles from `assets/css/main.css`.
- Changed `static/js/header-animation.js` to step a transparent clip at the rendered band boundaries. Added a full-pattern hold, print override, and unsupported-clip fallback.
- Twenty mock DOM/API checks passed. Live HTML checks passed for home, blog, lesson, and about pages. Browser checks were not run.
- Adam then requested alternatives before this log entry was added. Kept the installed discrete header unchanged during comparison-page work.

#### Comparison page implementation

- Adam approved `/header-demos/` and the five proposed designs. He also requested slow organic motion like the reference, using the palette as colours rather than stripes.
- Read the current reference JavaScript and stylesheet. Confirmed its layered metaball implementation. Did not view its rendered motion or copy its code.
- Added the comparison content file, layout, SVG partial, stylesheet, and script. Added a page-specific opt-out in the base layout. Changed no installed header artwork, styles, or playback code during this phase.
- Added six server-rendered compositions with transparent backgrounds, individual pause controls, reduced-motion support, print handling, and viewport/tab/page visibility checks.
- Used one shared frame callback and cached SVG nodes. Cancelled frame work whenever all previews are stopped or off screen. No new directory, dependency, data fetch, or build step was added.
- `node --check` passed for `static/js/header-demos.js` and `static/js/header-animation.js`.
- Live Hugo checks passed for `/header-demos/`: six labelled SVG previews, unique IDs, local assets, decorative accessibility attributes, and no installed strip. Home, about, time lesson, and kW/kWh blog checks confirmed the original header remains present and comparison assets are absent.
- Twenty tests using live SVG markup and mocked browser APIs passed. Checked geometry over 121 phase samples, fixed colours, periodic ribbon/contour/lens/organic geometry, discrete mosaic states, frame limits, independent controls, pause time, reduced motion, print, page restoration, and unsupported APIs.
- The rendered comparison page is approximately 76 KB; its uncompressed script is approximately 8.7 KB. These are source sizes, not measured browser resource costs.
- No browser runner is available in this container. Chrome, Firefox, Safari, and iOS Safari remain untested. Loop appearance, SVG filter performance, focus rendering, and actual browser event behaviour need visual checks.
- Updated this plan as the last implementation step. Design selection remains open.

#### Mosaic promotion

- Adam selected Mosaic and approved installation with the existing header height, its 24-second loop, and pause/resume controls.
- Reused the comparison's Mosaic SVG in `layouts/partials/header-animation.html`. The installed header and comparison now render identical tile markup.
- Replaced the old header animation script with a single-timer Mosaic player. It updates visibility only at state boundaries and only writes changed tile attributes. It preserves partial-step time across pauses.
- Kept viewport, tab, page, print, and reduced-motion stops. Manual pause survives all automatic stops. Direct fragment links remain static.
- Removed obsolete clip-path CSS, the old 71-value timeline, and the reveal helpers. Kept 120/80-pixel heights and compact controls with full accessible labels. Kept the comparison page unchanged.
- Changed only the installed header partial, its script, `assets/css/main.css`, and this plan. Added no file, directory, dependency, data request, or build step.
- JavaScript syntax checks passed for both header scripts. Live Hugo checks passed for home, about, the time lesson, and the kW/kWh blog post. Each uses the exact 192-tile Mosaic SVG and does not load comparison assets. All six comparison previews remain available.
- Sixteen tests with live SVG markup and mocked browser APIs passed. Checked all 64 settled states against the comparison renderer, static first paint, two complete cycles, exact partial-step pause time, single-timer scheduling, visibility and page events, print, reduced motion, focus, fragment/API fallbacks, and all 64 playback predicate combinations.
- Browser visual checks remain open. Updated this plan as the last implementation step.

#### Placement above the navbar

- Adam requested Mosaic above the navbar and approved keeping the navbar sticky.
- Moved the conditional header partial before the navigation in `layouts/_default/baseof.html`. Kept the comparison-page opt-out and all animation code unchanged.
- Live HTML checks passed for home, about, the time lesson, and the kW/kWh blog post. Each has one Mosaic strip before the sticky navbar. `/header-demos/` still has six previews and no installed strip.
- Browser visual checks remain open. Updated this plan as the last implementation step.

#### Fixed dark Mosaic background

- Adam approved a fixed `#111827` background for the installed Mosaic in both themes.
- Added `background-color: #111827` to `.header-animation` in `assets/css/main.css`. Left navbar, page, controls, and comparison styles unchanged.
- Checked the served minified CSS: the background is set on the base component rule, with no dark-theme override. Browser visual checks remain open.
- Updated this plan as the last implementation step.

#### Matching navbar background

- Adam approved matching the navbar to Mosaic's `#111827` background in both themes.
- Changed the navbar class in `layouts/_default/baseof.html` to `bg-gray-900`. Removed the redundant dark-theme background class. Kept sticky positioning and page theme classes unchanged.
- Live HTML checks passed for home, about, the time lesson, the kW/kWh blog post, and the comparison page. Browser visual checks remain open.
- Updated this plan as the last implementation step.

#### Two-month temperature rows

- Adam approved one dummy year per column and six two-month rows, with temperatures and colour strength increasing downward. He requested no change to the horizontal progression, background, or motion.
- Added six hardcoded temperatures, 8 through 18°C in two-degree steps, in the shared Mosaic artwork partial. Each column repeats these values. SVG data attributes record the month pair and temperature.
- Hugo now mixes white with each column's base colour at 35-100% strength. It emits six distinct opaque RGB shades per column. No runtime colour calculation, filter, opacity animation, or dependency was added.
- Updated the installed partial's dummy-data comment and the Mosaic comparison description. Left the five other artworks, all playback scripts, CSS, and layout unchanged.
- Live Hugo checks passed for all 192 tile colours, month pairs, temperatures, geometry, and initial visibility. All 32 columns have six distinct shades and increasing temperatures. The bottom row keeps the original column colours.
- Compared the other five SVG previews with their saved pre-change markup; all were identical. Home, about, the time lesson, and the kW/kWh blog post render the same new Mosaic above the dark navbar. Served playback code and background remain unchanged.
- Both JavaScript syntax checks passed. Browser visual checks remain open. Updated this plan as the last implementation step.

#### Square repeating strip

- Adam requested square tiles. He rejected responsive column generation in favour of a long repeating strip cropped to the screen width. He approved keeping six rows, the current heights, and current colours.
- Put the 192 existing tile definitions in an SVG pattern. Changed tile geometry to 26-by-26 squares with equal four-unit gaps. A single path repeats the pattern 32 times across a long SVG.
- Updated `assets/css/main.css` and the Mosaic rule in `assets/css/header-demos.css` to scale the SVG by height and crop its width. Used uniform SVG scaling instead of `preserveAspectRatio="none"` for Mosaic only.
- Changed no JavaScript, colour calculations, dummy values, controls, or layout placement. Added no file, dependency, resize observer, or per-repeat DOM tiles.
- Live checks confirmed 192 square tile definitions, equal gaps across repeats, unchanged colours and month data, and the correct pattern reference. The five other SVG previews are identical to their saved pre-change markup.
- Geometry calculations passed at viewport widths from 320 to 15360 pixels: squares remain square, all six rows fit vertically, and the strip covers the width. These are not browser layout tests.
- Two mocked comparison-renderer cycles passed against the installed visibility formula. Only tile visibility changed; colours, geometry, and the pattern-filled path stayed fixed.
- Home, about, the time lesson, and the kW/kWh blog post render the same new strip above the dark navbar. Served CSS has height-based sizing and clipping. Pattern IDs are unique, and the comparison page still omits the installed strip.
- Both JavaScript syntax checks passed; served scripts match the unchanged sources. Browser paint, visual, and resource checks remain open. Updated this plan as the last implementation step.

#### Distinct section patterns

- Adam approved different patterns and animation offsets in each 32-column section. Keep colours, six rows, and stable results across reloads.
- Added the pure `createSectionPath` function in `static/js/header-mosaic.js`. Both controllers now import it as an ES module. Removed the old tile-visibility helper and duplicated comparison formula.
- Replaced the single repeating path with 32 translated section paths. Hugo renders their initial states. The shared 192 colour definitions stay unchanged and no longer control visibility. Paths select the visible cells for each section.
- Kept the existing timer, comparison frame cap, manual pause, automatic stops, reduced motion, and static fallback. Changed no CSS, palette, dummy values, header height, or navbar placement.
- Added one file in the existing script directory. Updated both module entry tags. Added no package, directory, build step, or random state.
- Live checks confirmed that all 32 initial paths exactly match the shared JavaScript function. Section zero retains its earlier pattern. All 2048 section states are valid, nonempty, deterministic, and periodic; the 32 sections differ at every discrete step.
- All 192 colour definitions, square dimensions, and month values are unchanged. The five other SVG artworks are identical to saved pre-change markup. Home, about, the time lesson, and the kW/kWh blog post share the new artwork and do not load the comparison controller.
- Fifteen mocked runtime checks passed. They cover two complete cycles, section differences, first paint, a single timer, partial-step pause time, automatic stops, page restoration, reduced motion, focus, static fallbacks, all 64 playback flag combinations, and comparison-renderer parity.
- Syntax checks passed for all three scripts. Module assets return JavaScript MIME types and match their source files. Browser module execution, pattern painting, and resource checks remain open. Updated this plan as the last implementation step.

#### Responsive navbar and Pause visibility

- Adam approved the site-wide navbar change, then approved hover/focus Pause visibility with a touch-device exception.
- Changed `layouts/_default/baseof.html`, `layouts/partials/dark-mode-toggle.html`, and `assets/css/main.css`. Added no file, directory, dependency, or JavaScript handler.
- Navbar labels now use the 768-pixel Tailwind breakpoint. Removed expansion, movement, and shadow classes. Retained simple colour feedback and added keyboard outlines. The Source icon remains available on narrow pages.
- Kept labels available to screen readers. The home link has an explicit name. The theme control uses its selected text as its name, with both labels in a responsive wrapper and the existing JavaScript unchanged.
- Pause now appears on Mosaic hover or keyboard focus for fine pointers. A coarse-pointer override keeps it visible on touch and hybrid devices. Its hidden fallback, print hiding, focus styling, and playback logic are unchanged.
- Live checks passed for the same navbar on home, about, the time lesson, the kW/kWh post, and the comparison page. Checks confirmed four controls, responsive label classes, focus styles, destinations, external-link protections, and removal of expanding/moving styles.
- Mocked theme checks passed for no stored preference, light, and dark, including two toggles in each case. The selected icon, label, and stored preference agree. The served theme script is identical to its pre-change version.
- The first test lookup depended on a comment removed by Hugo minification. Changed the test to require the theme element IDs and assert that a script was found. The corrected checks passed; no application fix was needed.
- Served CSS contains the fine-pointer, hover, focus, coarse-pointer, and print rules. Mosaic markup is identical to its pre-change version. These are source and mocked-API checks, not browser layout or interaction checks.
- Browser checks for resizing, hover, keyboard access, and touch remain open. Updated this plan as the last implementation step.

#### Data-driven colours and square tooltips

- Adam requested year, month, and temperature-change details on hover. He then approved varying dummy temperatures, making them drive colours, and immediate implementation.
- Selected an illustrative 1990-2021 series and fixed period baselines as implementation defaults. Stored year changes in integer tenths, with a small period offset. The dataset repeats across the strip while section visibility remains different.
- Replaced Mosaic's unrelated column colours and white-tint formula with interpolation from temperature change. Added year, baseline, and change metadata alongside the existing period and temperature attributes.
- Extended the shared module with pure hit detection and value formatting, plus a tooltip controller. Added a high-contrast selection outline, pointer and touch input, arrow-key navigation, Escape dismissal, and hoverable tooltip content.
- Added an inspection pause flag to both players. The installed player retains the exact unused fraction of its step; comparison inspection stops only Mosaic. Static hash/API fallbacks and reduced-motion patterns remain inspectable.
- Changed no tile dimensions, section visibility formula, navbar controls, or other artwork. Added no project file, dependency, data request, or build infrastructure.
- Live checks passed for all 192 records: year/month metadata, baseline arithmetic, non-monotonic year variation with an overall warming trend, exact RGB interpolation, and equal colours for equal changes. Zero change produces the neutral swatch.
- Initial section paths are unchanged. The five other SVG artworks match their saved pre-change markup. Four normal routes share the updated SVG and remain isolated from comparison assets.
- Pure hit tests passed for square centres, gaps, rounded corners, repeat boundaries, and out-of-row positions. Tooltip formatting passed for negative, zero, and positive changes.
- Sixteen mocked integration checks passed with live SVG data. They cover hover, touch, keyboard, dismissal, hidden cells, repeated sections, viewport clamping, partial-step resume, manual pause, reduced motion, static fallbacks, page lifecycle, all 128 playback flag combinations, and independent comparison playback.
- All three script syntax checks passed. Served scripts match their sources, and tooltip interaction, layering, and print CSS is present. No browser executable was available. Browser appearance and interaction remain unverified. Updated this plan last.

#### Tooltip and Pause placement

- Adam identified that the tooltip could cover Pause. He approved moving it clear of the button and retaining button visibility during inspection.
- Changed only `static/js/header-mosaic.js`, `assets/css/main.css`, and this plan. Kept both playback controllers, data, colours, and SVG geometry unchanged.
- Added a pure placement function that uses the current button bounds. Prefer space to its left, then below; use space above on short screens. Keep eight pixels clear of the control and the viewport edges.
- Limit tooltip height when needed and permit scrolling. Measure from a consistent viewport position and retain the measured width so scrollbars do not invalidate placement.
- Set `data-mosaic-inspecting` on the playback button while details are open. The CSS reveal rule now includes this state. Remove it on dismissal, and clear details on both pointer and keyboard button activation.
- All 6912 calculated placement cases passed, across viewport widths of 240-3840 pixels, heights of 160-1080 pixels, and four button widths. Checks cover clearance, viewport bounds, and limited-height placement.
- Eighteen mocked integration checks passed, including the existing inspection/playback tests plus avoidance of Pause and keyboard activation. Syntax and served-asset checks passed. Four live routes retain identical Mosaic data, geometry, and initial paths.
- These are geometry, source, and mocked-browser checks. Browser visual and native interaction checks remain open. Updated this plan last.

#### Real temperature data file

- Adam requested real data to 2100, made from observations and a forecast, in one hand-editable JSON file. He requested a full plan.
- Downloaded HadCRUT5 5.2.0.0 global monthly data (last modified 2026-10-23, to 2026-09) and the AR6 SPM.8 panel a CSV files from CEDA. Checked the HadCRUT5 licence and acknowledgement text, and the CEDA citation.
- Created `assets/climate-temperatures.json` in an existing directory. Did not create a directory, change a template, or change the header. Hugo does not publish the file yet.
- Independent checks passed. There are 251 consecutive years with six values each. All 1060 observed values match the converted HadCRUT5 two-month means within rounding. All 446 projected values match SSP2-4.5 or the 2100 rule. The 1850-1900 mean is 0.00.
- A refresh script reproduced the file byte for byte from the downloaded CSV files. It was removed from this plan with the abandoned work.
- Updated this plan last.

#### Removal of real data and tooltips

- Adam abandoned real data and asked for synthetic data without tooltips.
- Deleted `assets/climate-temperatures.json`. Removed hit detection, formatting, placement, and tooltip code from `static/js/header-mosaic.js`; only `createSectionPath` remains.
- Removed the inspection flag and event handlers from both players. Removed tooltip, highlight, focus, and inspecting-state CSS from `assets/css/main.css`. Removed the unused tile data attributes and baseline list from `layouts/partials/header-demo-art.html`. Updated the comparison description.
- Kept the synthetic 1990-2021 series, data-driven fills, geometry, section patterns, playback, Pause rules, navbar, and the other five artworks.
- Syntax checks passed for all three scripts. No source file refers to inspection or tooltips.
- Live checks passed on four normal routes and the comparison page. All 192 fills and 32 initial paths match the previous markup without data attributes. The art is `aria-hidden="true"`, CSS sets `pointer-events: none`, and the served modules match their sources.
- Mocked player checks passed: the art stays decorative, pause/resume keeps the partial step, a full cycle returns to the first state, and all 64 playback flag combinations are correct.
- The installed header block is about 376 KB of raw HTML, of which about 285 KB is template whitespace. This is unchanged by the removal. Browser checks remain open. Updated this plan last.

#### Artwork whitespace

- Adam approved whitespace trimming. In `layouts/partials/header-demo-art.html`, changed the 60 actions at line starts to `{{-`. Did not change actions inside attributes or path data.
- All seven SVGs on home and `/header-demos/` have the same elements and attributes as before. The rest of both pages differs only in whitespace. About, the time lesson, and the kW/kWh post use the same header SVG.
- The installed header block changed from about 376 KB to 94 KB. Home HTML changed from 833 KB to 551 KB raw, and from 34.2 KB to 30.7 KB with gzip. `/header-demos/` changed from 420 KB to 136 KB raw. Updated this plan last.

## Background

### Reference implementation

Sources:

- [Reference page](https://lucumr.pocoo.org/2026/1/18/agent-psychosis/)
- [Animation JavaScript](https://lucumr.pocoo.org/static/app.js)
- [Stylesheet](https://lucumr.pocoo.org/static/style-2025.css)

The inspected source uses:

- A WebGL canvas, not a video, GIF, or CSS-only animation.
- Two layers of blue metaball shapes with noise-based movement.
- A moving lower boundary and different colours for light and dark themes.
- Red accent shapes that appear gradually on hover.
- A header height of 150 pixels, reduced to 100 pixels at widths up to 800 pixels.
- A second canvas in the footer. That is outside this request.
- A target frame interval of 33 milliseconds. Drawing stops for hidden canvases, but its animation callback continues to run.

These observations describe the fetched source. They are not a visual review of the animation.

### Economist image and revised direction

The supplied image is a version of Ed Hawkins' [warming stripes](https://showyourstripes.info/). It uses narrow vertical bands with irregular changes between neighbouring years. Its overall colour progression moves from blue to red. The visible title and dates make its climate subject explicit.

Use the colour structure without those labels. Adam then proposed a grey starting state with colour appearing over time, and requested hardcoded dummy data. The prototype therefore tests appearance and playback, not climate modelling.

### Local integration

- `layouts/_default/baseof.html` owns the shared sticky navigation and theme scripts.
- `layouts/_default/single.html` uses `top-20` for the sidebar and `scroll-mt-20` for headings. Keeping the new strip outside the sticky header should preserve these offsets.
- The page background is white in light mode and gray-900 (`#111827`) in dark mode.
- Existing hover accents use emerald colours.
- Existing JavaScript files are served from `static/js/`.

Keep navigation, Tailwind, and theme cleanup outside the approved navbar-button changes separate from this feature.

### Technical references

- [MDN: scripting media feature](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/scripting) - distinguish disabled scripting from an enabled document. This does not detect a failed script download.
- [MDN: Element.animate](https://developer.mozilla.org/en-US/docs/Web/API/Element/animate) - create and control the cover transform.
- [W3C: Pause, Stop, Hide](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html) - automatic motion lasting more than five seconds needs a user control under the criterion's conditions.

## Decision register

- **Authority - decided:** Adam selected Mosaic and authorised its installation. Keep the comparison page. Update this plan in place and leave legacy plans untouched.
- **Visual direction - revised:** Keep distinct section patterns, six two-month rows, square tiles, and a fixed `#111827` background. Crop the long strip. Show no dates, values, axis, legend, or tooltips.
- **Rendering - revised and implemented:** Keep 192 data-coloured tile definitions and 32 section paths. Use the shared module and matching Hugo formula for geometry. Scale by height and clip the width.
- **Palette - revised and implemented:** Interpolate the existing nine swatches from a -2 to +2°C change scale, with zero at the neutral centre. Derive change from temperature minus the period baseline. Generate fixed RGB fills in Hugo and remove separate white tinting.
- **Data - implementation defaults:** Use a synthetic 1990-2021 warming series with year-to-year variation and fixed period baselines. Repeat the same values across sections. Clearly label them illustrative; they are not observations or historical baseline averages.
- **Inspection - removed:** Adam removed tooltips. The Mosaic is decorative and has no pointer or keyboard interaction.
- **Placement and scope - revised and implemented:** Place Mosaic above the navbar, at 120 pixels high or 80 pixels below 768 pixels. Keep the navbar sticky at the top and leave sticky offsets unchanged. Adam approved this placement. Browser visual checks remain open.
- **Scope - decided:** Keep the current scope. The alternative was home-only, a reveal of at most 5 seconds, and pure CSS `@keyframes` with no JavaScript file. The alternative removes the pause control and its focus rules, the session rule, storage failure, fragment handling, `pagehide`, the grey flash on later pages, and the observers. It also keeps vertical space on reading pages. Its costs are a faster reveal that repeats on each home visit. Adam rejected it on 2026-11-14.
- **Duration and controls - revised and implemented:** Keep 24 seconds and 64 discrete states, with pause/resume. Reveal the installed control on Mosaic hover or keyboard focus for fine pointers; keep it visible when a coarse pointer is available. Reduced motion retains the `Motion off` control and focus. Keep manual pause state.
- **Navbar controls - approved and implemented:** Show icons with text from 768 pixels and icons only below that width, across the site. Keep screen-reader labels and all four controls. Remove hover expansion, movement, and shadows; retain colour and keyboard-focus feedback.
- **Repeat rule - implemented:** Loop without an empty reset or session limit. Preserve elapsed time when returning from automatic pauses or cached-page navigation.
- **Fallback - implemented:** Keep the server-rendered static Mosaic if JavaScript is disabled, fails to load, or lacks required APIs. Keep direct fragment links static. Storage availability does not affect playback.
- **First paint - implemented:** The initial HTML contains the first Mosaic state. There is no initial clip or grey cover and no blocking script.
- **Tile boundaries - revised and implemented:** Use 26-by-26 square tiles on a 30-unit grid, with the existing rounded corners. Keep four-unit gaps through each repeat boundary. Browser layout checks remain open.
- **Real data - abandoned:** Adam abandoned HadCRUT5 and IPCC AR6 data after the file was created. The file is deleted. Keep the synthetic series.
- **Comparison scope - retained:** Keep all six previews. Share the Mosaic SVG partial but load comparison JavaScript and CSS only on `/header-demos/`. No new directory, dependency, data request, build step, or component framework.

## Out of scope

- Real climate records, projections, data downloads, or tooltips.
- Claims that dummy values represent measured or projected temperatures. Claims that the projection is a prediction for a specific month.
- Replacing Mosaic with another design without Adam's approval.
- WebGL, pointer-driven artwork effects, and copying reference-site code.
- Footer animation.
- Navigation redesign beyond the approved button changes, or changes to sticky offsets.
- Changes to article content, taxonomies, search, or theme storage.
- New JavaScript dependencies or build tooling.
- Broad accessibility or styling changes outside this component.
