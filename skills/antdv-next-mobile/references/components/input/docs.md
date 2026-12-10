---
title: Input
description: Through keyboard input content, it is the most basic form field wrapper.
---

## When To Use

- A user input in a form field is needed.
- Provides the multi-line `TextArea`, the search bar `InputSearch`, the password field `InputPassword` and the verification code `InputOTP`.

The API is aligned with the `Input` of Antdv Next. On mobile the font size is never smaller than 16px (to avoid the iOS focus zoom), the clear button is only shown while focused by default, and IME composition is handled.

## Examples

| Demo | Path |
| --- | --- |
| Basic usage | demo/basic.md |
| Variants | demo/variant.md |
| Three sizes | demo/size.md |
| Prefix, suffix and count | demo/affix.md |
| Custom count and modifiers | demo/count.md |
| Status | demo/status.md |
| Multi-line text | demo/textarea.md |
| Search bar | demo/search.md |
| Password field | demo/password.md |
| Verification code | demo/otp.md |

## API

### Input Props

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| value | The input content, supports `v-model:value` and its `.trim` / `.number` / `.lazy` modifiers | `string \| number \| null` | - |
| defaultValue | The initial input content | `string \| number` | - |
| valueModifiers | Modifiers of `v-model:value`, passed automatically by `v-model:value.trim` etc. | `{ trim?: boolean, number?: boolean, lazy?: boolean }` | - |
| placeholder | Placeholder text | `string` | - |
| disabled | Whether it is disabled | `boolean` | `false` |
| readOnly | Whether it is read-only (can also be written as `readonly`) | `boolean` | `false` |
| maxlength | The max length (native hard limit); a value set by code that is longer marks the field out of range | `number` | - |
| minlength | Native `minlength` | `number` | - |
| showCount | Whether to show the character count, the format can be customized | `boolean \| { formatter: (info: { value: string, count: number, maxLength?: number }) => VueNode }` | `false` |
| count | Character count config | [CountConfig](#countconfig) | - |
| changeOnComposing | Whether `change` / `update:value` also fire during IME composition | `boolean` | `false` |
| allowClear | Whether to show the clear button, the icon can be customized | `boolean \| { clearIcon?: VueNode }` | `false` |
| clearTrigger | When to show the clear button | `'focus' \| 'always'` | `'focus'` |
| prefix | The prefix, the same-named slot takes precedence | `VueNode` | - |
| suffix | The suffix, the same-named slot takes precedence | `VueNode` | - |
| size | The size of the control | `'small' \| 'middle' \| 'large'` | `'middle'` |
| status | The validation status | `'error' \| 'warning'` | - |
| variant | The variant | `'outlined' \| 'filled' \| 'borderless' \| 'underlined'` | `'outlined'` (`'borderless'` inside a form) |
| type | The `type` of the native `input` | `string` | `'text'` |
| inputMode | Virtual keyboard type: `text` / `numeric` / `decimal` / `tel` / `email` / `url` / `search` (can also be written as `inputmode`) | `string` | - |
| enterkeyhint | Label of the enter key on the virtual keyboard: `done` / `go` / `next` / `search` / `send` | `string` | - |
| align | Text alignment | `'start' \| 'center' \| 'end'` | `'start'` |
| autoFocus | Focus automatically (can also be written as `autofocus`) | `boolean` | `false` |
| autoComplete | Native `autocomplete` (can also be written as `autocomplete`) | `string` | - |
| pattern | Native `pattern` | `string` | - |
| autocapitalize | Native `autocapitalize`: `off` / `none` / `sentences` / `words` / `characters` | `string` | - |
| autocorrect | Native `autocorrect`: `on` / `off` | `string` | - |
| spellcheck | Native `spellcheck` | `boolean` | - |
| tabindex | `tabindex` of the native input | `number` | - |
| name | Native `name` | `string` | - |
| id | The `id` of the native input, defaults to the field id inside `FormItem` | `string` | - |
| rootClass | Class name of the root node | `string` | - |
| classes | Semantic structure class names | `Record<'root' \| 'input' \| 'prefix' \| 'suffix' \| 'clear' \| 'count', string>` | - |
| styles | Semantic structure styles | `Record<'root' \| 'input' \| 'prefix' \| 'suffix' \| 'clear' \| 'count', CSSProperties>` | - |

### Input Events

| Event | Description | Type |
| --- | --- | --- |
| update:value | Triggered when the value changes; a `number` with the `.number` modifier when the text parses as one, a `string` otherwise | `(value: string \| number) => void` |
| change | Triggered when the input content changes (same as PC, fires on every input) | `(event: Event) => void` |
| input | Same as `change`; still fires on every input with the `.lazy` modifier | `(event: Event) => void` |
| pressEnter | Triggered when Enter is pressed | `(event: KeyboardEvent) => void` |
| focus | Triggered when it gets focus | `(event: FocusEvent) => void` |
| blur | Triggered when it loses focus | `(event: FocusEvent) => void` |
| clear | Triggered when the clear button is clicked | `() => void` |
| keydown / keyup | Keyboard events | `(event: KeyboardEvent) => void` |
| compositionstart / compositionend | IME composition starts / ends | `(event: CompositionEvent) => void` |

### Input Slots

| Slot | Description |
| --- | --- |
| prefix | The prefix, takes precedence over the `prefix` prop |
| suffix | The suffix, takes precedence over the `suffix` prop |
| clearIcon | Custom clear icon |

### Input Methods

| Method | Description | Type |
| --- | --- | --- |
| focus | Get focus | `(options?: { preventScroll?: boolean, cursor?: 'start' \| 'end' \| 'all' }) => void` |
| blur | Remove focus | `() => void` |
| select | Select all the content | `() => void` |
| setSelectionRange | Set the selection / caret position | `(start: number, end: number, direction?: 'forward' \| 'backward' \| 'none') => void` |
| input | The native `input` element | `HTMLInputElement` |
| nativeElement | The root element | `HTMLElement` |

Other attributes (`class`, `style`, `data-*` ...) land on the root node; attributes meant for the native input are passed with the same-named props of the table above.

### CountConfig

```ts
interface CountConfig {
  // Max character count. Unlike the native `maxlength`, the field is marked out of range (red counter) and nothing is cut
  max?: number
  // Custom character count. Defaults to user-perceived characters (an emoji counts as 1)
  strategy?: (value: string) => number
  // Same as `showCount`, a formatter can also be passed
  show?: boolean | ((args: { value: string, count: number, maxLength?: number }) => VueNode)
  // Custom clipping logic when the count exceeds `count.max`, nothing is clipped when it is not set
  exceedFormatter?: (value: string, config: { max: number }) => string
}
```

### TextArea

The tag is `<am-textarea>`. It supports all the props, events and methods of Input except `prefix`, `suffix`, `type` and `pattern` (the native element is available through `textArea`, or `resizableTextArea.textArea` as on PC), plus:

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| rows | The number of rows | `number` | `2` |
| autoSize | Adapt the height to the content, the min / max rows can be set | `boolean \| { minRows?: number, maxRows?: number }` | `false` |

| Event | Description | Type |
| --- | --- | --- |
| resize | Triggered when `autoSize` changes the height | `({ width: number, height: number }) => void` |

Enter is a newline in a TextArea: `pressEnter` still fires, but with the `.lazy` modifier the value is only committed on blur (the native `change`), whereas Input also commits on Enter.

### InputSearch

The tag is `<am-input-search>`. It supports all the props, events and methods of Input except `type` (fixed to `search`); the props below are new or have another default:

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| placeholder | Placeholder text | `string` | Locale `InputSearch.placeholder` |
| allowClear | Whether to show the clear button | `boolean \| { clearIcon?: VueNode }` | `true` |
| clearTrigger | When to show the clear button | `'focus' \| 'always'` | `'always'` |
| inputMode | Virtual keyboard type | `string` | `'search'` |
| enterkeyhint | Label of the enter key on the virtual keyboard | `string` | `'search'` |
| variant | The variant | `Variant` | `'filled'` |
| round | Whether it is capsule-shaped | `boolean` | `true` |
| loading | Search loading state, `search` is not triggered meanwhile | `boolean` | `false` |
| searchIcon | Custom search icon: the leading icon inside the field, and the icon of the button when `enterButton` is `true`; the same-named slot takes precedence | `VueNode` | - |
| enterButton | The search button after the input, `true` for an icon button, text or a node can also be passed | `boolean \| VueNode` | - |
| showCancel | Show the cancel button when focused or when there is content | `boolean` | `false` |
| cancelText | Text of the cancel button, the same-named slot takes precedence | `VueNode` | Locale `InputSearch.cancelText` |
| classes / styles | Semantic structure. `input` is the native input; `button` is a class / style of the search button itself, or `{ root, icon, content }` as on PC; `cancel` is mobile only | `Record<'root' \| 'input' \| 'prefix' \| 'suffix' \| 'clear' \| 'count' \| 'button' \| 'cancel', ...>` | - |

| Event | Description | Type |
| --- | --- | --- |
| search | Triggered when Enter is pressed, or the search button or the clear button is clicked | `(value: string, event?: Event, info?: { source: 'input' \| 'clear' }) => void` |
| cancel | Triggered when the cancel button is clicked (it also clears the content and blurs the input) | `() => void` |

| Slot | Description |
| --- | --- |
| searchIcon | Custom search icon (leading icon and icon button) |
| enterButton | Custom search button content |
| cancelText | Custom cancel button content |
| prefix / suffix / clearIcon | Same as Input |

### InputPassword

The tag is `<am-input-password>`. It supports all the props, events, slots and methods of Input except `type`, plus:

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| visibilityToggle | Whether to show the toggle button | `boolean` | `true` |
| iconVisible | Whether the password is visible, supports `v-model:icon-visible` | `boolean` | `false` |
| iconRender | Custom toggle button icon, the same-named slot takes precedence | `({ visible }) => VueNode` | - |

| Event | Description | Type |
| --- | --- | --- |
| update:iconVisible | Triggered when the visibility of the password changes | `(visible: boolean) => void` |

### InputOTP

The tag is `<am-input-otp>`.

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| value | The input content, supports `v-model:value` | `string` | - |
| defaultValue | The default value | `string` | - |
| length | The number of input elements | `number` | `6` |
| formatter | Format the whole value, e.g. keep digits only | `(value: string) => string` | - |
| mask | Custom display, `true` shows dots, the original value is not modified | `boolean \| string` | `false` |
| separator | The separator, the same-named slot takes precedence | `VueNode \| ((index: number) => VueNode)` | - |
| disabled | Whether it is disabled | `boolean` | `false` |
| status | The validation status | `'error' \| 'warning'` | - |
| size | The size | `'small' \| 'middle' \| 'large'` | `'middle'` |
| variant | The variant | `'outlined' \| 'filled' \| 'borderless' \| 'underlined'` | `'outlined'` |
| inputMode | Virtual keyboard type | `string` | `'numeric'` |
| autoFocus | Focus automatically | `boolean` | `false` |
| name | Native `name` | `string` | - |
| id | The `id` of the native input, defaults to the field id inside `FormItem` | `string` | - |
| rootClass | Class name of the root node | `string` | - |
| classes / styles | Semantic structure, `input` is the box of each character (the former name `cell` still works, deprecated) | `Record<'root' \| 'input' \| 'separator', ...>` | - |

| Event | Description | Type |
| --- | --- | --- |
| update:value | Fires on every input | `(value: string) => void` |
| change | Triggered when all cells are filled | `(value: string) => void` |
| input | Triggered when the input value changes | `(cells: string[]) => void` |
| focus / blur | Focus / blur | `(event: FocusEvent) => void` |

Methods: `focus()`, `blur()`, `nativeElement`.

## Design Token

Customize through `theme.components.Input` of `ConfigProvider` or by overriding the CSS variables directly.

| Token | Description | Default |
| --- | --- | --- |
| `--am-input-height` | Input height | `var(--am-control-height)` |
| `--am-input-font-size` | Font size | `var(--am-font-size-lg)` |
| `--am-input-padding-inline` | Horizontal padding | `var(--am-padding-sm)` |
| `--am-input-border-radius` | Border radius | `var(--am-border-radius)` |
| `--am-input-color` | Text color | `var(--am-color-text)` |
| `--am-input-placeholder-color` | Placeholder color | `var(--am-color-text-placeholder)` |
| `--am-input-background` | Background color | `var(--am-color-bg-container)` |
| `--am-input-border-color` | Border color | `var(--am-color-border)` |
| `--am-input-active-border-color` | Border and caret color when focused | `var(--am-color-primary)` |
| `--am-input-filled-background` | Background color of the `filled` variant | `var(--am-color-fill-tertiary)` |
| `--am-input-affix-color` | Prefix / suffix color | `var(--am-color-text-tertiary)` |
| `--am-input-affix-gap` | Gap between the prefix / suffix and the input area | `var(--am-margin-xs)` |
| `--am-input-clear-size` | Clear icon size | `16px` |
| `--am-input-search-height` | Search bar height | `36px` |
| `--am-input-search-border-radius` | Search bar border radius | `999px` (`round`) |
| `--am-input-search-gap` | Gap between the search bar and the button | `var(--am-margin-sm)` |
| `--am-input-search-action-color` | Search button color | `var(--am-color-primary)` |
| `--am-otp-cell-size` | OTP cell size | `var(--am-control-height-lg)` |
| `--am-otp-gap` | Gap between OTP cells | `var(--am-margin-xs)` |
| `--am-otp-font-size` | OTP font size | `var(--am-font-size-heading-3)` |
| `--am-otp-border-radius` | OTP cell border radius | `var(--am-border-radius)` |
| `--am-otp-active-border-color` | Border and caret color of the active OTP cell | `var(--am-color-primary)` |

## Differences from PC

- The deprecated `addonBefore` / `addonAfter`, `bordered` and `Input.Group` are not supported (use `Space.Compact` and `variant`), neither are `htmlSize` and `prefixCls`.
- Undeclared attributes (`class`, `style`, `data-*`) land on the root node instead of the native input; native attributes are passed with named props: `minlength`, `pattern`, `autocapitalize`, `autocorrect`, `spellcheck`, `tabindex`, `name`, `id` ...
- The object form of `allowClear` only supports `clearIcon` (no `disabled` / `tabIndex`); there is no global `input` / `textArea` / `inputSearch` config on ConfigProvider.
- `classes` / `styles` only support the object form, and have an extra `clear` key.
- Adds `align`, `clearTrigger`, `enterkeyhint`, `name` and the `input` event; the clear button is only shown when focused and non-empty by default (`clearTrigger="always"` matches PC); characters are counted as user-perceived characters by default.
- `TextArea` has no drag resizing and no `mousedown` event, `resize` only fires when `autoSize` changes the height; it additionally exposes `select()`, `setSelectionRange()` and `textArea`.
- `InputSearch` is a mobile search bar: `filled` capsule shape by default, `allowClear` enabled, a search icon inside the field (`searchIcon` drives it too), and `enterButton` is a text-style button instead of a primary one; `type` is fixed to `search`; adds `showCancel`, `cancelText`, `round`, the `cancel` event and the `cancel` semantic key; it blurs automatically after searching with Enter to dismiss the keyboard.
- `visibilityToggle` of `InputPassword` only supports `boolean` (use `v-model:icon-visible` for controlled visibility), `action="hover"` is not supported.
- `InputOTP` is driven by a single native input (`autocomplete="one-time-code"`, supports SMS code autofill and paste), so `type` is not supported and `inputMode` defaults to `'numeric'`; adds `name`, `id`, the `blur` event and the `blur()` method.
