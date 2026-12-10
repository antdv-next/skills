# Draggable track

With `range.draggableTrack`, press the track between the two handles to drag the whole range. Its width stays the same.

## Source

```vue
<script setup lang="ts">
import { ref } from 'vue'

const value = ref<[number, number]>([8, 12])
</script>

<template>
  <am-slider v-model:value="value" :range="{ draggableTrack: true }" :min="0" :max="24" />
  <div class="demo-slider-text">
    Time window: {{ value[0] }}:00 - {{ value[1] }}:00
  </div>
</template>

<style scoped>
.demo-slider-text {
  color: var(--am-color-text-secondary);
  font-size: var(--am-font-size);
}
</style>
```
