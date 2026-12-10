# useForm, tooltip and cross field rules

`Form.useForm()` creates the instance before the form is mounted (bound through `:ref`), and `Form.useFormInstance()` returns the closest form instance inside a child component. `tooltip` shows a tappable question mark after the label; a function rule can read other fields for cross field validation; a field with `preserve: false` is removed from `model` once it is unmounted.

## Source

```vue
<script setup lang="ts">
import type { FormInstance } from '@antdv-next/mobile'
import { Form } from '@antdv-next/mobile'
import { reactive, ref } from 'vue'

const form = Form.useForm()
const model = reactive<Record<string, any>>({ password: '', confirm: '', invoice: false, company: '' })
const canSubmit = ref(false)

const confirmRules = [
  (instance: FormInstance) => ({
    required: true,
    validator: async (_rule: unknown, value: string) => {
      if (value !== instance.getFieldValue('password'))
        throw new Error('The two passwords do not match')
    },
  }),
]

function onFieldsChange() {
  canSubmit.value = form.isFieldsTouched(['password', 'confirm'], true)
    && form.getFieldsError().every(field => !field.errors.length)
}
</script>

<template>
  <am-form :ref="form" :model="model" @fields-change="onFieldsChange">
    <am-form-item name="password" label="Password" tooltip="At least 6 characters" :rules="[{ required: true, min: 6 }]">
      <am-input-password v-model:value="model.password" placeholder="Please enter" />
    </am-form-item>
    <am-form-item name="confirm" label="Confirm" :rules="confirmRules">
      <am-input-password v-model:value="model.confirm" placeholder="Enter it again" />
    </am-form-item>
    <am-form-item name="invoice" label="Invoice" content-align="end">
      <am-switch v-model:checked="model.invoice" />
    </am-form-item>
    <am-form-item v-if="model.invoice" name="company" label="Company" :preserve="false" :rules="[{ required: true }]">
      <am-input v-model:value="model.company" placeholder="Removed from the model when hidden" />
    </am-form-item>
    <template #footer>
      <am-button type="primary" html-type="submit" block :disabled="!canSubmit">
        Submit
      </am-button>
      <div style="margin-top: 8px; word-break: break-all">
        {{ JSON.stringify(model) }}
      </div>
    </template>
  </am-form>
</template>
```
