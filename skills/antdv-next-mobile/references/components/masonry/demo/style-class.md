# Custom semantic dom styling

Customize the class names and styles of the semantic parts `root` and `item` with `classes` and `styles`.

## Source

```vue
<script setup lang="ts">
const items = [90, 60, 120, 70, 100, 80].map((height, index) => ({
  key: `item-${index}`,
  data: height,
}))
</script>

<template>
  <am-masonry
    :items="items"
    :gutter="12"
    :classes="{ root: 'demo-masonry', item: 'demo-masonry-item' }"
    :styles="{ item: { borderRadius: 'var(--am-border-radius-lg)' } }"
  >
    <template #itemRender="{ data, index }">
      <div class="block" :style="{ height: `${data}px` }">
        {{ index + 1 }}
      </div>
    </template>
  </am-masonry>
</template>

<style scoped>
.demo-masonry {
  padding: var(--am-padding-sm);
  background: var(--am-color-fill-quaternary);
  border-radius: var(--am-border-radius-lg);
}

.demo-masonry :deep(.demo-masonry-item) {
  overflow: hidden;
  border: 1px solid var(--am-color-primary-border);
}

.block {
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--am-color-primary);
  font-weight: 600;
  background: var(--am-color-primary-bg);
}
</style>
```
