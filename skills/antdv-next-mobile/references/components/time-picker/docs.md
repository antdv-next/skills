---
title: TimePicker
description: Select a point in time with wheels.
---

## When To Use

Use it when the user needs to enter a time (alarm, business hours, appointment slot). To select a time range, use `TimePicker.RangePicker`; to select a date at the same time, use `showTime` of [DatePicker](../date-picker/docs.md).

The API is aligned with `TimePicker` of Antdv Next: `value` sends and receives dayjs objects by default, and strings once `valueFormat` is set; `format` determines both the display format and the wheel columns.

## Examples

| Demo | Path |
| --- | --- |
| Basic usage | demo/basic.md |
| Format and step | demo/format.md |
| 12-hour clock | demo/12hours.md |
| Value format | demo/value-format.md |
| Disabled time | demo/disabled-time.md |
| Time range (RangePicker) | demo/range.md |
| Custom trigger | demo/custom-trigger.md |

## API

### TimePicker

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| value (v-model) | The committed time | `Dayjs \| string \| null` | - |
| defaultValue | Default time (uncontrolled) | `Dayjs \| string \| null` | - |
| valueFormat | Format of the bound value, strings in this format are sent and received once set, e.g. `HH:mm` | `string` | - |
| format | Display format, also determines the wheel columns: `HH:mm:ss`, `HH:mm`, `h:mm a`, etc. | `string` | `'HH:mm:ss'` |
| use12Hours | Use the 12-hour clock, the default format becomes `h:mm:ss a` | `boolean` | `false` |
| hourStep | Interval between hour options | `number` | `1` |
| minuteStep | Interval between minute options | `number` | `1` |
| secondStep | Interval between second options | `number` | `1` |
| showHour | Whether to show the hour column | `boolean` | `true` |
| showMinute | Whether to show the minute column | `boolean` | `true` |
| showSecond | Whether to show the second column | `boolean` | `true` |
| disabledTime | Times that cannot be selected, the corresponding options are grayed out and skipped | `(date: Dayjs) => { disabledHours?: () => number[], disabledMinutes?: (hour) => number[], disabledSeconds?: (hour, minute) => number[] }` | - |
| hideDisabledOptions | Hide the disabled hour / minute / second options instead of graying them out | `boolean` | `false` |
| defaultOpenValue | The time the wheels rest on by default when there is no value | `Dayjs \| string` | Current time |
| filter | Filter or reorder the options of a column | `(type: 'hour' \| 'minute' \| 'second' \| 'meridiem', options: PickerOption[]) => PickerOption[]` | - |
| renderLabel | Customize the option text | `(type, value: number) => string \| number` | - |
| open (v-model) | Whether the popup is open | `boolean` | - |
| defaultOpen | Whether the popup is open by default | `boolean` | `false` |
| placeholder | Placeholder text | `string` | `'Select time'` |
| title | Popup title, the same-named slot takes precedence | `VueNode` | - |
| okText | Text of the confirm button | `string` | `'OK'` |
| cancelText | Text of the cancel button | `string` | `'Cancel'` |
| disabled | Whether the component is disabled | `boolean` | `false` |
| allowClear | Show a clear icon when there is a value. The object form customises the icon | `boolean \| { clearIcon?: VueNode, disabled?: boolean, label?: string }` | `false` |
| status | Validation status, only `error` / `warning` change the style of the trigger | `'error' \| 'warning' \| 'success' \| 'validating'` | - |
| variant | Variant, defaults to `borderless` inside a form | `'outlined' \| 'filled' \| 'borderless' \| 'underlined'` | `'outlined'` |
| size | Size of the trigger | `'small' \| 'middle' \| 'large'` | `'middle'` |
| trigger | Whether to render the built-in trigger | `boolean` | `true` |
| prefix | Prefix of the trigger. The same-named slot takes precedence | `VueNode` | - |
| suffix | Suffix of the trigger. The same-named slot takes precedence; `null` / `false` hides it | `VueNode \| ((info: { open: boolean, loading: boolean }) => VueNode)` | Arrow icon |
| ~~suffixIcon~~ | Deprecated, use `suffix` | `VueNode` | - |
| renderExtraFooter | Extra content at the bottom of the popup. The same-named slot takes precedence | `VueNode \| ((mode: 'time') => VueNode)` | - |
| itemHeight | Option height (px) | `number` | `40` |
| visibleItemCount | Number of visible options | `number` | `5` |
| virtual | Virtual scrolling: each column only renders options near the visible area, so only a few dozen nodes are mounted even with tens of thousands of options; renders all options when `false`. Follows `virtual` of `ConfigProvider` when unset | `boolean` | `true` |
| getContainer | Mount node of the popup, `false` renders in place | `string \| HTMLElement \| (() => HTMLElement) \| false` | `document.body` |
| glass | Turn glass on (`true`) or off (`false`) for this component only; follows [`theme.token.glass`](../../docs/customize-theme.md) when not set | `boolean` | - |
| zIndex | z-index of the popup | `number` | - |
| maskClosable | Whether clicking the mask closes the popup (treated as cancel) | `boolean` | `true` |
| destroyOnHidden | Destroy the popup content when closed | `boolean` | `false` |
| id | The id of the trigger, defaults to the field id inside a form | `string` | - |
| rootClass | Class name of the root elements of the trigger and the popup | `string` | - |
| classes | Semantic structure class names. `popup` also accepts `{ root, header, title, content, item, footer }` for the parts of the popup | `Record<'root' \| 'prefix' \| 'content' \| 'placeholder' \| 'suffix' \| 'clear' \| 'popup', string>` | - |
| styles | Semantic structure styles. `popup` also accepts `{ root, header, title, content, item, footer }` for the parts of the popup | `Record<'root' \| 'prefix' \| 'content' \| 'placeholder' \| 'suffix' \| 'clear' \| 'popup', CSSProperties>` | - |

### TimePicker.RangePicker

`TimePicker.RangePicker` (`<am-time-range-picker>`, named export `TimeRangePicker`) selects a time range in one bottom popup with a "Start / End" tab pair. It behaves like [DatePicker.RangePicker](../date-picker/docs.md): tapping the start or the end part of the trigger opens that tab, the end never goes before the start, and "OK" commits both sides together.

Apart from the table below, the props (`format`, `valueFormat`, `use12Hours`, the steps, the column switches such as `showHour`, `hideDisabledOptions`, `filter`, `renderLabel`, `prefix`, `suffix`, `renderExtraFooter`, the popup and semantic props ...) are the same as TimePicker.

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| value (v-model) | The committed `[start, end]`, an empty side is `null` | `[Dayjs \| string \| null, Dayjs \| string \| null] \| null` | - |
| defaultValue | Default range (uncontrolled) | Same as `value` | - |
| disabledTime | Times that cannot be selected. `range` is the side whose wheels are shown, `info.from` the chosen start while the end is being selected | `(date: Dayjs, range: 'start' \| 'end', info: { from?: Dayjs }) => DisabledTimes` | - |
| defaultOpenValue | The time the wheels rest on when there is no value, one per side if needed | `Dayjs \| string \| [Dayjs \| string, Dayjs \| string]` | Current time |
| placeholder | Placeholders of the start and the end | `[string, string]` | `['Start', 'End']` |
| separator | Separator between the two sides of the trigger. The same-named slot takes precedence | `VueNode` | Arrow icon |
| allowEmpty | Allow a side to stay empty: a side without a value whose tab was never opened is committed as `null` | `boolean \| [boolean, boolean]` | `false` |
| disabled | Disable the field, or one side of it with `[start, end]` (a disabled side keeps its value) | `boolean \| [boolean, boolean]` | `false` |

### Events

| Event | Description | Type |
| --- | --- | --- |
| change | Triggered when the committed value changes (confirm or clear) | `(time: Dayjs \| string \| null, timeString: string) => void` |
| ok | Triggered when the confirm button is clicked | `(time: Dayjs \| string) => void` |
| confirm | Triggered together with `ok`, with the formatted string in addition | `(time: Dayjs \| string, timeString: string) => void` |
| cancel | Triggered when the cancel button or the mask is clicked | `() => void` |
| calendarChange | Triggered when a wheel settles on a new option, the value is not yet committed at this point. For RangePicker `info.range` is the side that changed | `(time: Dayjs \| string, timeString: string, info: { range?: 'start' \| 'end' }) => void` |
| select | Triggered together with `calendarChange` (not available on RangePicker) | `(time: Dayjs \| string, timeString: string) => void` |
| openChange | Triggered when the popup opens / closes | `(open: boolean) => void` |
| clear | Triggered when the clear icon is clicked | `() => void` |

RangePicker has the same events, with `time` being `[start, end]` and `timeString` being `[string, string]`.

### Slots

| Slot | Description | Params |
| --- | --- | --- |
| default | Custom trigger, replaces the built-in input box. RangePicker adds `labels: [string, string]` and `toggle` takes a second `range` argument | `{ open, value, label, disabled, toggle }` |
| title | Popup title | - |
| prefix | Prefix of the trigger | - |
| suffix | Suffix of the trigger | `{ open, loading }` |
| ~~suffixIcon~~ | Deprecated, use `suffix` | - |
| separator | RangePicker only: separator between the two sides of the trigger | - |
| header | Content between the title bar (the tabs for RangePicker) and the wheels | - |
| footer | Content below the wheels | - |
| renderExtraFooter | Extra content at the bottom of the popup | `{ mode: 'time' }` |

### Methods

| Method | Description | Type |
| --- | --- | --- |
| toggle | Toggle the popup, the target state can be passed in. RangePicker takes `range` to choose the tab to open on | `(open?: boolean, range?: 'start' \| 'end') => void` |
| focus | Focus the trigger | `(options?: FocusOptions) => void` |
| blur | Remove focus from the trigger | `() => void` |
| nativeElement | Root element of the trigger, `null` with a custom trigger or `trigger=false` (`focus` / `blur` do nothing then) | `HTMLElement \| null` |

## Design Token

TimePicker has no component tokens of its own: for the trigger and popup variables, see [Picker](../picker/docs.md); for the wheel variables, see [PickerView](../picker-view/docs.md).

## Differences from PC

- A bottom popup with wheels replaces the dropdown panel and the trigger does not accept manual input. The value is committed after tapping "OK" (equivalent to `needConfirm` always being `true`), so there is no `needConfirm`, `changeOnScroll`, `showNow`, `inputReadOnly`, `previewValue`, `placement`, `cellRender`, `components` or `locale`, and no millisecond column; `format` only accepts a string.
- Events: `ok` and `calendarChange` are the same as PC; `confirm` (`ok` plus the string), `cancel` and `update:open` are mobile additions, and `select` carries an extra `timeString`. There are no `focus`, `blur`, `keydown` or `panelChange` events; native `focus` / `blur` listeners can be put on the component directly.
- `TimePicker.RangePicker` keeps the end at or after the start and has no `order` (overnight ranges such as 22:00 ~ 06:00 are not supported); `allowEmpty` means "a side without a value whose tab was never opened stays empty"; `id: { start, end }` is not supported.
- `allowClear` defaults to `false` (the clear icon takes the place of the arrow), and its object form has no `tabIndex`.
- The default `suffix` is an arrow icon instead of a clock icon; `suffix` additionally accepts a function / slot params `{ open, loading }`.
- `classes` / `styles` only accept objects, not the function form; the text part of the trigger is `content` (`input` on PC), `placeholder` and `clear` are added; the parts of `popup` are `root`, `header`, `title`, `content`, `item` and `footer`, there is no `container`.
- The popup container uses `getContainer` (consistent with Popup), `getPopupContainer` is not supported.
- `size` is `'small' | 'middle' | 'large'`, `medium` is not accepted.
- Mobile-only props are added: `title`, `okText`, `cancelText`, `trigger`, `filter`, `renderLabel`, `itemHeight`, `visibleItemCount`, `virtual`, `zIndex`, `maskClosable`, `destroyOnHidden`; so are the `default` (custom trigger), `title`, `header` and `footer` slots and the `toggle` method.
