# Floating glass tab bar

`floating` detaches the tab bar from the edges as a capsule: the pill slides to the new tab, and can be dragged sideways to switch. Add `glass` and it becomes an iOS-style liquid glass tab bar that blurs the content scrolling behind it. `glass` only applies to this bar; `theme.token.glass` turns glass on everywhere.

## Source

```vue
<script setup lang="ts">
import type { TabBarItem } from '@antdv-next/mobile'
import { AppstoreFilled, AppstoreOutlined, HeartFilled, HeartOutlined, HomeFilled, HomeOutlined, MessageFilled, MessageOutlined } from '@antdv-next/icons'
import { computed, h, ref } from 'vue'

const items: TabBarItem[] = [
  { key: 'home', title: 'Home', icon: active => h(active ? HomeFilled : HomeOutlined) },
  { key: 'apps', title: 'Apps', icon: active => h(active ? AppstoreFilled : AppstoreOutlined) },
  { key: 'message', title: 'Messages', icon: active => h(active ? MessageFilled : MessageOutlined), badge: 3 },
  { key: 'likes', title: 'Likes', icon: active => h(active ? HeartFilled : HeartOutlined) },
]
const colors = ['#ff7a45', '#9254de', '#36cfc9', '#f759ab', '#4096ff', '#73d13d', '#ffc53d']

const activeKey = ref('home')
const glass = ref(true)
const dark = ref(false)
const theme = computed(() => ({ algorithm: dark.value ? 'dark' as const : 'default' as const }))
</script>

<template>
  <am-config-provider :theme="theme">
    <div class="viewport">
      <div class="scroller">
        <div class="controls">
          <span>Glass</span>
          <am-switch v-model:checked="glass" size="small" />
          <span>Dark</span>
          <am-switch v-model:checked="dark" size="small" />
        </div>
        <div v-for="i in 14" :key="i" class="tile" :style="{ background: colors[i % colors.length] }">
          {{ activeKey }} {{ i }}
        </div>
        <am-tab-bar v-model:active-key="activeKey" :items="items" floating :glass="glass" fixed placeholder />
      </div>
    </div>
  </am-config-provider>
</template>

<style scoped>
/* transform makes inner fixed elements position relative to this container */
.viewport {
  height: 420px;
  overflow: hidden;
  color: var(--am-color-text);
  background: var(--am-color-bg-layout);
  transform: translateZ(0);
}

.scroller {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
  box-sizing: border-box;
  height: 100%;
  padding: 12px;
  overflow-y: auto;
}

.scroller > :last-child,
.controls {
  grid-column: 1 / -1;
}

.controls {
  display: flex;
  gap: 8px;
  align-items: center;
}

.tile {
  display: flex;
  align-items: flex-end;
  box-sizing: border-box;
  height: 110px;
  padding: 12px;
  color: #fff;
  font-weight: 600;
  border-radius: 16px;
}
</style>
```
