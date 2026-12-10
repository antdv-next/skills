---
title: Result
description: Used to feed back the results of a series of operational tasks.
---

## When To Use

- Use when important operations need to inform the user of the result and the feedback is relatively complex, such as a payment success page or a submission failure page.
- Full-page prompts when a page does not exist, access is denied or the server fails.

## Examples

| Demo | Path |
| --- | --- |
| Success | demo/success.md |
| Info | demo/info.md |
| Warning | demo/warning.md |
| Error with details | demo/error.md |
| 403 / 404 / 500 | demo/exception.md |
| Custom icon | demo/custom-icon.md |

## API

### Props

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| status | The status of the result, decides the icon and color | `'success' \| 'error' \| 'info' \| 'warning' \| '403' \| '404' \| '500'` (exception statuses also accept numbers) | `'info'` |
| icon | Custom icon. The same-named slot takes precedence; set to `false` or `null` to hide the icon | `VueNode` | - |
| title | Title text. The same-named slot takes precedence | `VueNode` | - |
| subTitle | Subtitle text. The same-named slot takes precedence | `VueNode` | - |
| extra | Operating area. The same-named slot takes precedence | `VueNode` | - |
| rootClass | Class name of the root element | `string` | - |
| classes | Semantic structure class names | `Record<'root' \| 'icon' \| 'title' \| 'subTitle' \| 'extra' \| 'body', string>` | - |
| styles | Semantic structure styles | `Record<'root' \| 'icon' \| 'title' \| 'subTitle' \| 'extra' \| 'body', CSSProperties>` | - |

### Slots

| Slot | Description |
| --- | --- |
| default | Supplementary content, such as a detailed explanation of the failure, shown in a content area with a background |
| icon | Custom icon |
| title | Title |
| subTitle | Subtitle |
| extra | Operating area |

### Methods

| Name | Description | Type |
| --- | --- | --- |
| nativeElement | The root DOM element | `HTMLDivElement \| undefined` |

### Static properties

| Name | Description |
| --- | --- |
| `Result.PRESENTED_IMAGE_403` | The built-in 403 illustration |
| `Result.PRESENTED_IMAGE_404` | The built-in 404 illustration |
| `Result.PRESENTED_IMAGE_500` | The built-in 500 illustration |

They can be rendered as components on their own or passed to any render prop, e.g. `<am-empty :image="Result.PRESENTED_IMAGE_404" />`.

## Design Token

| Token | Description | Default |
| --- | --- | --- |
| `--am-result-padding` | Padding | `var(--am-padding-xl) var(--am-padding)` |
| `--am-result-icon-size` | Icon size | `64px` |
| `--am-result-icon-color` | Icon color, changes with `status` | `var(--am-color-info)` |
| `--am-result-image-height` | Height of the 403 / 404 / 500 illustrations | `140px` |
| `--am-result-title-font-size` | Title font size | `20px` |
| `--am-result-subtitle-font-size` | Subtitle font size | `var(--am-font-size)` |
| `--am-result-body-bg` | Background color of the supplementary content area | `var(--am-color-fill-alter)` |

## Differences from PC

- The operating area `extra` is placed after the supplementary content (before it on PC), following the mobile convention of putting primary actions at the bottom of the page.
- 403 / 404 / 500 use lightweight illustrations redrawn for mobile; their colors come from design tokens and adapt to dark mode automatically. `Result.PRESENTED_IMAGE_403 / 404 / 500` are these illustrations as render functions, used the same way as on PC.
- A custom `icon` (including `false` / `null`) also applies to 403 / 404 / 500 and replaces or hides the built-in illustration; on PC exception statuses always render the built-in image.
- An unknown `status` falls back to the `info` icon.
- `classes` / `styles` accept the object form only, not the function form; `prefixCls` and the ConfigProvider `result` class / style config are not supported, use the design tokens instead.
- More compact sizes: icon 64px, title 20px.
