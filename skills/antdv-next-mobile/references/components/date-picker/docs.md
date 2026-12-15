---
title: DatePicker
description: Select a year, month, day, time and other date information with wheels.
---

## When To Use

- When the user needs to enter a date (birthday, ID expiry date, appointment time, etc.).
- When a date range has to be selected, use `DatePicker.RangePicker`.
- When you want to see a whole month calendar at a glance, use [Calendar](../calendar/docs.md).

The API is aligned with `DatePicker` in Antdv Next: `value` takes and emits [dayjs](https://day.js.org/) objects by default, and formatted strings once `valueFormat` is set; `picker` switches the granularity and `showTime` adds time columns. On mobile, bottom wheels replace the calendar panel, and the value is only committed after tapping "OK".

## Examples

| Demo | Path |
| --- | --- |
| Basic usage | demo/basic.md |
| Picker granularity | demo/picker.md |
| Date and time | demo/show-time.md |
| Selectable range and disabled dates | demo/range.md |
| Value format | demo/value-format.md |
| Filter options and custom labels | demo/filter.md |
| Preset shortcuts | demo/presets.md |
| Custom trigger | demo/custom-trigger.md |
| Inline view DatePickerView | demo/view.md |
| Date range with RangePicker | demo/range-basic.md |
| Range precision and format | demo/range-picker.md |
| Range limits, empty and disabled sides | demo/range-limit.md |
| Limit the span and default times | demo/range-span.md |
| Range: form and custom trigger | demo/range-form.md |

## API

### DatePicker Props

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| value (v-model) | The committed date | `Dayjs \| string \| null` | - |
| defaultValue | Default date (uncontrolled) | `Dayjs \| string \| null` | - |
| valueFormat | Format of the bound value. Once set, `value`, `defaultValue`, `minDate` and `maxDate` accept strings in this format and `change` returns a string in the same format | `string` | - |
| picker | Picker granularity | `'date' \| 'month' \| 'year' \| 'quarter' \| 'week' \| 'time'` | `'date'` |
| showTime | Add time selection (only with `picker="date"`); an object configures the time columns | `boolean \| DatePickerShowTime` | `false` |
| format | Display format of the trigger, see [dayjs format](https://day.js.org/docs/en/display/format); a function is also accepted | `string \| ((value: Dayjs) => string)` | See below |
| minDate | The minimum selectable date | `Dayjs \| string` | Ten years ago |
| maxDate | The maximum selectable date | `Dayjs \| string` | Ten years later |
| disabledDate | Dates that cannot be selected; the matching options are grayed out and skipped | `(current: Dayjs, info: { type: DatePickerMode }) => boolean` | - |
| disabledTime | Times that cannot be selected | `(date: Dayjs) => { disabledHours?, disabledMinutes?, disabledSeconds? }` | - |
| defaultPickerValue | The date the wheels rest on by default when there is no value | `Dayjs \| string` | Current time |
| use12Hours | Use the 12-hour clock | `boolean` | `false` |
| hourStep | Interval between hour options | `number` | `1` |
| minuteStep | Interval between minute options | `number` | `1` |
| secondStep | Interval between second options | `number` | `1` |
| hideDisabledOptions | Hide the hour / minute / second options disabled by `disabledTime` instead of graying them out | `boolean` | `false` |
| presets | Shortcuts above the wheels. Tapping one moves the wheels to that date; the value is still committed with "OK" | `{ label: VueNode, value: Dayjs \| string \| (() => Dayjs \| string) }[]` | - |
| renderExtraFooter | Extra content at the bottom of the popup; the same-named slot takes precedence. The function receives `picker` | `VueNode \| ((mode: DatePickerMode) => VueNode)` | - |
| filter | Filter or reorder the options of a column | `(type: DatePickerColumnType, options: PickerOption[]) => PickerOption[]` | - |
| renderLabel | Custom option text; by default the unit from the locale is appended (e.g. `2024年` in zh-CN) | `(type: DatePickerColumnType, value: number) => string \| number` | - |
| open (v-model) | Whether the popup is open | `boolean` | - |
| defaultOpen | Whether the popup is open by default | `boolean` | `false` |
| placeholder | Placeholder text | `string` | `'Select date'` |
| title | Title of the popup; the same-named slot takes precedence | `VueNode` | - |
| okText | Text of the confirm button | `string` | `'OK'` |
| cancelText | Text of the cancel button | `string` | `'Cancel'` |
| disabled | Whether it is disabled | `boolean` | `false` |
| allowClear | Show a clear icon when there is a value; the object form customizes the icon | `boolean \| { clearIcon?: VueNode, disabled?: boolean, label?: string }` | `false` |
| status | Validation status; only `error` / `warning` are styled | `'error' \| 'warning' \| 'success' \| 'validating' \| ''` | - |
| variant | Variant; defaults to `borderless` inside a form | `'outlined' \| 'filled' \| 'borderless' \| 'underlined'` | `'outlined'` |
| size | Size of the trigger | `'small' \| 'middle' \| 'large'` | `'middle'` |
| trigger | Whether to render the built-in trigger | `boolean` | `true` |
| prefix | Prefix of the trigger; the same-named slot takes precedence | `VueNode` | - |
| suffix | Suffix of the trigger; the same-named slot takes precedence, `null` / `false` hides it | `VueNode \| ((info: { open: boolean, loading: boolean }) => VueNode)` | Arrow icon |
| ~~suffixIcon~~ | Deprecated, use `suffix` | `VueNode` | - |
| itemHeight | Option height (px) | `number` | `40` |
| visibleItemCount | Number of visible options | `number` | `5` |
| virtual | Virtual scrolling: each column only renders the options near the visible area, so even tens of thousands of options mount just a few dozen nodes; `false` renders all options. Follows `virtual` of `ConfigProvider` when unset | `boolean` | `true` |
| getContainer | The node the popup is mounted to; `false` renders in place | `string \| HTMLElement \| (() => HTMLElement) \| false` | `document.body` |
| glass | Turn glass on (`true`) or off (`false`) for this component only; follows [`theme.token.glass`](../../docs/customize-theme.md) when not set | `boolean` | - |
| zIndex | The z-index of the popup | `number` | - |
| maskClosable | Whether tapping the mask closes the popup (treated as cancel) | `boolean` | `true` |
| destroyOnHidden | Destroy the popup content when closed | `boolean` | `false` |
| id | The id of the trigger; defaults to the field id inside a form | `string` | - |
| rootClass | Class name of the root elements of the trigger and the popup | `string` | - |
| classes | Semantic structure class names, see [Semantic structure](#semantic) | `Record<'root' \| 'prefix' \| 'content' \| 'placeholder' \| 'suffix' \| 'clear', string> & { popup?: string \| Record<'root' \| 'header' \| 'title' \| 'presets' \| 'content' \| 'item' \| 'footer', string> }` | - |
| styles | Semantic structure styles, see [Semantic structure](#semantic) | `Record<'root' \| 'prefix' \| 'content' \| 'placeholder' \| 'suffix' \| 'clear', CSSProperties> & { popup?: CSSProperties \| Record<'root' \| 'header' \| 'title' \| 'presets' \| 'content' \| 'item' \| 'footer', CSSProperties> }` | - |

The default value of `format` depends on `picker`:

| picker | Default format | Columns |
| --- | --- | --- |
| `date` | `YYYY-MM-DD` | Year, month, day |
| `date` + `showTime` | `YYYY-MM-DD HH:mm:ss` | Year, month, day, hour, minute, second |
| `month` | `YYYY-MM` | Year, month |
| `quarter` | `YYYY-[Q]Q` | Year, quarter |
| `week` | `GGGG-[W]WW` (ISO week) | Year, week |
| `year` | `YYYY` | Year |
| `time` | `HH:mm:ss` | Hour, minute, second, i.e. [TimePicker](../time-picker/docs.md) |

### DatePickerShowTime

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| format | Time format, decides which time columns are shown, e.g. `HH:mm` only shows hour and minute | `string` | `'HH:mm:ss'` |
| showHour / showMinute / showSecond | Control whether a single column is shown | `boolean` | `true` |
| use12Hours | Use the 12-hour clock | `boolean` | `false` |
| hourStep / minuteStep / secondStep | Option intervals, take precedence over the same-named outer props | `number` | `1` |
| hideDisabledOptions | Hide the disabled time options, takes precedence over the same-named outer prop | `boolean` | `false` |
| defaultOpenValue | The time the wheels open on when there is no value (the date still comes from `defaultPickerValue` or today): a dayjs object or a time string such as `00:00:00` / `23:59` (the `showTime.format` format is accepted too); RangePicker also accepts `[start, end]` | `Dayjs \| string \| [Dayjs \| string, Dayjs \| string]` | - |

### Semantic structure

| Name | Description |
| --- | --- |
| root | The trigger |
| prefix | Prefix of the trigger |
| content | Value / placeholder text of the trigger (`input` on PC) |
| placeholder | Added to `content` while the placeholder is shown |
| suffix | Suffix of the trigger |
| clear | The clear icon |
| popup | The bottom popup. A string / style object applies to the popup body; like PC it also accepts an object: `root` (popup body), `header` (title bar), `title`, `presets` (shortcut row), `content` (the wheels), `item` (a wheel option), `footer` (container of `renderExtraFooter`) |

### Events

| Event | Description | Type |
| --- | --- | --- |
| change | Triggered when the committed value changes (confirm or clear) | `(date: Dayjs \| string \| null, dateString: string) => void` |
| ok | Triggered when the confirm button is tapped | `(date: Dayjs \| string) => void` |
| confirm | Triggered together with `ok`, with the formatted string as well | `(date: Dayjs \| string, dateString: string) => void` |
| cancel | Triggered when the cancel button or the mask is tapped | `() => void` |
| calendarChange | Triggered when a wheel settles on a new option or a preset is tapped; the value is not committed yet | `(date: Dayjs \| string, dateString: string) => void` |
| select | Triggered together with `calendarChange` | `(date: Dayjs \| string, dateString: string) => void` |
| openChange | Triggered when the popup opens / closes | `(open: boolean) => void` |
| clear | Triggered when the clear icon is tapped | `() => void` |

### Slots

| Slot | Description | Params |
| --- | --- | --- |
| default | Custom trigger, replaces the built-in input | `{ open, value, label, disabled, toggle }` |
| title | Title of the popup | - |
| prefix | Prefix of the trigger | - |
| suffix | Suffix of the trigger | `{ open, loading }` |
| ~~suffixIcon~~ | Deprecated, use `suffix` | - |
| header | Content between the title bar and the wheels | - |
| footer | Content below the wheels (no padding) | - |
| renderExtraFooter | Extra content at the bottom of the popup | `{ mode }` |

### Methods

| Method | Description | Type |
| --- | --- | --- |
| toggle | Toggle the popup; a target state can be passed | `(open?: boolean) => void` |
| focus | Focus the trigger | `(options?: FocusOptions) => void` |
| blur | Remove focus from the trigger | `() => void` |
| nativeElement | Root element of the trigger; `null` with a custom trigger or `trigger=false` (`focus` / `blur` do nothing then) | `HTMLElement \| null` |

### DatePickerView

The inline wheel view, also available as `DatePicker.View`. It supports all the date-related props in the table above (`value`, `defaultValue`, `valueFormat`, `picker`, `showTime`, `format`, `minDate`, `maxDate`, `disabledDate`, `disabledTime`, `defaultPickerValue`, `use12Hours`, `hourStep`, `minuteStep`, `secondStep`, `hideDisabledOptions`, `filter`, `renderLabel`, `itemHeight`, `visibleItemCount`, `virtual`), plus `rootClass`, `classes` and `styles` of [PickerView](../picker-view/docs.md).

| Event | Description | Type |
| --- | --- | --- |
| change | Triggered when the wheels settle on a new date | `(date: Dayjs \| string, dateString: string) => void` |

### RangePicker

`DatePicker.RangePicker` (`<am-range-picker>`, named export `DateRangePicker`) selects a date range in a single bottom popup with two tabs, "Start / End", each showing a set of wheels. Tapping the start or the end part of the trigger opens the matching tab; the minimum of the end wheels follows the chosen start, and "OK" commits both sides together. To pick a range visually on a calendar you can also use `selection-mode="range"` of [Calendar](../calendar/docs.md).

It supports every date prop of DatePicker (`valueFormat`, `picker`, `showTime`, `format`, `minDate`, `maxDate`, `use12Hours`, `hourStep`, `minuteStep`, `secondStep`, `hideDisabledOptions`, `filter`, `renderLabel`, `itemHeight`, `visibleItemCount`, `virtual`) and the popup / trigger props (`open`, `defaultOpen`, `title`, `okText`, `cancelText`, `renderExtraFooter`, `allowClear`, `status`, `variant`, `size`, `trigger`, `prefix`, `suffix`, `getContainer`, `zIndex`, `maskClosable`, `destroyOnHidden`, `id`, `rootClass`, `classes`, `styles`). The following props differ:

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| value (v-model) | The committed range, `null` means that side is empty | `[Dayjs \| string \| null, Dayjs \| string \| null] \| null` | - |
| defaultValue | Default range (uncontrolled) | `[Dayjs \| string \| null, Dayjs \| string \| null] \| null` | - |
| placeholder | Placeholders of the start and the end | `[string, string]` | `['Start date', 'End date']` |
| separator | Separator between the two sides of the trigger, the same-named slot wins | `VueNode` | `<SwapRightOutlined />` |
| allowEmpty | Allow a side to stay empty: a side without a value whose tab was never opened is committed as `null` | `boolean \| [boolean, boolean]` | `false` |
| disabled | Whether disabled; pass a tuple to disable one side only, a disabled side keeps its value and its tab cannot be selected | `boolean \| [boolean, boolean]` | `false` |
| disabledDate | Dates that cannot be selected. `info.from` is the start chosen in this selection, given on the end wheels only | `(current: Dayjs, info: { type: DatePickerMode, from?: Dayjs }) => boolean` | - |
| disabledTime | Times that cannot be selected; `range` is the side being picked, `info.from` as above | `(date: Dayjs, range: 'start' \| 'end', info: { from?: Dayjs }) => { disabledHours?, disabledMinutes?, disabledSeconds? }` | - |
| defaultPickerValue | The date the wheels rest on when there is no value; a tuple sets each side | `Dayjs \| string \| [Dayjs \| string, Dayjs \| string]` | Current time |
| presets | Shortcuts above the wheels. Tapping one moves both wheels to that range; the value is still committed with "OK" | `{ label: VueNode, value: [Dayjs \| string, Dayjs \| string] \| (() => [Dayjs \| string, Dayjs \| string]) }[]` | - |

| Event | Description | Type |
| --- | --- | --- |
| change | Fired when the committed range changes (confirm or clear, `null` on clear) | `(dates: [Dayjs \| string \| null, Dayjs \| string \| null] \| null, dateStrings: [string, string]) => void` |
| calendarChange | Fired when a wheel settles on a new date or a preset is tapped, the value is not committed yet | `(dates, dateStrings: [string, string], info: { range: 'start' \| 'end' }) => void` |
| ok | Fired when the confirm button is tapped | `(dates) => void` |
| confirm | Fired together with `ok`, with the formatted strings as well | `(dates, dateStrings: [string, string]) => void` |
| cancel | Fired when the cancel button or the mask is tapped | `() => void` |
| openChange | Fired when the popup opens / closes | `(open: boolean) => void` |
| clear | Fired when the clear icon is tapped | `() => void` |

| Slot | Description | Params |
| --- | --- | --- |
| default | Custom trigger, replaces the built-in input. `toggle(open?, range?)` can name the tab to open on | `{ open, value, label, labels, disabled, toggle }` |
| separator | Separator of the trigger | - |
| title | Popup title | - |
| prefix | Prefix of the trigger | - |
| suffix | Suffix of the trigger | `{ open, loading }` |
| ~~suffixIcon~~ | Deprecated, use `suffix` | - |
| header | Content between the tabs and the wheels | - |
| footer | Content below the wheels (no padding) | - |
| renderExtraFooter | Extra content at the bottom of the popup | `{ mode }` |

| Method | Description | Type |
| --- | --- | --- |
| toggle | Toggle the popup; accepts the target state and the tab to open on | `(open?: boolean, range?: 'start' \| 'end') => void` |
| focus / blur / nativeElement | Same as DatePicker | - |

## Design Token

See [Picker](../picker/docs.md) for the trigger and popup tokens, and [PickerView](../picker-view/docs.md) for the wheel tokens.

| Token | Description | Default |
| --- | --- | --- |
| `--am-date-picker-view-font-size` | Font size of the wheel options | `var(--am-font-size-lg)` |
| `--am-date-picker-presets-padding` | Padding of the presets row (declared on `.am-date-picker-presets`) | `var(--am-padding-xs) var(--am-padding)` |
| `--am-date-picker-presets-gap` | Gap between the presets | `var(--am-padding-xs)` |
| `--am-range-picker-separator-color` | Color of the RangePicker separator | `var(--am-color-text-quaternary)` |
| `--am-range-picker-gap` | Gap between the two sides and the separator of RangePicker | `var(--am-padding-xs)` |
| `--am-range-picker-tabs-padding` | Padding of the RangePicker tab bar (declared on `.am-range-picker-tabs`) | `var(--am-padding-xs) var(--am-padding)` |
| `--am-range-picker-tab-padding-block` | Block padding of a tab | `6px` |
| `--am-range-picker-tab-title-font-size` | Font size of the tab title | `var(--am-font-size-sm)` |
| `--am-range-picker-tab-value-font-size` | Font size of the tab date | `var(--am-font-size)` |
| `--am-range-picker-tab-active-color` | Color of the date of the active tab | `var(--am-color-primary)` |

## Differences from PC

- Bottom wheels replace the dropdown calendar panel, and the value is committed after tapping "OK" (as if `needConfirm` were always `true` on PC; the prop does not exist). `confirm` fires together with the PC `ok` event and adds `dateString`; `cancel` is mobile only; `select` fires for every `picker` (PC: only `picker="time"`) and carries `dateString`; `calendarChange` of the single picker has no third argument.
- `presets` are a row of shortcuts above the wheels. Tapping one only moves the wheels, the value is still committed with "OK" (PC commits at once).
- The function form of `renderExtraFooter` receives `picker` (there is no panel mode) and its slot receives `{ mode }`; the unpadded `header` / `footer` slots are mobile additions.
- `RangePicker` uses "Start / End" tabs with wheels inside one bottom popup instead of the two calendar panels of PC: the end is kept from going before the start (there is no `order`); `allowEmpty` means "a side without a value whose tab was never opened stays empty"; `info.from` of `disabledDate` / `disabledTime` is only given on the end wheels; `id` is a string only (there is one trigger); `toggle(open, range)` can name the tab.
- The trigger is not an input and cannot be typed into: no `inputReadOnly`, `inputRender`, `name`, `required`, `autoComplete`, `preserveInvalidOnBlur`, no array / mask form of `format`, and no `focus` / `blur` events with `info.range` nor a `keydown` event (native `focus` / `blur` listeners fall through to the trigger); `focus()` / `blur()` act on the trigger.
- There is no calendar panel, hence no `multiple`, `maxTagCount`, `tagRender`, `removeIcon`, `showNow`, `showWeek`, `mode`, `pickerValue`, `panelRender`, `cellRender`, `components`, `previewValue`, `prevIcon` / `nextIcon` / `superPrevIcon` / `superNextIcon` or `panelChange` event; use [Calendar](../calendar/docs.md) for multiple dates and `filter` / `renderLabel` to customize the wheels.
- The popup always opens from the bottom: no `placement`, `popupAlign`, `transitionName`; its container is set with `getContainer` (same as Popup), `getPopupContainer` is not supported.
- There are no shortcut sub components such as `DatePicker.MonthPicker`, use the `picker` prop; `picker="time"` is [TimePicker](../time-picker/docs.md), the column switches (`showHour` ...) only exist inside `showTime`, and there is no millisecond column or `changeOnScroll`; `picker="week"` uses ISO weeks (the week starts on Monday) and its default format is `GGGG-[W]WW`.
- `minDate` / `maxDate` default to ten years before and after (wheels need a finite range); `disabledDate` only applies to the last column of the current granularity, and the matching options are grayed out and skipped automatically.
- `allowClear` defaults to `false` (the clear icon replaces the suffix) and its object form has no `tabIndex`; the default suffix is an arrow instead of a calendar icon, and `suffixIcon` is kept as a deprecated alias of `suffix`.
- Texts come from the `locale` of ConfigProvider only, there is no per-component `locale` prop (override them with `placeholder`, `title`, `okText`, `cancelText`, `renderLabel`).
- `classes` / `styles` accept objects only, not the function form; see the [semantic structure](#semantic): `content` is the PC `input`, `popup` has no `body` / `container`, and `placeholder`, `clear`, `popup.title`, `popup.presets` are added.
- Adds mobile props: `title`, `okText`, `cancelText`, `trigger`, `filter`, `renderLabel`, `itemHeight`, `visibleItemCount`, `virtual`, `maskClosable`, `zIndex`, the `toggle()` method, as well as the inline view `DatePickerView`.
