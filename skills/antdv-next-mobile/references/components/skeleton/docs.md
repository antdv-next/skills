---
title: Skeleton
description: Provide a placeholder while you wait for content to load.
---

## When To Use

- When the network is slow and loading takes a long time.
- In lists / cards that contain a lot of text and image content.
- Only when loading data for the first time.
- It can be fully replaced by Spin, but where applicable it provides a better visual effect and user experience than Spin.

The API is aligned with `Skeleton` of Antdv Next: the default slot is rendered when `loading` is `false`, and `avatar` / `title` / `paragraph` can be either a boolean or a config object.

## Examples

| Demo | Path |
| --- | --- |
| Basic usage | demo/basic.md |
| Complex combination | demo/complex.md |
| Active animation | demo/active.md |
| Contains sub component | demo/children.md |
| List | demo/list.md |
| Button / Avatar / Input / Image / Node | demo/element.md |
| Semantic class names and component tokens | demo/style-class.md |

## API

### Skeleton Props

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| active | Show the animation effect | `boolean` | `false` |
| loading | Shows the placeholder when `true` and the default slot when `false` | `boolean` | - |
| avatar | Show the avatar placeholder | `boolean \| SkeletonAvatarConfig` | `false` |
| title | Show the title placeholder | `boolean \| SkeletonTitleConfig` | `true` |
| paragraph | Show the paragraph placeholder | `boolean \| SkeletonParagraphConfig` | `true` |
| round | Show the paragraph and title with rounded corners when `true` | `boolean` | `false` |
| rootClass | Class name of the root element | `string` | - |
| classes | Semantic structure class names | `Partial<Record<'root' \| 'header' \| 'section' \| 'avatar' \| 'title' \| 'paragraph', string>>` | - |
| styles | Semantic structure styles | `Partial<Record<'root' \| 'header' \| 'section' \| 'avatar' \| 'title' \| 'paragraph', CSSProperties>>` | - |

#### SkeletonAvatarConfig

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| size | The size of the avatar placeholder | `'small' \| 'middle' \| 'large' \| number` | `'large'` |
| shape | The shape of the avatar placeholder | `'circle' \| 'square'` | `'circle'` (`'square'` when there is only a title) |

#### SkeletonTitleConfig

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| width | The width of the title placeholder | `number \| string` | - |

#### SkeletonParagraphConfig

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| rows | The number of rows of the paragraph placeholder | `number` | `3` (`2` with an avatar or without a title) |
| width | The width of the paragraph placeholder; an array sets the width of each row, otherwise it is the width of the last row | `number \| string \| Array<number \| string>` | - |

### Skeleton.Button Props

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| active | Show the animation effect | `boolean` | `false` |
| block | Fit the width to the parent | `boolean` | `false` |
| shape | Button shape | `'default' \| 'circle' \| 'round' \| 'square'` | `'default'` |
| size | Button size; follows `componentSize` of `ConfigProvider` when not set | `'small' \| 'middle' \| 'large'` | `'middle'` |
| rootClass | Class name of the root element | `string` | - |
| classes | Semantic structure class names | `Partial<Record<'root' \| 'content', string>>` | - |
| styles | Semantic structure styles | `Partial<Record<'root' \| 'content', CSSProperties>>` | - |

### Skeleton.Avatar Props

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| active | Show the animation effect | `boolean` | `false` |
| shape | Avatar shape | `'circle' \| 'square'` | `'circle'` |
| size | Avatar size; follows `componentSize` of `ConfigProvider` when not set | `'small' \| 'middle' \| 'large' \| number` | `'middle'` |
| rootClass | Class name of the root element | `string` | - |
| classes | Semantic structure class names | `Partial<Record<'root' \| 'content', string>>` | - |
| styles | Semantic structure styles | `Partial<Record<'root' \| 'content', CSSProperties>>` | - |

### Skeleton.Input Props

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| active | Show the animation effect | `boolean` | `false` |
| block | Fit the width to the parent | `boolean` | `false` |
| size | Input size; follows `componentSize` of `ConfigProvider` when not set | `'small' \| 'middle' \| 'large'` | `'middle'` |
| rootClass | Class name of the root element | `string` | - |
| classes | Semantic structure class names | `Partial<Record<'root' \| 'content', string>>` | - |
| styles | Semantic structure styles | `Partial<Record<'root' \| 'content', CSSProperties>>` | - |

### Skeleton.Image Props

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| active | Show the animation effect | `boolean` | `false` |
| size | Size of the image placeholder; an array is `[width, height]` | `number \| string \| [number \| string, number \| string]` | `96` |
| rootClass | Class name of the root element | `string` | - |
| classes | Semantic structure class names | `Partial<Record<'root' \| 'content', string>>` | - |
| styles | Semantic structure styles | `Partial<Record<'root' \| 'content', CSSProperties>>` | - |

### Skeleton.Node Props

A custom placeholder block; the default slot is rendered inside the block (an icon, a QR code, a chart placeholder ...). It is `96px` by default, resize it with `styles.content`.

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| active | Show the animation effect | `boolean` | `false` |
| rootClass | Class name of the root element | `string` | - |
| classes | Semantic structure class names | `Partial<Record<'root' \| 'content', string>>` | - |
| styles | Semantic structure styles | `Partial<Record<'root' \| 'content', CSSProperties>>` | - |

### Slots

| Slot | Description |
| --- | --- |
| default | The real content shown when `loading` is `false` |

The `default` slot of `Skeleton.Node` is the custom content inside the placeholder block.

### Methods

Get the `Skeleton` instance through a `ref` (type `SkeletonRef`).

| Name | Description | Type |
| --- | --- | --- |
| nativeElement | Root element of the placeholder, `null` when `loading` is `false` | `HTMLDivElement \| null` |

## Design Token

Customize through `theme.components.Skeleton` of `ConfigProvider`, or override the CSS variables directly.

| Token | Description | Default |
| --- | --- | --- |
| `--am-skeleton-color` | Color of the placeholder blocks | `var(--am-color-fill-secondary)` |
| `--am-skeleton-color-highlight` | Highlight color of the animation | `var(--am-color-fill)` |
| `--am-skeleton-title-height` | Title height | `16px` |
| `--am-skeleton-paragraph-height` | Height of a paragraph row | `16px` |
| `--am-skeleton-paragraph-gap` | Gap between paragraph rows | `12px` |
| `--am-skeleton-border-radius` | Border radius of the placeholder blocks | `var(--am-border-radius-sm)` |
| `--am-skeleton-avatar-size` | Avatar size | `var(--am-control-height)` |
| `--am-skeleton-duration` | Animation duration | `1.4s` |

## Differences from PC

- `Skeleton.Image` gains a `size` prop, making it easy to fit images of different aspect ratios on mobile.
- On the element components (Button / Avatar / Input / Image / Node) both `class` and `style` land on the root element (on PC `style` lands on the inner block); resize the placeholder block with `styles.content`, or with `size` on `Skeleton.Image`.
- Sizes use the mobile `'small' \| 'middle' \| 'large'`; `'medium'` and the deprecated `'default'` of PC are not supported.
- `classes` / `styles` accept objects only, not the function form; the semantic keys are the same as on PC.
- `prefixCls` and the `skeleton` config of `ConfigProvider` (global `class` / `style` / `classes` / `styles`) are not supported, use `theme.components.Skeleton` or the CSS variables; RTL is handled with `[dir='rtl']` selectors.
- The `avatar` / `title` / `paragraph` config objects only contain the documented fields (types are named `Skeleton*Config`); class names and styles go through the semantic keys of the same name.
- `Skeleton.Node` does not have `fullSize`, which PC declares but never uses.
