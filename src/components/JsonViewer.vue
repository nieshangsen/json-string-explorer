<template>
  <div class="json-viewer-node">
    <div v-if="isObject(data)" class="object-view">
      <span class="bracket">{</span>
      <div class="object-content" :style="{ paddingLeft: `${level * 20}px` }">
        <div v-for="(value, key) in data" :key="key" class="property">
          <span class="key">{{ key }}</span>
          <span class="colon">: </span>
          
          <!-- Check if value is a JSON string -->
          <span v-if="isJsonString(value)" class="value-container">
            <span class="string-value">"{{ truncate(value) }}"</span>
            <button @click="$emit('show-json-string', value)" class="parse-btn" title="Parse JSON">
              🔍
            </button>
          </span>
          
          <!-- Recursive component for nested objects/arrays -->
          <JsonViewer
            v-else-if="isObject(value) || isArray(value)"
            :data="value"
            :level="level + 1"
            @show-json-string="$emit('show-json-string', $event)"
          />
          
          <!-- Primitive values -->
          <span v-else :class="getValueClass(value)">
            {{ formatValue(value) }}
          </span>
          
          <span v-if="!isLastProperty(key)" class="comma">,</span>
        </div>
      </div>
      <span class="bracket">}</span>
    </div>

    <div v-else-if="isArray(data)" class="array-view">
      <span class="bracket">[</span>
      <div class="array-content" :style="{ paddingLeft: `${level * 20}px` }">
        <div v-for="(item, index) in data" :key="index" class="array-item">
          <!-- Check if item is a JSON string -->
          <span v-if="isJsonString(item)" class="value-container">
            <span class="string-value">"{{ truncate(item) }}"</span>
            <button @click="$emit('show-json-string', item)" class="parse-btn" title="Parse JSON">
              🔍
            </button>
          </span>
          
          <!-- Recursive component for nested objects/arrays -->
          <JsonViewer
            v-else-if="isObject(item) || isArray(item)"
            :data="item"
            :level="level + 1"
            @show-json-string="$emit('show-json-string', $event)"
          />
          
          <!-- Primitive values -->
          <span v-else :class="getValueClass(item)">
            {{ formatValue(item) }}
          </span>
          
          <span v-if="index < data.length - 1" class="comma">,</span>
        </div>
      </div>
      <span class="bracket">]</span>
    </div>

    <!-- Shouldn't reach here, but just in case -->
    <span v-else :class="getValueClass(data)">
      {{ formatValue(data) }}
    </span>
  </div>
</template>

<script setup>
const props = defineProps({
  data: {
    type: [Object, Array, String, Number, Boolean, null],
    required: true
  },
  level: {
    type: Number,
    default: 0
  }
})

defineEmits(['show-json-string'])

const isObject = (val) => {
  return val !== null && typeof val === 'object' && !Array.isArray(val)
}

const isArray = (val) => {
  return Array.isArray(val)
}

const isJsonString = (val) => {
  if (typeof val !== 'string') return false
  const trimmed = val.trim()
  if (!trimmed) return false
  
  // Check if it starts with { or [
  if ((trimmed.startsWith('{') && trimmed.endsWith('}')) ||
      (trimmed.startsWith('[') && trimmed.endsWith(']'))) {
    try {
      JSON.parse(val)
      return true
    } catch {
      return false
    }
  }
  return false
}

const truncate = (str, maxLength = 60) => {
  if (str.length <= maxLength) return str
  return str.substring(0, maxLength) + '...'
}

const formatValue = (val) => {
  if (typeof val === 'string') {
    return `"${val}"`
  }
  if (val === null) {
    return 'null'
  }
  if (val === undefined) {
    return 'undefined'
  }
  return String(val)
}

const getValueClass = (val) => {
  if (typeof val === 'string') return 'string-value'
  if (typeof val === 'number') return 'number-value'
  if (typeof val === 'boolean') return 'boolean-value'
  if (val === null) return 'null-value'
  return 'value'
}

const isLastProperty = (key) => {
  const keys = Object.keys(props.data)
  return key === keys[keys.length - 1]
}
</script>

<style scoped>
.json-viewer-node {
  line-height: 1.6;
}

.object-view,
.array-view {
  display: inline-block;
  width: 100%;
}

.object-content,
.array-content {
  margin-left: 20px;
}

.property,
.array-item {
  margin: 2px 0;
}

.key {
  color: #881391;
  font-weight: 500;
}

.colon {
  color: #333;
}

.bracket {
  color: #333;
  font-weight: bold;
}

.comma {
  color: #333;
}

.string-value {
  color: #c41a16;
}

.number-value {
  color: #1c00cf;
}

.boolean-value {
  color: #0d22aa;
  font-weight: 500;
}

.null-value {
  color: #808080;
  font-style: italic;
}

.value-container {
  display: inline-flex;
  align-items: center;
  gap: 6px;
}

.parse-btn {
  background: #4CAF50;
  color: white;
  border: none;
  border-radius: 3px;
  padding: 2px 6px;
  font-size: 12px;
  cursor: pointer;
  transition: background 0.2s;
  line-height: 1;
}

.parse-btn:hover {
  background: #45a049;
}

.parse-btn:active {
  transform: scale(0.95);
}
</style>
