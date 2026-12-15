# Glass

`token.glass` turns on glass: the nav bar, tab bar, cards and popups become translucent and blur what is behind them. It composes with the dark and compact algorithms; `glassBlur`, `glassOpacity` and `glassOpacityElevated` tune the blur and the opacity. Glass needs something to show through: the richer the background, the stronger the effect.

## Source

```vue
<script setup lang="ts">
import { AppstoreOutlined, HomeOutlined, UserOutlined } from '@antdv-next/icons'
import { computed, h, ref } from 'vue'

const glass = ref(true)
const dark = ref(false)
const blur = ref(20)
const opacity = ref(68)

const theme = computed(() => ({
  algorithm: dark.value ? 'dark' as const : 'default' as const,
  token: { glass: glass.value, glassBlur: blur.value, glassOpacity: opacity.value / 100 },
}))

const tabs = [
  { key: 'home', title: 'Home', icon: () => h(HomeOutlined) },
  { key: 'apps', title: 'Apps', icon: () => h(AppstoreOutlined), badge: 3 },
  { key: 'me', title: 'Me', icon: () => h(UserOutlined) },
]
const actions = [{ key: 'share', text: 'Share' }, { key: 'copy', text: 'Copy link' }, { key: 'delete', text: 'Delete', danger: true }]

const sheetOpen = ref(false)
const modalOpen = ref(false)
const popupOpen = ref(false)
</script>

<template>
  <am-config-provider :theme="theme">
    <div class="stage">
      <am-nav-bar title="Glass" fixed placeholder :bordered="false" />
      <div class="content">
        <am-card title="Controls">
          <div class="row">
            <span>Glass</span>
            <am-switch v-model:checked="glass" size="small" />
          </div>
          <div class="row">
            <span>Dark</span>
            <am-switch v-model:checked="dark" size="small" />
          </div>
          <div class="row">
            <span>Blur</span>
            <am-slider v-model:value="blur" class="slider" :min="0" :max="40" />
          </div>
          <div class="row">
            <span>Opacity</span>
            <am-slider v-model:value="opacity" class="slider" :min="20" :max="100" />
          </div>
        </am-card>
        <am-card title="Popups" :actions="['Like', 'Reply']">
          <am-flex gap="small" wrap>
            <am-button size="small" @click="sheetOpen = true">
              ActionSheet
            </am-button>
            <am-button size="small" @click="modalOpen = true">
              Modal
            </am-button>
            <am-button size="small" @click="popupOpen = true">
              Popup
            </am-button>
            <am-popover :actions="actions" trigger="click" placement="top">
              <am-button size="small">
                Popover
              </am-button>
            </am-popover>
          </am-flex>
        </am-card>
        <am-card v-for="i in 3" :key="i" :title="`Card ${i}`">
          Scroll: the bars blur whatever passes behind them.
        </am-card>
      </div>
      <am-tab-bar :items="tabs" fixed placeholder :safe-area="false" :bordered="false" />
    </div>
    <am-action-sheet v-model:open="sheetOpen" :actions="actions" title="Actions" cancel-text="Cancel" />
    <am-modal v-model:open="modalOpen" title="Glass modal" content="The page shows through the dialog." @ok="modalOpen = false" />
    <am-popup v-model:open="popupOpen" round closable>
      <div class="popup">
        The page shows through the popup.
      </div>
    </am-popup>
  </am-config-provider>
</template>

<style scoped>
/* `transform` makes the stage the viewport of the fixed bars, the content scrolls between them */
.stage {
  position: relative;
  height: 560px;
  overflow: hidden;
  background:
    radial-gradient(circle at 15% 15%, #ff7a45 0, transparent 38%),
    radial-gradient(circle at 85% 25%, #9254de 0, transparent 42%),
    radial-gradient(circle at 20% 75%, #36cfc9 0, transparent 42%),
    radial-gradient(circle at 85% 85%, #f759ab 0, transparent 40%), #4096ff;
  transform: translateZ(0);
}

.content {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  gap: 12px;
  padding: 58px 12px 62px;
  overflow-y: auto;
}

.content > * {
  flex: none;
}

.row {
  display: flex;
  gap: 16px;
  align-items: center;
  justify-content: space-between;
  min-height: 36px;
}

.slider {
  flex: 1;
  max-width: 200px;
}

.popup {
  padding: 48px 24px 72px;
  text-align: center;
}
</style>
```
