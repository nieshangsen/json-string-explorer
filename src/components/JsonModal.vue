<template>
  <div class="modal-overlay" :style="overlayStyle" @click.self="$emit('close')">
    <div class="modal-container">
      <div class="modal-header">
        <h3>Parsed JSON</h3>
        <button @click="$emit('close')" class="close-btn">×</button>
      </div>
      <div class="modal-body">
        <JsonViewerWrapper
          :data="data"
          @show-json-string="handleShowJsonString"
        />
      </div>
    </div>

    <JsonModal
      v-if="nestedModalData"
      :data="nestedModalData"
      :level="level + 1"
      @close="nestedModalData = null"
    />
  </div>
</template>

<script setup>
import { computed, ref } from 'vue'
import JsonViewerWrapper from './JsonViewerWrapper.vue'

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

defineEmits(['close'])

const nestedModalData = ref(null)

const overlayStyle = computed(() => ({
  zIndex: 1000 + props.level
}))

function handleShowJsonString(jsonString) {
  try {
    nestedModalData.value = JSON.parse(jsonString)
  } catch (error) {
    nestedModalData.value = {
      error: 'Failed to parse JSON string',
      message: error.message
    }
  }
}
</script>

<style scoped>
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  animation: fadeIn 0.2s ease-out;
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

.modal-container {
  background: white;
  border-radius: 8px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
  max-width: 800px;
  max-height: 80vh;
  width: 90%;
  display: flex;
  flex-direction: column;
  animation: slideUp 0.3s ease-out;
}

@keyframes slideUp {
  from {
    transform: translateY(20px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px;
  border-bottom: 1px solid #eee;
}

.modal-header h3 {
  margin: 0;
  font-size: 20px;
  color: #333;
  font-weight: 600;
}

.close-btn {
  background: none;
  border: none;
  font-size: 32px;
  line-height: 1;
  color: #999;
  cursor: pointer;
  padding: 0;
  width: 32px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 4px;
  transition: all 0.2s;
}

.close-btn:hover {
  background: #f0f0f0;
  color: #333;
}

.modal-body {
  padding: 20px;
  overflow: auto;
  flex: 1;
  font-family: 'Courier New', monospace;
  font-size: 14px;
}
</style>
