<script setup>
import { ref, onMounted } from 'vue'

const message = ref('Hello from Node.js backend!')
const error = ref(null)
const uploading = ref(false)
const selectedFile = ref(null)
const previewUrl = ref(null)
const processedImageUrl = ref(null)
const prompt = ref('Re-imagine this image in a creative artistic style.')

const handleFileChange = (event) => {
  const file = event.target.files[0]
  if (file) {
    selectedFile.value = file
    previewUrl.value = URL.createObjectURL(file)
    processedImageUrl.value = null
  }
}

const uploadImage = async () => {
  if (!selectedFile.value) return

  uploading.ref = true
  error.value = null
  processedImageUrl.value = null

  const formData = new FormData()
  formData.append('image', selectedFile.value)
  formData.append('prompt', prompt.value)

  try {
    const response = await fetch('http://localhost:3333/api/process-image', {
      method: 'POST',
      body: formData,
    })

    if (!response.ok) {
      const errData = await response.json()
      throw new Error(errData.error || 'Failed to process image')
    }

    const data = await response.json()
    if (data.image) {
      processedImageUrl.value = `data:image/png;base64,${data.image}`
    }
  } catch (err) {
    error.value = err.message
  } finally {
    uploading.value = false
  }
}

onMounted(async () => {
  try {
    const response = await fetch('http://localhost:3333/api/hello')
    const data = await response.json()
    message.value = data.message
  } catch (err) {
    console.error('Backend check failed:', err)
  }
})
</script>

<template>
  <div class="container">
    <header>
      <h1>Gemini Image AI</h1>
      <p class="subtitle">{{ message }}</p>
    </header>
    
    <main>
      <div class="upload-section card">
        <h3>1. Upload Image</h3>
        <div class="file-input-wrapper">
          <input type="file" @change="handleFileChange" accept="image/*" id="file-input" />
          <label for="file-input" class="file-label">
            {{ selectedFile ? selectedFile.name : 'Choose an image...' }}
          </label>
        </div>
        
        <div v-if="previewUrl" class="preview-container">
          <img :src="previewUrl" class="preview-img" alt="Original" />
        </div>

        <div class="prompt-wrapper">
          <label>Prompt:</label>
          <textarea v-model="prompt" placeholder="What should Gemini do with this image?"></textarea>
        </div>

        <button 
          @click="uploadImage" 
          :disabled="!selectedFile || uploading" 
          class="primary-btn"
        >
          {{ uploading ? 'Processing with Gemini...' : 'Process Image' }}
        </button>
      </div>

      <div v-if="error" class="card error-card">
        <p class="error-msg">Error: {{ error }}</p>
      </div>

      <div v-if="processedImageUrl" class="result-section card animate-fade-in">
        <h3>2. Gemini Result</h3>
        <div class="result-container">
          <img :src="processedImageUrl" class="result-img" alt="Processed" />
        </div>
        <a :href="processedImageUrl" download="gemini-result.png" class="download-link">Download Result</a>
      </div>
    </main>
  </div>
</template>

<style>
:root {
  font-family: 'Inter', system-ui, -apple-system, sans-serif;
  color-scheme: dark;
  background-color: #0f172a;
  color: #f8fafc;
}

body {
  margin: 0;
  display: flex;
  justify-content: center;
  min-height: 100vh;
}

#app {
  width: 100%;
}

.container {
  max-width: 900px;
  margin: 0 auto;
  padding: 3rem 1.5rem;
}

header {
  text-align: center;
  margin-bottom: 3rem;
}

h1 {
  font-size: 3rem;
  font-weight: 800;
  background: linear-gradient(to right, #6366f1, #a855f7, #ec4899);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  margin: 0;
}

.subtitle {
  color: #94a3b8;
  margin-top: 0.5rem;
}

.card {
  background: #1e293b;
  border: 1px solid #334155;
  border-radius: 1.5rem;
  padding: 2rem;
  margin-bottom: 2rem;
  box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
}

h3 {
  margin-top: 0;
  margin-bottom: 1.5rem;
  color: #cbd5e1;
}

.file-input-wrapper {
  margin-bottom: 1.5rem;
}

input[type="file"] {
  display: none;
}

.file-label {
  display: block;
  padding: 1rem;
  background: #334155;
  border: 2px dashed #475569;
  border-radius: 0.75rem;
  text-align: center;
  cursor: pointer;
  transition: all 0.2s;
}

.file-label:hover {
  background: #475569;
  border-color: #6366f1;
}

.preview-container, .result-container {
  margin: 1.5rem 0;
  display: flex;
  justify-content: center;
}

.preview-img, .result-img {
  max-width: 100%;
  max-height: 400px;
  border-radius: 1rem;
  box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.3);
}

.prompt-wrapper {
  margin-bottom: 1.5rem;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

textarea {
  background: #0f172a;
  border: 1px solid #334155;
  border-radius: 0.75rem;
  padding: 1rem;
  color: white;
  resize: vertical;
  min-height: 80px;
}

.primary-btn {
  width: 100%;
  padding: 1rem;
  background: linear-gradient(to right, #6366f1, #8b5cf6);
  border: none;
  border-radius: 0.75rem;
  color: white;
  font-weight: 700;
  font-size: 1.1rem;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
}

.primary-btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 10px 15px -3px rgba(99, 102, 241, 0.4);
}

.primary-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.error-card {
  background: rgba(153, 27, 27, 0.2);
  border-color: #991b1b;
}

.error-msg {
  color: #f87171;
  margin: 0;
}

.download-link {
  display: inline-block;
  margin-top: 1rem;
  color: #6366f1;
  text-decoration: none;
  font-weight: 600;
}

.download-link:hover {
  text-decoration: underline;
}

.animate-fade-in {
  animation: fadeIn 0.5s ease-out;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
