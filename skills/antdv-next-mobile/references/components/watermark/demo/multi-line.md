# Multi-line watermark

Pass an array to `content` to specify a multi-line text watermark. An item of the form `{ text, font }` gives that line its own font (merged over the component level `font`).

## Source

```vue
<script setup lang="ts">
import type { WatermarkContent } from '@antdv-next/mobile'

const lines: WatermarkContent[] = [
  { text: 'Antdv Mobile', font: { fontWeight: 'bold', fontSize: 18 } },
  { text: 'ID 10086', font: { fontSize: 12 } },
]
</script>

<template>
  <am-flex vertical gap="middle">
    <am-watermark :content="['Antdv Mobile', 'Happy Working']" :gap="[60, 80]">
      <div style="height: 160px" />
    </am-watermark>
    <am-watermark :content="lines" :gap="[60, 80]">
      <div style="height: 160px" />
    </am-watermark>
  </am-flex>
</template>
```
