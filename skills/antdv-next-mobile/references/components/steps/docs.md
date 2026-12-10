---
title: Steps
description: A navigation bar that guides users through the steps of a task.
---

## When To Use

- When a task is complicated or has a certain sequence, break it down into a series of steps to reduce the user's cognitive load.
- To show the current progress of a flow such as an order, a delivery or an approval.

The API is aligned with `Steps` of Antdv Next (`items`, `current`, `status`, `orientation`, `titlePlacement`, `type`, etc.).

## Examples

| Demo | Path |
| --- | --- |
| Basic usage | demo/basic.md |
| Step status | demo/status.md |
| Vertical steps | demo/vertical.md |
| Dot style | demo/dot.md |
| Custom icon | demo/icon.md |
| Title placement and size | demo/title-placement.md |
| Clickable | demo/clickable.md |
| Collapsed steps and text ellipsis | demo/max-count.md |
| Progress and outlined variant | demo/percent.md |

## API

### Props

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| items | Step configuration | [StepsItem](#stepsitem)[] | `[]` |
| current(v-model) | The current step, counted from `initial` | `number` | `0` |
| initial | The starting index | `number` | `0` |
| status | The status of the current step | `'wait' \| 'process' \| 'finish' \| 'error'` | `'process'` |
| orientation | The direction of the steps | `'horizontal' \| 'vertical'` | `'horizontal'` |
| titlePlacement | The position of the title relative to the icon, only works in the horizontal direction | `'horizontal' \| 'vertical'` | `'vertical'` |
| type | The type of the steps | `'default' \| 'dot'` | `'default'` |
| variant | Variant of the steps | `'filled' \| 'outlined'` | `'filled'` |
| size | Size. `medium` equals `middle`; `large` looks the same as `middle`. Follows `componentSize` of `ConfigProvider` when not set | `'small' \| 'middle' \| 'medium' \| 'large'` | `'middle'` |
| maxCount | Maximum number of steps shown; the others collapse into an ellipsis (first, last and current steps always stay). Applies from `3` | `number` | - |
| ellipsis | Truncate title, subtitle and content to a single line | `boolean` | `false` |
| percent | Progress (0 - 100) of the step in progress, drawn as a ring around its icon. Ignored by `type="dot"` | `number` | - |
| iconRender | Custom icon rendering; the same-named slot takes precedence | `(ctx: StepsIconRenderContext) => VNodeChild` | - |
| rootClass | Class name of the root element | `string` | - |
| classes | Semantic structure class names | `Record<'root' \| 'item' \| 'itemIcon' \| 'itemSection' \| 'itemHeader' \| 'itemTitle' \| 'itemSubtitle' \| 'itemContent' \| 'itemRail', string>` | - |
| styles | Semantic structure styles | `Record<'root' \| 'item' \| 'itemIcon' \| 'itemSection' \| 'itemHeader' \| 'itemTitle' \| 'itemSubtitle' \| 'itemContent' \| 'itemRail', CSSProperties>` | - |
| ~~direction~~ | Use `orientation` instead | `'horizontal' \| 'vertical'` | - |
| ~~labelPlacement~~ | Use `titlePlacement` instead | `'horizontal' \| 'vertical'` | - |
| ~~progressDot~~ | Use `type="dot"` instead | `boolean` | `false` |
| ~~size="default"~~ | Use `size="middle"` instead | - | - |

### StepsItem

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| key | Unique key, defaults to the index | `PropertyKey` | - |
| title | Title | `VueNode` | - |
| subTitle | Subtitle | `VueNode` | - |
| content | Detailed description of the step | `VueNode` | - |
| icon | Custom icon | `VueNode` | - |
| status | The status of the step; derived from `current` automatically when not set | `'wait' \| 'process' \| 'finish' \| 'error'` | - |
| disabled | Disable clicking | `boolean` | `false` |
| class | Class name of the step | `string` | - |
| style | Style of the step | `CSSProperties` | - |
| classes | Semantic structure class names of this step, merged after `classes` of the component | `Record<'root' \| 'icon' \| 'section' \| 'header' \| 'title' \| 'subtitle' \| 'content' \| 'rail', string>` | - |
| styles | Semantic structure styles of this step, merged after `styles` of the component | `Record<'root' \| 'icon' \| 'section' \| 'header' \| 'title' \| 'subtitle' \| 'content' \| 'rail', CSSProperties>` | - |
| onClick | Called when the step is tapped (the current step included). Makes the step tappable even without a `change` listener | `(event: MouseEvent) => void` | - |
| ~~description~~ | Use `content` instead | `VueNode` | - |

### Events

| Event | Description | Type |
| --- | --- | --- |
| change | Triggered when a step is clicked to switch. Steps are clickable only when this event is listened to (or `v-model:current` is used) | `(current: number) => void` |
| update:current | Triggered when a step is clicked to switch, for `v-model:current` | `(current: number) => void` |

### Slots

| Slot | Description | Params |
| --- | --- | --- |
| iconRender | Custom icon rendering, takes precedence over the `iconRender` prop and `item.icon` | [StepsIconRenderContext](#stepsiconrendercontext) |

### StepsIconRenderContext

Parameter of the `iconRender` prop and slot. `oriNode` and `info` match Antdv Next, the other fields are shortcuts kept by the mobile library. `iconRender` is not called for a collapsed ellipsis step.

| Property | Description | Type |
| --- | --- | --- |
| oriNode | The default icon (number, check, close, dot or `item.icon`), to wrap the default icon instead of replacing it | `VNodeChild` |
| info | Step information; `index` is the step number (`initial + index`) | `{ index: number, active: boolean, item: StepsItem, status: StepsStatus }` |
| item | Same as `info.item` | `StepsItem` |
| index | Zero based index in `items` (without `initial`) | `number` |
| status | Same as `info.status` | `StepsStatus` |
| active | Same as `info.active` | `boolean` |

## Design Token

Customize through `theme.components.Steps` of `ConfigProvider`, or override the CSS variables directly.

| Token | Description | Default |
| --- | --- | --- |
| `--am-steps-icon-size` | Size of the icon container | `28px` |
| `--am-steps-icon-font-size` | Font size of the step number | `var(--am-font-size)` |
| `--am-steps-custom-icon-font-size` | Font size of a custom icon | `22px` |
| `--am-steps-dot-size` | Dot size of the dot style | `8px` |
| `--am-steps-progress-size` | Diameter of the `percent` progress ring | `calc(var(--am-steps-icon-size) + 8px)` |
| `--am-steps-title-font-size` | Title font size | `var(--am-font-size)` |
| `--am-steps-title-line-height` | Title line height | `22px` |
| `--am-steps-content-font-size` | Description font size | `var(--am-font-size-sm)` |
| `--am-steps-rail-size` | Thickness of the connecting line | `var(--am-line-width)` |
| `--am-steps-rail-color` | Color of the connecting line | `var(--am-color-border)` |
| `--am-steps-rail-gap` | Gap between the connecting line and the icon | `6px` |
| `--am-steps-process-color` | Color of the in-progress status | `var(--am-color-primary)` |
| `--am-steps-finish-color` | Color of the finished status | `var(--am-color-primary)` |
| `--am-steps-error-color` | Color of the error status | `var(--am-color-error)` |
| `--am-steps-wait-color` | Color of the waiting status | `var(--am-color-text-tertiary)` |
| `--am-steps-item-gap` | Gap between vertical steps | `var(--am-padding)` |

## Differences from PC

- `titlePlacement` in the horizontal direction defaults to `vertical` (title below the icon), which suits narrow screens better; PC defaults to `horizontal`.
- `type` only supports `default` and `dot`; `navigation`, `inline` and `panel` are not supported (they rely on hover tooltips or desktop width), so `offset`, which only works with `inline`, does not exist either.
- `responsive` (a phone is always below the breakpoint) and `prefixCls` are not supported; `progressDot` only accepts a boolean, use `iconRender` for custom rendering.
- Besides the PC `{ oriNode, info }`, the `iconRender` parameter keeps the `item`, `index`, `status` and `active` shortcuts; `info` has an extra `status` and no `components`. `oriNode` is the content inside the icon box, and `iconRender` is not called for ellipsis steps.
- `classes` / `styles` only accept objects, not the function form; there is no `itemWrapper`, the step element itself (`item`) is the container of icon and content.
- `size` additionally accepts `large` (looks the same as `middle`).
- `variant` is not read from `ConfigProvider`; it is `filled` when not set.
- Without `current` the component keeps the current step itself (uncontrolled), PC is controlled only; when steps are clickable the current step has no `role="button"` (unless it has an `onClick`).
- `update:current` is emitted before `change` (the other way round on PC).
