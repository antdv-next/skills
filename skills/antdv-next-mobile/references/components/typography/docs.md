---
title: Typography
description: Basic text formatting, with multi-line ellipsis, expand / collapse and one-tap copy.
---

## When To Use

- When you need to display titles, paragraphs or list content, such as articles / detail pages / agreement text.
- When you need to truncate long text and support "expand / collapse".
- When you need one-tap copying of text (order number, invitation code).
- When you need inline links inside running text (agreements, jumps to a detail page).

The API is aligned with `Typography` of Antdv Next: `Typography.Text`, `Typography.Title`, `Typography.Paragraph` and `Typography.Link` share props such as `type`, text decorations, `ellipsis` and `copyable`.

## Examples

| Demo | Path |
| --- | --- |
| Basic | demo/basic.md |
| Title component | demo/title.md |
| Text and decorations | demo/text.md |
| Ellipsis | demo/ellipsis.md |
| Expand and collapse | demo/expandable.md |
| Controlled expansion | demo/controlled.md |
| Copyable | demo/copyable.md |
| Link | demo/link.md |

## API

### Typography Props

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| component | Tag of the root element | `string` | `'article'` |
| rootClass | Class name of the root element | `string` | - |

### Common Props

`Typography.Text`, `Typography.Title`, `Typography.Paragraph` and `Typography.Link` all support:

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| type | Text type | `'secondary' \| 'success' \| 'warning' \| 'danger'` | - |
| disabled | Disabled text | `boolean` | `false` |
| mark | Marked style | `boolean` | `false` |
| code | Code style | `boolean` | `false` |
| keyboard | Keyboard style | `boolean` | `false` |
| underline | Underlined style | `boolean` | `false` |
| delete | Deleted line style | `boolean` | `false` |
| strong | Whether the text is bold | `boolean` | `false` |
| italic | Whether the text is italic | `boolean` | `false` |
| ellipsis | Display an ellipsis when the text overflows, the number of rows and expand / collapse can be configured | `boolean \| TypographyEllipsisConfig` | `false` |
| copyable | Whether the text is copyable, the copied text and the icon can be configured | `boolean \| TypographyCopyConfig` | `false` |
| rootClass | Class name of the root element | `string` | - |
| classes | Semantic class names, `action` is the expand / collapse / copy button | `TypographySemanticClassNames`: `{ root?: string, action?: string }` | - |
| styles | Semantic styles | `TypographySemanticStyles`: `{ root?: CSSProperties, action?: CSSProperties }` | - |

### Typography.Title Props

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| level | Level of importance, equivalent to `h1` ~ `h5` | `1 \| 2 \| 3 \| 4 \| 5` | `1` |

### Typography.Link Props

Renders an `<a>`; other native attributes (such as `download`) are passed through as attrs.

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| href | Link address, not rendered when `disabled` | `string` | - |
| target | Where to open the link | `string` | - |
| rel | Same as the native attribute; `noopener noreferrer` when `target="_blank"` and it is not set | `string` | - |
| ellipsis | Single-line ellipsis, boolean only | `boolean` | `false` |

### TypographyEllipsisConfig

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| rows | Maximum number of rows to display | `number` | `1` |
| expandable | Whether the text is expandable: `true` cannot be collapsed after expanding, `'collapsible'` can be expanded and collapsed repeatedly | `boolean \| 'collapsible'` | `false` |
| symbol | Customize the expand / collapse text | `RenderNodeFn<boolean>`: `VNodeChild \| ((expanded: boolean) => VNodeChild)` | Locale text "Expand" / "Collapse" |
| defaultExpanded | Whether the text is expanded by default | `boolean` | `false` |
| expanded | Whether the text is expanded (controlled) | `boolean` | - |
| onExpand | Called when expand or collapse is tapped, same as the `expand` event | `(event: MouseEvent, info: { expanded: boolean }) => void` | - |
| onEllipsis | Called when the truncated state changes, same as the `ellipsis` event | `(ellipsis: boolean) => void` | - |

### TypographyCopyConfig

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| text | The text copied to the clipboard, defaults to the rendered text; while a returned Promise is pending the button shows a loading state | `string \| (() => string \| Promise<string>)` | - |
| icon | Custom icon: `[copy icon, copied icon]` or a single node | `VueNode \| VueNode[]` | - |
| onCopy | Called after the clipboard write succeeded, same as the `copy` event | `(event?: MouseEvent) => void` | - |

### Events

| Event | Description | Type |
| --- | --- | --- |
| click | Triggered when the text is tapped (native event, passed to the root element) | `(event: MouseEvent) => void` |
| ellipsis | Triggered when the truncated state changes, `expandable` is not required | `(ellipsis: boolean) => void` |
| expand | Triggered when expand or collapse is clicked | `(expanded: boolean, event: MouseEvent) => void` |
| update:expanded | Triggered when the expanded state changes | `(expanded: boolean) => void` |
| copy | Triggered after the clipboard write succeeded, not when it failed or `text()` threw | `(event: MouseEvent) => void` |

### Slots

| Slot | Description | Params |
| --- | --- | --- |
| default | Text content | - |
| ellipsisSymbol | Customize the expand / collapse content, takes precedence over `ellipsis.symbol` | `{ expanded: boolean }` |
| copyIcon | Customize the copy icon, takes precedence over `copyable.icon` | `{ copied: boolean, loading: boolean }` |

## Design Token

Customize through `theme.components.Typography` of `ConfigProvider`, or by overriding the CSS variables directly.

| Token | Description | Default |
| --- | --- | --- |
| `--am-typography-color` | Text color | `var(--am-color-text)` |
| `--am-typography-font-size` | Text font size | `var(--am-font-size)` |
| `--am-typography-line-height` | Line height | `var(--am-line-height)` |
| `--am-typography-title-color` | Title color | `var(--am-color-text-heading)` |
| `--am-typography-title-font-weight` | Title font weight | `var(--am-font-weight-strong)` |
| `--am-typography-title-margin-top` | Top margin of the title (when it follows another typography element) | `1.2em` |
| `--am-typography-title-margin-bottom` | Bottom margin of the title | `0.5em` |
| `--am-typography-paragraph-margin-bottom` | Bottom margin of the paragraph | `1em` |
| `--am-typography-action-color` | Color of actions such as expand / copy | `var(--am-color-link)` |
| `--am-typography-link-color` | Color of `Typography.Link` | `var(--am-color-link)` |
| `--am-typography-action-gap` | Gap between the actions and the text | `4px` |
| `--am-typography-code-bg` | Background color of the code style | `var(--am-color-fill-secondary)` |
| `--am-typography-mark-bg` | Background color of the marked style | Mixed from `--am-color-warning` |

## Differences from PC

- Ellipsis is implemented with CSS `line-clamp`: with multi-line ellipsis the "Expand" button floats at the end of the last line. It does not truncate the text with JS, so any rich content can be truncated. For that reason `ellipsis` supports neither `suffix` nor `tooltip` (there is no hover on mobile).
- `Typography.Text` also supports `ellipsis.rows` and `ellipsis.expandable` (Paragraph / Title only on PC), and `Typography.Title` accepts `strong`.
- `ellipsis.onEllipsis` is also available as the `ellipsis` event (next to `expand` / `copy`, which exist on PC as well).
- Added slots `ellipsisSymbol` and `copyIcon`, which take precedence over `ellipsis.symbol` and `copyable.icon`.
- Editing is not supported (`editable`, its events and the `textarea` semantic part): edit through a form field or a popup on mobile.
- `shimmer` is not supported, nest a [ShimmerText](../shimmer-text/docs.md) inside the text instead.
- `actions.placement` is not supported: the action buttons always follow the text, so there is no `actions` semantic part either; `classes` / `styles` only take the object form with `root` and `action`, not the function form.
- `copyable` does not support `tooltips`, `tabIndex` or `format`; a successful copy is shown by the icon change, and a `Toast` can be shown in the `copy` event.
- With `disabled` the copy button is disabled as well (PC only changes the style) and `Typography.Link` no longer navigates.
- There is no per-component `direction` or `prefixCls`: the direction comes from `ConfigProvider` / `dir`; `title`, `id` and `data-*` are passed to the root element as attrs.
- Global `classes` / `styles` through the `typography` config of `ConfigProvider` are not supported, theme through `theme.components.Typography`.
