---
title: Flex
description: A flex layout container for alignment.
---

## When To Use

- When you need to set the gap, alignment and wrapping of elements.
- A `Flex` without children is hidden (`:empty { display: none }`), so it takes no slot in a parent `gap` layout.
- Difference from `Space`: `Space` wraps every child in an element for inline alignment; `Flex` adds no wrapper element, which suits page-level block layouts.

## Examples

| Demo | Path |
| --- | --- |
| Basic layout | demo/basic.md |
| Alignment | demo/align.md |
| Gap | demo/gap.md |
| Wrap | demo/wrap.md |
| Combination | demo/combination.md |

## API

### Props

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| vertical | Whether the main axis is vertical, i.e. `flex-direction: column`; `orientation` takes priority when both are set | `boolean` | `false` |
| orientation | Direction of the main axis. Takes priority over `vertical` when set together | `'horizontal' \| 'vertical'` | - |
| wrap | Whether to wrap, `true` is equivalent to `wrap`, any [flex-wrap](https://developer.mozilla.org/en-US/docs/Web/CSS/flex-wrap) value is also accepted | `boolean \| CSSProperties['flexWrap']` | `nowrap` |
| justify | Alignment on the main axis, same as [justify-content](https://developer.mozilla.org/en-US/docs/Web/CSS/justify-content) | `CSSProperties['justifyContent']` | `'normal'` |
| align | Alignment on the cross axis, same as [align-items](https://developer.mozilla.org/en-US/docs/Web/CSS/align-items) | `CSSProperties['alignItems']` | `'normal'` |
| flex | The [flex](https://developer.mozilla.org/en-US/docs/Web/CSS/flex) shorthand property of the container itself | `CSSProperties['flex']` | - |
| gap | Gap between children, presets `small`(8px) / `middle`(16px, also spelled `medium` as on PC) / `large`(24px), numbers scale with the design unit (px on the default 375 design), any CSS length is also accepted | `'small' \| 'middle' \| 'medium' \| 'large' \| number \| string` | - |
| component | Custom root element | `string \| Component` | `'div'` |
| rootClass | Class name of the root node | `string` | - |

### Slots

| Slot | Description |
| --- | --- |
| default | Children |

## Design Token

| Token | Description | Default |
| --- | --- | --- |
| `--am-flex-gap-small` | Gap of `gap="small"` | `var(--am-padding-xs)` |
| `--am-flex-gap-middle` | Gap of `gap="middle"` / `gap="medium"` | `var(--am-padding)` |
| `--am-flex-gap-large` | Gap of `gap="large"` | `var(--am-padding-lg)` |

## Differences from PC

- `justify` / `align` / `flex`, custom `gap` values and the `nowrap` / `wrap-reverse` values of `wrap` are output as inline styles (utility class names such as `ant-flex-justify-*` on PC), and the `style` passed by the user has higher priority.
- A numeric `gap` scales with the design unit (`calc(n * var(--am-design-unit))`) instead of a fixed `px` value as on PC; string lengths such as `1rem` are output as is.
- `gap="medium"` equals `gap="middle"` and both output the `am-flex-gap-middle` class (`ant-flex-gap-medium` on PC).
- `flex` also applies when it is `0` (PC ignores falsy values).
- `orientation="vertical"` is additionally supported, consistent with `Space` and `Divider`, with the same precedence: `orientation` wins over `vertical`.
- `prefixCls` is not supported (the class prefix is always `am-`), and neither is the `flex` config of `ConfigProvider` (global `vertical` / `class` / `style`).
