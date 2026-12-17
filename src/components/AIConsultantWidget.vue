
<template>
  <div class="ai-widget">

    <!-- Botón flotante -->
    <button
      class="ai-widget__toggle"
      @click="isOpen = !isOpen"
      :aria-expanded="isOpen"
      aria-label="Abrir AI Consultant"
    >
      <span v-if="!isOpen">✦</span>
      <span v-else>×</span>
    </button>

    <!-- Ventana de conversación -->
   
    <section
  v-if="isOpen"
  class="ai-widget__panel"
  :data-theme="theme"
  aria-label="Conversación con AI Consultant"
>

      <header class="ai-widget__header">
        <div>
          <h2>AI Consultant</h2>
          <p>Asesoría web inteligente</p>
        </div>
       
        <div class="ai-widget__header-actions">

  <span class="ai-widget__status">● En línea</span>

  <button
    type="button"
    class="ai-widget__theme"
    @click="toggleTheme"
    :aria-label="theme === 'dark' ? 'Activar modo claro' : 'Activar modo oscuro'"
    :title="theme === 'dark' ? 'Activar modo claro' : 'Activar modo oscuro'"
  >
    {{ theme === 'dark' ? '☀' : '☾' }}
  </button>

</div>
       
       <div class="communication-switch" aria-label="Modo de comunicación">

  <button
    type="button"
    class="communication-switch__button"
    :class="{ 'is-active': communicationMode === 'text' }"
    @click="communicationMode = 'text'"
    :aria-pressed="communicationMode === 'text'"
  >
    <span>Texto</span>
  </button>

  <button
    type="button"
    class="communication-switch__button"
    :class="{ 'is-active': communicationMode === 'voice' }"
    @click="activateVoiceMode"
    :aria-pressed="communicationMode === 'voice'"
    :disabled="!speechSupported"
  >
    <span>Voz</span>
  </button>

</div> 


      </header>

      <div class="ai-widget__messages">
        <div
          v-for="(message, index) in messages"
          :key="index"
          class="ai-widget__message"
          :class="`ai-widget__message--${message.role}`"
        >
          {{ message.content }}
        </div>

        <div
          v-if="isLoading"
          class="ai-widget__message ai-widget__message--assistant"
        >
          AI Consultant está pensando...
        </div>
      </div>

      <form class="ai-widget__form" @submit.prevent="sendMessage">
        <input
          v-model="userMessage"
          type="text"
          placeholder="Cuéntame qué necesitas..."
          aria-label="Escribe tu mensaje"
          :disabled="isLoading"
        />
        

        <button
  v-if="communicationMode === 'voice'"
  type="button"
  class="ai-widget__mic"
  :class="{ 'is-listening': voiceStatus === 'listening' }"
  @click="voiceStatus === 'listening'
    ? stopVoiceRecognition()
    : startVoiceRecognition()"
  :disabled="!speechSupported"
  :aria-pressed="voiceStatus === 'listening'"
  :aria-label="voiceStatus === 'listening'
    ? 'Detener micrófono'
    : 'Activar micrófono'"
>
  {{ voiceStatus === 'listening' ? '■' : '🎙' }}
</button>



        <button
          type="submit"
          :disabled="isLoading || !userMessage.trim()"
          aria-label="Enviar mensaje"
        >
          ↑
        </button>
      </form>

    </section>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const isOpen = ref(false)
const isLoading = ref(false)
const userMessage = ref('')
const communicationMode = ref('text')
const voiceStatus = ref('idle')

const theme = ref('dark')

const toggleTheme = () => {
  theme.value = theme.value === 'dark' ? 'light' : 'dark'

  localStorage.setItem('ai-consultant-theme', theme.value)
}

const recognitionRef = ref(null)

const shouldKeepListening = ref(false)

const SpeechRecognitionAPI =
  window.SpeechRecognition ||
  window.webkitSpeechRecognition

const speechSupported = Boolean(SpeechRecognitionAPI)


const sessionId = ref(
  localStorage.getItem('ai-consultant-session-id') || null
)

const messages = ref([
  {
    role: 'assistant',
    content: 'Hola. Soy AI Consultant. ¿Qué proyecto web tienes en mente?'
  }
])

const startVoiceRecognition = () => {
  if (!SpeechRecognitionAPI) {
    console.warn('El reconocimiento de voz no está disponible.')
    return
  }

  if (recognitionRef.value) return

  shouldKeepListening.value = true

  const recognition = new SpeechRecognitionAPI()

  recognition.lang = 'es-ES'
  recognition.interimResults = true
  recognition.continuous = true

  recognition.onresult = (event) => {
    const transcript = Array.from(event.results)
      .map(result => result[0].transcript)
      .join(' ')

    userMessage.value = transcript
  }

  recognition.onerror = (event) => {
    console.error('Error de reconocimiento:', event.error)

    if (event.error === 'not-allowed' || event.error === 'service-not-allowed') {
      shouldKeepListening.value = false
    }
  }

  recognition.onend = () => {
    recognitionRef.value = null

    if (shouldKeepListening.value) {
      startVoiceRecognition()
    } else {
      voiceStatus.value = 'idle'
    }
  }

  recognitionRef.value = recognition
  voiceStatus.value = 'listening'

  try {
    recognition.start()
  } catch (error) {
    console.error('No se pudo iniciar el micrófono:', error)
    recognitionRef.value = null
    shouldKeepListening.value = false
    voiceStatus.value = 'idle'
  }
}

const stopVoiceRecognition = () => {
  shouldKeepListening.value = false
  recognitionRef.value?.stop()
  voiceStatus.value = 'idle'
}




const activateVoiceMode = () => {
  communicationMode.value = 'voice'
}

onMounted(() => {
  const savedTheme = localStorage.getItem('ai-consultant-theme')

  if (savedTheme === 'light' || savedTheme === 'dark') {
    theme.value = savedTheme
  }

  stopVoiceRecognition()
})

const sendMessage = async () => {
  const trimmedMessage = userMessage.value.trim()

  if (!trimmedMessage || isLoading.value) return

  messages.value.push({
    role: 'user',
    content: trimmedMessage
  })

  userMessage.value = ''
  isLoading.value = true
console.log('API URL:', import.meta.env.VITE_AI_API_URL)
console.log('Session ID:', sessionId.value)
  try {
    const apiResponse = await fetch(
      `${import.meta.env.VITE_AI_API_URL}/api/chat`,
      {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({
          message: trimmedMessage,
          session_id: sessionId.value
        })
      }
    )

    const data = await apiResponse.json()

    if (!apiResponse.ok) {
      throw new Error(
        data.error || 'Error al comunicarse con el servidor.'
      )
    }

    sessionId.value = data.session_id

    localStorage.setItem(
      'ai-consultant-session-id',
      data.session_id
    )

    messages.value.push({
      role: 'assistant',
      content: data.response
    })

  } catch (error) {
    console.error('Chat error:', error)

    messages.value.push({
      role: 'assistant',
      content: 'No he podido conectar con el servidor. Inténtalo de nuevo.'
    })

  } finally {
    isLoading.value = false
  }
}
</script>

<style scoped>
.ai-widget {
  font-family: Inter, sans-serif;
  position: relative;
  z-index: 9999;
}

.ai-widget__toggle {
  position: fixed;
  right: 95px;
  bottom: 26px;
  width: 55px;
  height: 55px;
  border: 1px solid #bd8b61;
  border-radius: 50%;
  background: #ece9e9;
  color: #d6a77e;
  font-size: 30px;
  cursor: pointer;
  box-shadow: 0 5px 25px rgba(0, 0, 0, 0.2);
}

.ai-widget__panel {
  position: fixed;
  right: 28px;
  bottom: 100px;
  width: 360px;
  max-width: calc(100vw - 32px);
  height: 480px;
  max-height: calc(100vh - 130px);
  display: flex;
  flex-direction: column;
  background: #202020;
  color: #f3f0ec;
  border: 1px solid #66513f;
  box-shadow: 0 12px 45px rgba(0, 0, 0, 0.25);
}

.ai-widget__header {
  padding: 20px;
  background: #292929;
  border-bottom: 1px solid #514235;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.ai-widget__header h2 {
  margin: 0;
  font-family: 'Roboto Slab', serif;
  font-size: 19px;
  font-weight: 500;
}

.ai-widget__header p {
  margin: 5px 0 0;
  font-size: 12px;
  color: #b6aaa0;
}

.ai-widget__status {
  color: #c59b75;
  font-size: 11px;
}

.ai-widget__messages {
  flex: 1;
  overflow-y: auto;
  padding: 18px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.ai-widget__message {
  max-width: 85%;
  padding: 11px 14px;
  font-size: 13px;
  line-height: 1.6;
  white-space: pre-wrap;
  overflow-wrap: anywhere;
}

.ai-widget__message--assistant {
  align-self: flex-start;
  background: #33302d;
  border-left: 2px solid #bd8b61;
}

.ai-widget__message--user {
  align-self: flex-end;
  background: #554334;
}

.ai-widget__form {
  display: flex;
  gap: 8px;
  padding: 14px;
  border-top: 1px solid #514235;
}

.ai-widget__form input {
  flex: 1;
  min-width: 0;
  padding: 12px;
  border: 1px solid #514235;
  background: #292929;
  color: white;
  font: inherit;
  font-size: 13px;
  outline: none;
}

.ai-widget__form input:focus {
  border-color: #bd8b61;
}

.ai-widget__form button {
  width: 42px;
  border: none;
  background: #bd8b61;
  color: #201b17;
  font-size: 22px;
  cursor: pointer;
}

.ai-widget__form button:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}



/* Panel: colores según el tema */
.ai-widget__panel {
  --panel-bg: #202020;
  --header-bg: #292929;
  --text-color: #f3f0ec;
  --muted-color: #b6aaa0;
  --message-bg: #33302d;
  --input-bg: #292929;
  --input-text: #ffffff;
  --border-color: #514235;
  --assistant-bg: #33302d;
  --user-bg: #554334;

  position: fixed;
  right: 28px;
  bottom: 100px;
  width: 360px;
  max-width: calc(100vw - 32px);
  height: 480px;
  max-height: calc(100vh - 130px);
  display: flex;
  flex-direction: column;
  background: var(--panel-bg);
  color: var(--text-color);
  border: 1px solid #66513f;
  box-shadow: 0 12px 45px rgba(0, 0, 0, 0.25);
  transition: background 0.25s ease, color 0.25s ease;
}

/* Tema claro */
.ai-widget__panel[data-theme="light"] {
  --panel-bg: #f5f2ed;
  --header-bg: #eae5dd;
  --text-color: #292929;
  --muted-color: #756b62;
  --message-bg: #ffffff;
  --input-bg: #ffffff;
  --input-text: #292929;
  --border-color: #d7c8b9;
  --assistant-bg: #ffffff;
  --user-bg: #eadbce;

  border-color: #c8a98e;
}

/* Cabecera */
.ai-widget__header {
  padding: 20px;
  background: var(--header-bg);
  border-bottom: 1px solid var(--border-color);
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 12px;
}

.ai-widget__header h2 {
  margin: 0;
  font-family: 'Roboto Slab', serif;
  font-size: 19px;
  font-weight: 500;
}

.ai-widget__header p {
  margin: 5px 0 0;
  font-size: 12px;
  color: var(--muted-color);
}

.ai-widget__header-actions {
  display: flex;
  align-items: center;
  gap: 12px;
}

.ai-widget__status {
  color: #c59b75;
  font-size: 11px;
}

.ai-widget__theme {
  width: 32px;
  height: 32px;
  border: 1px solid var(--border-color);
  background: transparent;
  color: #bd8b61;
  font-size: 19px;
  cursor: pointer;
}

/* Conversación */
.ai-widget__messages {
  flex: 1;
  overflow-y: auto;
  padding: 18px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.ai-widget__message {
  max-width: 85%;
  padding: 11px 14px;
  font-size: 13px;
  line-height: 1.6;
  white-space: pre-wrap;
  overflow-wrap: anywhere;
}

.ai-widget__message--assistant {
  align-self: flex-start;
  background: var(--assistant-bg);
  color: var(--text-color);
  border-left: 2px solid #bd8b61;
}

.ai-widget__message--user {
  align-self: flex-end;
  background: var(--user-bg);
  color: var(--text-color);
}

/* Entrada de mensajes */
.ai-widget__form {
  display: flex;
  gap: 8px;
  padding: 14px;
  border-top: 1px solid var(--border-color);
}

.ai-widget__form input {
  flex: 1;
  min-width: 0;
  padding: 12px;
  border: 1px solid var(--border-color);
  background: var(--input-bg);
  color: var(--input-text);
  font: inherit;
  font-size: 13px;
  outline: none;
}

.ai-widget__form input:focus {
  border-color: #bd8b61;
}

.ai-widget__form input::placeholder {
  color: var(--muted-color);
}

.ai-widget__form button {
  width: 42px;
  border: none;
  background: #bd8b61;
  color: #201b17;
  font-size: 22px;
  cursor: pointer;
}

.ai-widget__form button:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

/* Botón de tema */
.ai-widget__theme:hover {
  border-color: #bd8b61;
}

@media (max-width: 480px) {
  .ai-widget__toggle {
    right: 78px;
    bottom: 18px;
  }

  .ai-widget__panel {
    right: 16px;
    bottom: 88px;
    width: calc(100vw - 32px);
  }
}
</style>
