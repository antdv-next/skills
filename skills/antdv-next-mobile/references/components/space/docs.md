---
title: Space
description: Set the spacing between components.
---

## When To Use

- Avoid components clinging together and set a unified space.
- Suitable for horizontal spacing of inline elements; when a separator needs to be inserted between children.
- Difference from `Flex`: `Space` adds a wrapper element around each child for alignment and supports separators; `Flex` adds no wrapper element and is suitable for block-level layout.

## Examples

| Demo | Path |
| --- | --- |
| Basic usage | demo/basic.md |
| Vertical space | demo/vertical.md |
| Space size | demo/size.md |
| Align | demo/align.md |
| Wrap | demo/wrap.md |
| Separator | demo/separator.md |
| Block mode | demo/block.md |
| Compact group | demo/compact.md |
| Group selection fields | demo/compact-fields.md |
| Search input and textarea | demo/compact-search.md |
| Button group | demo/compact-buttons.md |
| Vertical group | demo/compact-vertical.md |
| Nesting and form | demo/compact-nested.md |

## API

### Props

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| size | The space size. Presets are `small`(8px) / `middle`(16px) / `large`(24px), `medium` is an alias of `middle` (the Antdv Next spelling); numbers are in px; the array form is `[horizontal, vertical]` | `Size \| [Size, Size]` (`Size = 'small' \| 'middle' \| 'medium' \| 'large' \| number \| string`) | `'small'` |
| orientation | The space direction | `'horizontal' \| 'vertical'` | `'horizontal'` |
| vertical | Whether vertical; `orientation` takes priority when both are set | `boolean` | - |
| ~~direction~~ | Deprecated, use `orientation`; has lower priority than `orientation` and `vertical` | `'horizontal' \| 'vertical'` | - |
| align | Cross-axis alignment, defaults to `center` in the horizontal direction | `'start' \| 'end' \| 'center' \| 'baseline' \| 'stretch'` | - |
| wrap | Whether to wrap automatically, only works in the horizontal direction | `boolean` | `false` |
| separator | The separator between children; the same-named slot takes precedence | `VueNode` | - |
| block | Whether to fit the width of the parent element (mobile only) | `boolean` | `false` |
| rootClass | Class name of the root node | `string` | - |
| classes | Semantic structure class names | `Record<'root' \| 'item' \| 'separator', string>` | - |
| styles | Semantic structure styles | `Record<'root' \| 'item' \| 'separator', CSSProperties>` | - |

### Space.Compact

Joins multiple bordered components into one seamless whole. Components that can take part in a group: `Button`, `Input`, `Input.Password`, `Input.Search`, `TextArea`, `InputNumber`, `Select`, `Picker`, `DatePicker`, `TimePicker`, `Cascader`, `Calendar` (trigger mode) and `Space.Addon`.

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| size | Size of the members of the group; a member's own `size` takes precedence. Follows the outer `Space.Compact`, then `componentSize` of `ConfigProvider` by default | `'small' \| 'middle' \| 'large'` | - |
| orientation | Orientation | `'horizontal' \| 'vertical'` | `'horizontal'` |
| vertical | Arrange vertically; `orientation` takes priority when both are set | `boolean` | - |
| ~~direction~~ | Deprecated, use `orientation`; has lower priority than `orientation` and `vertical` | `'horizontal' \| 'vertical'` | - |
| block | Fit the width of the parent element; inputs and selection fields share the remaining space equally | `boolean` | `false` |
| rootClass | Class name of the root node | `string` | - |

- In a horizontal group, `Input`, selection fields and `InputNumber` in input mode share the remaining width equally; add `style="flex: 0 0 96px"` to a member that needs a fixed width.
- `Input.Search` becomes a bordered, non-pill segment by default inside a group; `TextArea` stretches the row it is in, and the members in the same row follow its height.
- Fields in a group use the `outlined` variant by default, even inside a `Form` that is borderless by default; an explicitly set `variant` wins.
- Layers popped up from a field in the group (picker panels, etc.) do not belong to the group, and the components inside them are not affected.

### Space.Addon

A prefix / suffix block in a group, used to hold text or an icon.

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| variant | Variant | `'outlined' \| 'filled' \| 'borderless' \| 'underlined'` | `'outlined'` |
| status | Validation status; `error` / `warning` recolor the border, the text and the filled background. Follows the enclosing `Form.Item` by default | `'error' \| 'warning' \| 'success' \| 'validating' \| ''` | - |
| size | Size, follows the enclosing `Space.Compact` by default | `'small' \| 'middle' \| 'large'` | - |
| disabled | Disabled style, follows `ConfigProvider` by default | `boolean` | - |
| rootClass | Class name of the root node | `string` | - |

### Custom components

Your own bordered components can take part in a group too: put `classes` on the root element that draws the border, and merge `size`.

```ts
import { useCompactItemContext } from '@antdv-next/mobile'

const compact = useCompactItemContext()
// compact.classes.value -> ['am-compact-item', 'am-compact-first-item']
// compact.size.value    -> 'small' | 'middle' | 'large' | undefined
// compact.inCompact.value
```

### Slots

| Slot | Description |
| --- | --- |
| default | Children. Fragments produced by `v-for` / `<template>` are flattened, and nodes whose `v-if` is false are ignored; nothing is rendered without a valid child |
| separator | Custom separator, takes precedence over the `separator` prop |

`Space.Compact` and `Space.Addon` only have a `default` slot: the members of the group (fragments are flattened too, nothing is rendered without a valid member) and the content of the block.

### Methods

`Space.Compact` exposes through `ref`:

| Name | Description | Type |
| --- | --- | --- |
| nativeElement | The root element, `null` while the group has no members (not rendered) | `HTMLDivElement \| null` |

## Design Token

| Token | Description | Default |
| --- | --- | --- |
| `--am-space-gap-small` | Gap of `size="small"` | `var(--am-padding-xs)` |
| `--am-space-gap-middle` | Gap of `size="middle"` | `var(--am-padding)` |
| `--am-space-gap-large` | Gap of `size="large"` | `var(--am-padding-lg)` |

## Differences from PC

- `Space` adds the `block` prop, which fits the width of the parent element; commonly used for full-row buttons arranged vertically.
- `size` additionally supports a CSS length as a string; numbers are design units that scale with `--am-unit`. The preset keeps this library's name `middle`, and the PC name `medium` is accepted too.
- `Space.Addon` adds `size` (follows the enclosing `Space.Compact` by default), and its `status` also follows the enclosing `Form.Item` by default.
- `block` on `Space.Compact` makes inputs and selection fields share the remaining width equally; the stepper mode of `InputNumber` inside it adds borders to the plus / minus buttons to align the seams.
- `useCompactItemContext` is exported so that custom components can take part in a group.
- The `space` config of `ConfigProvider` (global `size` / `classes` / `styles`) is not supported, use the design tokens for a global gap; `classes` / `styles` only accept objects; `prefixCls` is not supported.
