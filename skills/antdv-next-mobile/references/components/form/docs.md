---
title: Form
description: A form with data collection, validation and submission, presented as mobile cells.
---

## When To Use

- When you need to create an instance or collect information.
- When you need to validate fields in certain rules.

The API is aligned with `Form` of Antdv Next: validation is driven by `model` + `rules`, `FormItem` is bound to a field through `name`, and instance methods such as `validate` / `resetFields` / `setFieldsValue` keep the same names. On mobile a `FormItem` is rendered as a cell row (separated by hairlines, with the error message below the control), and input components inside a form use the `borderless` variant by default.

## Examples

| Demo | Path |
| --- | --- |
| Login form | demo/basic.md |
| Validation | demo/validate.md |
| Vertical layout | demo/layout.md |
| Card mode | demo/card.md |
| With pickers | demo/picker.md |
| More fields and disabled | demo/fields.md |
| Clickable cells | demo/clickable.md |
| Instance methods | demo/methods.md |
| useForm, tooltip and cross field rules | demo/use-form.md |

## API

### Form Props

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| model | Form data object (a reactive object), validation, reset and `finish` all rely on it | `Record<string, any>` | - |
| rules | Form-level validation rules, organized by field name, nested paths are supported; merged with the `rules` of `FormItem` | `FormRulesMap` | - |
| name | Form name, used as the prefix of the field `id` | `string` | - |
| layout | Form layout | `'horizontal' \| 'vertical'` | `'horizontal'` |
| labelAlign | Alignment of the label in horizontal layout. `'left'` / `'right'` are deprecated aliases of `'start'` / `'end'`, kept for PC compatibility | `'start' \| 'end'` | `'start'` |
| labelWidth | Width of the label in horizontal layout | `number \| string` | `5.6em` |
| labelWrap | Whether the label text wraps (truncated with an ellipsis by default) | `boolean` | `false` |
| colon | Whether to show a colon after the label in horizontal layout | `boolean` | `false` |
| contentAlign | Alignment of the control area | `'start' \| 'end'` | `'start'` |
| disabled | Disable all components inside the form | `boolean` | `false` |
| size | Size of the components inside the form | `'small' \| 'middle' \| 'large'` | - |
| variant | Variant of the components inside the form | `'outlined' \| 'filled' \| 'borderless' \| 'underlined'` | `'borderless'` |
| requiredMark | Required mark. `'optional'` marks the optional items instead; a function receives the label node and returns the whole label content | `boolean \| 'optional' \| ((labelNode: any, info: { required: boolean }) => any)` | `true` |
| validateTrigger | When fields trigger validation, `false` means validating only on submit / manual calls | `'change' \| 'blur' \| ('change' \| 'blur')[] \| false` | `'change'` |
| validateMessages | Validation message templates, override the defaults of the locale, variables such as `${label}` and `${min}` are supported; every entry is a string or a function returning one | `FormValidateMessages` | - |
| scrollToFirstError | Scroll to the first error field after a failed submit | `boolean \| { behavior?, block?, focus? }` | `false` |
| feedbackIcons | Custom status icons of `hasFeedback`; a status that is not returned keeps the built-in icon, `false` hides it | `(itemStatus: { status, errors?, warnings? }) => { success?, warning?, error?, validating? }` | - |
| tooltip | Defaults of the label tooltip of every `FormItem` | `PopoverProps & { icon?: VueNode }` | - |
| preserve | Keep the value of a field in `model` after it was unmounted | `boolean` | `true` |
| clearOnDestroy | Delete every key of `model` when the form is unmounted | `boolean` | `false` |
| validateOnRuleChange | Validate again when `rules` changed | `boolean` | `false` |
| mode | Display mode, `card` is an inset card with rounded corners | `'default' \| 'card'` | `'default'` |
| header | Title above the form items, the same-named slot takes precedence | `VueNode` | - |
| footer | Area below the form items (usually holds the submit button), the same-named slot takes precedence | `VueNode` | - |
| autocomplete | `autocomplete` of the native `form` | `string` | - |
| rootClass | Class name of the root node | `string` | - |
| classes | Semantic structure class names | `Record<'root' \| 'header' \| 'body' \| 'footer' \| 'item' \| 'label' \| 'content' \| 'help' \| 'helpItem' \| 'extra', string>` | - |
| styles | Semantic structure styles | `Record<'root' \| 'header' \| 'body' \| 'footer' \| 'item' \| 'label' \| 'content' \| 'help' \| 'helpItem' \| 'extra', CSSProperties>` | - |

### Form Events

| Event | Description | Type |
| --- | --- | --- |
| finish | Triggered after the form is submitted and validation passes | `(values: Record<string, any>) => void` |
| finishFailed | Triggered after the form is submitted and validation fails | `({ values, errorFields, message, outOfDate }) => void` |
| submit | Triggered when the form is submitted (before validation) | `(event: Event) => void` |
| reset | Triggered when the form is reset natively (`htmlType="reset"`), `resetFields` runs afterwards | `(event: Event) => void` |
| validate | Triggered after any field has been validated | `(name: (string \| number)[], status: boolean, errors: string[] \| null) => void` |
| valuesChange | Triggered when a field value changes: user input, `setFieldValue` / `setFieldsValue` / `setFields` (with a `value`) and direct changes of `model` all count, `resetFields` does not. An instance method fires it once per call, synchronously, with what was written as `changedValues` | `(changedValues, values) => void` |
| fieldsChange | Triggered when the value or the validation state of a field changes | `(changedFields: FormFieldData[], allFields: FormFieldData[]) => void` |

### Form Slots

| Slot | Description |
| --- | --- |
| default | Form items |
| header | Header area, takes precedence over the `header` prop |
| footer | Footer area, takes precedence over the `footer` prop |

### Form Methods

| Method | Description | Type |
| --- | --- | --- |
| validate / validateFields | Validate and get the field values, fields can be specified; rejects with `{ values, errorFields, message, outOfDate }` on failure. `recursive` also validates every field below the given paths | `(nameList?: NamePath[], options?: ValidateOptions) => Promise<Values>`<br>`(options?: ValidateOptions) => Promise<Values>`<br>`ValidateOptions = { validateOnly?: boolean, dirty?: boolean, recursive?: boolean }` |
| resetFields | Reset fields to their initial values and clear the validation status | `(nameList?: NamePath[]) => void` |
| clearValidate | Clear the validation status | `(nameList?: NamePath[]) => void` |
| scrollToField | Scroll to the position of the field | `(name: NamePath, options?: boolean \| { behavior?, block?, focus? }) => void` |
| focusField | Focus the control of the field | `(name: NamePath) => void` |
| getFieldValue | Get the value of a field | `(name: NamePath) => any` |
| getFieldsValue | Get the values of a set of fields, see [getFieldsValue](#get-fields-value) | `(nameList?: NamePath[] \| true, filterFunc?: FilterFunc) => Values`<br>`(config: { filter?: FilterFunc }) => Values` |
| setFieldValue | Set the value of a field. A path containing `__proto__` / `constructor` / `prototype` is ignored | `(name: NamePath, value: any) => void` |
| setFieldsValue | Set the values of a set of fields. Plain objects are deep merged into `model` (siblings that are not given are kept), other values are cloned | `(values: Record<string, any>) => void` |
| setFields | Set the values and validation status of a set of fields | `(fields: { name, value?, errors?, warnings?, touched?, validating? }[]) => void` |
| getFieldError / getFieldWarning | Get the error / warning messages of a field | `(name: NamePath) => string[]` |
| getFieldsError | Get the error messages of a set of fields | `(nameList?: NamePath[]) => { name, errors, warnings }[]` |
| isFieldTouched | Whether the value of the field has changed | `(name: NamePath) => boolean` |
| isFieldsTouched | Whether any of the fields has changed, all of them when `allFieldsTouched` is `true` | `(nameList?: NamePath[] \| boolean, allFieldsTouched?: boolean) => boolean` |
| isFieldValidating | Whether the field is being validated | `(name: NamePath) => boolean` |
| isFieldsValidating | Whether any of the fields is being validated | `(nameList?: NamePath[]) => boolean` |
| submit | Submit the form, same as clicking the `submit` button | `() => void` |
| nativeElement | The native `form` element | `HTMLFormElement` |

> `NamePath` is `string | number | (string | number)[]`.

#### getFieldsValue

| Call | Returns |
| --- | --- |
| `getFieldsValue()` | The values of every registered field |
| `getFieldsValue(true)` | The whole `model` (including fields that are not registered) |
| `getFieldsValue(nameList)` | The values of the given paths; a parent path is narrowed to the registered fields below it, a path without registered fields reads `model` directly |
| `getFieldsValue(nameList \| true, filterFunc)` / `getFieldsValue({ filter })` | Only the fields whose `filter(meta)` is truthy, `meta` is `{ name, touched, validating, validated, errors, warnings }` and `null` for a path that is not registered. E.g. `getFieldsValue({ filter: meta => !!meta?.touched })` returns the changed fields only |

### Static Methods

| Method | Description | Type |
| --- | --- | --- |
| Form.useForm | Creates a form instance before the form is mounted. Binding (by priority): `<am-form :ref="form">`; `useForm('login')` matches `<am-form name="login">`; unnamed instances are bound to the descendant forms in declaration order. The result is a lazy proxy, do not destructure it | `(name?: string) => FormHookInstance` |
| Form.useFormInstance | Returns the instance of the closest `Form`, only usable in components inside a `Form` | `() => FormInstance` |

Both are also named exports: `import { useForm, useFormInstance } from '@antdv-next/mobile'`.

### FormItem Props

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| name | Path of the field in `model`, e.g. `'name'` or `['user', 'name']` | `NamePath` | - |
| label | Label text, the same-named slot takes precedence | `VueNode` | - |
| rules | Validation rules, see [Rule](#rule) | `FormRule[]` | - |
| required | Required style. Generated from the validation rules when not set | `boolean` | - |
| help | Prompt message, shown instead of the validation message once set, the same-named slot takes precedence | `VueNode` | - |
| extra | Extra prompt message, the same-named slot takes precedence | `VueNode` | - |
| validateStatus | Set the validation status manually | `'success' \| 'warning' \| 'error' \| 'validating'` | - |
| hasFeedback | Show the validation status icon at the end of the control, `{ icons }` customizes the icons (wins over the `feedbackIcons` of Form) | `boolean \| { icons: FormFeedbackIcons }` | `false` |
| tooltip | Question mark after the label that shows a bubble on tap. An object is passed to `Popover` (`title` is the bubble content), `icon` replaces the question mark; the same-named slot takes precedence | `VueNode \| (PopoverProps & { icon?: VueNode })` | - |
| preserve | Keep the value in `model` after the item was unmounted | `boolean` | Inherits from Form |
| validateTrigger | When the field triggers validation | `'change' \| 'blur' \| ('change' \| 'blur')[] \| false` | Inherits from Form |
| validateFirst | Stop validating the remaining rules once a rule fails, `'parallel'` validates in parallel | `boolean \| 'parallel'` | `false` |
| validateDebounce | Debounce time (ms) of validation triggered by `change` / `blur` | `number` | - |
| messageVariables | Variables of the validation templates, `label` defaults to the `label` prop | `Record<string, string>` | - |
| noStyle | Render the control only, without the cell; validation messages are shown on the nearest parent `FormItem` | `boolean` | `false` |
| hidden | Hide the item (it still takes part in validation and submission) | `boolean` | `false` |
| layout | Override the `layout` of Form | `'horizontal' \| 'vertical'` | Inherits from Form |
| labelAlign | Overrides the `labelAlign` of Form | `'start' \| 'end'` (`'left'` / `'right'` accepted) | Inherits from Form |
| labelWidth | Override the `labelWidth` of Form | `number \| string` | Inherits from Form |
| colon | Override the `colon` of Form | `boolean` | Inherits from Form |
| contentAlign | Override the `contentAlign` of Form | `'start' \| 'end'` | Inherits from Form |
| id | `id` of the control, generated from `name` by default | `string` | - |
| clickable | Make the whole row clickable (with press feedback) | `boolean` | `false` |
| arrow | Arrow at the end of the row, a custom node is also accepted, the same-named slot takes precedence | `boolean \| VueNode` | Same as `clickable` |
| rootClass | Class name of the root node | `string` | - |
| classes | Semantic structure class names | `Record<'root' \| 'label' \| 'content' \| 'help' \| 'helpItem' \| 'extra', string>` | - |
| styles | Semantic structure styles | `Record<'root' \| 'label' \| 'content' \| 'help' \| 'helpItem' \| 'extra', CSSProperties>` | - |

### FormItem Events

| Event | Description | Type |
| --- | --- | --- |
| click | Triggered when the cell is clicked | `(event: MouseEvent) => void` |

### FormItem Slots

| Slot | Description |
| --- | --- |
| default | The control |
| label | Label, takes precedence over the `label` prop |
| tooltip | Content of the label tooltip, takes precedence over the `tooltip` prop |
| help | Prompt message, takes precedence over the `help` prop |
| extra | Extra prompt, takes precedence over the `extra` prop |
| arrow | Custom arrow, takes precedence over the `arrow` prop |

### FormItem Methods

| Method | Description | Type |
| --- | --- | --- |
| validate | Validate this field, rejects on failure | `(options?: ValidateOptions) => Promise<void>` |
| clearValidate | Clear the validation status of this field | `() => void` |
| resetField | Reset to the initial value and clear the validation status | `() => void` |
| nativeElement | Root element of the cell (`undefined` with `noStyle`) | `HTMLElement` |

### Rule

A `FormRule` is a rule object, or a function that receives the form instance and returns one (called on every validation, for cross field rules): `(form: FormInstance) => RuleObject`.

| Property | Description | Type |
| --- | --- | --- |
| type | Type of the value | `'string' \| 'number' \| 'boolean' \| 'integer' \| 'float' \| 'array' \| 'object' \| 'enum' \| 'date' \| 'url' \| 'hex' \| 'email' \| 'tel' \| 'regexp' \| 'method'` |
| required | Whether the field is required | `boolean` |
| message | Error message, the template of the locale is used when not set. A function is called while rendering, so reactive data (i18n ...) updates the message without validating again; `getFieldError` and friends then return the function itself | `string \| Component \| (() => VueNode)` |
| len / min / max | Limit of the length (string, array) or the value (number) | `number` |
| pattern | Regular expression validation | `RegExp` |
| enum | Enum values, requires `type: 'enum'` | `any[]` |
| whitespace | Treat a value with only whitespace as an error, requires `type: 'string'` | `boolean` |
| transform | Transform the value before validation | `(value) => any` |
| validator | Custom validation, returns a Promise, the `Error.message` of the rejection is used as the error message; calling `callback(error?)` works too | `(rule, value, callback) => Promise<void \| any> \| void` |
| warningOnly | Warning only, does not block submission | `boolean` |
| trigger / validateTrigger | When this rule is triggered | `'change' \| 'blur' \| ('change' \| 'blur')[]` |
| defaultField | Rule of each element when `type: 'array'` | `Rule` |

### Custom form controls

A custom control only needs to support `v-model:value`; `FormItem` watches the corresponding field in `model` and triggers `change` validation. Use `useFormItemInputContext` when you need `blur` validation, the validation status or the `id`:

```ts
import { useFormItemInputContext, useMergedStatus } from '@antdv-next/mobile'

const formItem = useFormItemInputContext()
const status = useMergedStatus(() => props.status) // 'error' | 'warning' | ...

formItem.onFieldChange() // call after the value changed
formItem.onFieldBlur() // call on blur / after the popup closed
formItem.id.value // control id
```

## Design Token

Customize through `theme.components.Form` of `ConfigProvider`, or override the CSS variables directly.

| Token | Description | Default |
| --- | --- | --- |
| `--am-form-background` | Background color of form items | `var(--am-color-bg-container)` |
| `--am-form-font-size` | Font size | `var(--am-font-size-lg)` |
| `--am-form-label-width` | Label width in horizontal layout | `5.6em` |
| `--am-form-label-color` | Label color | `var(--am-color-text)` |
| `--am-form-label-gap` | Gap between the label and the control | `var(--am-padding-sm)` |
| `--am-form-item-padding-block` | Vertical padding of form items | `9px` |
| `--am-form-item-padding-inline` | Horizontal padding of form items | `var(--am-padding)` |
| `--am-form-item-content-min-height` | Minimum height of the control area | `30px` |
| `--am-form-item-active-background` | Pressed background color of clickable form items | `var(--am-color-fill-tertiary)` |
| `--am-form-explain-font-size` | Font size of validation / prompt messages | `var(--am-font-size-sm)` |
| `--am-form-header-color` | Header color | `var(--am-color-text-tertiary)` |
| `--am-form-card-radius` | Border radius in card mode | `var(--am-border-radius-lg)` |
| `--am-form-card-margin` | Side margin in card mode | `var(--am-margin-sm)` |

## Differences from PC

- `FormItem` is rendered as a mobile cell: separated by hairlines, label on the left (or on top), error message below the control. There is no `inline` layout and no grid (`labelCol` / `wrapperCol`); use `labelWidth` to control the label width.
- Added `mode="card"`, `header` / `footer` and `contentAlign`; `FormItem` gains `clickable`, `arrow`, the `click` event, `classes` / `styles` and the instance methods `validate` / `clearValidate` / `resetField` / `nativeElement`; the semantic structure of Form also has `header` / `body` / `footer` / `item`.
- `variant` defaults to `'borderless'` (`'outlined'` on PC), `colon` defaults to `false`, and `labelAlign` defaults to `'start'`.
- `tooltip` is built on `Popover` and opens when the question mark is tapped (a hover `Tooltip` on PC), the object form takes `PopoverProps`; the `tooltip` slot only provides the bubble content.
- `scrollToFirstError` / `scrollToField` use the native `scrollIntoView` and only support `behavior` / `block` / `focus`; they scroll to the middle of the screen and do not focus by default (to avoid opening the keyboard), enable focusing with `{ focus: true }`.
- `validateTrigger` only supports `change` / `blur` (no `focus`); `FormItem` talks to the control through `useFormItemInputContext` instead of cloning its child, so there is no `getFieldInstance` and native controls handle `id` and `blur` themselves.
- `valuesChange` fires once per call, synchronously, for a write through `setFieldValue` / `setFieldsValue` / `setFields` (even when a parent or a child path is written and several registered fields are affected); `isFieldsTouched(true)` means "every field has changed".
- `classes` / `styles` only take the object form; `prefixCls`, `htmlFor`, the `trigger` of `FormItem` and the `form` global config of `ConfigProvider` are not supported (validation templates can be set globally through the locale).
