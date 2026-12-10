---
title: Alert
description: Display warning messages that require attention.
---

## When To Use

- When you need to show alert messages to users.
- When you need a persistent static container which is not a floating layer: it stays visible, never disappears by itself, and can be closed by the user.

The API is aligned with `Alert` of Antdv Next: `title` (compatible with the deprecated `message`), `description`, `showIcon`, `closable`, `action`, `banner`, `variant`. Use [NoticeBar](../notice-bar/docs.md) when you need a single-line scrolling notice.

## Examples

| Demo | Path |
| --- | --- |
| Four styles | demo/basic.md |
| Description | demo/description.md |
| Icon | demo/icon.md |
| Closable | demo/closable.md |
| Action | demo/action.md |
| Borderless | demo/variant.md |
| Banner | demo/banner.md |

## API

### Props

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| type | Type of the alert style | `'success' \| 'info' \| 'warning' \| 'error'` | `'info'` (`'warning'` in `banner` mode) |
| variant | Variant: `outlined` has a light background with a border of the same color, `filled` hides the border | `'filled' \| 'outlined'` | `'outlined'` |
| title | Content of the alert, the same-named slot takes precedence | `VueNode` | - |
| description | Additional content of the alert, the same-named slot takes precedence | `VueNode` | - |
| showIcon | Whether to show the icon | `boolean` | `false` (`true` in `banner` mode) |
| icon | Custom icon, effective when `showIcon` is `true` | `VueNode` | - |
| closable | Whether to show the close button. A config object is also accepted: its `closeIcon` wins over the `closeIcon` prop, `aria-*` / `data-*` are forwarded to the close button, the `onClose` / `afterClose` callbacks replace the same-named events once set | `boolean \| ({ closeIcon?: VueNode, disabled?: boolean, onClose?: (event?: MouseEvent) => void, afterClose?: () => void } & AriaAttributes)` | `false` |
| closeIcon | Custom close icon, the close button is shown automatically once it is set; the same-named slot takes precedence | `VueNode` | - |
| action | Custom action | `VueNode` | - |
| banner | Whether to show as a top banner: no border, no border radius | `boolean` | `false` |
| role | The `role` of the root node | `string` | `'alert'` |
| message | Deprecated, please use `title` | `VueNode` | - |
| rootClass | Class name of the root node | `string` | - |
| classes | Semantic structure class names | `Record<'root' \| 'icon' \| 'section' \| 'title' \| 'description' \| 'actions' \| 'close', string>` | - |
| styles | Semantic structure styles | `Record<'root' \| 'icon' \| 'section' \| 'title' \| 'description' \| 'actions' \| 'close', CSSProperties>` | - |

### Events

| Event | Description | Type |
| --- | --- | --- |
| close | Triggered when the close button is clicked (not emitted when `closable.onClose` is set) | `(event: MouseEvent) => void` |
| afterClose | Triggered when the close animation ends (not emitted when `closable.afterClose` is set) | `() => void` |

### Slots

| Slot | Description |
| --- | --- |
| default | Content of the alert, same as `title` |
| title | Content of the alert |
| message | Deprecated, please use `title` |
| description | Additional content |
| icon | Custom icon |
| action | Custom action |
| closeIcon | Custom close icon |

### Methods

Available through `ref`.

| Name | Description | Type |
| --- | --- | --- |
| nativeElement | The root DOM node, `undefined` once closed | `HTMLElement \| undefined` |

## Design Token

Customize through `theme.components.Alert` of `ConfigProvider`, or override the CSS variables directly.

| Token | Description | Default |
| --- | --- | --- |
| `--am-alert-padding-block` | Vertical padding | `var(--am-padding-xs)` |
| `--am-alert-padding-inline` | Horizontal padding | `var(--am-padding-sm)` |
| `--am-alert-with-description-padding` | Padding when there is a description | `var(--am-padding-sm) var(--am-padding)` |
| `--am-alert-border-radius` | Border radius | `var(--am-border-radius)` |
| `--am-alert-font-size` | Font size | `var(--am-font-size)` |
| `--am-alert-icon-size` | Icon size | `16px` |
| `--am-alert-with-description-icon-size` | Icon size when there is a description | `22px` |
| `--am-alert-title-color` | Title color | `var(--am-color-text-heading)` |
| `--am-alert-description-color` | Description color | `var(--am-color-text)` |
| `--am-alert-color` | Main color of the icon (varies with `type`) | `var(--am-color-info)` |
| `--am-alert-bg` | Background color (varies with `type`) | `var(--am-color-info-bg)` |
| `--am-alert-border-color` | Border color (varies with `type`) | `var(--am-color-info-border)` |

## Differences from PC

- The default slot can be used directly as the title content (`<am-alert>content</am-alert>`).
- The close button has an enlarged touch area, and press feedback uses `:active`.
- The `click` / `mouseenter` / `mouseleave` events and the `id` prop are not declared: they land on the root node as native listeners / attrs, so usage is the same.
- `afterClose` is an event (`@after-close`) instead of a prop; `closable.onClose` / `closable.afterClose` behave as on PC (once set, the matching event is no longer emitted).
- The `closeIcon` slot wins over `closable.closeIcon` (on PC the config object wins over the slot); the order between props is the same as PC.
- `classes` / `styles` accept objects only, not the function form.
- `prefixCls` is not supported and there is no ConfigProvider `alert` config (`successIcon` / `infoIcon` / `warningIcon` / `errorIcon` ...); use the `icon` / `closeIcon` props and CSS variables.
- Use the mobile-only `NoticeBar` for carousel / scrolling notices.
