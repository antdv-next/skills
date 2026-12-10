# Search

`showSearch` shows a search input at the top of the popup: typing lists the matching full paths, and tapping one selects it directly. Use `prefix` to show an icon before the value of the trigger.

## Source

```vue
<script setup lang="ts">
import { EnvironmentOutlined } from '@antdv-next/icons'
import { h, ref } from 'vue'
import { regions } from './data'

const value = ref<string[]>([])
const prefix = h(EnvironmentOutlined)
</script>

<template>
  <am-cascader
    v-model:value="value"
    :options="regions"
    :show-search="{ placeholder: 'Search a district' }"
    :prefix="prefix"
    title="Region"
    allow-clear
  />
</template>
```
