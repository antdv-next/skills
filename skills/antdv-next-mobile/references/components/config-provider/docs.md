---
title: ConfigProvider
description: Provide a uniform global configuration for components - theme, locale, size and disabled state.
---

## When To Use

- When you need to customize or switch the theme (primary color, dark, compact).
- When you need to switch the language.
- When you need to set the component size or disabled state globally.

`ConfigProvider` can be nested, and the inner configuration is merged with the outer one.

## Examples

| Demo | Path |
| --- | --- |
| Customize theme | demo/theme.md |
| Theme algorithm | demo/algorithm.md |
| Nested theme | demo/nested.md |
| Glass | demo/glass.md |
| Component token | demo/component-token.md |
| Locale | demo/locale.md |
| Component size and disabled | demo/size.md |

## API

### Props

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| theme | Theme configuration, see [Customize Theme](../../docs/customize-theme.md) | `ThemeConfig` | - |
| locale | Language package | `Locale` | `zh_CN` |
| componentSize | Set the default size of components, `medium` (the PC spelling) is the same as `middle` | `'small' \| 'middle' \| 'medium' \| 'large'` | - |
| componentDisabled | Set the disabled state of components | `boolean` | - |
| direction | Layout direction | `'ltr' \| 'rtl'` | `'ltr'` |
| getPopupContainer | Default mount node of popups. `Popover` calls it with its trigger node, `Popup`, `Modal` and the like without one | `(triggerNode?: HTMLElement) => HTMLElement` | `() => document.body` |
| getTargetContainer | Default scroll container that `Affix` listens to | `() => HTMLElement \| Window` | `() => window` |
| variant | Default variant of data-entry components, overridden by the `variant` of the component and of `Form` | `'outlined' \| 'filled' \| 'borderless' \| 'underlined'` | - |
| virtual | `false` turns off virtual scrolling for every list (`Select`, `Cascader`, `Tree`, `Listy`, `Picker`, `Calendar`, `VirtualList` ...); `true` also turns it on for the data mode of `List`, which is off by default. Overridden by the `virtual` of the component | `boolean` | - |
| renderEmpty | Customize the empty state of components, receives the component name (`Select`, `Cascader`, `List`); overridden by the `notFoundContent` / `locale.emptyText` of the component and the same-named slots | `(componentName?: string) => VueNode` | - |
| csp | Set the [Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP) config, `nonce` is put on the `<style>` that carries `theme.components` | `{ nonce?: string }` | - |

The inline `--am-*` variables are written to the `style` attribute of the container, so a strict CSP still has to allow `style-src-attr`.

### Slots

| Slot | Description | Params |
| --- | --- | --- |
| default | Children | - |
| renderEmpty | Customize the empty state of components, wins over the prop | `(componentName?: string)` |

### ThemeConfig

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| algorithm | Theme algorithm, an array is also accepted | `ThemeAlgorithm \| 'default' \| 'dark' \| 'compact'` | - |
| token | Global tokens, written as `--am-*` variables | `AliasToken` | - |
| components | Component tokens, written as `--am-<component>-*` variables | `Record<string, ComponentToken>` | - |
| inherit | Whether to inherit the parent theme | `boolean` | `true` |
| cssVar | Kept for PC compatibility only, has no effect (the theme is always in CSS variable mode) | `boolean \| object` | - |
| hashed | Kept for PC compatibility only, has no effect | `boolean` | - |

### Static Methods

| Method | Description | Type |
| --- | --- | --- |
| ConfigProvider.config | Set the global config of static methods such as `message`, `Modal.confirm` and `Toast` | `(config: GlobalConfig) => void` |
| ConfigProvider.useConfig | Same as `useConfig()`, so `componentSize` and `componentDisabled` can be destructured as on PC | `() => ConfigContext` |

#### GlobalConfig

| Property | Description | Type | Default |
| --- | --- | --- | --- |
| theme | Theme of static methods | `ThemeConfig` | - |
| locale | Language package of static methods | `Locale` | - |
| direction | Layout direction of static methods | `'ltr' \| 'rtl'` | - |
| holderRender | Wraps the root of static methods, e.g. to add a `ConfigProvider` or other providers | `(children: VNodeChild) => VNodeChild` | - |
| appContext | App context (global components, plugins) shared with static methods; the `appContext` of a single method wins | `AppContext` | - |

Passing `undefined` resets that config.

### Composables

| Function | Description |
| --- | --- |
| `useConfig()` | Read the current context, every field is a ref (`config.direction.value`): `locale`, `direction`, `componentSize`, `componentDisabled`, `getPopupContainer`, `getTargetContainer`, `variant`, `virtual`, `renderEmpty`, `csp`, `themeConfig`, `theme`, plus `unit` and `designUnit` which are read through `useUnit()` |
| `useSize(() => props.size)` | Component size: prop > `componentSize`, `medium` is normalized to `middle` |
| `useDisabled(() => props.disabled)` | Disabled state: prop > `Form` > `componentDisabled` |
| `useVirtual(() => props.virtual, fallback?)` | Virtual scrolling switch: prop > `virtual` > `fallback` (`true` by default) |
| `usePopupTheme()` | Theme `class`, `style` and `dir` that a node outside the normal flow has to carry |
| `useLocale(name)` | Read the texts of a component |
| `theme.useToken()` | Read the current theme: `token`, `isDark`, `cssVar()` |
| `applyTheme(theme, el?)` | Apply a theme to `<html>` or the given element, returns an undo function |

## Differences from PC

- `ConfigProvider` renders a `display: contents` container to carry the CSS variables, which does not affect layout; attrs such as `class` and `style` land on it.
- The theme only has the CSS variable mode: `cssVar` and `hashed` are kept for compatibility only and `zeroRuntime` is not supported; `algorithm` only takes the built-in `default`, `dark` and `compact` (or `theme.darkAlgorithm` ...), custom algorithm functions are not supported; `components` has no per-component `algorithm`.
- The class name prefix is fixed to `am`: `prefixCls` and `iconPrefixCls` are not supported (also in `ConfigProvider.config`).
- Setting common props per component such as `button` and `input` is not supported, use `theme.components` to customize styles.
- No `popupMatchSelectWidth` and `popupOverflow` (selectors open a bottom popup), `wave` (press feedback is `:active`), `warning` and `transformCellText` (there is no Table).
- `locale` defaults to `zh_CN`, PC defaults to English.
- The default step of `componentSize` is still `middle`; `medium` is accepted as an alias.
- `csp.nonce` only applies to the `<style>` of component tokens, global tokens stay inline `style`.
- `variant` has no effect inside a `Form`: fields in a `Form` default to `borderless`.
- `useConfig()` and `ConfigProvider.useConfig()` return the same object of refs (`config.direction.value`) instead of a `Ref` of an object.
- `ConfigProvider.config` also takes `direction`, and passing `undefined` resets a config; `globalConfig` is a reactive object rather than a function.
