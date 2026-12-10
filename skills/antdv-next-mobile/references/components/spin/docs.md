---
title: Spin
description: Used for the loading status of a page or a block.
---

## When To Use

When part of the page is waiting for asynchronous data or during a rendering process, an appropriate loading animation can effectively alleviate users' inquietude.

The API is aligned with `Spin` of Antdv Next: `spinning`, `size`, `description`, `delay`, `indicator`, `fullscreen` and `percent`, and a translucent mask is added automatically when it wraps content.

## Examples

| Demo | Path |
| --- | --- |
| Basic usage | demo/basic.md |
| Size | demo/size.md |
| Description | demo/description.md |
| Wrap content | demo/nested.md |
| Delay | demo/delay.md |
| Fullscreen | demo/fullscreen.md |
| Custom indicator | demo/indicator.md |
| Progress | demo/percent.md |

## API

### Props

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| spinning | Whether it is in the loading state | `boolean` | `true` |
| size | Size of the component | `'small' \| 'middle' \| 'large'` | `'middle'` |
| description | Description below the indicator, the same-named slot takes precedence | `VueNode` | - |
| delay | Time to delay showing the loading effect (prevents flashing), in milliseconds | `number` | `0` |
| indicator | Custom loading indicator, the same-named slot takes precedence | `VueNode` | - |
| fullscreen | Show a fullscreen loading with a mask and lock page scrolling | `boolean` | `false` |
| percent | Show the progress (0 - 100), `'auto'` shows an estimated progress (never reaches 100), only works with the default indicator | `number \| 'auto'` | - |
| tip | Deprecated, use `description` instead | `VueNode` | - |
| rootClass | Class name of the root node | `string` | - |
| classes | Semantic structure class names | `Record<'root' \| 'section' \| 'indicator' \| 'description' \| 'container', string>` | - |
| styles | Semantic structure styles | `Record<'root' \| 'section' \| 'indicator' \| 'description' \| 'container', CSSProperties>` | - |

### Slots

| Slot | Description |
| --- | --- |
| default | The wrapped content, which becomes translucent and unclickable while loading |
| indicator | Custom loading indicator |
| description | Custom description |
| tip | Deprecated, use `description` instead |

### Methods

| Name | Description | Type |
| --- | --- | --- |
| nativeElement | The root DOM node | `HTMLElement` |

## Design Token

Customize through `theme.components.Spin` of `ConfigProvider`, or override the CSS variables directly.

| Token | Description | Default |
| --- | --- | --- |
| `--am-spin-color` | Color of the indicator | `var(--am-color-primary)` |
| `--am-spin-size` | Size of the indicator | `28px` (small `20px`, large `40px`) |
| `--am-spin-stroke-width` | Stroke width of the ring (relative to a canvas of 48) | `4` |
| `--am-spin-description-color` | Color of the description | `var(--am-color-text-secondary)` |
| `--am-spin-description-font-size` | Font size of the description | `var(--am-font-size)` |
| `--am-spin-gap` | Gap between the indicator and the description | `var(--am-margin-xs)` |
| `--am-spin-z-index` | z-index of the fullscreen mode | `var(--am-z-index-popup-base)` |

## Differences from PC

- The default indicator is a ring (the more common style on mobile) instead of the four rotating dots on PC; a custom `indicator` is rendered as is, `percent` is not injected into it.
- The fullscreen mode locks page scrolling and intercepts touches, and it ignores the default slot (PC renders the children inside the fullscreen layer).
- When wrapping content the root node is `am-spin-wrapper`, and `am-spin` with its state classes sits on the `section` node; on PC `ant-spin` always stays on the root.
- `size` follows the mobile-wide `'small' | 'middle' | 'large'`; `'medium'` and the deprecated `'default'` are not supported.
- `classes` / `styles` accept objects only, not the function form, and the deprecated `tip` / `mask` semantic keys are not supported.
- There is no global default indicator: `Spin.setDefaultIndicator` (module-level global state) is not supported and `ConfigProvider` has no `spin` component config; use the `indicator` prop / slot or the `--am-spin-*` variables instead.
- The deprecated `wrapperClassName` is not supported, use `rootClass` or `classes.root` instead.
