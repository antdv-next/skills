# Dynamic height

Turn on `fresh` when the height of the content changes outside of loading (expand / collapse, async content): the size of every item is observed and the layout follows. Alternatively leave `fresh` off and call `layout()` after the height changed.

## Source

```vue
<script setup lang="ts">
import type { MasonryItemType, MasonryRef } from '@antdv-next/mobile'
import { nextTick, ref } from 'vue'

interface Note {
  title: string
  text: string
}

const text = 'Tap the card to expand it. The other cards move to their new position.'

const items: MasonryItemType<Note>[] = ['Trip', 'Books', 'Recipes', 'Ideas', 'Music', 'Tasks'].map((title, index) => ({
  key: index,
  data: { title, text },
}))

const fresh = ref(true)
const expanded = ref<(string | number)[]>([])
const masonryRef = ref<MasonryRef>()

async function toggle(key: string | number) {
  expanded.value = expanded.value.includes(key) ? expanded.value.filter(item => item !== key) : [...expanded.value, key]
  if (!fresh.value) {
    await nextTick()
    masonryRef.value?.layout()
  }
}
</script>

<template>
  <am-space vertical block>
    <am-flex align="center" justify="space-between">
      <span>fresh</span>
      <am-switch v-model:checked="fresh" />
    </am-flex>
    <am-masonry ref="masonryRef" :items="items" :fresh="fresh" :gutter="12">
      <template #itemRender="{ data, key }">
        <div class="note" @click="toggle(key)">
          <div class="note-title">
            {{ data.title }}
          </div>
          <div class="note-text" :class="{ 'note-text-clamp': !expanded.includes(key) }">
            {{ data.text }}
          </div>
        </div>
      </template>
    </am-masonry>
  </am-space>
</template>

<style scoped>
.note {
  padding: var(--am-padding-sm);
  background: var(--am-color-fill-tertiary);
  border: 1px solid var(--am-color-border-secondary);
  border-radius: var(--am-border-radius);
}

.note:active {
  background: var(--am-color-fill-secondary);
}

.note-title {
  color: var(--am-color-text);
  font-weight: 600;
}

.note-text {
  margin-block-start: 4px;
  color: var(--am-color-text-secondary);
  font-size: var(--am-font-size-sm);
}

.note-text-clamp {
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}
</style>
```
