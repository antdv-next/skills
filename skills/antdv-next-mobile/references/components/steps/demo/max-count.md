# Collapsed steps and text ellipsis

With many steps, `maxCount` collapses the ones that do not fit into an ellipsis while the first, last and current steps always stay visible; `ellipsis` truncates long text to a single line.

## Source

```vue
<script setup lang="ts">
import type { StepsItem } from '@antdv-next/mobile'
import { ref } from 'vue'

const items: StepsItem[] = Array.from({ length: 9 }, (_, index) => ({
  title: `Step ${index + 1}`,
}))

const long: StepsItem[] = [
  { title: 'Order placed successfully', content: 'Waiting for the seller to confirm' },
  { title: 'Package handed to the carrier', content: 'Estimated delivery in three days' },
  { title: 'Delivered to the pickup point' },
]

const current = ref(4)
</script>

<template>
  <am-flex vertical gap="large">
    <am-steps v-model:current="current" :items="items" :max-count="4" />
    <am-flex gap="small">
      <am-button block :disabled="current === 0" @click="current--">
        Previous
      </am-button>
      <am-button block type="primary" :disabled="current === items.length - 1" @click="current++">
        Next
      </am-button>
    </am-flex>
    <am-steps :current="1" :items="long" ellipsis />
  </am-flex>
</template>
```
