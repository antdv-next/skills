# Progress

With `percent` set, the default indicator shows the current progress; `percent="auto"` shows an estimated progress that never finishes.

## Source

```vue
<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'

const auto = ref(false)
const percent = ref(0)
const mergedPercent = computed(() => auto.value ? 'auto' : percent.value)
let timer: ReturnType<typeof setInterval> | undefined

onMounted(() => {
  timer = setInterval(() => {
    percent.value = percent.value >= 100 ? 0 : percent.value + 10
  }, 500)
})
onBeforeUnmount(() => clearInterval(timer))
</script>

<template>
  <am-flex vertical gap="large">
    <am-flex gap="small" align="center">
      <am-switch v-model:checked="auto" />
      <span>Auto</span>
    </am-flex>
    <am-flex gap="large" align="center">
      <am-spin size="small" :percent="mergedPercent" />
      <am-spin :percent="mergedPercent" />
      <am-spin size="large" :percent="mergedPercent" :description="auto ? 'Auto' : `${percent}%`" />
    </am-flex>
  </am-flex>
</template>
```
