---
title: Tag
description: Small tags for marking and categorizing.
---

## When To Use

- To mark the attributes and dimensions of things.
- To categorize.
- When tappable filter tags are needed, use `CheckableTag`.

## Examples

| Demo | Path |
| --- | --- |
| Basic usage | demo/basic.md |
| Colorful tags | demo/colorful.md |
| Status tags | demo/status.md |
| Variants | demo/variant.md |
| Size and rounded corners | demo/size.md |
| Icon | demo/icon.md |
| Closable | demo/closable.md |
| Checkable tags | demo/checkable.md |

## API

### Tag Props

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| color | Color of the tag, supports preset color names, status color names and any CSS color | `string` | - |
| variant | Variant of the tag | `'filled' \| 'solid' \| 'outlined'` | `'filled'` |
| bordered | Whether it has a border; `false` removes the border of every variant. Legacy prop, prefer `variant` | `boolean` | `true` |
| closable | Whether to show the close button. The object form configures the close icon, and its `aria-*` / `data-*` keys are forwarded to the close button (`ariaLabel` is deprecated, use `'aria-label'`) | `boolean \| ({ closeIcon?: VueNode } & AriaAttributes)` | `false` |
| closeIcon | Custom close icon; when `closable` is not set, setting it shows the close button. The same-named slot takes precedence | `VueNode` | - |
| icon | Set the icon; the same-named slot takes precedence | `VueNode` | - |
| href | Renders as `<a>` when set | `string` | - |
| target | Same as the `target` of `<a>`, takes effect when `href` is present | `string` | - |
| disabled | Whether it is disabled; a disabled tag does not respond to tap or close | `boolean` | `false` |
| size | Size of the tag (mobile only) | `'small' \| 'middle' \| 'large'` | `'middle'` |
| round | Whether it is fully rounded (mobile only) | `boolean` | `false` |
| rootClass | Class name of the root element | `string` | - |
| classes | Semantic structure class names | `Record<'root' \| 'icon' \| 'content' \| 'close', string>` | - |
| styles | Semantic structure styles | `Record<'root' \| 'icon' \| 'content' \| 'close', CSSProperties>` | - |

- Preset color names: `pink` `red` `yellow` `orange` `cyan` `green` `blue` `purple` `geekblue` `magenta` `volcano` `gold` `lime`.
- Status color names: `success` `processing` `error` `warning` `default`.

### Tag Events

| Event | Description | Type |
| --- | --- | --- |
| close | Triggered when the close button is tapped (or activated with Enter / Space while focused); call `event.preventDefault()` to stop the tag from hiding itself and let external data control it. Closing a tag with `href` never follows the link | `(event: MouseEvent) => void` |

The native `click` event is passed through to the root element, so `@click` can be used directly.

### Tag Slots

| Slot | Description |
| --- | --- |
| default | Tag content |
| icon | Custom icon, takes precedence over the `icon` prop |
| closeIcon | Custom close icon, takes precedence over the `closeIcon` prop |

### CheckableTag Props

Use `<am-checkable-tag>` in templates; also available as `Tag.CheckableTag`.

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| checked (v-model) | Whether it is checked | `boolean` | - |
| defaultChecked | Initial checked state in uncontrolled mode | `boolean` | `false` |
| icon | Set the icon; the same-named slot takes precedence | `VueNode` | - |
| disabled | Whether it is disabled | `boolean` | `false` |
| size | Size of the tag (mobile only) | `'small' \| 'middle' \| 'large'` | `'middle'` |
| round | Whether it is fully rounded (mobile only) | `boolean` | `false` |
| rootClass | Class name of the root element | `string` | - |

### CheckableTag Events

| Event | Description | Type |
| --- | --- | --- |
| update:checked | Triggered when the checked state changes | `(checked: boolean) => void` |
| change | Triggered when the checked state changes | `(checked: boolean) => void` |
| click | Triggered when the tag is tapped; not triggered when disabled | `(event: MouseEvent) => void` |
| keydown | Triggered on key down, before the built-in toggle; call `event.preventDefault()` to veto the toggle | `(event: KeyboardEvent) => void` |

### CheckableTag Slots

| Slot | Description |
| --- | --- |
| default | Tag content |
| icon | Custom icon, takes precedence over the `icon` prop |

## Design Token

| Token | Description | Default |
| --- | --- | --- |
| `--am-tag-height` | Height of the tag | `22px` (`small` 18px / `large` 28px, checkable tag 28px) |
| `--am-tag-font-size` | Font size | `var(--am-font-size-sm)` |
| `--am-tag-padding-inline` | Horizontal padding | `var(--am-padding-xs)` |
| `--am-tag-border-radius` | Border radius | `var(--am-border-radius-sm)` |
| `--am-tag-icon-gap` | Gap between the icon and the text | `4px` |
| `--am-tag-c` | Main color of the tag; the text, background and border colors are all derived from it | `var(--am-color-text)` |
| `--am-tag-bg` | Background color of the `filled` variant | `var(--am-color-fill-secondary)` |
| `--am-tag-border-color` | Border color of the `outlined` variant | `var(--am-color-border)` |

## Differences from PC

- Adds `size` and `round`, for the large filter tags and pill tags common on mobile.
- Custom colors (e.g. `#f50`) follow `variant` as well: the light background and border are derived from the main color with `color-mix()` and adapt to dark mode automatically.
- `bordered={false}` removes the border of every variant; on PC it only switches the default variant to `filled` when `variant` is not set. Prefer `variant`.
- `*-inverse` colors are not supported, use `variant="solid"`.
- `classes` / `styles` accept objects only, not functions; `prefixCls` is not supported.
- The ConfigProvider `tag` config (global `variant`, `closable`, `closeIcon` ...) is not supported; only `componentSize` and `componentDisabled` are followed.
- A closed tag is unmounted, whereas PC keeps the node and adds a hidden class.
- `CheckableTag` supports uncontrolled usage (`defaultChecked`), whereas it is a fully controlled component on PC; its default height is 28px to guarantee the tap area; Enter toggles it in addition to Space.
- `CheckableTagGroup` is not provided; use `Selector` for multiple selection (its `value` is always an array).
- No hover state or click wave; press feedback uses `:active`.
