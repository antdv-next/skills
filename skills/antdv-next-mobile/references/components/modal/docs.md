---
title: Modal
description: Display a modal dialog box, providing a title, content area, and action buttons.
---

## When To Use

- When users need to handle a task without jumping to another page and interrupting their workflow, use `Modal` to open a floating layer in the center of the current page to hold the related operations.
- When a concise confirmation dialog is needed to ask the user, use syntactic sugar methods such as `Modal.confirm()`.

The API is aligned with `Modal` of Antdv Next, and it looks like the iOS-style dialog that is common on mobile: rounded corners, centered title and content, and full-width buttons at the bottom.

## Examples

| Demo | Path |
| --- | --- |
| Basic usage | demo/basic.md |
| Confirmation dialog | demo/confirm.md |
| Information dialog | demo/info.md |
| Asynchronous close | demo/async.md |
| Custom actions | demo/actions.md |
| Custom footer | demo/footer.md |
| Image and header | demo/image.md |
| Use hooks to get context | demo/hooks.md |

## API

### Props

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| open | Whether the modal is visible, supports `v-model:open` | `boolean` | `false` |
| title | Title, the same-named slot takes precedence | `VueNode` | - |
| content | Content, the default slot takes precedence | `VueNode` | - |
| footer | Footer content, set to `null` or `false` to hide the footer | `VueNode` | (OK and Cancel buttons) |
| okText | Text of the OK button | `VueNode` | `OK` |
| cancelText | Text of the Cancel button | `VueNode` | `Cancel` |
| okType | Type of the OK button | `'default' \| 'primary' \| 'danger' \| 'dashed' \| 'link' \| 'text'` | `'primary'` |
| okButtonProps | Props of the OK button | [ButtonProps](../button/docs.md) | - |
| cancelButtonProps | Props of the Cancel button | [ButtonProps](../button/docs.md) | - |
| confirmLoading | Loading state of the OK button. While `true` the Cancel button, the mask, the close button and ESC do not close the modal | `boolean` | `false` |
| okCancel | Whether to show the Cancel button. When `false` there is only one button, whose default text is `OK` | `boolean` | `true` |
| closable | Whether to show the close button at the top right, an object configures it further | `boolean` \| [ClosableType](#closabletype) | `false` |
| closeIcon | Custom close icon, set to `null` or `false` to hide the close button | `VueNode` | `<CloseOutlined />` |
| mask | Whether to show the mask, an object configures blur and click-to-close | `boolean` \| [MaskType](#masktype) | `true` |
| maskClosable | Whether clicking the mask is allowed to close the modal, `mask.closable` wins | `boolean` | `true` |
| centered | Vertically centered. Always centered on mobile, kept only for consistency with PC | `boolean` | `true` |
| keyboard | Whether pressing ESC closes the modal | `boolean` | `true` |
| destroyOnHidden | Destroy the child elements of the modal on close | `boolean` | `false` |
| forceRender | Force render the modal | `boolean` | `false` |
| getContainer | The mount node, `false` mounts in place | `string \| HTMLElement \| (() => HTMLElement) \| false` | `document.body` |
| glass | Turn glass on (`true`) or off (`false`) for this component only; follows [`theme.token.glass`](../../docs/customize-theme.md) when not set | `boolean` | - |
| zIndex | z-index | `number` | Auto increment |
| width | Width, at most the screen width minus `48px` | `number \| string` | `300` |
| scrollLock | Whether to lock page scrolling while open | `boolean` | `true` |
| loading | The content is loading: shows a loading indicator in the content area and hides the footer | `boolean` | `false` |
| aria-label | Accessible name that overrides the default title association | `string` | - |
| aria-labelledby | IDs of elements that label the dialog, taking precedence over aria-label and the default title | `string` | ID of the title element |
| image | URL of the image at the top of the modal | `string` | - |
| actions | List of action buttons that replaces the default OK and Cancel buttons, stacked vertically when there are more than 2 | [ModalAction](#modalaction)[] | - |
| closeOnAction | Whether to close after an action button is clicked | `boolean` | `false` |
| rootClass | Class name of the root node | `string` | - |
| rootStyle | Style of the root node | `CSSProperties` | - |
| classes | Semantic structure class names | `Record<SemanticDOM, string>` | - |
| styles | Semantic structure styles | `Record<SemanticDOM, CSSProperties>` | - |

`SemanticDOM`: `root` (root node), `mask` (mask), `container` (modal container), `header` (image / header area), `title`, `body`, `footer`, `close`.

### Events

| Event | Description | Type |
| --- | --- | --- |
| update:open | Fired when the visible state changes | `(open: boolean) => void` |
| ok | Callback when the OK button is clicked | `(event: MouseEvent) => void` |
| cancel | Callback when the mask, the close button at the top right or the Cancel button is clicked, or ESC is pressed. Not fired while `confirmLoading` | `(event?: Event) => void` |
| action | Fired when an action button in `actions` is clicked (after the Promise returned by `onClick` settles) | `(action: ModalAction, index: number) => void` |
| afterClose | Callback after the modal is completely closed | `() => void` |
| afterOpenChange | Callback after the open and close animations end | `(open: boolean) => void` |

### Slots

| Slot | Description | Params |
| --- | --- | --- |
| default | Content, takes precedence over the `content` prop | - |
| title | Title, takes precedence over the `title` prop | - |
| header | Area above the title for an illustration or an icon, takes precedence over the `image` prop | - |
| footer | Footer content, takes precedence over the `footer` prop | `{ ok, cancel, confirmLoading }` |
| okText | Text of the OK button | - |
| cancelText | Text of the Cancel button | - |
| closeIcon | Custom close icon | - |

### ClosableType

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| closeIcon | Custom close icon, takes precedence over the `closeIcon` prop | `VueNode` | - |
| disabled | Whether the close button is disabled | `boolean` | `false` |
| onClose | Called after the `ok` or `cancel` event was fired | `() => void` | - |
| afterClose | Called after the modal is completely closed | `() => void` | - |

### MaskType

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| enabled | Whether to show the mask | `boolean` | `true` |
| blur | Whether the mask blurs the page behind it | `boolean` | `false` |
| closable | Whether clicking the mask is allowed to close the modal, takes precedence over `maskClosable` | `boolean` | `true` (`false` for static methods) |

### ModalAction

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| key | Unique identifier | `string \| number` | - |
| text | Text of the button | `VueNode` | - |
| danger | Dangerous action, the text is red | `boolean` | `false` |
| bold | Emphasized action, uses the primary color and bold text | `boolean` | `false` |
| disabled | Whether the action is disabled | `boolean` | `false` |
| onClick | Click callback. When it returns a Promise the button enters the loading state, and the `action` event is fired only after it settles | `(action: ModalAction) => void \| Promise<void>` | - |

### Static Methods

- `Modal.confirm(config)`
- `Modal.info(config)`
- `Modal.success(config)`
- `Modal.error(config)`
- `Modal.warning(config)` (alias `Modal.warn`)
- `Modal.show(config)`: a modal without a preset type, usually used together with `actions`
- `Modal.alert(config): Promise<void>`: an alert with a single button, the Promise settles after it is closed
- `Modal.confirmAsync(config): Promise<boolean>`: the Promise form of the confirmation dialog, `true` for OK and `false` for Cancel
- `Modal.destroyAll()`: destroy all modals opened through static methods

`confirm` / `info` / `success` / `error` / `warning` / `show` return a reference through which the modal can be updated and closed:

```ts
const modal = Modal.info({ title: 'Notice' })

modal.update({ title: 'Updated title' })
// A function can be passed as well
modal.update(prev => ({ ...prev, title: `${prev.title} (new)` }))

modal.destroy()
```

The `config` parameters are as follows:

| Parameter | Description | Type | Default |
| --- | --- | --- | --- |
| type | Type of the modal | `'info' \| 'success' \| 'error' \| 'warn' \| 'warning' \| 'confirm'` | - |
| title | Title | `VueNode` | - |
| content | Content | `VueNode` | - |
| icon | Icon above the title, `info / success / error / warning` have default icons, set to `null` to hide it | `VueNode` | - |
| image | URL of the image at the top | `string` | - |
| okText | Text of the OK button | `VueNode` | `OK` (`OK` for a single button) |
| cancelText | Text of the Cancel button | `VueNode` | `Cancel` |
| okType | Type of the OK button | `'default' \| 'primary' \| 'danger' \| ...` | `'primary'` |
| okButtonProps | Props of the OK button | `ButtonProps` | - |
| cancelButtonProps | Props of the Cancel button | `ButtonProps` | - |
| okCancel | Whether to show the Cancel button | `boolean` | `true` for `confirm`, `false` for the others |
| actions | List of action buttons that replaces the default buttons | `ModalAction[]` | - |
| closeOnAction | Whether to close after an action button is clicked | `boolean` | `true` |
| footer | Footer content, set to `null` to hide the footer | `VueNode` | - |
| closable | Whether to show the close button at the top right | `boolean` \| [ClosableType](#closabletype) | `false` |
| closeIcon | Custom close icon | `VueNode` | - |
| mask | Whether to show the mask | `boolean` \| [MaskType](#masktype) | `true` |
| maskClosable | Whether clicking the mask is allowed to close the modal, `mask.closable` wins | `boolean` | `false` |
| keyboard | Whether pressing ESC closes the modal | `boolean` | `true` |
| centered | Always centered on mobile, kept only for consistency with PC | `boolean` | `true` |
| scrollLock | Whether to lock page scrolling while open | `boolean` | `true` |
| getContainer | The mount node | `string \| HTMLElement \| (() => HTMLElement) \| false` | `document.body` |
| glass | Turn glass on (`true`) or off (`false`) for this component only; follows [`theme.token.glass`](../../docs/customize-theme.md) when not set | `boolean` | - |
| zIndex | z-index | `number` | Auto increment |
| width | Width | `number \| string` | `300` |
| class | Class name of the root node | `string` | - |
| style | Style of the root node | `CSSProperties` | - |
| rootClass | Class name of the root node | `string` | - |
| classes | Semantic structure class names | `Record<SemanticDOM, string>` | - |
| styles | Semantic structure styles | `Record<SemanticDOM, CSSProperties>` | - |
| afterClose | Callback after the modal is completely closed | `() => void` | - |
| onOk | Callback when the OK button is clicked. When the `close` parameter is declared you have to call it to close the modal; otherwise, when a Promise is returned the button shows loading, the modal closes automatically on resolve and stays open on reject | `(close: () => void) => any` | - |
| onCancel | Callback when the Cancel button, the mask or the close button is clicked, or ESC is pressed; same rules as `onOk` | `(close: () => void) => any` | - |
| appContext | App context, so that globally registered components and provides can be used in the content | `AppContext` | - |

Modals created by static methods are rendered in a separate app. Their theme and locale follow the global configuration of `ConfigProvider.config()`, and they cannot read the `ConfigProvider` context of the call site. Use `Modal.useModal()` when the context is needed.

### Modal.useModal()

```vue
<script setup lang="ts">
import { Modal } from '@antdv-next/mobile'

const [modal, ContextHolder] = Modal.useModal()

async function onDelete() {
  // as on PC the return value can be awaited: true for OK, false otherwise
  const confirmed = await modal.confirm({ title: 'Are you sure to delete it?' })
}
</script>

<template>
  <ContextHolder />
  <am-button @click="onDelete">
    Delete
  </am-button>
</template>
```

As on PC it is also a named export: `import { useModal } from '@antdv-next/mobile'`.

`modal` has the `info`, `success`, `error`, `warning`, `confirm`, `show`, `alert` and `confirmAsync` methods. The modal is rendered where `<ContextHolder />` is placed, so it gets the theme and locale of `ConfigProvider` as well as the context from `provide`.

Unlike the static methods, the return value of `info` / `success` / `error` / `warning` / `confirm` / `show` has a `then` besides `update` and `destroy`, so it can be awaited: it resolves `true` when OK is clicked and `false` when the modal is cancelled, closed by the mask or destroyed.

## Design Token

Customize through `theme.components.Modal` of `ConfigProvider`, or override the CSS variables directly (on the root node that carries `rootClass`).

| Token | Description | Default |
| --- | --- | --- |
| `--am-modal-width` | Width of the modal | `300px` |
| `--am-modal-border-radius` | Border radius | `var(--am-border-radius-xl)` |
| `--am-modal-bg` | Background color | `var(--am-color-bg-elevated)` |
| `--am-modal-content-padding` | Padding of the title and content area | `var(--am-padding-lg) var(--am-padding-md) var(--am-padding-md)` |
| `--am-modal-title-font-size` | Font size of the title | `var(--am-font-size-xl)` |
| `--am-modal-title-color` | Color of the title | `var(--am-color-text-heading)` |
| `--am-modal-body-font-size` | Font size of the content | `var(--am-font-size)` |
| `--am-modal-body-color` | Color of the content | `var(--am-color-text-secondary)` |
| `--am-modal-body-max-height` | Maximum height of the content area, scrolls when exceeded | `60vh` |
| `--am-modal-action-height` | Height of the footer buttons | `50px` |
| `--am-modal-action-font-size` | Font size of the footer buttons | `var(--am-font-size-lg)` |

## Differences from PC

- It looks like an iOS-style centered dialog, `centered` is always in effect, the default width is `300px` (`520px` on PC), and responsive breakpoint widths are not supported.
- `closable` defaults to `false` (`true` on PC), and its object form does not take `aria-*` attributes. `maskClosable` is not deprecated and works alongside `mask.closable`.
- `afterClose` / `afterOpenChange` are events (`@after-close`, `@after-open-change`) instead of function props.
- The footer buttons are full-width text buttons: `okButtonProps` / `cancelButtonProps` can still pass `ButtonProps` through (such as `disabled`, `loading`, `danger`), and `okType` is mapped to the button color.
- `footer` has no function form, and the params of the `footer` slot are `{ ok, cancel, confirmLoading }` instead of `{ originNode, extra }` on PC.
- `loading` shows a loading indicator instead of a skeleton.
- There is no `wrapper` semantic part; `header` is the image / `header` slot area above the title, not a bar wrapping the title. `classes` / `styles` only support the object form.
- Adds the `content`, `okCancel`, `image`, `actions` and `closeOnAction` props, the `header` slot and the `action` event.
- Static methods add `Modal.show`, `Modal.alert` and `Modal.confirmAsync`, and there is no `Modal.config` (static modals follow `ConfigProvider.config()`); the icon of `info` and similar methods is shown above the title, `confirm` shows no icon by default, and there is no preset type when `type` is omitted.
- In static methods the mask, the close button and ESC follow the same `onCancel(close)` / Promise rules as the Cancel button (PC always closes directly); when the Promise returned by `onOk` / `onCancel` rejects the modal stays open and nothing is thrown.
- `modalRender`, `mousePosition`, `focusable`, `focusTriggerAfterClose`, `autoFocusButton`, `wrapClassName`, `wrapProps`, `transitionName`, `maskTransitionName`, the props deprecated on PC (`destroyOnClose`, `bodyStyle`, `maskStyle`) and `prefixCls` are not supported.
- Global configuration through the `modal` prop of `ConfigProvider` is not supported, use `theme.components.Modal` for the design tokens.
