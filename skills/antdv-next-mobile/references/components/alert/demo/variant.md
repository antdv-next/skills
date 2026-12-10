# Borderless

`variant="filled"` hides the border and keeps the light background only. The default `outlined` has a border of the same color.

## Source

```vue
<template>
  <am-flex vertical gap="small">
    <am-alert variant="filled" title="Success Text" type="success" show-icon />
    <am-alert variant="filled" title="Info Text" type="info" show-icon />
    <am-alert
      variant="filled"
      title="Warning Text"
      description="Further details about this warning."
      type="warning"
      show-icon
    />
    <am-alert variant="outlined" title="Outlined (default)" type="error" show-icon />
  </am-flex>
</template>
```
