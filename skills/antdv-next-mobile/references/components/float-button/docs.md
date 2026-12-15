---
title: FloatButton
description: A button that floats above the page.
---

## When To Use

- For global functionality on the site: customer service, feedback, shopping cart entry, etc.
- Buttons that stay visible wherever you browse.
- Use `BackTop` to provide a shortcut back to the top when the page is long.

The API is aligned with `FloatButton` of Antdv Next, with dragging and magnetic edge snapping added, which are common on mobile.

## Examples

| Demo | Path |
| --- | --- |
| Basic usage | demo/basic.md |
| Type, shape and text | demo/type.md |
| Badge | demo/badge.md |
| Float button group | demo/group.md |
| Menu mode | demo/menu.md |
| Dragging and magnetic snapping | demo/draggable.md |
| Back to top | demo/back-top.md |
| Glass | demo/glass.md |

> The float button uses `position: fixed` by default and is fixed at the bottom right corner of the screen. To keep the button inside the demo area, the examples above all place it in a relatively positioned container through `:style="{ position: 'absolute' }"`.

## API

### FloatButton Props

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| icon | Custom icon, the same-named slot takes precedence | `VueNode` | `<FileTextOutlined />` |
| content | Text below the icon, the default slot takes precedence | `VueNode` | - |
| ~~description~~ | Please use `content` instead | `VueNode` | - |
| type | Button type | `'default' \| 'primary'` | `'default'` |
| shape | Button shape | `'circle' \| 'square'` | `'circle'` |
| href | The URL to navigate to on click. When specified, the button is rendered as `<a>` | `string` | - |
| target | Same as the `target` attribute of `<a>`, works when `href` is specified | `string` | - |
| htmlType | The `type` of the native `button` | `'button' \| 'submit' \| 'reset'` | `'button'` |
| badge | Float button with a badge | `{ count?: number \| string, dot?: boolean, overflowCount?: number, showZero?: boolean, color?: string }` | - |
| ariaLabel | Accessibility label | `string` | - |
| disabled | Whether the button is disabled, follows the form / `componentDisabled` of `ConfigProvider` by default. A disabled button cannot be tapped or dragged and its `href` is dropped | `boolean` | - |
| glass | Turn glass on (`true`) or off (`false`) for this component only; follows the `glass` of its group or [`theme.token.glass`](../../docs/customize-theme.md) when not set | `boolean` | - |
| draggable | Whether the button is draggable | `boolean` | `false` |
| axis | The direction in which the button can be dragged | `'x' \| 'y' \| 'xy'` | `'xy'` |
| magnetic | Snap to the nearest edge in this direction after release | `'x' \| 'y'` | - |
| offset | Position of the top left corner of the button (px). Relative to the viewport, or to the positioned parent when absolutely positioned. Supports `v-model:offset` | `{ x: number, y: number }` | - |
| gap | Minimum distance to the edges while dragging (px) | `number` | `16` |
| rootClass | Class name of the root element | `string` | - |
| classes | Semantic class names | `Record<'root' \| 'icon' \| 'content' \| 'badge', string>` | - |
| styles | Semantic styles | `Record<'root' \| 'icon' \| 'content' \| 'badge', CSSProperties>` | - |

### FloatButton Events

| Event | Description | Type |
| --- | --- | --- |
| click | Triggered when the button is clicked, not triggered at the end of a drag | `(event: MouseEvent) => void` |
| update:offset | The position changed after dragging ends | `(offset: { x: number, y: number }) => void` |
| offsetChange | Triggered after dragging ends (including magnetic snapping) | `(offset: { x: number, y: number }) => void` |

### FloatButton Slots

| Slot | Description |
| --- | --- |
| default | Text below the icon, takes precedence over the `content` prop |
| icon | Custom icon, takes precedence over the `icon` prop |

### FloatButton Methods

The instances of `FloatButton`, `FloatButton.Group` and `FloatButton.BackTop` expose the same member, typed as `FloatButtonRef`, `FloatButtonGroupRef` and `BackTopRef`.

| Name | Description | Type |
| --- | --- | --- |
| nativeElement | The root element: the button element for `FloatButton` / `BackTop`, the container for `Group` | `HTMLButtonElement \| HTMLAnchorElement \| HTMLDivElement \| null` |

### FloatButton.Group Props

Used through `<am-float-button-group>`.

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| shape | Shape of all buttons in the group | `'circle' \| 'square'` | `'circle'` |
| trigger | Trigger mode, enables menu mode when set | `'click'` | - |
| open | Whether the menu is open, use together with `trigger`, supports `v-model:open`. A tap outside the group closes the menu | `boolean` | - |
| defaultOpen | Whether the menu is open by default | `boolean` | `false` |
| placement | The position where the menu pops up | `'top' \| 'left' \| 'right' \| 'bottom'` | `'top'` |
| icon | Icon of the trigger button, the same-named slot takes precedence | `VueNode` | `<FileTextOutlined />` |
| closeIcon | Icon of the trigger button when open, the same-named slot takes precedence | `VueNode` | `<CloseOutlined />` |
| content | Text of the trigger button | `VueNode` | - |
| type | Type of the trigger button | `'default' \| 'primary'` | `'default'` |
| badge | Badge of the trigger button | `FloatButtonBadgeProps` | - |
| ariaLabel | Accessibility label of the trigger button; applied to the root when there is no trigger (`trigger` unset) | `string` | - |
| disabled | Whether the trigger button is disabled (neither the trigger nor an outside tap toggles the menu, the buttons in the group are not affected), follows the form / `componentDisabled` of `ConfigProvider` by default | `boolean` | - |
| glass | Turn glass on (`true`) or off (`false`) for the group and every button in it (the trigger included); a button can override it with its own `glass`. A square group without trigger becomes one glass card that follows the group, where a button can only stay opaque with `glass: false`. Follows [`theme.token.glass`](../../docs/customize-theme.md) when not set | `boolean` | - |
| rootClass | Class name of the root element | `string` | - |
| classes | Semantic class names. `item*` applies to every button in the group, `trigger*` to the trigger button | `Record<'root' \| 'list' \| 'item' \| 'itemIcon' \| 'itemContent' \| 'trigger' \| 'triggerIcon' \| 'triggerContent', string>` | - |
| styles | Semantic styles, same keys as `classes` | `Record<'root' \| 'list' \| 'item' \| 'itemIcon' \| 'itemContent' \| 'trigger' \| 'triggerIcon' \| 'triggerContent', CSSProperties>` | - |

### FloatButton.Group Events

| Event | Description | Type |
| --- | --- | --- |
| update:open | The open state changed | `(open: boolean) => void` |
| openChange | Callback when the menu opens or closes | `(open: boolean) => void` |
| click | Callback when the trigger button is clicked (menu mode only) | `(event: MouseEvent) => void` |

### FloatButton.Group Slots

| Slot | Description |
| --- | --- |
| default | Float buttons in the group |
| icon | Icon of the trigger button |
| closeIcon | Icon of the trigger button when open |

### FloatButton.BackTop Props

Used through `<am-back-top>`.

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| visibilityHeight | The button appears only after the scroll height reaches this value | `number` | `400` |
| target | The element whose scroll event is listened to, returning `document` is the same as `window` | `() => HTMLElement \| Window \| Document` | `() => window` |
| duration | Time to return to the top (ms); has no effect when "Reduce Motion" is enabled | `number` | `450` |
| showProgress | Whether to show the scroll progress as a ring around the button | `boolean` | `false` |
| icon | Custom icon, the same-named slot takes precedence | `VueNode` | `<VerticalAlignTopOutlined />` |
| content | Text below the icon, the default slot takes precedence | `VueNode` | - |
| type | Button type | `'default' \| 'primary'` | `'default'` |
| shape | Button shape | `'circle' \| 'square'` | `'circle'` |
| htmlType | The `type` of the native `button` | `'button' \| 'submit' \| 'reset'` | `'button'` |
| badge | Badge | `FloatButtonBadgeProps` | - |
| ariaLabel | Accessibility label | `string` | - |
| disabled | Whether the button is disabled, same as FloatButton | `boolean` | - |
| glass | Glass, same as FloatButton | `boolean` | - |
| rootClass | Class name of the root element | `string` | - |
| classes | Semantic class names | Same as FloatButton | - |
| styles | Semantic styles | Same as FloatButton | - |

### FloatButton.BackTop Events

| Event | Description | Type |
| --- | --- | --- |
| click | Callback when the button is clicked | `(event: MouseEvent) => void` |

### FloatButton.BackTop Slots

| Slot | Description |
| --- | --- |
| default | Text below the icon, takes precedence over the `content` prop |
| icon | Custom icon, takes precedence over the `icon` prop |

## Design Token

Customize through `theme.components.FloatButton` of `ConfigProvider`, or by overriding the CSS variables directly. The variables are declared on the root element of a standalone float button or of a button group; buttons inside a group inherit the variables of the group.

| Token | Description | Default |
| --- | --- | --- |
| `--am-float-button-size` | Button size | `48px` |
| `--am-float-button-inset-inline-end` | Distance from the right side of the screen (left side in RTL), the safe area is added automatically | `24px` |
| `--am-float-button-inset-block-end` | Distance from the bottom of the screen, the bottom safe area is added automatically | `48px` |
| `--am-float-button-z-index` | z-index | `99` |
| `--am-float-button-bg` | Background color of the default type | `var(--am-color-bg-elevated)` |
| `--am-float-button-color` | Text color of the default type | `var(--am-color-text)` |
| `--am-float-button-primary-bg` | Background color of the primary type | `var(--am-color-primary)` |
| `--am-float-button-primary-color` | Text color of the primary type | `var(--am-color-text-light-solid)` |
| `--am-float-button-icon-size` | Icon size | `20px` |
| `--am-float-button-content-font-size` | Font size of the text | `10px` |
| `--am-float-button-border-radius` | Border radius of square buttons | `var(--am-border-radius)` |
| `--am-float-button-shadow` | Shadow | `var(--am-box-shadow)` |
| `--am-float-button-group-gap` | Gap between buttons in a group | `var(--am-margin-sm)` |
| `--am-float-button-progress-width` | Width of the `BackTop` progress ring | `2px` |
| `--am-float-button-progress-color` | Color of the progress ring (`--am-float-button-primary-color` for the primary type) | `var(--am-color-primary)` |
| `--am-float-button-progress-rail-color` | Color of the progress ring rail | `var(--am-color-border-secondary)` |

## Differences from PC

- Dragging is added: `draggable`, `axis`, `magnetic`, `offset` (`v-model:offset`), `gap`, and the `offsetChange` event. To drag arbitrary content, use [Draggable](../draggable/docs.md).
- The position is controlled by the `--am-float-button-inset-inline-end` / `--am-float-button-inset-block-end` variables and avoids the safe area automatically.
- There is no hover on mobile: `tooltip` (prop and slot) is not supported, `trigger` of `FloatButton.Group` only supports `'click'`, and the `mouseenter` / `mouseleave` events are not declared. Native events such as `focus` / `blur` can be bound on the component directly (they fall through to the root element).
- `badge` is built on the lightweight built-in badge and only supports `count` (`number \| string`), `dot`, `overflowCount`, `showZero` and `color`; style it through the mobile-only semantic key `badge` (`classes.badge` / `styles.badge`).
- `classes` / `styles` only support the object form, not the function form.
- `FloatButton.Group` only declares the props that concern its trigger button; it does not inherit `href`, `target`, `htmlType` or `description`.
- The list of a closed menu and a hidden `BackTop` stay in the DOM (`v-show`), PC unmounts them.
- The tag of `BackTop` is `<am-back-top>` (`<a-float-back-top>` on PC), and it is also accessible through `FloatButton.BackTop`; `target` defaults to `window`. It only declares the common FloatButton props, the others (such as `href`) work through attribute fallthrough.
- Adds `glass`: glass surfaces, see [Customize Theme · Glass](../../docs/customize-theme.md); set on `FloatButton.Group` it reaches every button inside.
- Global configuration of `backTopIcon`, `closeIcon`, `classes` and `styles` through `floatButton` / `floatButtonGroup` of `ConfigProvider` is not supported.
