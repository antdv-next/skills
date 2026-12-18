---
title: Card
description: A general purpose card container.
---

## When To Use

- Hold a group of related information: title, content and actions, such as order cards, product cards and feeds.
- When the whole card can be tapped to enter a detail page, turn on `clickable` to get press feedback.

## Examples

| Demo | Path |
| --- | --- |
| Basic usage | demo/basic.md |
| Borderless | demo/borderless.md |
| Cover and meta | demo/cover.md |
| Actions and footer | demo/actions.md |
| Clickable card | demo/clickable.md |
| Loading | demo/loading.md |
| Inner card | demo/inner.md |
| Semantic class names and component tokens | demo/style-class.md |

## API

### Card Props

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| title | Card title, the same-named slot takes precedence | `VueNode` | - |
| extra | Content on the right side of the header, the same-named slot takes precedence | `VueNode` | - |
| cover | Card cover, the same-named slot takes precedence | `VueNode` | - |
| actions | Action group at the bottom of the card, the same-named slot takes precedence | `VueNode[]` | - |
| footer | Free-form footer below the content (mobile only), the same-named slot takes precedence | `VueNode` | - |
| loading | Show a skeleton placeholder while loading | `boolean` | `false` |
| variant | Variant of the card | `'outlined' \| 'borderless'` | `'outlined'` |
| glass | Turn glass on (`true`) or off (`false`) for this component only; follows [`theme.token.glass`](../../docs/customize-theme.md) when not set | `boolean` | - |
| bordered | Deprecated, use `variant`. `false` is equivalent to `variant="borderless"` | `boolean` | - |
| size | Size of the card, follows `componentSize` of `ConfigProvider` when not set. `'default'` is a deprecated alias of `'middle'` | `'middle' \| 'small'` | `'middle'` |
| type | Card type, `inner` is used for cards nested in a card | `'inner'` | - |
| clickable | Whether the whole card has press feedback (mobile only) | `boolean` | `false` |
| rootClass | Class name of the root node | `string` | - |
| classes | Semantic structure class names | `Record<'root' \| 'header' \| 'title' \| 'extra' \| 'cover' \| 'body' \| 'footer' \| 'actions', string>` | - |
| styles | Semantic structure styles | `Record<'root' \| 'header' \| 'title' \| 'extra' \| 'cover' \| 'body' \| 'footer' \| 'actions', CSSProperties>` | - |

Native events such as `click` are passed through to the root node, so `@click` can be used directly.

### Card Slots

| Slot | Description |
| --- | --- |
| default | Card content |
| title | Card title |
| extra | Content on the right side of the header |
| cover | Card cover |
| actions | Action group, each root node in the slot is one action |
| footer | Footer |

### Card Methods

Available through `ref`, typed as `CardRef`.

| Name | Description | Type |
| --- | --- | --- |
| nativeElement | Root node of the card | `HTMLDivElement \| null` |

### Card.Meta Props

Use `<am-card-meta>` in templates.

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| avatar | Avatar / icon, the same-named slot takes precedence | `VueNode` | - |
| title | Title, the same-named slot takes precedence | `VueNode` | - |
| description | Description, the same-named slot takes precedence | `VueNode` | - |
| rootClass | Class name of the root node | `string` | - |
| classes | Semantic structure class names | `Record<'root' \| 'avatar' \| 'section' \| 'title' \| 'description', string>` | - |
| styles | Semantic structure styles | `Record<'root' \| 'avatar' \| 'section' \| 'title' \| 'description', CSSProperties>` | - |

### Card.Meta Slots

| Slot | Description |
| --- | --- |
| avatar | Avatar / icon |
| title | Title |
| description | Description |

### Card.Meta Methods

Available through `ref`, typed as `CardMetaRef`.

| Name | Description | Type |
| --- | --- | --- |
| nativeElement | Root node | `HTMLDivElement \| null` |

## Design Token

| Token | Description | Default |
| --- | --- | --- |
| `--am-card-bg` | Background color of the card | `var(--am-color-bg-container)` |
| `--am-card-border-color` | Color of the border and dividers | `var(--am-color-border-secondary)` |
| `--am-card-border-radius` | Border radius | `var(--am-border-radius-lg)` |
| `--am-card-padding` | Padding of the body and horizontal padding of the header | `var(--am-padding)` (`var(--am-padding-sm)` for `small`) |
| `--am-card-header-height` | Minimum height of the header | `48px` |
| `--am-card-header-font-size` | Font size of the title | `var(--am-font-size-lg)` |
| `--am-card-header-bg` | Background color of the header | `transparent` |
| `--am-card-actions-bg` | Background color of the action bar | `var(--am-color-bg-container)` |
| `--am-card-actions-height` | Minimum height of the action bar | `44px` |
| `--am-card-action-color` | Text color of the action buttons, `var(--am-color-text-secondary)` on glass | `var(--am-color-icon)` |

## Differences from PC

- Adds `clickable` (press scale + opacity feedback); `hoverable` (hover effect) on PC is not supported.
- Adds the `footer` prop / slot and the matching `footer` semantic structure.
- `Card.Meta` additionally supports `rootClass`.
- `size` uses `middle` (`medium` on PC); `default` is a deprecated alias.
- `classes` / `styles` only accept objects, the function form is not supported.
- Tab related features are not supported: the `tabList`, `activeTabKey`, `defaultActiveTabKey`, `tabBarExtraContent`, `tabProps` props, the `tabChange` event and the `tabContentRender` / `tabLabelRender` / `tabBarExtraContent` slots. Compose `Tabs` inside the card content instead.
- `Card.Grid` is not provided, use `Grid` for grid layouts.
- The deprecated `headStyle` / `bodyStyle` are not supported, use `styles.header` / `styles.body` instead; `prefixCls` is not supported.
- The `card` / `cardMeta` component config and the global `variant` of `ConfigProvider` are not read, `variant` only comes from the prop.
- The loading state uses the default title + paragraph placeholder of `Skeleton` (4 paragraph rows without a title on PC).
