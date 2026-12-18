---
title: Customize Theme
---

Theming is implemented entirely with CSS variables; no styles are generated at runtime. Variable names map one-to-one to the Design Tokens of Antdv Next: `colorPrimary` maps to `--am-color-primary`, `fontSizeLG` maps to `--am-font-size-lg`.

Click the palette in the top-right corner of the page to switch the primary color, border radius and algorithm in real time; the simulator on the right updates in sync.

## Use ConfigProvider

The usage is the same as on PC:

```vue
<script setup lang="ts">
import { theme } from '@antdv-next/mobile'
</script>

<template>
  <am-config-provider
    :theme="{
      algorithm: theme.darkAlgorithm,
      token: { colorPrimary: '#00b96b', borderRadius: 12 },
      components: { Button: { height: 44 } },
    }"
  >
    <App />
  </am-config-provider>
</template>
```

| Field | Description | Type |
| --- | --- | --- |
| algorithm | Theme algorithm; pass an array to combine several | `theme.defaultAlgorithm \| theme.darkAlgorithm \| theme.compactAlgorithm` or `'default' \| 'dark' \| 'compact'` |
| token | Global tokens, with the same keys as Antdv Next | `AliasToken` |
| components | Component tokens; `{ Button: { height: 44 } }` is written as `--am-button-height: 44px` | `Record<string, ComponentToken>` |
| inherit | Whether to inherit the theme of the parent ConfigProvider | `boolean`, default `true` |

`ConfigProvider` can be nested; the inner one only needs to declare the differences. Popups mounted to `body` (Popup, Modal, Picker, etc.) automatically carry the theme of their `ConfigProvider`.

## Global switching

If you want the page background, `body` and all content to switch together, use `applyTheme` to write the theme onto `<html>`:

```ts
import { applyTheme, theme } from '@antdv-next/mobile'

// Switch to dark + a green primary color; the return value reverts it
const revert = applyTheme({
  algorithm: theme.darkAlgorithm,
  token: { colorPrimary: '#00b96b' },
})
```

You can also switch the algorithm with an attribute, without writing any JS:

```html
<html data-am-theme="dark compact"></html>
```

## Override CSS variables directly

```css
:root {
  --am-color-primary: #7c3aed;
  --am-border-radius: 12px;
  --am-control-height: 44px;
}

/* Only affects the buttons inside a certain area */
.checkout .am-button {
  --am-button-height: 52px;
  --am-button-border-radius: 26px;
}
```

Variables come in two layers:

- **Seed variables**: `--am-color-primary`, `--am-color-text-base`, `--am-font-size` and so on, which hold direct values.
- **Derived variables**: `--am-color-primary-bg`, `--am-color-text-secondary`, `--am-color-border` and so on, which are computed from the seed variables with `color-mix()`.

So changing just `--am-color-primary` also changes the pressed state, the light background and the border color.

> Derived variables are computed on `:root` and on every `ConfigProvider`. If you override a seed variable on an ordinary element and want the derived colors to follow, add the `am-theme` class to it, or simply use `ConfigProvider`.

## Common variables

| Variable | Token | Default |
| --- | --- | --- |
| `--am-color-primary` | colorPrimary | `#1677ff` |
| `--am-color-success` | colorSuccess | `#52c41a` |
| `--am-color-warning` | colorWarning | `#faad14` |
| `--am-color-error` | colorError | `#ff4d4f` |
| `--am-color-text-base` | colorTextBase | `#000` |
| `--am-color-bg-base` | colorBgBase | `#fff` |
| `--am-color-text` | colorText | Text color 88% |
| `--am-color-text-secondary` | colorTextSecondary | Text color 65% |
| `--am-color-bg-container` | colorBgContainer | Container background |
| `--am-color-bg-layout` | colorBgLayout | Page background |
| `--am-color-border` | colorBorder | Border color |
| `--am-font-size` | fontSize | `14px` |
| `--am-control-height` | controlHeight | `40px` |
| `--am-border-radius` | borderRadius | `8px` |
| `--am-padding` | padding | `16px` |
| `--am-unit` | unit | `1px`, see [Design Adaptation](adaptation.md) |

See `style/tokens.css` in the source for the full list. The variables of each component are listed in the "Design Token" section of its documentation.

## Motion

The motion tokens are the same as in Antdv Next. Durations and easings are CSS variables, so a nested `ConfigProvider` can set its own.

| Variable | Token | Default |
| --- | --- | --- |
| `--am-motion-duration-fast` | motionDurationFast | `0.1s` |
| `--am-motion-duration-mid` | motionDurationMid | `0.2s` |
| `--am-motion-duration-slow` | motionDurationSlow | `0.3s` |
| `--am-motion-ease-in-out` | motionEaseInOut | `cubic-bezier(0.645, 0.045, 0.355, 1)` |
| `--am-motion-ease-out` | motionEaseOut | `cubic-bezier(0.215, 0.61, 0.355, 1)` |
| `--am-motion-ease-out-circ` | motionEaseOutCirc | `cubic-bezier(0.08, 0.82, 0.17, 1)` |
| `--am-motion-ease-in-out-circ` | motionEaseInOutCirc | `cubic-bezier(0.78, 0.14, 0.15, 0.86)` |
| `--am-motion-ease-out-back` | motionEaseOutBack | `cubic-bezier(0.12, 0.4, 0.29, 1.46)` |
| `--am-motion-ease-in-back` | motionEaseInBack | `cubic-bezier(0.71, -0.46, 0.88, 0.6)` |
| `--am-motion-ease-out-quint` | motionEaseOutQuint | `cubic-bezier(0.23, 1, 0.32, 1)` |
| `--am-motion-ease-in-quint` | motionEaseInQuint | `cubic-bezier(0.755, 0.05, 0.855, 0.06)` |

Three more seeds are only used in `theme.token`:

| Token | Description | Default |
| --- | --- | --- |
| motion | `false` turns every motion off (the three durations become `0s`); `true` turns it back on below a provider that turned it off | `true` |
| motionUnit | Step between the durations, in seconds: fast / mid / slow = `motionBase + motionUnit × 1 / 2 / 3` | `0.1` |
| motionBase | Base of the durations, in seconds | `0` |

An explicit `motionDurationFast` etc. wins over `motionUnit` / `motionBase`; a number is milliseconds. When the system asks for reduced motion (`prefers-reduced-motion`) the three durations default to `0s` as well; a duration set explicitly on a `ConfigProvider` still applies.

```vue
<template>
  <!-- turn every motion off in this part of the app -->
  <am-config-provider :theme="{ token: { motion: false } }">
    <App />
  </am-config-provider>
</template>
```

### Theme transition

When the primary color, the dark algorithm, the radius or the shadows change, the colors, backgrounds, borders, radii and shadows of the components ease over `motionDurationMid` instead of snapping. The shared variable `--am-theme-transition` provides it and your own components can use it too; put other properties after it (a later entry for the same property wins):

```css
.my-card {
  background: var(--am-color-bg-container);
  border-radius: var(--am-border-radius-lg);
  transition:
    var(--am-theme-transition),
    transform var(--am-motion-duration-slow) var(--am-motion-ease-out);
}
```

### Shared motions

The library ships enter / leave motions named like the ones of Antdv Next, ready for `<Transition>` / `<TransitionGroup>`:

| Name | Effect | Used by |
| --- | --- | --- |
| `am-fade` | Fade | Masks, Toast, image preview |
| `am-zoom` | Scale (0.85) + fade | Centered dialogs |
| `am-zoom-big` / `am-zoom-big-fast` | Grow from the anchor (0.8) + fade, set `transform-origin` | Popover, FloatButton menu |
| `am-move-up` / `am-move-down` / `am-move-left` / `am-move-right` | Move in from an edge of the screen + fade, with a `-move` class for lists | Message |
| `am-slide-up` / `am-slide-down` | Unfold vertically (scaleY 0.8) + fade | Menus below / above their trigger |
| `am-slide-top` / `am-slide-bottom` / `am-slide-left` / `am-slide-right` | Slide the whole panel in from an edge of the screen | Popup, Drawer |

```vue
<template>
  <Transition name="am-zoom-big">
    <div v-if="open" class="bubble" style="transform-origin: 50% 0">
      ...
    </div>
  </Transition>
</template>
```

They are CSS transitions (Antdv Next uses keyframes): an interrupted motion turns back from where it is, and an inline `transform` such as a drag offset keeps winning.

## Glass

`token.glass` turns the surfaces of the components into frosted glass: translucent, with whatever is behind them blurred. It is off by default, composes with the `dark` and `compact` algorithms, and an inner `ConfigProvider` can turn it off again with `glass: false`.

```vue
<template>
  <am-config-provider :theme="{ token: { glass: true, glassBlur: 24 } }">
    <App />
  </am-config-provider>
</template>
```

Without a `ConfigProvider`, call `applyTheme({ token: { glass: true } })` or write `<html data-am-theme="glass">` (it can sit next to the algorithms, such as `"dark glass"`).

Glass can also be turned on for a few components only: every component listed below takes a `glass` prop. `true` turns it on for that component, `false` keeps it opaque while glass is on globally, and leaving it unset follows `theme.token.glass`. On popup components (such as `Modal` and `Select`) `glass` applies to the popup, and static methods such as `Modal.confirm` take `glass` too.

```vue
<template>
  <!-- only the tab bar and this dialog are glass -->
  <am-tab-bar :items="items" floating glass fixed />
  <am-modal v-model:open="open" title="Glass" glass />
</template>
```

| Variable | Token | Description | Default |
| --- | --- | --- | --- |
| - | glass | Turn glass on | `false` |
| `--am-glass-blur` | glassBlur | Blur radius | `20px` |
| `--am-glass-saturate` | glassSaturate | Saturation of what shows through, `1.8` or `'180%'` | `180%` |
| `--am-glass-opacity` | glassOpacity | Opacity of the surfaces in the page, `0.68` or `'68%'`, numbers from 0 to 1 | `68%` |
| `--am-glass-opacity-elevated` | glassOpacityElevated | Opacity of the layers above the page, `0.76` or `'76%'`, numbers from 0 to 1 | `76%` |

Supported components (each can be switched on its own with the `glass` prop):

- In the page: `NavBar`, `TabBar`, `Card`.
- Above the page: `Popup`, `Modal`, `ActionSheet`, `Popover`, the ones built on `Popup`: `Drawer`, `ShareSheet` and `Calendar`, and the popups of `Picker`, `Select`, `Cascader`, `DatePicker`, `TimePicker` and `ColorPicker`.
- Floating: `FloatButton` (with `FloatButton.Group` and `BackTop`).

Add the `.am-glass` class to an element of your own to make it follow the glass switch like the components; while glass is off it is an opaque `colorBgContainer` surface. Add `.am-glass-elevated` as well for an element above the page (a custom layer, say), which then uses `colorBgElevated` and `glassOpacityElevated`. Radius and padding are up to you. To give glass to that element only, put `data-am-theme="glass"` on it or on a parent:

```html
<!-- follows theme.token.glass -->
<div class="am-glass" style="padding: 16px; border-radius: 16px">Panel</div>
<!-- always glass -->
<div class="am-glass am-glass-elevated" data-am-theme="glass" style="padding: 16px; border-radius: 16px">Sheet</div>
```

What shows through tints a surface, so lines and controls adapt on glass: dividers and borders become translucent and show the backdrop with the surface; colored labels (buttons, the selected tab, danger items) mix in a little of the text color so they stand apart from a backdrop of the same hue; outlined buttons get a translucent frosted fill and the light color fills become a translucent tint of that color (derived from base colors such as `colorPrimary`, no longer from fill tokens such as `colorPrimaryBg`); the actions of a `Card` use the secondary text color. With glass off these colors are exactly as before.

Keep in mind:

- Glass needs something to show through. It is barely visible on a plain page, so pair it with a gradient or an image; `NavBar` and `TabBar` have to be `fixed` so that content scrolls behind them.
- A background set through `theme.components` or CSS wins. Use a translucent color to keep the glass.
- Raise `glassOpacity` on high-contrast backgrounds to keep secondary text readable.
- Surfaces go back to opaque when the browser does not support `backdrop-filter` or the system asks for reduced transparency (`prefers-reduced-transparency`).
- `backdrop-filter` makes an element the containing block of the `position: fixed` nodes inside it: mount fixed nodes outside of a `Card`.
- Blurring costs rendering time. Turn it off with `glass: false` for long lists with many cards.

## Read in JS

```ts
import { theme } from '@antdv-next/mobile'

const { token, isDark, cssVar } = theme.useToken()

cssVar('colorPrimary') // 'var(--am-color-primary)'
```
