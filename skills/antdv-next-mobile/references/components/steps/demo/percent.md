# Progress and outlined variant

`percent` draws a progress ring around the icon of the step in progress; `variant="outlined"` switches to the outlined look.

## Source

```vue
<script setup lang="ts">
import type { StepsItem } from '@antdv-next/mobile'
import { ref } from 'vue'

const items: StepsItem[] = [
  { title: 'Upload' },
  { title: 'Verify' },
  { title: 'Review' },
  { title: 'Done' },
]

const percent = ref(60)
</script>

<template>
  <am-flex vertical gap="large">
    <am-steps :current="1" :percent="percent" :items="items" />
    <am-steps :current="1" :percent="percent" variant="outlined" :items="items" />
    <am-steps :current="2" status="error" variant="outlined" size="small" :items="items" />
    <am-flex gap="small">
      <am-button block :disabled="percent <= 0" @click="percent -= 20">
        -20%
      </am-button>
      <am-button block type="primary" :disabled="percent >= 100" @click="percent += 20">
        +20%
      </am-button>
    </am-flex>
  </am-flex>
</template>
```
