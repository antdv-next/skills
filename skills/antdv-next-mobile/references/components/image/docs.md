---
title: Image
description: An image with configurable fit mode, lazy loading, placeholder and preview.
---

## When To Use

- When you need to display images and want the loading placeholder and load-failure fallback handled consistently.
- When you need to control the fit mode (`cover` / `contain` ...), the border radius or lazy loading of an image.
- When tapping an image should open a full-screen preview with gesture zoom (the preview is provided by [ImagePreview](../image-preview/docs.md)).

The API is aligned with `Image` in Antdv Next: `src`, `alt`, `width`, `height`, `fallback`, `placeholder`, `preview`, `Image.PreviewGroup`.

## Examples

| Demo | Path |
| --- | --- |
| Basic usage | demo/basic.md |
| Fit mode | demo/fit.md |
| Rounded and circular | demo/shape.md |
| Loading placeholder and fallback | demo/placeholder.md |
| Lazy loading | demo/lazy.md |
| Tap to preview | demo/preview.md |
| Preview multiple images | demo/preview-group.md |

## API

### Image

#### Props

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| src | Image URL | `string` | - |
| alt | Image description | `string` | - |
| width | Image width; numbers are lengths on the design draft and scale with `--am-unit` / `theme.token.designWidth` | `string \| number` | - |
| height | Image height; numbers are lengths on the design draft, like `width` | `string \| number` | - |
| fit | Image fit mode, same as `object-fit` | `'contain' \| 'cover' \| 'fill' \| 'none' \| 'scale-down'` | `'fill'` |
| position | Image position, same as `object-position` | `string` | - |
| fallback | Fallback URL used when loading fails, also applied to the image's own preview layer | `string` | - |
| placeholder | Loading placeholder. `true` uses the default placeholder, `false` shows none; a node is also accepted, and the same-named slot takes precedence | `boolean \| VueNode` | `true` |
| preview | Full-screen preview on tap; pass an object to configure the preview. Enabled by default inside `ImagePreviewGroup` | `boolean \| ImagePreviewConfig` | `false` |
| lazy | Whether to lazy load: loading starts only after the image enters the viewport | `boolean` | `false` |
| radius | Border radius; numbers are lengths on the design draft, like `width` | `string \| number` | - |
| round | Whether to display as a circle | `boolean` | `false` |
| crossorigin | Same as the native `crossorigin` | `'anonymous' \| 'use-credentials' \| ''` | - |
| referrerpolicy | Same as the native `referrerpolicy` | `ImgHTMLAttributes['referrerpolicy']` | - |
| srcset | Same as the native `srcset`, e.g. to serve 2x / 3x images by pixel density | `string` | - |
| sizes | Same as the native `sizes` | `string` | - |
| decoding | Same as the native `decoding` | `'async' \| 'auto' \| 'sync'` | - |
| loading | Same as the native `loading` (native lazy loading; the `lazy` prop is the IntersectionObserver based one) | `'eager' \| 'lazy'` | - |
| fetchpriority | Same as the native `fetchpriority` | `'high' \| 'low' \| 'auto'` | - |
| usemap | Same as the native `usemap` | `string` | - |
| rootClass | Class name of the root element | `string` | - |
| classes | Semantic structure class names; `popup` targets the preview layer | `{ root?, image?, placeholder?: string, popup?: Record<'root' \| 'image' \| 'index' \| 'footer', string> }` | - |
| styles | Semantic structure styles; `popup` targets the preview layer | `{ root?, image?, placeholder?: CSSProperties, popup?: Record<'root' \| 'image' \| 'index' \| 'footer', CSSProperties> }` | - |

#### Events

| Event | Description | Type |
| --- | --- | --- |
| load | Triggered when the image has loaded | `(event: Event) => void` |
| error | Triggered when the image fails to load | `(event: Event) => void` |
| click | Triggered when the image is tapped | `(event: MouseEvent) => void` |
| openChange | Triggered when the preview opens / closes | `(open: boolean) => void` |
| afterOpenChange | Triggered after the open / close animation of the preview has finished | `(open: boolean) => void` |

#### Slots

| Slot | Description |
| --- | --- |
| placeholder | Custom loading placeholder, takes precedence over the `placeholder` prop |
| fallback | Custom content shown when loading fails |

### ImagePreviewConfig

| Parameter | Description | Type | Default |
| --- | --- | --- | --- |
| open | Whether the preview is shown (controlled) | `boolean` | - |
| src | URL used for the preview, e.g. the original image of a thumbnail. When set, `srcset` / `sizes` of the thumbnail are not carried over to the preview image | `string` | `src` |
| closable | Whether to show the close icon | `boolean` | `false` |
| closeIcon | Custom close icon | `VueNode` | - |
| closeOnClick | Whether a single tap closes the preview | `boolean` | `true` |
| swipeToClose | Whether swiping down closes the preview | `boolean` | `true` |
| maxScale | Maximum zoom scale | `number` | `3` |
| minScale | Minimum zoom scale | `number` | `1/3` |
| doubleTapZoom | Double-tap zoom; a number is the zoom-in scale | `boolean \| number` | `true` |
| getContainer | The node the preview is mounted to | `string \| HTMLElement \| (() => HTMLElement) \| false` | `document.body` |
| zIndex | `z-index` of the preview layer | `number` | - |
| rootClass | Class name of the root element of the preview layer | `string` | - |

### ImagePreviewGroup

Also available as `Image.PreviewGroup`.

#### Props

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| items | Array of images to preview; when not set, the `Image`s inside the group are collected. See [ImagePreviewImage](../image-preview/docs.md) for the object form | `(string \| ImagePreviewImage)[]` | - |
| preview | Preview config; `false` disables it | `boolean \| ImagePreviewGroupConfig` | `true` |
| fallback | Fallback URL of a preview image that failed to load, and the default `fallback` of the `Image`s inside the group | `string` | - |
| classes | Semantic structure class names. The group renders no element of its own, so only the preview layer `popup` exists | `{ popup?: Record<'root' \| 'image' \| 'index' \| 'footer', string> }` | - |
| styles | Semantic structure styles | `{ popup?: Record<'root' \| 'image' \| 'index' \| 'footer', CSSProperties> }` | - |

`ImagePreviewGroupConfig` adds the following on top of `ImagePreviewConfig`:

| Parameter | Description | Type | Default |
| --- | --- | --- | --- |
| current | Index of the image currently previewed (controlled) | `number` | - |
| loop | Whether to loop when switching | `boolean` | `true` |
| showIndex | Whether to show the page indicator | `boolean` | `true` |
| countRender | Custom page indicator; `current` starts at 1, and the same-named slot takes precedence | `(current: number, total: number) => VueNode` | - |

#### Events

| Event | Description | Type |
| --- | --- | --- |
| openChange | Triggered when the preview opens / closes | `(open: boolean, info: { current: number }) => void` |
| change | Triggered when the previewed image is switched | `(current: number, prevCurrent: number) => void` |
| afterOpenChange | Triggered after the open / close animation of the preview has finished | `(open: boolean) => void` |

#### Slots

| Slot | Description | Params |
| --- | --- | --- |
| default | Content of the group; the previewable `Image`s inside it are collected | - |
| countRender | Custom page indicator, takes precedence over `preview.countRender`. `current` starts at 1 | `{ current: number, total: number }` |

## Design Token

Customize through `theme.components.Image` of `ConfigProvider`, or by overriding the CSS variables directly.

| Token | Description | Default |
| --- | --- | --- |
| `--am-image-placeholder-bg` | Background color of the placeholder | `var(--am-color-fill-tertiary)` |
| `--am-image-placeholder-color` | Color of the placeholder icon and text | `var(--am-color-text-quaternary)` |
| `--am-image-placeholder-icon-size` | Size of the placeholder icon | `28px` |
| `--am-image-placeholder-font-size` | Font size of the placeholder text | `var(--am-font-size-sm)` |
| `--am-image-border-radius` | Border radius | `0` |

## Differences from PC

- `preview` defaults to `false` (`true` on PC): on mobile, images mostly sit inside tappable cards / lists, so enable the preview explicitly when needed, or put the image into `ImagePreviewGroup`.
- The preview layer is the mobile [ImagePreview](../image-preview/docs.md): pinch zoom, double-tap zoom and swipe down to close replace the PC toolbar. `actionsRender`, `imageRender`, `icons`, `cover`, `mask`, `scaleStep`, `movable`, `wheel`, `focusTrap`, `onTransform` and `motionName` are therefore not supported; for a bottom action bar or a custom image node use the `footer` / `image` slots of `ImagePreview` directly.
- The preview config adds the mobile options `closeOnClick`, `swipeToClose` and `doubleTapZoom`, and the group adds `loop` and `showIndex`. The close icon is hidden by default (a tap or a swipe down closes) and is turned on with `closable`, instead of being turned off with `closeIcon: false` as on PC. `maxScale` / `minScale` default to `3` / `1/3` (`50` / `1` on PC).
- `preview.onOpenChange` / `onChange` / `afterOpenChange` become the component events `openChange` / `change` / `afterOpenChange`, with the same payloads as PC.
- The `countRender` slot receives an object `{ current, total }`; `preview.countRender` is `(current, total)` as on PC. `current` starts at 1 in both.
- The semantic parts are `root` / `image` / `placeholder` (there is no hover `cover`); the parts of `popup` are `root` / `image` / `index` / `footer` (`root` / `mask` / `body` / `footer` / `actions` / `close` on PC). `classes` / `styles` accept objects only, not the function form. The root class of the preview layer is `preview.rootClass` (`rootClassName` on PC).
- `placeholder` shows the built-in placeholder by default (none on PC); when loading fails and there is no `fallback` URL a failure hint with an icon is shown, and the `fallback` slot customizes that content (on PC the `fallback` slot returns the fallback URL).
- `fallback` of `ImagePreviewGroup` applies to the images of the preview layer as on PC, and is also the default fallback URL of the `Image`s inside the group; the preview layer of a group only uses the group `fallback`, not the `fallback` of a single `Image`.
- The preview image gets the same `alt`, `crossorigin`, `referrerpolicy`, `srcset` and `sizes` as the thumbnail (PC passes every `<img>` attribute; `decoding` / `loading` / `fetchpriority` / `usemap` are not passed on). With `preview.src` set, `srcset` / `sizes` are left out, otherwise the browser would prefer the `srcset` of the thumbnail. The objects of `items` support `src`, `alt` and the native attributes above.
- Native `<img>` attributes are passed through the same-named props (`srcset`, `sizes`, `decoding`, `loading`, `fetchpriority`, `usemap`, `crossorigin`, `referrerpolicy`); any other undeclared attribute lands on the root element, not on the `<img>`.
- The `image` config of `ConfigProvider` is not supported, and the deprecated PC props (`wrapperStyle`, `preview.visible` ...) do not exist.
- Adds the `fit`, `position`, `lazy`, `radius` and `round` props and the `load` event.
