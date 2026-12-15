---
title: Cascader
description: Select hierarchical data level by level in a bottom popup.
---

## When To Use

- When you need to select from a set of associated data, such as province / city / district, company hierarchy or product categories.
- When the hierarchy is fixed and each level has few options (two or three columns), you can also use the cascading columns of [Picker](../picker/docs.md).

The API is aligned with `Cascader` of Antdv Next: `options`, `fieldNames`, `value` (an array of the value path), `changeOnSelect`, `loadData`, `displayRender`. On mobile, selection happens level by level with "tabs + option list" in a bottom popup; once a leaf node is selected, the value is committed and the popup closes automatically.

## Examples

| Demo | Path |
| --- | --- |
| Basic usage | demo/basic.md |
| Change on select | demo/change-on-select.md |
| Load options lazily | demo/lazy.md |
| Search | demo/search.md |
| Large data / virtual scrolling | demo/virtual.md |
| Custom display and field names | demo/custom.md |
| Custom trigger and form | demo/custom-trigger.md |
| Inline view CascaderView | demo/view.md |

## API

### Cascader Props

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| options | The data source of the options | `CascaderOption[]` | - |
| fieldNames | Custom field names | `{ label?: string, value?: string, children?: string }` | `{ label: 'label', value: 'value', children: 'children' }` |
| value (v-model) | The committed value path | `(string \| number)[]` | - |
| defaultValue | Default value (uncontrolled) | `(string \| number)[]` | - |
| changeOnSelect | Allow selecting a parent option only. When enabled, the popup shows an "OK" button and the selection must be confirmed manually | `boolean` | `false` |
| loadData | Load options lazily: called when an option with `isLeaf: false` is selected, to set `children` on the target option (may return a Promise) | `(selectedOptions: CascaderOption[]) => void \| Promise<void>` | - |
| displayRender | Customize the content displayed in the trigger; the same-named slot takes precedence | `(labels: string[], selectedOptions: CascaderOption[]) => VNodeChild` | `labels => labels.join(' / ')` |
| optionRender | Customize the option content; the same-named slot takes precedence | `(info: { option, level, selected }) => VueNode` | - |
| notFoundContent | Content shown when a level has no options; the same-named slot takes precedence; falls back to `renderEmpty('Cascader')` of `ConfigProvider` when unset | `VueNode` | `'No data'` |
| showSearch | Show a search input at the top of the popup that lists the matching paths. Only loaded options are searched, so it is not meant to be combined with `loadData` | `boolean \| `[CascaderSearchConfig](#showsearch) | `false` |
| loading | The options are loading: the trigger suffix and the popup show a spinner and nothing can be selected | `boolean` | `false` |
| virtual | Virtual scrolling: the option list of each level is rendered through [VirtualList](../virtual-list/docs.md) and only mounts the options near the visible area; `false` renders all options. Follows `virtual` of `ConfigProvider` when unset | `boolean` | `true` |
| listHeight | Height of the option list | `number \| string` | View height (`--am-cascader-view-height`, `360px`) minus the tabs |
| listItemHeight | Option height (px): used as the minimum height of an option and the estimated height before measuring. Options are rendered with a fixed height when there is no custom rendering | `number` | `48` |
| open (v-model) | Whether the popup is open | `boolean` | - |
| defaultOpen | Whether the popup is open by default | `boolean` | `false` |
| placeholder | Placeholder text | `string` | `'Please select'` |
| title | Popup title; the same-named slot takes precedence | `VueNode` | - |
| okText | Text of the confirm button (shown with `changeOnSelect`) | `string` | `'OK'` |
| cancelText | Text of the cancel button | `string` | `'Cancel'` |
| disabled | Whether disabled | `boolean` | `false` |
| allowClear | Show a clear icon when there is a value. The object form customises the icon | `boolean \| { clearIcon?: VueNode, disabled?: boolean, label?: string }` | `false` |
| status | Validation status | `'error' \| 'warning'` | - |
| variant | Variant, defaults to `borderless` inside a form | `'outlined' \| 'filled' \| 'borderless' \| 'underlined'` | `'outlined'` |
| size | Size of the trigger | `'small' \| 'middle' \| 'large'` | `'middle'` |
| trigger | Whether to render the built-in trigger | `boolean` | `true` |
| prefix | Prefix of the trigger. The same-named slot takes precedence | `VueNode` | - |
| suffix | Suffix of the trigger. The same-named slot takes precedence; `null` / `false` hides it | `VueNode \| ((info: { open: boolean, loading: boolean }) => VueNode)` | Arrow icon |
| ~~suffixIcon~~ | Deprecated, use `suffix` | `VueNode` | - |
| getContainer | The node the popup is mounted to, `false` renders in place | `string \| HTMLElement \| (() => HTMLElement) \| false` | `document.body` |
| glass | Turn glass on (`true`) or off (`false`) for this component only; follows [`theme.token.glass`](../../docs/customize-theme.md) when not set | `boolean` | - |
| zIndex | The `z-index` of the popup | `number` | - |
| maskClosable | Whether to close when the mask is tapped (treated as cancel) | `boolean` | `true` |
| destroyOnHidden | Destroy the popup content when closed | `boolean` | `false` |
| id | The id of the trigger, defaults to the field id inside a form | `string` | - |
| rootClass | Class name of the root nodes of the trigger and the popup | `string` | - |
| classes | Semantic structure class names, see [Semantic DOM](#semantic-dom) | `Record<'root' \| 'prefix' \| 'content' \| 'placeholder' \| 'suffix' \| 'clear', string> & { popup?: string \| Record<PopupSemanticDOM, string> }` | - |
| styles | Semantic structure styles, see [Semantic DOM](#semantic-dom) | `Record<'root' \| 'prefix' \| 'content' \| 'placeholder' \| 'suffix' \| 'clear', CSSProperties> & { popup?: CSSProperties \| Record<PopupSemanticDOM, CSSProperties> }` | - |

### showSearch

Fields of `showSearch` when it is an object:

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| placeholder | Placeholder of the search input | `string` | `'Search'` |
| autoFocus | Focus the search input when the popup opens (the view is mounted); raises the keyboard | `boolean` | `false` |
| filter | Custom match: return `true` when `path` matches. By default the `label` of any option of the path is matched (case-insensitive) | `(inputValue: string, path: CascaderOption[], fieldNames) => boolean` | - |
| render | Customize the content of a search result. By default the labels are joined with ` / ` and the keyword is highlighted. `prefixCls` is `'am-cascader-view'` | `(inputValue: string, path: CascaderOption[], prefixCls: string, fieldNames) => VNodeChild` | - |
| sort | Sort the search results | `(a: CascaderOption[], b: CascaderOption[], inputValue: string, fieldNames) => number` | - |
| limit | Max number of search results; `false`, `0` or a negative number for no limit | `number \| false` | `50` |
| searchValue | The search text (controlled) | `string` | - |
| onSearch | Called when the search text changes, same as the `search` event | `(value: string) => void` | - |

### Semantic DOM

| Name | Description |
| --- | --- |
| root | Root node of the trigger |
| prefix | Prefix of the trigger |
| content | Value / placeholder text of the trigger |
| placeholder | Added to `content` while the placeholder is shown |
| suffix | Suffix of the trigger |
| clear | The clear icon |
| popup | The popup: a string / style object targets the popup body (same as `popup.root`), or pass an object with the keys below |
| popup.root | Body of the popup |
| popup.header | Header of the popup (cancel · title · OK) |
| popup.title | Title of the popup |
| popup.search | The search bar |
| popup.tabs | The tab bar |
| popup.tab | A tab |
| popup.list | The option list |
| popup.listItem | An option |

### CascaderOption

| Property | Description | Type |
| --- | --- | --- |
| label | Option text | `string \| number` |
| value | Option value | `string \| number` |
| disabled | Whether disabled | `boolean` |
| children | Child options | `CascaderOption[]` |
| isLeaf | Whether it is a leaf node. Used with `loadData`; `false` means the child options need to be loaded lazily | `boolean` |

### Events

| Event | Description | Type |
| --- | --- | --- |
| change | Triggered when the committed value changes | `(value: (string \| number)[], selectedOptions: CascaderOption[]) => void` |
| confirm | Triggered when the selection is finished (a leaf node is selected or OK is tapped) | `(value: (string \| number)[], selectedOptions: CascaderOption[]) => void` |
| cancel | Triggered when the cancel button or the mask is tapped | `() => void` |
| select | Triggered when an option of any level is tapped; the value is not committed yet | `(option: CascaderOption, level: number) => void` |
| tabChange | Triggered when the current level (tab) changes | `(index: number) => void` |
| openChange | Triggered when the popup opens / closes | `(open: boolean) => void` |
| clear | Triggered when the clear icon is tapped | `() => void` |
| search | Triggered when the search text changes (`showSearch`) | `(value: string) => void` |

### Slots

| Slot | Description | Params |
| --- | --- | --- |
| default | Custom trigger, replaces the built-in field | `{ open, value, label, selectedOptions, disabled, toggle }` |
| displayRender | Customize the content displayed in the trigger | `{ labels, selectedOptions }` |
| optionRender | Customize the option content | `{ option, level, selected }` |
| ~~option~~ | Deprecated, use `optionRender` | `{ option, level, selected }` |
| notFoundContent | Content shown when a level has no options (or the search has no result) | - |
| title | Popup title | - |
| prefix | Prefix of the trigger | - |
| suffix | Suffix of the trigger | `{ open, loading }` |
| ~~suffixIcon~~ | Deprecated, use `suffix` | - |

### Methods

| Method | Description | Type |
| --- | --- | --- |
| toggle | Toggle the popup; the target state can be passed in | `(open?: boolean) => void` |
| focus | Focus the trigger | `(options?: FocusOptions) => void` |
| blur | Remove focus from the trigger | `() => void` |
| nativeElement | Root element of the trigger; `null` with a custom trigger (`default` slot or `trigger: false`), where `focus` / `blur` do nothing | `HTMLElement \| null` |

### CascaderView

The cascading view without the trigger and the popup, also available as `Cascader.View`.

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| options / fieldNames / changeOnSelect / loadData / optionRender / notFoundContent / showSearch / loading / virtual / listHeight / listItemHeight | Same as Cascader | - | - |
| value (v-model) | The current value path | `(string \| number)[]` | - |
| defaultValue | Default value (uncontrolled) | `(string \| number)[]` | - |
| placeholder | Tab text of the level that has not been selected yet | `string` | `'Please select'` |
| disabled | Whether disabled: taps on options are ignored (tabs can still be switched to look around). Follows Form / ConfigProvider | `boolean` | `false` |
| rootClass | Class name of the root node | `string` | - |
| classes | Semantic structure class names (`option` is a deprecated alias of `listItem`) | `Record<'root' \| 'search' \| 'tabs' \| 'tab' \| 'list' \| 'listItem', string>` | - |
| styles | Semantic structure styles (`option` is a deprecated alias of `listItem`) | `Record<'root' \| 'search' \| 'tabs' \| 'tab' \| 'list' \| 'listItem', CSSProperties>` | - |

| Event | Description | Type |
| --- | --- | --- |
| change | Triggered when the value changes: only when a leaf node is selected by default, at every level with `changeOnSelect` | `(value, selectedOptions) => void` |
| finish | Triggered when a leaf node is selected (the path is complete) | `(value, selectedOptions) => void` |
| select | Triggered when an option of any level is tapped | `(option, level) => void` |
| tabChange | Triggered when the current level changes | `(index: number) => void` |
| search | Triggered when the search text changes (`showSearch`) | `(value: string) => void` |

| Slot | Description | Params |
| --- | --- | --- |
| optionRender | Customize the option content | `{ option, level, selected }` |
| ~~option~~ | Deprecated, use `optionRender` | `{ option, level, selected }` |
| notFoundContent | Content shown when a level has no options (or the search has no result) | - |

| Method | Description | Type |
| --- | --- | --- |
| scrollToSelected | Scroll the selected option of the current level to the middle of the list (called automatically when switching tabs or opening the popup) | `() => void` |
| focusSearch | Focus the search input (`showSearch`) | `(options?: FocusOptions) => void` |
| clearSearch | Empty the search text and go back to the tabs | `() => void` |

## Design Token

For the trigger and popup tokens, see [Picker](../picker/docs.md).

| Token | Description | Default |
| --- | --- | --- |
| `--am-cascader-view-height` | View height | `360px` |
| `--am-cascader-view-font-size` | Font size | `var(--am-font-size-lg)` |
| `--am-cascader-view-tab-height` | Tab height | `44px` |
| `--am-cascader-view-tab-color` | Tab text color | `var(--am-color-text)` |
| `--am-cascader-view-tab-placeholder-color` | Text color of the unselected tab | `var(--am-color-text-tertiary)` |
| `--am-cascader-view-active-color` | Color of the current tab and the selected option | `var(--am-color-primary)` |
| `--am-cascader-view-option-height` | Minimum height of an option | `48px` |
| `--am-cascader-view-option-padding-inline` | Horizontal padding of an option | `var(--am-padding)` |
| `--am-cascader-view-disabled-color` | Text color of a disabled option | `var(--am-color-text-disabled)` |
| `--am-cascader-view-search-bg` | Background of the search bar | `var(--am-color-fill-tertiary)` |
| `--am-cascader-view-search-height` | Height of the search bar | `36px` |

## Differences from PC

- Uses "tabs + list" in a bottom popup instead of a multi-column dropdown menu: selecting an option moves to the next level automatically, and selecting a leaf node commits the value and closes the popup. Dropdown-panel APIs such as `expandTrigger`, `expandIcon`, `placement`, `popupRender` and `popupMatchSelectWidth` therefore do not exist, and the lazy-load indicator is always the built-in spinner (no `loadingIcon`).
- With `changeOnSelect` enabled, the value is not committed on every tap; an "OK" button is shown instead and `change` fires once after the user confirms the current path.
- Multiple selection and its APIs are not supported: `multiple`, `showCheckedStrategy`, `Cascader.SHOW_PARENT` / `Cascader.SHOW_CHILD`, `tagRender`, `maxTagCount`, `maxTagPlaceholder`, `maxTagTextLength`, `removeIcon`, `Option.disableCheckbox`.
- The inline panel is `CascaderView` (`Cascader.View`), the counterpart of PC `Cascader.Panel`.
- `showSearch`: the search input lives in the popup, not in the trigger. `filter`, `render`, `sort`, `limit`, `searchValue` and `onSearch` are supported, `placeholder` and `autoFocus` are added, `matchInputWidth`, `searchIcon` and `autoClearSearchValue` are not supported. With `loadData` only the loaded options are searched.
- `optionRender` receives `{ option, level, selected }` (`option` on PC). `Option.label` only accepts `string | number` (it is also the text of the tab and the trigger); use `optionRender` / `displayRender` for rich content.
- Besides the PC way of "mutating the `children` of the target option", `loadData` can also return a Promise; if there are no child options after loading, the option is treated as a leaf node.
- Adds `virtual`, `listHeight` and `listItemHeight`, consistent with Select: the list of every level is virtually scrolled, and switching tabs scrolls the selected option of that level to the middle of the list.
- `allowClear` defaults to `false` (the clear icon takes the place of the arrow) and its object form has no `tabIndex`. Clearing emits `change([], [])` (`undefined` on PC) plus an extra `clear` event.
- `suffix` only receives `{ open, loading }`.
- The popup container uses `getContainer` (consistent with Popup); `getPopupContainer` is not supported.
- `title` is the popup title (the native `title` tooltip on PC). Adds the `okText`, `cancelText`, `trigger`, `zIndex` and `maskClosable` props, the `confirm`, `cancel`, `select`, `tabChange` and `clear` events, `v-model:open`, the `default` (custom trigger) slot, and the `toggle` and `nativeElement` methods.
- `classes` / `styles` only accept objects (no function form) and have no `input`, `item`, `itemContent`, `itemRemove` (the search input and tags are not part of the trigger); `popup` additionally supports `header`, `title`, `search`, `tabs`, `tab` and can also be a plain string / style object.
- `size` is `'small' | 'middle' | 'large'`. Mouse / keyboard events (`keydown`, `mouseenter`, `popupScroll` ...), `autoFocus` and `tabIndex` are not supported; native listeners fall through to the root of the trigger.
