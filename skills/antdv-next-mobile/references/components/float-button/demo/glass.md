# Glass

`glass` turns glass on for this float button only; it follows `theme.token.glass` when not set. On a group it reaches every button inside (the trigger included), and a button can override it with its own `glass`. A square group without trigger becomes one glass card, where a button can only stay opaque with `glass: false`.

## Source

```vue
<script setup lang="ts">
import { CommentOutlined, CustomerServiceOutlined, PlusOutlined, QuestionCircleOutlined } from '@antdv-next/icons'

const abs = { position: 'absolute' } as const
</script>

<template>
  <div class="demo-box">
    <span class="blob blob-1" />
    <span class="blob blob-2" />
    <am-float-button glass :style="{ ...abs, insetInlineEnd: '168px' }">
      <template #icon>
        <PlusOutlined />
      </template>
    </am-float-button>
    <am-float-button-group glass :style="{ ...abs, insetInlineEnd: '96px' }">
      <am-float-button :badge="{ count: 3 }">
        <template #icon>
          <QuestionCircleOutlined />
        </template>
      </am-float-button>
      <am-float-button type="primary">
        <template #icon>
          <CustomerServiceOutlined />
        </template>
      </am-float-button>
    </am-float-button-group>
    <am-float-button-group glass shape="square" :style="abs">
      <am-float-button>
        <template #icon>
          <QuestionCircleOutlined />
        </template>
      </am-float-button>
      <am-float-button>
        <template #icon>
          <CommentOutlined />
        </template>
      </am-float-button>
      <am-float-button content="Reply" />
    </am-float-button-group>
  </div>
</template>

<style scoped>
.demo-box {
  position: relative;
  height: 240px;
  overflow: hidden;
  background: linear-gradient(135deg, #fbc2eb 0%, #a6c1ee 100%);
  border-radius: var(--am-border-radius);
}

.blob {
  position: absolute;
  border-radius: 50%;
}

.blob-1 {
  right: 40px;
  bottom: 60px;
  width: 110px;
  height: 110px;
  background: #ff7eb3;
}

.blob-2 {
  right: 150px;
  bottom: 10px;
  width: 90px;
  height: 90px;
  background: #4d8bff;
}

/* The component variables are declared on the root of the float button (group), so override them on that element */
.demo-box > .am-float-button,
.demo-box > .am-float-button-group {
  --am-float-button-inset-block-end: 24px;
}
</style>
```
