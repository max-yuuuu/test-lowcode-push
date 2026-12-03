<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, reactive, ref } from 'vue'
import { Button, Field, TextInput, type Column } from '@yuanda-lowcode-ai/scaffold-ui/components/ui'
import { FormDialog } from '@yuanda-lowcode-ai/scaffold-ui/components/business'
import { useListPage } from '@yuanda-lowcode-ai/scaffold-ui/composables/list'
import { pushToast, toastError } from '@yuanda-lowcode-ai/scaffold-ui/composables/toast'
import { confirm } from '@yuanda-lowcode-ai/scaffold-ui/composables/confirm'
import { required, validate } from '@yuanda-lowcode-ai/scaffold-ui/utils/validate'
import { demoApi, type DemoRow } from '@/api/demo/demo'
import { createGeneratedPageRuntime, resolveGeneratedTarget } from '@yuanda-lowcode-ai/scaffold-ui/composables/generated-behavior'
import type { JsonValue, PageDesignV2 } from '@yuanda-lowcode-ai/scaffold-ui/capabilities'

type DialogOpenOptions = { title?: string, desc?: string }
const props = withDefaults(defineProps<{ parameters?: Record<string, JsonValue>; options?: DialogOpenOptions }>(), { parameters: () => ({}), options: () => ({}) })
const emit = defineEmits<{ saved: []; closed: [] }>()
const dialogTitle = ref('123')
const dialogDesc = ref('期望')
const saving = ref(false)
const loading = ref(false)
const errors = ref<Record<string, string>>({})
type DemoForm = {
  name: string | null
}
const form: DemoForm = reactive({
  name: computed({
    get: () => {
      const value = pageBehavior.propValue('9ac256b0-3a9b-40dd-8f75-8b3aac38a463', 'modelValue')
      return (value === undefined ? '' : value) as string | null
    },
    set: (value: string | null) => pageBehavior.update('9ac256b0-3a9b-40dd-8f75-8b3aac38a463', 'modelValue', value),
  }),
})
let requestedClose: { saved: boolean } | null = null
function finishPageAction(success: boolean) {
  const request = requestedClose
  requestedClose = null
  if (!request || !success || pageBehavior.runtime.disposed) return
  dialog.value = false
  if (request.saved) emit('saved')
  emit('closed')
}
const behaviorDocument = {"flows":[{"id":"demo-dialog-load","name":"加载：参数映射及编辑详情回填","edges":[{"id":"demo-dialog-load#edge-0","port":"next","source":"demo-dialog-load#start","target":"demo-dialog-load#map-parameters"},{"id":"demo-dialog-load#edge-1","port":"next","source":"demo-dialog-load#map-parameters","target":"demo-dialog-load#is-new"},{"id":"demo-dialog-load#edge-2","port":"true","source":"demo-dialog-load#is-new","target":"demo-dialog-load#ready"},{"id":"demo-dialog-load#edge-3","port":"false","source":"demo-dialog-load#is-new","target":"demo-dialog-load#detail"},{"id":"demo-dialog-load#edge-4","port":"next","source":"demo-dialog-load#detail","target":"demo-dialog-load#backfill"},{"id":"demo-dialog-load#edge-5","port":"next","source":"demo-dialog-load#backfill","target":"demo-dialog-load#ready"},{"id":"demo-dialog-load#edge-6","port":"next","source":"demo-dialog-load#ready","target":"demo-dialog-load#end"},{"id":"demo-dialog-load#edge-7","port":"next","source":"demo-dialog-load#error","target":"demo-dialog-load#error-end"}],"nodes":[{"id":"demo-dialog-load#start","type":"trigger","editor":{"x":400,"y":40}},{"id":"demo-dialog-load#map-parameters","type":"assign","value":{"path":["parameters"],"source":"eventPayload","fallback":{"id":null,"name":""}},"editor":{"x":400,"y":180},"variableId":"demo-record"},{"id":"demo-dialog-load#is-new","type":"condition","editor":{"x":400,"y":340},"condition":{"value":{"path":["id"],"source":"variable","fallback":null,"variableId":"demo-record"},"operator":"isNull"}},{"id":"demo-dialog-load#detail","type":"api","editor":{"x":680,"y":500},"params":{"id":{"path":["id"],"source":"variable","variableId":"demo-record"}},"operationId":"detail"},{"id":"demo-dialog-load#backfill","type":"assign","value":{"nodeId":"demo-dialog-load#detail","source":"stepResult"},"editor":{"x":680,"y":660},"variableId":"demo-record"},{"id":"demo-dialog-load#ready","type":"assign","value":{"value":true,"source":"literal"},"editor":{"x":400,"y":820},"variableId":"demo-ready"},{"id":"demo-dialog-load#end","type":"end","editor":{"x":400,"y":980}},{"id":"demo-dialog-load#error","type":"pageAction","action":"toast","editor":{"x":1000,"y":180},"params":{"tone":{"value":"danger","source":"literal"},"message":{"value":"详情加载失败，请关闭弹窗后重试","source":"literal"}}},{"id":"demo-dialog-load#error-end","type":"end","editor":{"x":1000,"y":340}}],"policy":{"reentry":"ignore","timeoutMs":30000},"variables":[],"entryNodeId":"demo-dialog-load#start","catchEntryNodeId":"demo-dialog-load#error"},{"id":"demo-dialog-save-click","name":"保存：按主键分支新增或修改","edges":[{"id":"demo-dialog-save-click#edge-0","port":"next","source":"demo-dialog-save-click#start","target":"demo-dialog-save-click#ready"},{"id":"demo-dialog-save-click#edge-1","port":"true","source":"demo-dialog-save-click#ready","target":"demo-dialog-save-click#is-new"},{"id":"demo-dialog-save-click#edge-2","port":"false","source":"demo-dialog-save-click#ready","target":"demo-dialog-save-click#not-ready"},{"id":"demo-dialog-save-click#edge-3","port":"next","source":"demo-dialog-save-click#not-ready","target":"demo-dialog-save-click#blocked-end"},{"id":"demo-dialog-save-click#edge-4","port":"true","source":"demo-dialog-save-click#is-new","target":"demo-dialog-save-click#create"},{"id":"demo-dialog-save-click#edge-5","port":"false","source":"demo-dialog-save-click#is-new","target":"demo-dialog-save-click#update"},{"id":"demo-dialog-save-click#edge-6","port":"next","source":"demo-dialog-save-click#create","target":"demo-dialog-save-click#success"},{"id":"demo-dialog-save-click#edge-7","port":"next","source":"demo-dialog-save-click#update","target":"demo-dialog-save-click#success"},{"id":"demo-dialog-save-click#edge-8","port":"next","source":"demo-dialog-save-click#success","target":"demo-dialog-save-click#close"},{"id":"demo-dialog-save-click#edge-9","port":"next","source":"demo-dialog-save-click#close","target":"demo-dialog-save-click#end"},{"id":"demo-dialog-save-click#edge-10","port":"next","source":"demo-dialog-save-click#error","target":"demo-dialog-save-click#error-end"}],"nodes":[{"id":"demo-dialog-save-click#start","type":"trigger","editor":{"x":400,"y":40}},{"id":"demo-dialog-save-click#ready","type":"condition","editor":{"x":400,"y":180},"condition":{"left":{"source":"variable","variableId":"demo-ready"},"right":{"value":true,"source":"literal"},"operator":"eq"}},{"id":"demo-dialog-save-click#not-ready","type":"pageAction","action":"toast","editor":{"x":80,"y":340},"params":{"tone":{"value":"danger","source":"literal"},"message":{"value":"页面尚未完成初始化，请关闭后重试","source":"literal"}}},{"id":"demo-dialog-save-click#blocked-end","type":"end","editor":{"x":80,"y":500}},{"id":"demo-dialog-save-click#is-new","type":"condition","editor":{"x":600,"y":340},"condition":{"value":{"path":["id"],"source":"variable","fallback":null,"variableId":"demo-record"},"operator":"isNull"}},{"id":"demo-dialog-save-click#create","type":"api","editor":{"x":400,"y":500},"params":{"name":{"path":["name"],"source":"variable","fallback":null,"variableId":"demo-record"}},"operationId":"create"},{"id":"demo-dialog-save-click#update","type":"api","editor":{"x":760,"y":500},"params":{"id":{"path":["id"],"source":"variable","variableId":"demo-record"},"name":{"path":["name"],"source":"variable","fallback":null,"variableId":"demo-record"}},"operationId":"update"},{"id":"demo-dialog-save-click#success","type":"pageAction","action":"toast","editor":{"x":600,"y":660},"params":{"tone":{"value":"ok","source":"literal"},"message":{"value":"保存成功","source":"literal"}}},{"id":"demo-dialog-save-click#close","type":"pageAction","action":"closePage","editor":{"x":600,"y":820},"params":{"saved":{"value":true,"source":"literal"}}},{"id":"demo-dialog-save-click#end","type":"end","editor":{"x":600,"y":980}},{"id":"demo-dialog-save-click#error","type":"pageAction","action":"toast","editor":{"x":1100,"y":180},"params":{"tone":{"value":"danger","source":"literal"},"message":{"value":"保存失败，请检查后重试","source":"literal"}}},{"id":"demo-dialog-save-click#error-end","type":"end","editor":{"x":1100,"y":340}}],"policy":{"reentry":"ignore","timeoutMs":30000},"variables":[],"entryNodeId":"demo-dialog-save-click#start","catchEntryNodeId":"demo-dialog-save-click#error"},{"id":"demo-dialog-save-submit","name":"回车提交：按主键分支新增或修改","edges":[{"id":"demo-dialog-save-submit#edge-0","port":"next","source":"demo-dialog-save-submit#start","target":"demo-dialog-save-submit#ready"},{"id":"demo-dialog-save-submit#edge-1","port":"true","source":"demo-dialog-save-submit#ready","target":"demo-dialog-save-submit#is-new"},{"id":"demo-dialog-save-submit#edge-2","port":"false","source":"demo-dialog-save-submit#ready","target":"demo-dialog-save-submit#not-ready"},{"id":"demo-dialog-save-submit#edge-3","port":"next","source":"demo-dialog-save-submit#not-ready","target":"demo-dialog-save-submit#blocked-end"},{"id":"demo-dialog-save-submit#edge-4","port":"true","source":"demo-dialog-save-submit#is-new","target":"demo-dialog-save-submit#create"},{"id":"demo-dialog-save-submit#edge-5","port":"false","source":"demo-dialog-save-submit#is-new","target":"demo-dialog-save-submit#update"},{"id":"demo-dialog-save-submit#edge-6","port":"next","source":"demo-dialog-save-submit#create","target":"demo-dialog-save-submit#success"},{"id":"demo-dialog-save-submit#edge-7","port":"next","source":"demo-dialog-save-submit#update","target":"demo-dialog-save-submit#success"},{"id":"demo-dialog-save-submit#edge-8","port":"next","source":"demo-dialog-save-submit#success","target":"demo-dialog-save-submit#close"},{"id":"demo-dialog-save-submit#edge-9","port":"next","source":"demo-dialog-save-submit#close","target":"demo-dialog-save-submit#end"},{"id":"demo-dialog-save-submit#edge-10","port":"next","source":"demo-dialog-save-submit#error","target":"demo-dialog-save-submit#error-end"}],"nodes":[{"id":"demo-dialog-save-submit#start","type":"trigger","editor":{"x":400,"y":40}},{"id":"demo-dialog-save-submit#ready","type":"condition","editor":{"x":400,"y":180},"condition":{"left":{"source":"variable","variableId":"demo-ready"},"right":{"value":true,"source":"literal"},"operator":"eq"}},{"id":"demo-dialog-save-submit#not-ready","type":"pageAction","action":"toast","editor":{"x":80,"y":340},"params":{"tone":{"value":"danger","source":"literal"},"message":{"value":"页面尚未完成初始化，请关闭后重试","source":"literal"}}},{"id":"demo-dialog-save-submit#blocked-end","type":"end","editor":{"x":80,"y":500}},{"id":"demo-dialog-save-submit#is-new","type":"condition","editor":{"x":600,"y":340},"condition":{"value":{"path":["id"],"source":"variable","fallback":null,"variableId":"demo-record"},"operator":"isNull"}},{"id":"demo-dialog-save-submit#create","type":"api","editor":{"x":400,"y":500},"params":{"name":{"path":["name"],"source":"variable","fallback":null,"variableId":"demo-record"}},"operationId":"create"},{"id":"demo-dialog-save-submit#update","type":"api","editor":{"x":760,"y":500},"params":{"id":{"path":["id"],"source":"variable","variableId":"demo-record"},"name":{"path":["name"],"source":"variable","fallback":null,"variableId":"demo-record"}},"operationId":"update"},{"id":"demo-dialog-save-submit#success","type":"pageAction","action":"toast","editor":{"x":600,"y":660},"params":{"tone":{"value":"ok","source":"literal"},"message":{"value":"保存成功","source":"literal"}}},{"id":"demo-dialog-save-submit#close","type":"pageAction","action":"closePage","editor":{"x":600,"y":820},"params":{"saved":{"value":true,"source":"literal"}}},{"id":"demo-dialog-save-submit#end","type":"end","editor":{"x":600,"y":980}},{"id":"demo-dialog-save-submit#error","type":"pageAction","action":"toast","editor":{"x":1100,"y":180},"params":{"tone":{"value":"danger","source":"literal"},"message":{"value":"保存失败，请检查后重试","source":"literal"}}},{"id":"demo-dialog-save-submit#error-end","type":"end","editor":{"x":1100,"y":340}}],"policy":{"reentry":"ignore","timeoutMs":30000},"variables":[],"entryNodeId":"demo-dialog-save-submit#start","catchEntryNodeId":"demo-dialog-save-submit#error"},{"id":"demo-dialog-close","name":"关闭：取消且不刷新列表","edges":[{"id":"demo-dialog-close#edge-0","port":"next","source":"demo-dialog-close#start","target":"demo-dialog-close#close"},{"id":"demo-dialog-close#edge-1","port":"next","source":"demo-dialog-close#close","target":"demo-dialog-close#end"}],"nodes":[{"id":"demo-dialog-close#start","type":"trigger","editor":{"x":400,"y":40}},{"id":"demo-dialog-close#close","type":"pageAction","action":"closePage","editor":{"x":400,"y":180},"params":{"saved":{"value":false,"source":"literal"}}},{"id":"demo-dialog-close#end","type":"end","editor":{"x":400,"y":340}}],"policy":{"reentry":"ignore","timeoutMs":30000},"variables":[],"entryNodeId":"demo-dialog-close#start"}],"variables":[{"id":"demo-record","code":"record","type":{"type":"object","fields":{"id":{"type":"number","nullable":true},"name":{"type":"string","nullable":true}},"additionalProperties":true},"label":"当前记录","nullable":false,"description":"新增或编辑共用的数据；id 为主键，name 为名称。","defaultValue":{"id":null,"name":""}},{"id":"demo-ready","code":"ready","type":{"type":"boolean"},"label":"初始化已完成","nullable":false,"description":"详情加载成功后才允许保存，避免加载失败时误新增。","defaultValue":false}],"propBindings":[{"id":"demo-name-binding","mode":"twoWay","prop":"modelValue","value":{"path":["name"],"source":"variable","variableId":"demo-record"},"targetNodeId":"9ac256b0-3a9b-40dd-8f75-8b3aac38a463"}],"eventBindings":[{"id":"demo-load-binding","event":"page-load","flowId":"demo-dialog-load","source":{"kind":"page"},"enabled":true},{"id":"demo-save-click-binding","event":"click","flowId":"demo-dialog-save-click","source":{"kind":"component","nodeId":"6cbb0a70-9b53-465c-99df-4b1e2f581827"},"enabled":true,"replaceDefault":true},{"id":"demo-save-submit-binding","event":"submit","flowId":"demo-dialog-save-submit","source":{"kind":"component","nodeId":"37b81199-98a5-40cc-8925-1626e366b36d"},"enabled":true,"replaceDefault":true},{"id":"demo-close-binding","event":"close","flowId":"demo-dialog-close","source":{"kind":"component","nodeId":"37b81199-98a5-40cc-8925-1626e366b36d"},"enabled":true,"replaceDefault":true}]} as unknown as PageDesignV2['behavior']
const behaviorTargets: Record<string, unknown> = {
}
const behaviorComponentTypes: Record<string, string> = {
  '37b81199-98a5-40cc-8925-1626e366b36d': 'FormDialog',
  '6cbb0a70-9b53-465c-99df-4b1e2f581827': 'Button',
  '9ac256b0-3a9b-40dd-8f75-8b3aac38a463': 'TextInput',
}
const pageBehavior = createGeneratedPageRuntime({
  document: { version: '2.0', pageType: 'dialog', modelRef: 'generated', layout: { id: 'generated', type: 'GeneratedPage' }, behavior: behaviorDocument } as unknown as PageDesignV2,
  host: {
    componentOfNode: nodeId => behaviorComponentTypes[nodeId],
    resolveTarget: (nodeId, scope) => resolveGeneratedTarget(pageBehavior.targets, nodeId, scope, behaviorTargets),
    runPageAction: async (action: string, args: Record<string, unknown>) => {
      if (action === 'closePage') {
        requestedClose = { saved: args.saved === true }
        return undefined
      }
      if (action === 'state.set') {
        throw new Error('弹窗页未绑定 open 页面状态，不能执行 state.set')
        return undefined
      }
      if (action === 'toast') { pushToast(String(args.message ?? ''), args.tone === 'danger' ? 'danger' : args.tone === 'ok' ? 'ok' : 'info'); return undefined }
      if (action === 'confirm.ask') return await confirm({ title: String(args.title ?? '确认'), message: String(args.message ?? ''), danger: Boolean(args.danger) })
      throw new Error('弹窗页动作「' + action + '」尚未适配')
    },
    invokeOperation: async (operationId: string, params: Record<string, unknown>, context: { nodeId: string; signal: AbortSignal }) => {
      context.signal.throwIfAborted()
      const method = operationId.split('.').pop() ?? ''
      if (!method) throw new Error('operation「' + operationId + '」缺少接口编码')
      const requireOperationId = (params: Record<string, unknown>) => {
        const id = params.id
        if (id === undefined || id === null || id === '') throw new Error('operation「' + operationId + '」缺少 params.id')
        return id as never
      }
      if (method === 'list') return await demoApi.list(params as never, context.signal)
      if (method === 'export') return await demoApi.export(params as never, context.signal)
      if (method === 'create') return await demoApi.create(params as never, context.signal)
      if (method === 'update') return await demoApi.update(requireOperationId(params), params as never, context.signal)
      if (method === 'detail') return await demoApi.detail(requireOperationId(params), context.signal)
      if (method === 'remove') return await demoApi.remove(requireOperationId(params), context.signal)
      return await demoApi.invoke(method, params, context.signal)
    },
  },
})
const dialog = ref(false)
const behaviorTargetDisposers = new Map<string, () => void>()
const behaviorTargetRef = (nodeId: string) => (instance: unknown | null) => {
  behaviorTargetDisposers.get(nodeId)?.()
  behaviorTargetDisposers.delete(nodeId)
  if (instance != null) behaviorTargetDisposers.set(nodeId, pageBehavior.targets.register(nodeId, instance))
}
function disposeBehaviorTargets() {
  for (const dispose of behaviorTargetDisposers.values()) dispose()
  behaviorTargetDisposers.clear()
}
async function dispatchPageEvent(nodeId: string, event: string) {
  try {
    const results = await pageBehavior.runtime.dispatch({ kind: 'component', nodeId }, event)
    if (results.some(result => result.status === 'failed' && !result.handled)) throw new Error(results.find(result => result.status === 'failed' && !result.handled)?.error?.message ?? '弹窗事件执行失败')
    finishPageAction(results.length > 0 && results.every(result => result.status === 'success'))
    return results
  } finally {
  }
}
async function dispatchFormEvent(event: string) {
  await dispatchPageEvent('37b81199-98a5-40cc-8925-1626e366b36d', event)
}
async function runDefaultThenFlow(run: () => unknown, nodeId: string, event = 'click') {
  if (await run() === false) return
  try {
    await dispatchPageEvent(nodeId, event)
  } catch (error) {
    toastError(error, '操作已执行，但后续流程失败')
  }
}
function applyOpenOptions(options: DialogOpenOptions) {
  dialogTitle.value = options.title || '123'
  dialogDesc.value = options.desc || '期望'
}
async function submit(nodeId = '37b81199-98a5-40cc-8925-1626e366b36d', event = 'submit') {
  if (saving.value || loading.value) return false
  errors.value = validate(form, {
  })
  if (Object.keys(errors.value).length) return false
  const configured = behaviorDocument.eventBindings.some(binding => binding.enabled !== false && binding.source.kind === 'component' && binding.source.nodeId === nodeId && binding.event === event)
  if (!configured) { pushToast('请先配置保存事件编排', 'danger'); return false }
  saving.value = true
  try {
    const results = await dispatchPageEvent(nodeId, event)
    return results.length > 0 && results.every(result => result.status === 'success')
  } catch (error) {
    toastError(error, '测试模型保存失败')
    return false
  } finally {
    saving.value = false
  }
}
async function close() {
  if (!true) dialog.value = false
  try {
    await dispatchFormEvent('close')
  } catch (error) {
    toastError(error, '关闭流程失败')
  }
  if (!dialog.value) emit('closed')
}
onMounted(() => {
  applyOpenOptions(props.options)
  dialog.value = true
  loading.value = true
  void pageBehavior.pageLoad({ payload: { parameters: JSON.parse(JSON.stringify(props.parameters)) } }).then(results => {
    finishPageAction(results.length > 0 && results.every(result => result.status === 'success'))
    if (!pageBehavior.runtime.disposed && results.some(result => result.status === 'failed' && !result.handled)) {
      pushToast('页面初始化失败', 'danger')
    }
  }).finally(() => { loading.value = false })
})
onBeforeUnmount(() => { disposeBehaviorTargets(); pageBehavior.dispose() })
defineExpose({ close })
</script>

<template>
  <FormDialog :open="dialog" :title="dialogTitle" :sub="dialogDesc" :width="1000" :height="560" :saving="saving || loading" :ref="behaviorTargetRef('37b81199-98a5-40cc-8925-1626e366b36d')" @close="close" @submit="submit()">
    <Field label="名称" wide :error="errors.name">
      <TextInput :model-value="form.name" @update:model-value="pageBehavior.update('9ac256b0-3a9b-40dd-8f75-8b3aac38a463', 'modelValue', $event)" :ref="behaviorTargetRef('9ac256b0-3a9b-40dd-8f75-8b3aac38a463')" />
    </Field>
    <template #footer>
      <div class="dialog-footer" :style="{ justifyContent: 'right' }">
        <Button :loading="saving || loading" :ref="behaviorTargetRef('6cbb0a70-9b53-465c-99df-4b1e2f581827')" @click="submit('6cbb0a70-9b53-465c-99df-4b1e2f581827', 'click')">保存</Button>
      </div>
    </template>
  </FormDialog>
</template>

<style scoped>
.dialog-footer,
.dialog-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.dialog-actions {
  grid-column: 1 / -1;
  margin-bottom: 12px;
}

.dialog-table {
  grid-column: 1 / -1;
}

.dialog-query {
  margin-bottom: 12px;
}

.dialog-search {
  align-self: end;
}
</style>
