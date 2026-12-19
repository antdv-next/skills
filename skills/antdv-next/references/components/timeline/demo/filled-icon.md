# Custom icons in the filled variant

## Description (en-US)

Custom icons stay visible with the filled variant, also together with the `dotBg` component token.

## Source

```vue
<script setup lang="ts">
import type { TimelineProps } from 'antdv-next'
import { ClockCircleOutlined } from '@antdv-next/icons'
import { h } from 'vue'

const iconItems: NonNullable<TimelineProps['items']> = [
  { color: 'blue', icon: h(ClockCircleOutlined), content: 'Blue clock' },
  { color: 'red', icon: h(ClockCircleOutlined), content: 'Red clock' },
  { loading: true, content: 'Loading' },
]

const theme = { components: { Timeline: { dotBg: 'yellow' } } }
</script>

<template>
  <a-flex wrap gap="large">
    <a-timeline variant="filled" :items="[{ content: 'Filled' }, ...iconItems]" />
    <a-config-provider :theme="theme">
      <a-timeline variant="filled" :items="[{ content: 'Filled with dotBg' }, ...iconItems]" />
      <a-timeline variant="outlined" :items="[{ content: 'Outlined with dotBg' }, ...iconItems]" />
    </a-config-provider>
  </a-flex>
</template>
```
