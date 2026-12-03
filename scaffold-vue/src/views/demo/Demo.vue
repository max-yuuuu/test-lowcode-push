<script setup lang="ts">
import { nextTick, ref } from 'vue'
import { Field, type Column } from '@yuanda-lowcode-ai/scaffold-ui/components/ui'
import { ListPage, PermissionButton, RowActions } from '@yuanda-lowcode-ai/scaffold-ui/components/business'
import { useListPage } from '@yuanda-lowcode-ai/scaffold-ui/composables/list'
import { confirm } from '@yuanda-lowcode-ai/scaffold-ui/composables/confirm'
import { pushToast, toastError } from '@yuanda-lowcode-ai/scaffold-ui/composables/toast'
import { demoApi, type DemoRow } from '@/api/demo/demo'
type DialogOpenOptions = { title?: string, desc?: string }
function dialogOpenOptions(args: Record<string, unknown>): DialogOpenOptions {
  return {
    ...(typeof args.title === 'string' && args.title ? { title: args.title } : {}),
    ...(typeof args.desc === 'string' && args.desc ? { desc: args.desc } : {}),
  }
}
type DialogPage = { close(): void }
import DemoDialog from './dialogs/DemoDialog.vue'
const activeDialog = ref<{ pageId: string; parameters: Record<string, JsonValue>; options: DialogOpenOptions; key: number } | null>(null)
let dialogSequence = 0
const dialogPages: Record<string, DialogPage | null> = {
  '34': null,
}
function setDialogPage(pageId: string, instance: unknown | null) {
  dialogPages[pageId] = instance as DialogPage | null
}
async function openDialogPage(pageId: unknown, args: Record<string, unknown>) {
  if (typeof pageId !== 'string' || !(pageId in dialogPages)) throw new Error('引用的弹窗页未生成或不可用：' + String(pageId))
  const parameters = args.params ?? (args.id === undefined || args.id === null ? {} : { id: args.id })
  if (!parameters || typeof parameters !== 'object' || Array.isArray(parameters)) throw new Error('弹窗传入参数必须是对象')
  const snapshot = JSON.parse(JSON.stringify(parameters)) as Record<string, JsonValue>
  const sequence = ++dialogSequence
  activeDialog.value = null
  await nextTick()
  if (sequence !== dialogSequence) return false
  activeDialog.value = { pageId, parameters: snapshot, options: dialogOpenOptions(args), key: sequence }
  await nextTick()
  return true
}
import { onBeforeUnmount, onMounted } from 'vue'
import { createGeneratedPageRuntime, resolveGeneratedTarget } from '@yuanda-lowcode-ai/scaffold-ui/composables/generated-behavior'
import type { JsonValue, PageDesignV2 } from '@yuanda-lowcode-ai/scaffold-ui/capabilities'

/* ============================================================
   由低代码设计器生成的页面。按模型定义生成，属 B 档：每次发布整文件覆盖。
   版式固定走 ListPage + useListPage（查询 / 重置 / 分页 / 导出 / 行操作都是公共能力），
   页面只声明字段、列与动作。要加区块写到 src/views/demo/overrides/ 里；
   要长期人工接管这一页，就把它改名并让发布不再产出它 —— 现在它每次发布都会被整文件覆盖。
   ============================================================ */

type DemoQuery = {
}

const list = useListPage<DemoRow, DemoQuery>({
  query: {
  },
  fetch: params => demoApi.list(params),
  exporter: params => demoApi.export(params),
  exportName: '测试模型.csv',
})

// 页面行为（2.0）：装配共享执行内核；页面动作接列表/提示/确认，方法实例与 operation 由 overrides 注入。
const behaviorDocument = {"flows":[{"id":"demo-list-create","name":"新增：打开空白弹窗","edges":[{"id":"demo-list-create#edge-0","port":"next","source":"demo-list-create#start","target":"demo-list-create#open"},{"id":"demo-list-create#edge-1","port":"next","source":"demo-list-create#open","target":"demo-list-create#end"}],"nodes":[{"id":"demo-list-create#start","type":"trigger","editor":{"x":400,"y":40}},{"id":"demo-list-create#open","type":"pageAction","action":"openPage","editor":{"x":400,"y":180},"params":{"page":{"source":"literal","value":"34"},"title":{"value":"新增测试模型","source":"literal"},"params":{"value":{},"source":"literal"}}},{"id":"demo-list-create#end","type":"end","editor":{"x":400,"y":340}}],"policy":{"reentry":"ignore","timeoutMs":30000},"variables":[],"entryNodeId":"demo-list-create#start"},{"id":"demo-list-edit","name":"编辑：传当前行并打开弹窗","edges":[{"id":"demo-list-edit#edge-0","port":"next","source":"demo-list-edit#start","target":"demo-list-edit#open"},{"id":"demo-list-edit#edge-1","port":"next","source":"demo-list-edit#open","target":"demo-list-edit#end"}],"nodes":[{"id":"demo-list-edit#start","type":"trigger","editor":{"x":400,"y":40}},{"id":"demo-list-edit#open","type":"pageAction","action":"openPage","editor":{"x":400,"y":180},"params":{"page":{"source":"literal","value":"34"},"title":{"value":"编辑测试模型","source":"literal"},"params":{"path":[],"source":"rowField"}}},{"id":"demo-list-edit#end","type":"end","editor":{"x":400,"y":340}}],"policy":{"reentry":"ignore","timeoutMs":30000},"variables":[],"entryNodeId":"demo-list-edit#start"},{"id":"demo-list-delete","name":"删除：确认后删除并刷新列表","edges":[{"id":"demo-list-delete#edge-0","port":"next","source":"demo-list-delete#start","target":"demo-list-delete#confirm"},{"id":"demo-list-delete#edge-1","port":"next","source":"demo-list-delete#confirm","target":"demo-list-delete#delete"},{"id":"demo-list-delete#edge-2","port":"next","source":"demo-list-delete#delete","target":"demo-list-delete#end"}],"nodes":[{"id":"demo-list-delete#start","type":"trigger","editor":{"x":400,"y":40}},{"id":"demo-list-delete#confirm","type":"pageAction","action":"confirm.ask","editor":{"x":400,"y":180},"params":{"title":{"value":"删除测试模型","source":"literal"},"danger":{"value":true,"source":"literal"},"message":{"value":"删除后无法恢复，确定删除当前记录吗？","source":"literal"}}},{"id":"demo-list-delete#delete","type":"pageAction","action":"delete","editor":{"x":400,"y":340},"params":{"id":{"path":["id"],"source":"rowField"},"confirm":{"value":false,"source":"literal"}}},{"id":"demo-list-delete#end","type":"end","editor":{"x":400,"y":500}}],"policy":{"reentry":"ignore","timeoutMs":30000},"variables":[],"entryNodeId":"demo-list-delete#start"}],"variables":[],"propBindings":[],"eventBindings":[{"id":"demo-create-binding","event":"click","flowId":"demo-list-create","source":{"kind":"component","nodeId":"5d710e3a-4e77-4791-8f78-2e42d8fc15dd"},"enabled":true,"replaceDefault":true},{"id":"demo-edit-binding","event":"click","flowId":"demo-list-edit","source":{"kind":"component","nodeId":"372f7992-553f-439c-a2fc-87eeb006c709"},"enabled":true,"replaceDefault":true},{"id":"demo-delete-binding","event":"click","flowId":"demo-list-delete","source":{"kind":"component","nodeId":"63d05275-124a-4e59-af7f-6c1151037bcf"},"enabled":true,"replaceDefault":true}]} as unknown as PageDesignV2['behavior']
// 页面级能力与组件实例分开：表格刷新/查询是列表代理，不伪装成物料实例。
const behaviorTargets: Record<string, unknown> = {
  '549e6471-c0a0-4eb1-9649-bcc05b7c9ef8': { refresh: () => list.load(), search: () => list.search() },
}
const behaviorComponentTypes: Record<string, string> = {
  'd14d93a4-773f-4f19-88d1-5cb38d4d3552': 'SearchForm',
  'af31a406-8a12-42e1-8e10-5f422a8fa398': 'Toolbar',
  '5d710e3a-4e77-4791-8f78-2e42d8fc15dd': 'Button',
  '0494f595-b0fb-4105-accc-c29ddf5326c9': 'Button',
  '549e6471-c0a0-4eb1-9649-bcc05b7c9ef8': 'DataTable',
  '3f89af6a-2b08-4e28-a2ef-55b0ca7391b2': 'RowActions',
  '372f7992-553f-439c-a2fc-87eeb006c709': 'Button',
  '63d05275-124a-4e59-af7f-6c1151037bcf': 'Button',
}
const pageBehavior = createGeneratedPageRuntime({
  document: { version: '2.0', pageType: 'list', modelRef: 'generated', layout: { id: 'generated', type: 'GeneratedPage' }, behavior: behaviorDocument } as unknown as PageDesignV2,
  host: {
    componentOfNode: (nodeId: string) => behaviorComponentTypes[nodeId],
    resolveTarget: (nodeId, scope) => resolveGeneratedTarget(pageBehavior.targets, nodeId, scope, behaviorTargets),
    runPageAction: async (action: string, args: Record<string, unknown>) => {
      if (action === 'openPage') {
        return await openDialogPage(args.page, args)
      }
      if (action === 'create') {
        const target = args.dialog ?? args.nodeId
        if (typeof target === 'string' && target in dialogPages) return await openDialogPage(target, args)
        throw new Error('页面动作 create 未配置可用的新增弹窗')
      }
      if (action === 'edit') {
        const target = args.dialog ?? args.nodeId
        if (typeof target === 'string' && target in dialogPages) return await openDialogPage(target, args)
        throw new Error('页面动作 edit 未配置可用的编辑弹窗')
      }
      if (action === 'delete') {
        const removed = await remove({ id: requireActionId(args.id) }, args.confirm !== false)
        if (!removed) throw new Error('删除测试模型未成功')
        return removed
      }
      if (action === 'state.set') {
        throw new Error('页面状态「' + String(args.key) + '」未由本页适配')
        return undefined
      }
      if (action === 'refresh') { await list.load(); return undefined }
      if (action === 'toast') { pushToast(String(args.message ?? ''), args.tone === 'danger' ? 'danger' : args.tone === 'ok' ? 'ok' : 'info'); return undefined }
      if (action === 'confirm.ask') { return await confirm({ title: String(args.title ?? '确认'), message: String(args.message ?? ''), danger: Boolean(args.danger) }) }
      // 未适配动作必须失败可见，不能以 undefined 伪装执行成功。
      throw new Error('页面动作「' + action + '」尚未由生成页宿主适配')
    },
    invokeOperation: async (operationId: string, params: Record<string, unknown>, context: { nodeId: string; signal: AbortSignal }) => {
      context.signal.throwIfAborted()
      // 约定：operation 末段是 CRUD 动作或同模型自定义接口编码
      const method = operationId.split('.').pop() ?? ''
      if (!method) throw new Error('operation「' + operationId + '」缺少接口编码')
      const requireOperationId = (operationId: string, params: Record<string, unknown>) => {
        const id = params.id
        if (id === undefined || id === null || id === '') throw new Error('operation「' + operationId + '」缺少 params.id')
        return id as never
      }
      if (method === 'list') return await demoApi.list(params as never, context.signal)
      if (method === 'export') return await demoApi.export(params as never, context.signal)
      if (method === 'create') return await demoApi.create(params as never, context.signal)
      if (method === 'update') return await demoApi.update(requireOperationId(operationId, params), params as never, context.signal)
      if (method === 'detail') return await demoApi.detail(requireOperationId(operationId, params), context.signal)
      if (method === 'remove') return await demoApi.remove(requireOperationId(operationId, params), context.signal)
      return await demoApi.invoke(method, params, context.signal)
    },
  },
})
async function dispatchPageEvent(nodeId: string, event: string, scope: { row?: DemoRow } = {}) {
  const result = await pageBehavior.runtime.dispatch({ kind: 'component', nodeId }, event, scope as never)
  return result
}
async function runDefaultThenFlow(defaultClick: () => unknown, nodeId: string, event: string, scope: { row?: DemoRow } = {}) {
  if (await defaultClick() === false) return
  await dispatchPageEvent(nodeId, event, scope)
}
function requireActionId(value: unknown): number {
  if (typeof value === 'string' && /^[0-9]+$/.test(value)) value = Number(value)
  if (typeof value !== 'number' || !Number.isSafeInteger(value) || value <= 0) throw new Error('页面动作缺少有效主键 id')
  return value
}
// Vue ref 回调把真实组件实例注册到共享运行时；null/卸载时立即注销。
const behaviorTargetDisposers = new Map<string, () => void>()
const behaviorTargetRef = (nodeId: string, key?: string | number) => (instance: unknown | null) => {
  const slot = JSON.stringify([nodeId, key === undefined ? null : [typeof key, key]])
  behaviorTargetDisposers.get(slot)?.()
  behaviorTargetDisposers.delete(slot)
  if (instance != null) behaviorTargetDisposers.set(slot, pageBehavior.targets.register(nodeId, instance, key))
}
function disposeBehaviorTargets() {
  for (const dispose of behaviorTargetDisposers.values()) dispose()
  behaviorTargetDisposers.clear()
}
onMounted(() => {
  void pageBehavior.pageLoad().then(results => {
    if (!pageBehavior.runtime.disposed && results.some(result => result.status === 'failed' && !result.handled)) {
      pushToast('页面初始化失败', 'danger')
    }
  })
})
onBeforeUnmount(() => { disposeBehaviorTargets(); pageBehavior.dispose() })

const columns: Column[] = [
  { key: 'name', title: '名称', minWidth: 160 },
  { key: 'createTime', title: '创建时间', width: 160 },
  { key: 'actions', title: '操作', width: 112, className: 'col-actions' },
]

async function remove(row: Pick<DemoRow, 'id'>, ask = true) {
  if (ask) {
    const ok = await confirm({
      title: '删除测试模型',
      message: '删除后无法恢复。确认删除这条测试模型吗？',
      confirmText: '删除',
      danger: true,
    })
    if (!ok) return false
  }
  try {
    await demoApi.remove(row.id)
    pushToast('测试模型已删除')
    await list.load()
    return true
  } catch (error) {
    toastError(error, '测试模型删除失败')
    return false
  }
}
</script>

<template>
  <ListPage
    title="测试模型列表页"
    desc="本页由低代码设计器按模型定义生成；要改字段回到设计器改模型再发布。"
    table-title="测试模型列表"
    :list="list"
    :columns="columns"
  >
    <template #actions>
      <PermissionButton perm="demo:demo:add" variant="primary" icon="plus" @click="dispatchPageEvent('5d710e3a-4e77-4791-8f78-2e42d8fc15dd', 'click')">新增</PermissionButton>
    </template>
    <template #cell-createTime="{ row }"><span class="tnum soft">{{ row.createTime ?? '—' }}</span></template>

    <template #cell-actions="{ row }">
      <RowActions label="更多">
        <PermissionButton perm="demo:demo:edit" icon-only icon="edit" label="编辑" :ref="behaviorTargetRef('372f7992-553f-439c-a2fc-87eeb006c709', row.id)" @click="dispatchPageEvent('372f7992-553f-439c-a2fc-87eeb006c709', 'click', { row })" />
        <PermissionButton perm="demo:demo:remove" icon-only icon="trash" label="删除" danger :ref="behaviorTargetRef('63d05275-124a-4e59-af7f-6c1151037bcf', row.id)" @click="dispatchPageEvent('63d05275-124a-4e59-af7f-6c1151037bcf', 'click', { row })" />
      </RowActions>
    </template>
  </ListPage>

  <DemoDialog v-if="activeDialog?.pageId === '34'" :key="activeDialog.key" :parameters="activeDialog.parameters" :options="activeDialog.options" :ref="instance => setDialogPage('34', instance)" @closed="activeDialog = null" @saved="list.load()" />
</template>
