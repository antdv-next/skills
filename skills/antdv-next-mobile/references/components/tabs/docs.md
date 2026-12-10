---
title: Tabs
description: A tab switching component, used to switch between content groups at the same level.
---

## When To Use

- When content needs to be shown in groups, one group at a time, to keep the interface tidy.
- When there are many tabs, the tab bar can scroll horizontally and the active tab is centered automatically.
- When groups need to be switched by swiping the content area left and right.

The API is aligned with the `Tabs` of Antdv Next (`items`, `activeKey`, `type`, `size`, `centered`, `destroyOnHidden`, etc.), with mobile capabilities such as swipe switching and a sticky tab bar added.

## Examples

| Demo | Path |
| --- | --- |
| Basic usage | demo/basic.md |
| Scrollable tab bar | demo/scrollable.md |
| Tab types | demo/type.md |
| Size and centered | demo/size.md |
| Icon, disabled and extra content | demo/icon.md |
| Indicator and scroll position | demo/indicator.md |
| Swipe to switch | demo/swipeable.md |
| Sticky | demo/sticky.md |
| Custom render | demo/slot.md |

## API

### Props

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| items | Tab configuration | [TabsItem](#tabsitem)[] | `[]` |
| activeKey(v-model) | The `key` of the currently active tab | `string \| number` | - |
| defaultActiveKey | The `key` of the tab active by default | `string \| number` | The `key` of the first tab that is not disabled |
| type | The tab type, `capsule` is a capsule style added for mobile | `'line' \| 'card' \| 'capsule'` | `'line'` |
| size | The size | `'small' \| 'middle' \| 'large'` | `'middle'` |
| centered | Center the tabs | `boolean` | `false` |
| stretch | Tabs share the tab bar width equally | `boolean` | `true` when there are no more than 4 tabs and `centered` is not set |
| tabPlacement | The position of the tab bar | `'top' \| 'bottom'` | `'top'` |
| animated | Whether to switch with animation, `true` enables it for both the ink bar and the content | `boolean \| { inkBar?: boolean, tabPane?: boolean }` | `{ inkBar: true, tabPane: false }` |
| indicator | Customize the width and alignment of the ink bar. A number `size` is a length on your design, a function receives the width of the active tab (px) | `{ size?: number \| ((origin: number) => number), align?: 'start' \| 'center' \| 'end' }` | - |
| scrollPosition | Where the active tab is scrolled to when the tab bar overflows, a number is a ratio from `0` (start) to `1` (end); `auto` only scrolls when the active tab is not fully visible | `'auto' \| 'start' \| 'center' \| 'end' \| number` | `'center'` |
| tabBarExtraContent | Extra content in the tab bar, a plain node is placed on the right; the `leftExtra` / `rightExtra` slots take precedence | `VueNode \| { left?: VueNode, right?: VueNode }` | - |
| swipeable | Whether tabs can be switched by swiping the content area left and right | `boolean` | `false` |
| sticky | Whether the tab bar is sticky | `boolean` | `false` |
| offsetTop | The distance from the top of the scroll container when sticky | `number \| string` | `0` |
| destroyOnHidden | Whether to destroy the tab content when it is hidden | `boolean` | `false` |
| rootClass | Class name of the root node | `string` | - |
| classes | Semantic structure class names | `Record<'root' \| 'header' \| 'item' \| 'indicator' \| 'body' \| 'content', string>` | - |
| styles | Semantic structure styles | `Record<'root' \| 'header' \| 'item' \| 'indicator' \| 'body' \| 'content', CSSProperties>` | - |
| ~~tabPosition~~ | Use `tabPlacement` instead | `'top' \| 'bottom'` | - |

### TabsItem

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| key | Unique identifier | `string \| number` | - |
| label | Tab title | `VueNode` | - |
| content | Tab content | `VueNode` | - |
| children | Alias of `content` | `VueNode` | - |
| icon | Tab icon | `VueNode` | - |
| disabled | Whether it is disabled | `boolean` | `false` |
| forceRender | Render the content even if it has never been active | `boolean` | `false` |
| destroyOnHidden | Whether to destroy the content when it is hidden, takes precedence over the same-named prop of `Tabs` | `boolean` | - |
| class | Class name of the tab content (pane) | `string` | - |
| style | Style of the tab content (pane) | `CSSProperties` | - |

Tab content is lazily rendered by default: it is rendered when first activated and stays mounted afterwards.

`class` / `style` target the tab content, the same as Antdv Next (up to `0.2.0` they were applied to the tab); use the `labelRender` slot to customize a single tab.

When the active tab is removed from `items`: uncontrolled tabs silently activate the first tab that is not disabled (no events, same as PC); with `v-model:activeKey` the nearest tab at the same position that is not disabled is requested through `update:activeKey` only (`change` is not triggered, it is reserved for switches made by the user).

### Events

| Event | Description | Type |
| --- | --- | --- |
| change | Triggered when the tab is switched | `(activeKey: string \| number) => void` |
| tabClick | Triggered when a tab is clicked (including disabled and already active tabs) | `(key: string \| number, event: MouseEvent \| KeyboardEvent) => void` |
| update:activeKey | Triggered when the tab is switched, for `v-model:activeKey` | `(activeKey: string \| number) => void` |

### Slots

| Slot | Description | Params |
| --- | --- | --- |
| labelRender | Custom tab title, takes precedence over `item.label` | `{ item: TabsItem, index: number }` |
| contentRender | Custom tab content, takes precedence over `item.content` | `{ item: TabsItem, index: number }` |
| default | Fallback content for tabs without `content` | `{ item: TabsItem, index: number }` |
| leftExtra | Extra content on the left of the tab bar, takes precedence over `tabBarExtraContent.left` | - |
| rightExtra | Extra content on the right of the tab bar, takes precedence over `tabBarExtraContent` | - |

### Methods

| Name | Description | Type |
| --- | --- | --- |
| nativeElement | The root element | `HTMLElement` |

## Design Token

Customize through `theme.components.Tabs` of `ConfigProvider` or by overriding the CSS variables directly.

| Token | Description | Default |
| --- | --- | --- |
| `--am-tabs-height` | Tab bar height | `44px` |
| `--am-tabs-background` | Tab bar background color | `var(--am-color-bg-container)` |
| `--am-tabs-color` | Tab text color | `var(--am-color-text)` |
| `--am-tabs-active-color` | Active tab text color | `var(--am-color-primary)` |
| `--am-tabs-font-size` | Tab font size | `var(--am-font-size-lg)` |
| `--am-tabs-tab-padding-inline` | Horizontal padding of a tab | `var(--am-padding-sm)` |
| `--am-tabs-ink-bar-width` | Ink bar width | `24px` |
| `--am-tabs-ink-bar-height` | Ink bar height | `2px` |
| `--am-tabs-ink-bar-color` | Ink bar color | `var(--am-color-primary)` |
| `--am-tabs-ink-bar-radius` | Ink bar border radius | `2px` |
| `--am-tabs-card-background` | Tab bar background color of the card type | `var(--am-color-fill-tertiary)` |
| `--am-tabs-capsule-height` | Capsule tab height | `30px` |
| `--am-tabs-capsule-background` | Capsule tab background color | `var(--am-color-fill-tertiary)` |
| `--am-tabs-z-index` | The z-index when sticky | `99` |

## Differences from PC

- Adds `type="capsule"`, `swipeable`, `sticky` / `offsetTop` and `stretch`, and `children` as an alias of `content` in `TabsItem`.
- An overflowing tab bar scrolls natively instead of using a "more" dropdown menu: `more`, `moreIcon`, `popupClassName`, `getPopupContainer`, `classes.popup` and the `tabScroll` event are not supported.
- `scrollPosition` defaults to `center` (`auto` on PC), the active tab is always scrolled to the middle of the tab bar.
- Without `indicator.size` the ink bar width comes from `--am-tabs-ink-bar-width` (the tab width on PC); a number `indicator.size` is a length on your design and scales with `--am-unit`.
- `type="editable-card"` and the related `addIcon`, `removeIcon`, `hideAdd`, the `edit` event, `TabsItem.closable` / `closeIcon` and `classes.remove` are not supported.
- `tabPlacement` only supports `top` and `bottom`, left / right layouts are not provided on mobile.
- `renderTabBar`, `tabBarGutter` (use `--am-tabs-tab-padding-inline`), `tabBarStyle` (use `styles.header`) and the deprecated `indicatorSize` and `destroyInactiveTabPane` are not supported.
- Extra content follows the "slot wins" rule of this library: the `leftExtra` / `rightExtra` slots take precedence over `tabBarExtraContent` (the prop wins on PC).
- The declarative `TabPane` child component is not supported, use `items` instead; the `default` slot becomes the fallback content for tabs without `content`.
- Without `defaultActiveKey` the first tab that is not disabled is active (the first tab on PC); re-selecting after the active tab was removed skips disabled tabs and never triggers `change` (controlled tabs only emit `update:activeKey`).
- `key` supports `number` and `label` is optional (the `labelRender` slot can provide it); the type of `TabsItem` does not accept arbitrary extra fields.
- When `animated` is `true` the content area slides when switching (it fades on PC).
- `classes` / `styles` only support the object form; `size` is `'small' \| 'middle' \| 'large'`; the direction comes from `direction` of `ConfigProvider`, there are no `direction`, `prefixCls` and `locale` props.
