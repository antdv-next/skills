---
title: TabBar
description: Placed at the bottom of the page to switch between the top-level pages of an app.
---

## When To Use

- The app has 2 ~ 5 equally important top-level pages that users switch between at any time.
- To hint at unread counts or new content on the entries.

`TabBar` is a mobile-only component. To switch between content groups within a page, use [Tabs](../tabs/docs.md).

## Examples

| Demo | Path |
| --- | --- |
| Basic usage | demo/basic.md |
| Badge | demo/badge.md |
| Icon only / title only | demo/only.md |
| Custom rendering | demo/slot.md |
| Controlled page switching | demo/controlled.md |
| Fixed at the bottom | demo/fixed.md |
| Floating glass tab bar | demo/floating.md |

## API

### Props

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| items | Tab items | [TabBarItem](#tabbaritem)[] | `[]` |
| activeKey(v-model) | The `key` of the active item | `string \| number` | - |
| defaultActiveKey | The `key` of the item active by default | `string \| number` | The `key` of the first item |
| fixed | Whether to fix it at the bottom of the viewport | `boolean` | `false` |
| floating | Whether to detach the bar from the edges as a capsule with a sliding, draggable pill; liquid glass together with `glass` | `boolean` | `false` |
| glass | Turn glass on (`true`) or off (`false`) for this component only; follows [`theme.token.glass`](../../docs/customize-theme.md) when not set | `boolean` | - |
| placeholder | Whether to keep a placeholder of the same height in the document flow when fixed | `boolean` | `false` |
| safeArea | Whether to adapt to the bottom safe area | `boolean` | `true` |
| bordered | Whether to show the top hairline; never shown when `floating` | `boolean` | `true` |
| zIndex | The `z-index` when fixed | `number` | `100` |
| rootClass | Class name of the root element | `string` | - |
| classes | Semantic structure class names | `Record<'root' \| 'content' \| 'item' \| 'icon' \| 'title' \| 'badge' \| 'indicator', string>` | - |
| styles | Semantic structure styles | `Record<'root' \| 'content' \| 'item' \| 'icon' \| 'title' \| 'badge' \| 'indicator', CSSProperties>` | - |

### TabBarItem

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| key | Unique identifier | `string \| number` | - |
| title | Title | `VueNode` | - |
| icon | Icon; can be a function that receives the active state | `VueNode \| ((active: boolean) => VueNode)` | - |
| badge | Badge content; shows a red dot when `true` | `number \| string \| boolean` | - |
| disabled | Whether it is disabled | `boolean` | `false` |
| class | Class name of the tab item | `string` | - |
| style | Style of the tab item | `CSSProperties` | - |

### Events

| Event | Description | Type |
| --- | --- | --- |
| change | Triggered when the tab is switched | `(key: string \| number) => void` |
| update:activeKey | Triggered when the tab is switched, for `v-model:activeKey` | `(key: string \| number) => void` |

### Slots

| Slot | Description | Params |
| --- | --- | --- |
| icon | Custom icon, takes precedence over `item.icon` | `{ item: TabBarItem, index: number, active: boolean }` |
| title | Custom title, takes precedence over `item.title` | `{ item: TabBarItem, index: number, active: boolean }` |

## Design Token

Customize through `theme.components.TabBar` of `ConfigProvider`, or override the CSS variables directly.

| Token | Description | Default |
| --- | --- | --- |
| `--am-tab-bar-height` | Height of the tab bar (excluding the safe area) | `50px` |
| `--am-tab-bar-background` | Background color | `var(--am-color-bg-container)` |
| `--am-tab-bar-color` | Inactive color | `var(--am-color-text-secondary)` |
| `--am-tab-bar-active-color` | Active color, mixed with a little of the text color on glass | `var(--am-color-primary)` |
| `--am-tab-bar-icon-size` | Icon size | `24px` |
| `--am-tab-bar-font-size` | Title font size | `10px` |
| `--am-tab-bar-badge-color` | Badge background color | `var(--am-color-error)` |
| `--am-tab-bar-z-index` | The `z-index` when fixed | `100` |

The variables below only apply when `floating`; `--am-tab-bar-height` then defaults to `60px` `--am-tab-bar-color` to `var(--am-color-text)`, and `--am-tab-bar-active-color` to the primary color with 25% of the text base color mixed in, so that small labels stay readable on a translucent surface.

| Token | Description | Default |
| --- | --- | --- |
| `--am-tab-bar-floating-margin` | Distance between the capsule and the edges of the screen | `16px` |
| `--am-tab-bar-floating-padding` | Padding of the capsule | `4px` |
| `--am-tab-bar-floating-item-width` | Maximum width of an item; with few items the capsule shrinks and is centered | `96px` |
| `--am-tab-bar-floating-radius` | Border radius of the capsule | Half the height |
| `--am-tab-bar-floating-shadow` | Shadow of the capsule | `var(--am-box-shadow)` |
| `--am-tab-bar-indicator-bg` | Background color of the pill | `var(--am-color-fill-secondary)` |

## Floating Glass Tab Bar

- `floating` only sets the shape. The glass comes from the `glass` prop or the global [`theme.token.glass`](../../docs/customize-theme.md); with neither the capsule is opaque. For glass on the tab bar alone, write `<am-tab-bar floating glass />`: the rest of the page is left as it is.
- While dragging, the highlight is a preview (the active state of `icon` and the `active` slot param follow the finger) and `change` fires on release. Releasing on a disabled item goes back to the current tab.
- The pill assumes items of equal width: do not give a single item another width.
- With `fixed` and `placeholder`, the placeholder includes the gap below the capsule.
