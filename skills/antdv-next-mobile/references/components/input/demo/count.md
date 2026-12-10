# Custom count and modifiers

`count` customizes counting: `max` is a soft limit that turns the counter red without blocking the keyboard, `strategy` changes how characters are counted and `exceedFormatter` cuts the overflow. `v-model:value` supports the `.trim` / `.number` / `.lazy` modifiers.

## Source

```vue
<script setup lang="ts">
import { ref } from 'vue'

const nickname = ref('Ant Design Mobile')
const emoji = ref('🔥🔥🔥')
const note = ref('')
const amount = ref<string | number>('')
const name = ref('')

// counts by code point, so an emoji is one character
const emojiCount = {
  show: true,
  max: 5,
  strategy: (text: string) => Array.from(text).length,
  exceedFormatter: (text: string, { max }: { max: number }) => Array.from(text).slice(0, max).join(''),
}
const noteCount = {
  max: 20,
  show: ({ count, maxLength }: { count: number, maxLength?: number }) => `${(maxLength ?? 0) - count} left`,
}
</script>

<template>
  <am-flex vertical gap="small">
    <am-input v-model:value="nickname" placeholder="Soft limit" :count="{ show: true, max: 10 }" />
    <am-input
      v-model:value="emoji"
      placeholder="Emoji counts as one"
      :count="emojiCount"
    />
    <am-textarea
      v-model:value="note"
      placeholder="Feedback"
      :count="noteCount"
    />
    <am-input v-model:value.number="amount" placeholder="Amount (.number)" input-mode="decimal" :suffix="typeof amount" />
    <am-input v-model:value.trim.lazy="name" placeholder="Name (.trim.lazy)" :suffix="`'${name}'`" />
  </am-flex>
</template>
```
