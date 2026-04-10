<template>
  <div class="app">
    <div class="container">
      <!-- Left Panel: Input -->
      <div class="panel left-panel">
        <h2>Input JSON</h2>
        <textarea
          v-model="inputText"
          placeholder="Paste your JSON object here..."
          class="json-input"
        ></textarea>
        <div v-if="parseError" class="error-message">
          {{ parseError }}
        </div>
      </div>

      <!-- Right Panel: Visualization -->
      <div class="panel right-panel">
        <h2>Visualization</h2>
        <div v-if="parsedJson !== null" class="json-viewer">
          <JsonTree :data="parsedJson" />
        </div>

        <div v-else class="json-viewer">
          <div class="placeholder">
            Enter valid JSON to see visualization
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue'
import JsonTree from './components/JsonTree.vue'

const inputText = ref('')
const parsedJson = ref(null)
const parseError = ref('')

// Watch for changes in input and parse JSON
watch(inputText, (newValue) => {
  if (!newValue.trim()) {
    parsedJson.value = null
    parseError.value = ''
    return
  }

  try {
    parsedJson.value = JSON.parse(newValue)
    parseError.value = ''
  } catch (error) {
    parsedJson.value = null
    parseError.value = `Invalid JSON: ${error.message}`
  }
})
</script>

<style scoped>
.app {
  width: 100%;
  height: 100vh;
  display: flex;
  flex-direction: column;
}

.container {
  flex: 1;
  display: flex;
  gap: 20px;
  padding: 20px;
  height: 100%;
  overflow: hidden;
}

.panel {
  display: flex;
  flex-direction: column;
  background: white;
  border-radius: 8px;
  padding: 20px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  overflow: hidden;
}

.left-panel {
  flex: 0.52;
}

.right-panel {
  flex: 1.78;
}

.left-panel h2,
.right-panel h2 {
  margin: 0 0 16px 0;
  font-size: 18px;
  color: #333;
  font-weight: 600;
}

.json-input {
  flex: 1;
  width: 100%;
  padding: 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-family: 'Courier New', monospace;
  font-size: 14px;
  resize: none;
  outline: none;
}

.json-input:focus {
  border-color: #4CAF50;
}

.json-viewer {
  flex: 1;
  min-height: 0;
  display: flex;
  flex-direction: column;
  overflow: auto;
  font-family: 'Courier New', monospace;
  font-size: 14px;
}

.placeholder {
  color: #999;
  text-align: center;
  padding: 40px;
}

.error-message {
  margin-top: 12px;
  padding: 12px;
  background: #fee;
  color: #c33;
  border-radius: 4px;
  font-size: 13px;
}

@media (max-width: 960px) {
  .container {
    flex-direction: column;
  }

  .left-panel,
  .right-panel {
    flex: 1;
  }
}
</style>
