---
title: Avatar
description: Used to represent users or things, supporting the display of images, icons, or characters.
---

## When To Use

- To represent users or groups in profile pages, comments and conversation lists.
- Falls back to an icon or characters automatically when the image fails to load, so no broken image is shown.

## Examples

| Demo | Path |
| --- | --- |
| Basic usage | demo/basic.md |
| Three types | demo/type.md |
| Size | demo/size.md |
| Fallback on load error | demo/fallback.md |
| Autoset font size | demo/gap.md |
| With badge | demo/badge.md |
| Avatar group | demo/group.md |
| Popover of folded avatars | demo/group-popover.md |
| In a list | demo/list.md |

## API

### Avatar Props

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| src | The address of the image, or a custom image node. The same-named slot takes precedence | `VueNode` | - |
| srcSet | The `srcset` of the image, for different screen densities | `string` | - |
| alt | The alternative text shown when the image cannot be displayed | `string` | - |
| icon | Icon avatar. The same-named slot takes precedence | `VueNode` | - |
| shape | The shape of the avatar | `'circle' \| 'square'` | `'circle'` |
| size | The size of the avatar. Numbers are in px | `'small' \| 'middle' \| 'large' \| number` | `'middle'` |
| gap | The minimum distance (px) between the characters and the left / right edges; the characters shrink automatically when they exceed it | `number` | `4` |
| fit | The `object-fit` of the image (mobile only) | `'cover' \| 'contain' \| 'fill' \| 'none' \| 'scale-down'` | `'cover'` |
| draggable | Whether the image is draggable | `boolean \| 'true' \| 'false'` | - |
| crossOrigin | The CORS setting of the image | `'' \| 'anonymous' \| 'use-credentials'` | - |
| rootClass | Class name of the root element | `string` | - |
| classes | Semantic structure class names | `Record<'root', string>` | - |
| styles | Semantic structure styles | `Record<'root', CSSProperties>` | - |

Display priority: a usable image `src` > `icon` > the characters in the default slot.

### Avatar Events

| Event | Description | Type |
| --- | --- | --- |
| error | Triggered when the image fails to load; the avatar then falls back to `icon` or characters | `(event: Event) => void` |

Native events such as `click` are passed through to the root element, so `@click` can be used directly.

### Avatar Methods

| Name | Description | Type |
| --- | --- | --- |
| nativeElement | Root element of the avatar | `HTMLSpanElement` |

### Avatar Slots

| Slot | Description |
| --- | --- |
| default | The content of a character avatar |
| icon | Custom icon, takes precedence over the `icon` prop |
| src | Custom image node, takes precedence over the `src` prop |

### AvatarGroup Props

Also available as `Avatar.Group`; use `<am-avatar-group>` in templates.

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| max | The maximum number of avatars to show (`0` folds nothing), the style of the folded avatar, and the props of the popover that shows the folded avatars when `+N` is tapped | `{ count?: number, style?: CSSProperties, popover?: PopoverProps }` | - |
| size | The size of all avatars in the group. The `size` of a single avatar takes precedence | `'small' \| 'middle' \| 'large' \| number` | - |
| shape | The shape of all avatars in the group. The `shape` of a single avatar takes precedence | `'circle' \| 'square'` | - |
| rootClass | Class name of the root element | `string` | - |
| classes | Semantic structure class names | `Record<'root', string>` | - |
| styles | Semantic structure styles | `Record<'root', CSSProperties>` | - |

`max.popover` accepts the [props of Popover](../popover/docs.md). It defaults to `trigger: 'click'`, `placement: 'top'` and `destroyOnHidden: true`, and the popover root carries the `am-avatar-group-popover` class. Set `content` to replace the default list of avatars; `trigger: 'manual'` without `open` turns the popover off.

### AvatarGroup Methods

| Name | Description | Type |
| --- | --- | --- |
| nativeElement | Root element of the group | `HTMLDivElement` |

### AvatarGroup Slots

| Slot | Description | Params |
| --- | --- | --- |
| default | The list of avatars | - |
| overflow | Custom content of the folded avatar, `+N` by default | `{ count: number }` |

## Design Token

| Token | Description | Default |
| --- | --- | --- |
| `--am-avatar-size` | Avatar size | `40px` (`small` 28px / `large` 56px) |
| `--am-avatar-font-size` | Character font size | `18px` |
| `--am-avatar-icon-size` | Icon size | `20px` |
| `--am-avatar-border-radius` | Border radius of a square avatar | `var(--am-border-radius)` |
| `--am-avatar-bg` | Background color | `var(--am-color-text-placeholder)` |
| `--am-avatar-color` | Text / icon color | `var(--am-color-text-light-solid)` |
| `--am-avatar-group-overlap` | Overlap distance between adjacent avatars in a group | `-8px` |
| `--am-avatar-group-border-color` | Outline color of the avatars in a group | `var(--am-color-bg-container)` |

## Differences from PC

- `error` is a plain event (its argument is the native `Event`), so the fallback cannot be prevented by returning `false`; provide `icon` or the default slot to customize the fallback content.
- `click` is not declared as a component event; the native event is passed through to the root element, so `@click` works the same way.
- `size` does not support the responsive breakpoint object (`{ xs, sm, ... }`), nor `'medium'` / `'default'`; use `'middle'`.
- A numeric `size` scales both the characters and the icon (PC only scales the icon).
- `max.popover` of `AvatarGroup` defaults to `trigger: 'click'` (`'hover'` on PC), and its props are those of the mobile Popover.
- `prefixCls` is not supported; the class prefix is always `am-`.
- Added the `fit` prop, the semantic `classes` / `styles` props, and the `overflow` slot of `AvatarGroup`.
- Larger default sizes: `middle` 40px, `small` 28px, `large` 56px.
