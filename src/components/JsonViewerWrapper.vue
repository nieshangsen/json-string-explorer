<template>
  <div class="json-wrapper">
    <vue-json-pretty
      :data="props.data"
      :rootPath="props.rootPath"
      :deep="5"
      :showLength="true"
      :showLine="false"
      :showDoubleQuotes="true"
      :highlightMouseoverNode="true"
    >
      <template #renderNodeValue="{ node, defaultValue }">
        <span
          v-if="isJsonString(node.content)"
          :class="['json-string-value', { 'json-string-value-active': node.path === props.activePath }]"
        >
          <span class="value-text">{{ truncate(node.content) }}</span>
          <button 
            @click.stop="handleParseClick(node.content, node.path)" 
            :class="['parse-btn', { 'parse-btn-active': node.path === props.activePath }]"
            title="Open parsed JSON"
            aria-label="Open parsed JSON"
          >
            JSON
          </button>
        </span>
        <span v-else>{{ defaultValue }}</span>
      </template>
    </vue-json-pretty>
  </div>
</template>

<script setup>
import VueJsonPretty from 'vue-json-pretty'
import 'vue-json-pretty/lib/styles.css'

const props = defineProps({
  data: {
    type: [Object, Array, String, Number, Boolean, null],
    required: true
  },
  rootPath: {
    type: String,
    default: 'root'
  },
  activePath: {
    type: String,
    default: ''
  }
})

const emit = defineEmits(['show-json-string'])

function isJsonString(value) {
  if (typeof value !== 'string') return false
  const trimmed = value.trim()
  if (!trimmed) return false
  
  if ((trimmed.startsWith('{') && trimmed.endsWith('}')) ||
      (trimmed.startsWith('[') && trimmed.endsWith(']'))) {
    try {
      JSON.parse(value)
      return true
    } catch {
      return false
    }
  }
  return false
}

function truncate(str, maxLength = 50) {
  if (str.length <= maxLength) return str
  return str.substring(0, maxLength) + '...'
}

function handleParseClick(jsonString, path) {
  emit('show-json-string', { jsonString, path })
}
</script>

<style scoped>
.json-wrapper {
  position: relative;
}

:deep(.vjs-tree) {
  font-size: 14px;
}

.json-string-value {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  flex-wrap: nowrap;
  max-width: 100%;
  padding: 2px 4px;
  border-radius: 6px;
  transition: background 0.2s, box-shadow 0.2s;
}

.json-string-value-active {
  background: rgba(227, 236, 246, 0.95);
  box-shadow: inset 0 0 0 1px rgba(174, 194, 215, 0.9);
}

.value-text {
  color: #c41a16;
  display: inline-block;
  max-width: 100%;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.parse-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex: 0 0 auto;
  background: #eef3f8;
  color: #35506b;
  border: 1px solid #c8d5e3;
  border-radius: 4px;
  padding: 1px 6px;
  min-width: 44px;
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  white-space: nowrap;
  cursor: pointer;
  transition: background 0.2s, border-color 0.2s, color 0.2s, transform 0.2s;
  line-height: 1;
}

.parse-btn:hover {
  background: #e4edf6;
  border-color: #aec2d7;
  color: #22384d;
}

.parse-btn-active {
  background: #d7e5f3;
  border-color: #7f9ebb;
  color: #18344f;
  box-shadow: 0 0 0 2px rgba(127, 158, 187, 0.18);
}

.parse-btn:active {
  transform: scale(0.95);
}
</style>
