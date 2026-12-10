---
title: Slider
description: A Slider component for displaying current value and intervals in range.
---

## When To Use

To input a value in a range / custom range, either continuous or discrete.

The API is aligned with the `Slider` of Antdv Next and optimized for touch: a larger handle and hit area, a value tooltip while dragging, and a horizontal slider that does not block the vertical scrolling of the page.

## Examples

| Demo | Path |
| --- | --- |
| Basic usage | demo/basic.md |
| Range | demo/range.md |
| Draggable track | demo/draggable-track.md |
| Start point | demo/start-point.md |
| Step and dots | demo/step.md |
| Marks | demo/marks.md |
| Value tooltip | demo/tooltip.md |
| Events | demo/event.md |
| Reverse | demo/reverse.md |
| Vertical | demo/vertical.md |
| Custom handle and component tokens | demo/style-class.md |

## API

### Props

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| value | The current value, `[number, number]` when `range` (at most two handles), supports `v-model:value` | `number \| [number, number]` | - |
| defaultValue | The initial value | `number \| [number, number]` | `0 \| [0, 0]` |
| min | The minimum value | `number` | `0` |
| max | The maximum value | `number` | `100` |
| step | The step, must be greater than 0. It can be set to `null` when `marks` is not empty, then the only selectable values are `marks`, `min` and `max` | `number \| null` | `1` |
| range | Dual handle mode; an object enables it as well and configures the draggable track | `boolean` \| [RangeConfig](#rangeconfig) | `false` |
| startPoint | The start value of the selected track in single handle mode | `number` | `min` |
| disabled | Disabled state | `boolean` | `false` |
| marks | Tick marks, the key must be a `number` within the closed interval [min, max], each label can be styled individually | `Record<number, VueNode \| { style?: CSSProperties, label?: VueNode }>` | - |
| dots | Whether to show a dot for each step | `boolean` | `false` |
| included | `true` means the values are inclusive (the selected track is shown), `false` means they are independent | `boolean` | `true` |
| reverse | Reverse the axis | `boolean` | `false` |
| vertical | Vertical direction | `boolean` | `false` |
| orientation | The orientation, takes precedence over `vertical` | `'horizontal' \| 'vertical'` | `'horizontal'` |
| keyboard | Support operating the handle with the keyboard (arrow keys, Home, End) | `boolean` | `true` |
| tooltip | Value tooltip config | [TooltipConfig](#tooltipconfig) | - |
| id | The id of the first handle, set automatically inside `Form.Item` | `string` | - |
| ariaLabelForHandle | The `aria-label` of the handle, an array maps to the handles in order | `string \| string[]` | - |
| ariaLabelledByForHandle | The `aria-labelledby` of the handle | `string \| string[]` | - |
| ariaDescribedByForHandle | The `aria-describedby` of the handle | `string \| string[]` | - |
| ariaRequired | The `aria-required` of the handle | `boolean` | - |
| ariaValueTextFormatterForHandle | Returns the `aria-valuetext` of the handle, so screen readers announce the formatted value | `((value: number) => string) \| ((value: number) => string)[]` | - |
| rootClass | Class name of the root node | `string` | - |
| classes | Semantic structure class names | `Record<'root' \| 'rail' \| 'track' \| 'handle', string>` | - |
| styles | Semantic structure styles | `Record<'root' \| 'rail' \| 'track' \| 'handle', CSSProperties>` | - |

### RangeConfig

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| draggableTrack | Press the track between the two handles to drag both of them together, keeping their distance; has no effect when `included` is `false` | `boolean` | `false` |

### TooltipConfig

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| open | The tooltip is always shown when `true`; never shown when `false`; only shown while dragging when not set | `boolean` | - |
| formatter | Format the tooltip content, `null` hides the tooltip | `((value: number) => VueNode) \| null` | The raw value |

### Events

| Event | Description | Type |
| --- | --- | --- |
| change | Triggered when the value changes (fires continuously while dragging) | `(value: number \| [number, number]) => void` |
| changeComplete | Triggered when the finger leaves (or the mouse / key is released), with the current value as the argument | `(value: number \| [number, number]) => void` |
| update:value | `v-model:value` update | `(value: number \| [number, number]) => void` |
| focus | Triggered when a handle gets focus | `(event: FocusEvent) => void` |
| blur | Triggered when a handle loses focus | `(event: FocusEvent) => void` |

### Slots

| Slot | Description | Params |
| --- | --- | --- |
| mark | Custom mark content | `{ point: number, label?: any }` |
| handle | Custom handle content | `{ value: number, index: number, dragging: boolean }` |

### Methods

| Name | Description |
| --- | --- |
| focus() | Get focus |
| blur() | Remove focus |

## Design Token

Customize through `theme.components.Slider` of `ConfigProvider` or by overriding the CSS variables directly.

| Token | Description | Default |
| --- | --- | --- |
| `--am-slider-rail-size` | Rail thickness | `4px` |
| `--am-slider-handle-size` | Handle size | `24px` |
| `--am-slider-dot-size` | Dot size | `8px` |
| `--am-slider-rail-bg` | Rail background color | `var(--am-color-fill-secondary)` |
| `--am-slider-track-bg` | Selected track color | `var(--am-color-primary)` |
| `--am-slider-handle-bg` | Handle background color | `var(--am-color-white)` |
| `--am-slider-handle-shadow` | Handle shadow | `0 1px 4px 0 rgb(0 0 0 / 24%), 0 0 1px 0 rgb(0 0 0 / 16%)` |
| `--am-slider-dot-border-color` | Dot border color | `var(--am-color-border)` |
| `--am-slider-vertical-height` | Height in vertical mode | `200px` |

## Differences from PC

- `tooltip` is simplified to a value tooltip: only `open` and `formatter` are supported, it is only shown while dragging by default (shown on hover / focus on PC), and popup positioning props such as `placement`, `getPopupContainer`, `autoAdjustOverflow` are not supported.
- At most two handles: the RangeConfig of `range` only supports `draggableTrack`, not `editable`, `minCount`, `maxCount`; only the first two items of a longer `value` are used. The two handles can cross each other.
- `disabled` only supports `boolean`, the `boolean[]` form that disables handles individually is not supported.
- `classes` / `styles` only support the object form, the semantic parts are `root`, `rail`, `track`, `handle` (there is a single track, so no `tracks`).
- `autoFocus`, `tabIndex`, `prefixCls` and the deprecated `handleStyle` / `trackStyle` / `railStyle` (use `styles`) are not supported.
- Adds the `handle` slot for customizing the handle content; `focus` / `blur` are declared events (passed through attrs on PC).
- Tapping anywhere on the rail makes the nearest handle jump to that position and it can then keep being dragged; pressing directly on a handle does not make it jump. With `draggableTrack`, pressing between the two handles drags the whole track instead.
