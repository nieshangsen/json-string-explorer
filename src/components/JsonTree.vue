<template>
  <div class="tree-shell">
    <div class="tree-toolbar">
      <span class="tree-stats">{{ layout.nodes.length }} nodes</span>
      <button
        class="toolbar-btn"
        :disabled="expandedPaths.size === 0"
        @click="collapseAll"
      >
        Collapse Expanded JSON
      </button>
    </div>

    <div
      ref="scrollRef"
      :class="['tree-scroll', { 'is-panning': isPanning }]"
      @pointerdown="handlePointerDown"
      @pointermove="handlePointerMove"
      @pointerup="handlePointerUp"
      @pointercancel="handlePointerUp"
      @pointerleave="handlePointerUp"
    >
      <div
        class="tree-stage"
        :style="{
          width: `${canvas.width}px`,
          height: `${canvas.height}px`
        }"
      >
        <div
          class="graph-layer"
          :style="{
            width: `${layout.width}px`,
            height: `${layout.height}px`,
            transform: `translate(${pan.x}px, ${pan.y}px)`
          }"
        >
          <svg
            class="tree-links"
            :width="layout.width"
            :height="layout.height"
            aria-hidden="true"
          >
            <path
              v-for="link in layout.links"
              :key="link.id"
              :d="link.path"
              :class="['tree-link', { 'tree-link-embedded': link.isEmbeddedChildLink }]"
            />
          </svg>

          <article
            v-for="node in layout.nodes"
            :key="node.path"
            :class="[
              'tree-node',
              `kind-${node.kind}`,
              {
                'is-root': node.path === 'root',
                'is-expandable': node.parseable,
                'is-expanded': node.expanded,
                'is-copied': copiedPath === node.path
              }
            ]"
            :style="{
              transform: `translate(${node.left}px, ${node.top}px)`
            }"
          >
            <span
              v-if="node.symbolMark"
              class="node-mark"
              aria-hidden="true"
            >
              {{ node.symbolMark }}
            </span>

            <div class="node-header">
              <strong class="node-key" :title="node.keyLabel">{{ node.keyLabel }}</strong>
              <span class="node-type">{{ node.kindLabel }}</span>
            </div>

            <p
              v-if="node.preview"
              class="node-value"
              :title="node.previewTitle"
            >
              {{ node.preview }}
            </p>

            <div class="node-actions">
              <button
                v-if="node.parseable"
                class="node-btn node-btn-expand"
                @click="toggleNode(node.path)"
              >
                {{ node.expanded ? 'Collapse JSON' : 'Expand JSON' }}
              </button>

              <button
                class="node-btn node-btn-copy"
                @click="copySubtree(node)"
              >
                {{ copiedPath === node.path ? 'Copied' : 'Copy JSON' }}
              </button>
            </div>
          </article>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed, onBeforeUnmount, ref, watch } from 'vue'
import { hierarchy, tree } from 'd3'

const NODE_WIDTH = 256
const NODE_HEIGHT = 112
const NODE_GAP_X = 312
const NODE_GAP_Y = 136
const STAGE_PADDING = {
  top: 28,
  right: 36,
  bottom: 28,
  left: 20
}
const CANVAS_MARGIN = 360

const props = defineProps({
  data: {
    type: [Object, Array, String, Number, Boolean, null],
    default: null
  }
})

const expandedPaths = ref(new Set())
const copiedPath = ref('')
const scrollRef = ref(null)
const isPanning = ref(false)
const pan = ref({ x: 72, y: 72 })

const panState = {
  pointerId: null,
  startX: 0,
  startY: 0,
  startPanX: 0,
  startPanY: 0
}

const treeData = computed(() => {
  if (props.data === null) {
    return null
  }

  return buildTreeNode({
    keyLabel: 'root',
    value: props.data,
    path: 'root',
    expanded: expandedPaths.value
  })
})

const layout = computed(() => {
  if (!treeData.value) {
    return {
      width: 0,
      height: 0,
      nodes: [],
      links: []
    }
  }

  const root = hierarchy(treeData.value)

  tree().nodeSize([NODE_GAP_Y, NODE_GAP_X])(root)

  const descendants = root.descendants()
  const minX = Math.min(...descendants.map((node) => node.x))
  const maxX = Math.max(...descendants.map((node) => node.x))
  const maxY = Math.max(...descendants.map((node) => node.y))

  const nodes = descendants.map((node) => ({
    ...node.data,
    top: node.x - minX - NODE_HEIGHT / 2 + STAGE_PADDING.top,
    left: node.y + STAGE_PADDING.left
  }))

  const links = root.links().map((link) => {
    const sourceTop = link.source.x - minX - NODE_HEIGHT / 2 + STAGE_PADDING.top
    const sourceLeft = link.source.y + STAGE_PADDING.left
    const targetTop = link.target.x - minX - NODE_HEIGHT / 2 + STAGE_PADDING.top
    const targetLeft = link.target.y + STAGE_PADDING.left
    const sourceX = sourceLeft + NODE_WIDTH
    const sourceY = sourceTop + NODE_HEIGHT / 2
    const targetX = targetLeft
    const targetY = targetTop + NODE_HEIGHT / 2
    const controlX = (sourceX + targetX) / 2

    return {
      id: `${link.source.data.path}->${link.target.data.path}`,
      path: `M ${sourceX} ${sourceY} C ${controlX} ${sourceY}, ${controlX} ${targetY}, ${targetX} ${targetY}`,
      isEmbeddedChildLink: link.source.data.kind === 'json-string'
    }
  })

  return {
    width: maxY + NODE_WIDTH + STAGE_PADDING.left + STAGE_PADDING.right,
    height: maxX - minX + NODE_HEIGHT + STAGE_PADDING.top + STAGE_PADDING.bottom,
    nodes,
    links
  }
})

const canvas = computed(() => ({
  width: layout.value.width + CANVAS_MARGIN * 2,
  height: layout.value.height + CANVAS_MARGIN * 2
}))

function toggleNode(path) {
  const next = new Set(expandedPaths.value)

  if (next.has(path)) {
    next.delete(path)
  } else {
    next.add(path)
  }

  expandedPaths.value = next
}

function collapseAll() {
  expandedPaths.value = new Set()
}

function handlePointerDown(event) {
  if (event.button !== 0) {
    return
  }

  const target = event.target

  if (target instanceof Element && target.closest('button')) {
    return
  }

  const container = scrollRef.value

  if (!container) {
    return
  }

  isPanning.value = true
  panState.pointerId = event.pointerId
  panState.startX = event.clientX
  panState.startY = event.clientY
  panState.startPanX = pan.value.x
  panState.startPanY = pan.value.y
  container.setPointerCapture(event.pointerId)
  event.preventDefault()
}

function handlePointerMove(event) {
  if (!isPanning.value || panState.pointerId !== event.pointerId) {
    return
  }

  const deltaX = event.clientX - panState.startX
  const deltaY = event.clientY - panState.startY

  pan.value = {
    x: panState.startPanX + deltaX,
    y: panState.startPanY + deltaY
  }
}

function handlePointerUp(event) {
  if (panState.pointerId !== null && panState.pointerId !== event.pointerId) {
    return
  }

  const container = scrollRef.value

  if (container?.hasPointerCapture(event.pointerId)) {
    container.releasePointerCapture(event.pointerId)
  }

  isPanning.value = false
  panState.pointerId = null
}

async function copySubtree(node) {
  const text = JSON.stringify(node.copyValue, null, 2)

  await navigator.clipboard.writeText(text)
  copiedPath.value = node.path

  window.clearTimeout(copyTimer)
  copyTimer = window.setTimeout(() => {
    copiedPath.value = ''
  }, 1400)
}

let copyTimer = 0

onBeforeUnmount(() => {
  window.clearTimeout(copyTimer)
})

watch(
  () => props.data,
  () => {
    pan.value = { x: 72, y: 72 }
  }
)

function buildTreeNode({ keyLabel, value, path, expanded }) {
  if (Array.isArray(value)) {
    return {
      path,
      keyLabel,
      symbolMark: '[]',
      kind: 'array',
      kindLabel: `${value.length} items`,
      preview: '',
      previewTitle: '',
      copyValue: value,
      parseable: false,
      expanded: false,
      children: value.map((item, index) => buildTreeNode({
        keyLabel: `[${index}]`,
        value: item,
        path: `${path}[${index}]`,
        expanded
      }))
    }
  }

  if (isPlainObject(value)) {
    const entries = Object.entries(value)

    return {
      path,
      keyLabel,
      symbolMark: '{}',
      kind: 'object',
      kindLabel: `${entries.length} keys`,
      preview: '',
      previewTitle: '',
      copyValue: value,
      parseable: false,
      expanded: false,
      children: entries.map(([key, childValue]) => buildTreeNode({
        keyLabel: key,
        value: childValue,
        path: `${path}.${key}`,
        expanded
      }))
    }
  }

  const parsed = parseJsonString(value)

  if (parsed) {
    const isExpanded = expanded.has(path)

    return {
      path,
      keyLabel,
      symbolMark: 'abc',
      kind: 'json-string',
      kindLabel: 'JSON string',
      preview: formatPrimitive(value),
      previewTitle: value,
      copyValue: value,
      parseable: true,
      expanded: isExpanded,
      children: isExpanded ? buildParsedChildren(path, parsed, expanded) : []
    }
  }

  return {
    path,
    keyLabel,
    symbolMark: getPrimitiveSymbolMark(value),
    kind: value === null ? 'null' : typeof value,
    kindLabel: getPrimitiveTypeLabel(value),
    preview: formatPrimitive(value),
    previewTitle: formatPrimitive(value),
    copyValue: value,
    parseable: false,
    expanded: false,
    children: []
  }
}

function buildParsedChildren(path, value, expanded) {
  return [buildParsedRootNode(path, value, expanded)]
}

function buildParsedRootNode(parentPath, value, expanded) {
  return buildTreeNode({
    keyLabel: 'parsed',
    value,
    path: `${parentPath}.$parsed`,
    expanded
  })
}

function parseJsonString(value) {
  if (typeof value !== 'string') {
    return null
  }

  const trimmed = value.trim()

  if (!trimmed) {
    return null
  }

  if (
    !(trimmed.startsWith('{') && trimmed.endsWith('}')) &&
    !(trimmed.startsWith('[') && trimmed.endsWith(']')) &&
    !(trimmed.startsWith('"') && trimmed.endsWith('"')) &&
    trimmed !== 'true' &&
    trimmed !== 'false' &&
    trimmed !== 'null' &&
    Number.isNaN(Number(trimmed))
  ) {
    return null
  }

  try {
    return JSON.parse(value)
  } catch {
    return null
  }
}

function isPlainObject(value) {
  return value !== null && typeof value === 'object' && !Array.isArray(value)
}

function formatPrimitive(value) {
  if (typeof value === 'string') {
    return `"${value}"`
  }

  if (value === null) {
    return 'null'
  }

  return String(value)
}

function getPrimitiveTypeLabel(value) {
  if (value === null) {
    return 'null'
  }

  return typeof value
}

function getPrimitiveSymbolMark(value) {
  if (typeof value === 'string') {
    return 'abc'
  }

  if (typeof value === 'number') {
    return '123'
  }

  return ''
}
</script>

<style scoped>
.tree-shell {
  flex: 1;
  min-height: 0;
  display: flex;
  flex-direction: column;
  gap: 12px;
  font-family: 'IBM Plex Sans', 'Segoe UI', sans-serif;
}

.tree-toolbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
}

.tree-stats {
  font-size: 13px;
  font-weight: 600;
  color: #5e6977;
}

.toolbar-btn,
.node-btn {
  border: 1px solid #d6d9d2;
  background: #f5f6f2;
  color: #6a7583;
  border-radius: 999px;
  padding: 4px 9px;
  font-size: 11px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s, color 0.2s, border-color 0.2s;
}

.toolbar-btn:disabled {
  opacity: 0.45;
  cursor: default;
}

.toolbar-btn:not(:disabled):hover,
.node-btn:hover {
  background: #eaeee7;
  border-color: #bfc7b5;
}

.tree-scroll {
  flex: 1;
  min-height: 0;
  overflow: hidden;
  cursor: grab;
  touch-action: none;
  border: 1px solid #e2e5de;
  border-radius: 12px;
  background:
    radial-gradient(circle at top left, rgba(230, 236, 228, 0.75), transparent 28%),
    linear-gradient(180deg, #fcfcfa 0%, #f6f7f3 100%);
}

.tree-scroll.is-panning {
  cursor: grabbing;
  user-select: none;
}

.tree-stage {
  position: relative;
  overflow: hidden;
}

.graph-layer {
  position: absolute;
  top: 0;
  left: 0;
  will-change: transform;
}

.tree-links {
  position: absolute;
  inset: 0;
}

.tree-link {
  fill: none;
  stroke: #c7d0db;
  stroke-width: 2;
}

.tree-link-embedded {
  stroke: #b99367;
  stroke-dasharray: 7 5;
  stroke-linecap: round;
}

.tree-node {
  position: absolute;
  width: 256px;
  height: 112px;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  padding: 12px 13px;
  border-radius: 14px;
  border: 1px solid #dce2d7;
  background: rgba(255, 255, 255, 0.94);
  box-shadow: 0 10px 24px rgba(37, 48, 60, 0.07);
  overflow: hidden;
}

.node-mark {
  position: absolute;
  right: 10px;
  bottom: -8px;
  font-family: 'IBM Plex Mono', 'SFMono-Regular', monospace;
  font-size: 52px;
  font-weight: 700;
  line-height: 1;
  letter-spacing: -0.08em;
  color: rgba(120, 136, 153, 0.11);
  pointer-events: none;
  user-select: none;
}

.tree-node.is-root {
  border-color: #b9c7d6;
  box-shadow: 0 12px 28px rgba(53, 80, 107, 0.12);
}

.tree-node.is-expanded {
  border-color: #90abc6;
  box-shadow: 0 12px 28px rgba(83, 118, 153, 0.18);
}

.tree-node.is-copied {
  border-color: #86ab84;
  box-shadow: 0 12px 28px rgba(91, 132, 88, 0.16);
}

.node-header {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 8px;
}

.node-key,
.node-type,
.node-value {
  min-width: 0;
}

.node-key {
  font-size: 13px;
  font-weight: 600;
  color: #5f6b79;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.node-type {
  flex: 0 0 auto;
  font-size: 10px;
  font-weight: 600;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: #94a0ae;
}

.node-value {
  margin: 8px 0 10px;
  font-family: 'IBM Plex Mono', 'SFMono-Regular', monospace;
  font-size: 15px;
  font-weight: 700;
  line-height: 1.4;
  color: #922f2c;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  text-shadow: 0 1px 0 rgba(255, 255, 255, 0.55);
}

.node-actions {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: nowrap;
  margin-top: auto;
}

.node-btn-expand {
  min-width: 108px;
  justify-content: center;
  background: #eef3f8;
  border-color: #d7e1ec;
  color: #66788d;
}

.node-btn-copy {
  background: #f4f4f0;
}

.kind-number .node-value,
.kind-boolean .node-value {
  color: #2447b2;
}

.kind-null .node-value {
  color: #616975;
}

.kind-object .node-value,
.kind-array .node-value {
  color: #253547;
}

.kind-json-string .node-value {
  color: #a03b24;
}

.kind-object .node-mark {
  color: rgba(90, 126, 166, 0.12);
}

.kind-array .node-mark {
  color: rgba(91, 137, 102, 0.12);
}

.kind-json-string .node-mark {
  color: rgba(188, 138, 79, 0.12);
}

.kind-string .node-mark {
  color: rgba(160, 85, 55, 0.11);
}

.kind-number .node-mark {
  color: rgba(66, 98, 184, 0.12);
}
</style>