# Preset shortcuts

`presets` shows a row of shortcuts above the wheels. Tapping one moves the wheels to that date (range); the value is still committed with the confirm button. `value` may be a function, evaluated on tap.

## Source

```vue
<script setup lang="ts">
import type { DatePickerPreset, RangePickerPreset } from '@antdv-next/mobile'
import type { Dayjs } from 'dayjs'
import dayjs from 'dayjs'
import { ref } from 'vue'

const date = ref<Dayjs | null>(null)
const range = ref<[Dayjs | null, Dayjs | null] | null>(null)

const presets: DatePickerPreset[] = [
  { label: 'Yesterday', value: () => dayjs().subtract(1, 'day') },
  { label: 'Today', value: () => dayjs() },
  { label: 'Tomorrow', value: () => dayjs().add(1, 'day') },
  { label: 'Next week', value: () => dayjs().add(1, 'week') },
]

const rangePresets: RangePickerPreset[] = [
  { label: 'Last 7 days', value: () => [dayjs().subtract(6, 'day'), dayjs()] },
  { label: 'Last 30 days', value: () => [dayjs().subtract(29, 'day'), dayjs()] },
  { label: 'This month', value: () => [dayjs().startOf('month'), dayjs().endOf('month')] },
  { label: 'Last month', value: () => [dayjs().subtract(1, 'month').startOf('month'), dayjs().subtract(1, 'month').endOf('month')] },
]
</script>

<template>
  <am-flex vertical gap="small">
    <am-date-picker v-model:value="date" :presets="presets" />
    <am-range-picker v-model:value="range" :presets="rangePresets" />
  </am-flex>
</template>
```
