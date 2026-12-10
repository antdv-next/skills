# Locate a node (useTree)

`getPath(key)` of `useTree` (also available as `Tree.useTree`) returns the path from the root to a node. With controlled expanded keys, use it to expand every parent of the target, then `scrollTo` the node.

## Source

```vue
<script setup lang="ts">
import type { TreeDataNode, TreeExpose } from '@antdv-next/mobile'
import { Tree } from '@antdv-next/mobile'
import { nextTick, ref } from 'vue'

type Key = string | number

const treeData: TreeDataNode[] = Array.from({ length: 12 }, (_, i) => ({
  key: `r${i}`,
  title: `Region ${i + 1}`,
  children: Array.from({ length: 4 }, (_, j) => ({
    key: `r${i}-c${j}`,
    title: `City ${i + 1}-${j + 1}`,
    children: Array.from({ length: 3 }, (_, k) => ({
      key: `r${i}-c${j}-s${k}`,
      title: `Store ${i + 1}-${j + 1}-${k + 1}`,
    })),
  })),
}))

const { getPath } = Tree.useTree(treeData)

const treeRef = ref<TreeExpose>()
const expandedKeys = ref<Key[]>([])
const selectedKeys = ref<Key[]>([])
const path = ref('-')

async function locate(key: Key) {
  const entities = getPath(key)
  const parents = entities.slice(0, -1).map(entity => entity.key)
  expandedKeys.value = Array.from(new Set([...expandedKeys.value, ...parents]))
  selectedKeys.value = [key]
  path.value = entities.map(entity => entity.node.title).join(' / ')
  await nextTick()
  treeRef.value?.scrollTo({ key })
}
</script>

<template>
  <am-flex vertical gap="small">
    <am-flex gap="small" wrap>
      <am-button size="small" @click="locate('r2-c1-s2')">
        Store 3-2-3
      </am-button>
      <am-button size="small" @click="locate('r9-c3-s0')">
        Store 10-4-1
      </am-button>
      <am-button size="small" @click="expandedKeys = []">
        Collapse all
      </am-button>
    </am-flex>
    <am-tree
      ref="treeRef"
      v-model:expanded-keys="expandedKeys"
      v-model:selected-keys="selectedKeys"
      :tree-data="treeData"
      :height="264"
    />
    <div class="demo-result">
      Path: {{ path }}
    </div>
  </am-flex>
</template>

<style scoped>
.demo-result {
  color: var(--am-color-text-tertiary);
  font-size: 13px;
}
</style>
```
