# Link

`Typography.Link` is an inline link that flows with the text. It supports `type`, `disabled`, decorations, single-line ellipsis and copying. `rel="noopener noreferrer"` is added automatically with `target="_blank"`.

## Source

```vue
<script setup lang="ts">
import { ref } from 'vue'

const tapped = ref('Nothing tapped yet')
</script>

<template>
  <am-flex vertical gap="small">
    <am-typography-paragraph>
      By continuing you agree to the
      <am-typography-link href="https://antdv-next.com" target="_blank">
        Terms of Service
      </am-typography-link>
      and the
      <am-typography-link @click="tapped = 'Privacy Policy tapped'">
        Privacy Policy
      </am-typography-link>.
    </am-typography-paragraph>
    <am-typography-link type="danger" underline @click="tapped = 'Delete account tapped'">
      Delete account
    </am-typography-link>
    <am-typography-link href="https://antdv-next.com" disabled>
      Disabled link
    </am-typography-link>
    <am-typography-link href="https://antdv-next.com" target="_blank" ellipsis>
      https://antdv-next.com/components/typography?from=a-very-long-link-that-is-truncated
    </am-typography-link>
    <am-typography-text type="secondary">
      {{ tapped }}
    </am-typography-text>
  </am-flex>
</template>
```
