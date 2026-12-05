<template>
  <div class="app-root" :class="{ 'mode-prompting': mode === 'prompting', 'is-slave': isSlave }">
    <div v-show="mode === 'edit' || !isSlave" class="sidebar">
      <ControlPanel
        :text="text"
        :fontSize="fontSize"
        :speed="speed"
        :isMirrored="isMirrored"
        :greenText="greenText"
        :isConnected="ws.isConnected.value"
        :isMaster="ws.role.value === 'master'"
        :roomCode="ws.roomCode.value"
        :slaveUrl="ws.slaveUrl.value"
        :highlightStyle="highlightStyle"
        :scripts="scripts"
        :activeScriptId="activeScriptId"
        :modalVisible="modalVisible"
        :editingScript="editingScript"
        @update:fontSize="fontSize = $event"
        @update:speed="speed = $event"
        @update:isMirrored="isMirrored = $event"
        @update:greenText="greenText = $event"
        @claim="ws.claimMaster()"
        @requestSync="ws.requestState()"
        @update:highlightStyle="highlightStyle = $event"
        @addScript="addScript"
        @editScript="editScript"
        @deleteScript="deleteScript"
        @startScript="startScript"
        @saveScript="saveScript"
        @closeModal="modalVisible = false"
        @joinRoom="ws.joinRoom($event)"
      />
    </div>

    <div class="main-area" @click="onMainAreaClick">
      <TeleprompterDisplay
        ref="displayRef"
        :text="text"
        :fontSize="displayFontSize"
        :speed="speed"
        :isPlaying="isPlaying"
        :isMirrored="isMirrored"
        :greenText="greenText"
        :countdown="countdown"
        :tokens="tokens"
        :highlightStyle="highlightStyle"
        @progress="onDisplayProgress"
      />

      <div v-if="showFullscreenHint" class="fullscreen-hint">点击屏幕进入全屏</div>

      <div v-if="mode === 'prompting'" class="floating-controls">
        <button v-if="!isSlave" class="float-btn zoom-btn" @click.stop="zoomPreview(-1)" title="缩小预览（只影响本机）">A−</button>
        <button class="float-btn" @click.stop="togglePlay" :title="isPlaying ? '暂停' : '播放'">
          <svg v-if="isPlaying" viewBox="0 0 24 24" class="btn-icon"><path d="M6 19h4V5H6v14zm8-14v14h4V5h-4z" fill="currentColor"/></svg>
          <svg v-else viewBox="0 0 24 24" class="btn-icon"><path d="M8 5v14l11-7z" fill="currentColor"/></svg>
        </button>
        <button class="float-btn" @click.stop="stopPrompting" title="停止">
          <svg viewBox="0 0 24 24" class="btn-icon"><path d="M6 6h12v12H6z" fill="currentColor"/></svg>
        </button>
        <button v-if="!isSlave" class="float-btn zoom-btn" @click.stop="zoomPreview(1)" title="放大预览（只影响本机）">A+</button>
        <div v-if="!isSlave && zoomLabelVisible" class="zoom-label">预览 {{ Math.round(previewScale * 100) }}%</div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, watch, nextTick, computed } from 'vue'
import ControlPanel from './components/ControlPanel.vue'
import TeleprompterDisplay from './components/TeleprompterDisplay.vue'
import { useWebSocket } from './composables/useWebSocket.js'

const text = ref('')
const fontSize = ref(64)
const speed = ref(5)
const isPlaying = ref(false)
const isMirrored = ref(false)
const greenText = ref(false)
const mode = ref('edit')
const countdown = ref(0)
const highlightStyle = ref('green')
const scripts = ref([])
const activeScriptId = ref(null)
const modalVisible = ref(false)
const editingScript = ref(null)
const displayRef = ref(null)
let countdownTimer = null

function generateId() {
  return Date.now().toString(36) + Math.random().toString(36).slice(2, 8)
}

const ws = useWebSocket()
const isSlave = computed(() => ws.role.value === 'slave')

// 主控端预览缩放：只改本机显示的字号，不同步给从显端
const ZOOM_STEPS = [0.25, 0.33, 0.4, 0.5, 0.6, 0.75, 0.9, 1, 1.25, 1.5]
const savedScale = parseFloat(localStorage.getItem('masterPreviewScale'))
const previewScale = ref(ZOOM_STEPS.includes(savedScale) ? savedScale : 1)
const zoomLabelVisible = ref(false)
let zoomLabelTimer = null
const displayFontSize = computed(() =>
  isSlave.value ? fontSize.value : Math.max(12, Math.round(fontSize.value * previewScale.value))
)
function zoomPreview(dir) {
  const i = ZOOM_STEPS.indexOf(previewScale.value)
  const next = ZOOM_STEPS[Math.max(0, Math.min(ZOOM_STEPS.length - 1, i + dir))]
  previewScale.value = next
  localStorage.setItem('masterPreviewScale', String(next))
  zoomLabelVisible.value = true
  clearTimeout(zoomLabelTimer)
  zoomLabelTimer = setTimeout(() => { zoomLabelVisible.value = false }, 1200)
}

ws.onSync((data) => {
  if (ws.role.value !== 'master') {
    if ((data.text || '') !== text.value) {
      // 换了文案：从头开始
      nextTick(() => displayRef.value?.resetScroll())
    }
    text.value = data.text || ''
    fontSize.value = data.fontSize || 64
    speed.value = data.speed || 5
    isMirrored.value = data.isMirrored || false
    greenText.value = data.greenText || false
    if (data.highlightStyle) {
      highlightStyle.value = data.highlightStyle
    }
    if (data.isPlaying !== undefined) {
      isPlaying.value = data.isPlaying
    }
    if (data.scripts) {
      scripts.value = data.scripts
    }
    if (data.activeScriptId !== undefined) {
      activeScriptId.value = data.activeScriptId
    }
    if (data.countdown !== undefined) {
      countdown.value = data.countdown
    }
    if (data.mode === 'prompting' || (data.mode === undefined && data.isPlaying)) {
      enterPromptingAsSlave()
    } else if (data.mode === 'edit' && mode.value === 'prompting') {
      exitPromptingAsSlave()
    }
  }
})

ws.onPlay((playing) => {
  if (ws.role.value !== 'master') {
    isPlaying.value = playing
    if (playing) enterPromptingAsSlave()
  }
})

// 主控端把滚动/拖动位置发给从显端
// 位置同步方案：
// - 从显端播放时自己匀速滚动（不追主控端，所以不会抽）
// - 主控端只在拖动时发 seek（从显端实时跟随），暂停时/每秒发 align（对齐、照顾中途加入的从显端）
// - 第一台从显端（领读端）上报自己的位置，主控端预览跟随它，保证看到的就是从显端正在读的地方
let lastAlignSent = 0
function onDisplayProgress(p) {
  if (!ws.isConnected.value || mode.value !== 'prompting') return
  if (ws.role.value === 'master') {
    if (p.interacting || p.final) {
      ws.sendScroll({ kind: 'seek', pos: p.pos, vel: p.vel, final: !!p.final })
    } else {
      const now = performance.now()
      if (now - lastAlignSent > (isPlaying.value ? 1000 : 500)) {
        ws.sendScroll({ kind: 'align', pos: p.pos })
        lastAlignSent = now
      }
    }
  } else if (ws.role.value === 'slave') {
    ws.sendReport({ pos: p.pos, vel: p.vel })
  }
}

ws.onScroll((msg) => {
  if (ws.role.value !== 'master') {
    displayRef.value?.pullTo(msg, isPlaying.value)
  }
})

ws.onReport((msg) => {
  if (ws.role.value === 'master') {
    displayRef.value?.setRemoteProgress(msg)
  }
})

// 主控端执行从显端发来的播放/暂停/停止
ws.onControl((action) => {
  if (ws.role.value !== 'master' || mode.value !== 'prompting') return
  if (action === 'stop') {
    stopPrompting()
  } else if (action === 'pause') {
    isPlaying.value = false
  } else if (action === 'play' && countdown.value <= 0) {
    isPlaying.value = true
  }
})

// 从显端跟随主控端进入提词模式（隐藏菜单）
function enterPromptingAsSlave() {
  if (mode.value === 'prompting') return
  mode.value = 'prompting'
  nextTick(() => {
    displayRef.value?.resetScroll()
  })
}

// 从显端跟随主控端退出提词模式
function exitPromptingAsSlave() {
  countdown.value = 0
  isPlaying.value = false
  exitFullscreen()
  mode.value = 'edit'
}

// 浏览器只允许用户点击后进入全屏，所以从显端点一下屏幕进入全屏
const isFullscreen = ref(false)
function onFullscreenChange() {
  isFullscreen.value = !!(document.fullscreenElement || document.webkitFullscreenElement)
}
document.addEventListener('fullscreenchange', onFullscreenChange)
document.addEventListener('webkitfullscreenchange', onFullscreenChange)

const canFullscreen = !!(document.documentElement.requestFullscreen || document.documentElement.webkitRequestFullscreen)
const showFullscreenHint = computed(() =>
  canFullscreen && mode.value === 'prompting' && ws.role.value !== 'master' && !isFullscreen.value
)

function onMainAreaClick() {
  if (showFullscreenHint.value) {
    enterFullscreen().catch(() => {})
  }
}

ws.onDisconnected(() => {
  isPlaying.value = false
})

ws.onSyncRequest(() => {
  if (ws.role.value === 'master') {
    syncState()
  }
})

function syncState() {
  if (ws.role.value === 'master' && ws.isConnected.value) {
    ws.sendSync({
      text: text.value,
      fontSize: fontSize.value,
      speed: speed.value,
      isPlaying: isPlaying.value,
      isMirrored: isMirrored.value,
      greenText: greenText.value,
      highlightStyle: highlightStyle.value,
      scripts: scripts.value,
      activeScriptId: activeScriptId.value,
      mode: mode.value,
      countdown: countdown.value
    })
  }
}

function broadcastScripts() {
  if (ws.role.value === 'master' && ws.isConnected.value) {
    ws.sendSync({
      fontSize: fontSize.value,
      speed: speed.value,
      isPlaying: isPlaying.value,
      isMirrored: isMirrored.value,
      greenText: greenText.value,
      highlightStyle: highlightStyle.value,
      scripts: scripts.value,
      activeScriptId: activeScriptId.value,
      text: text.value
    })
  }
}

function tokenizeText(value) {
  const tokens = []
  let i = 0
  while (i < value.length) {
    const ch = value[i]
    if (ch === '\n') {
      tokens.push({ text: '\n', clean: '', br: true })
      i++
    } else if (/[\u4e00-\u9fff]/.test(ch)) {
      tokens.push({ text: ch, clean: ch, br: false })
      i++
    } else if (/\s/.test(ch)) {
      let ws = ''
      while (i < value.length && /\s/.test(value[i]) && value[i] !== '\n') {
        ws += value[i]
        i++
      }
      tokens.push({ text: ws, clean: '', br: false })
    } else {
      let word = ''
      while (i < value.length && !/\s/.test(value[i]) && !/[\u4e00-\u9fff]/.test(value[i])) {
        word += value[i]
        i++
      }
      if (!word) { word = value[i]; i++ }
      const clean = word.replace(/[^\w\u4e00-\u9fff]/g, '').toLowerCase()
      tokens.push({ text: word, clean, br: false })
    }
  }
  return tokens
}

const tokens = computed(() => tokenizeText(text.value))

function addScript() {
  editingScript.value = null
  modalVisible.value = true
}

function editScript(id) {
  editingScript.value = scripts.value.find(s => s.id === id) || null
  modalVisible.value = true
}

function deleteScript(id) {
  scripts.value = scripts.value.filter(s => s.id !== id)
  if (activeScriptId.value === id) {
    activeScriptId.value = null
    text.value = ''
  }
  broadcastScripts()
}

function saveScript({ id, title, text: scriptText }) {
  if (id) {
    const script = scripts.value.find(s => s.id === id)
    if (script) {
      script.title = title
      script.text = scriptText
      // 正在提词的文案被修改时，立即更新显示（不重置滚动位置）
      if (id === activeScriptId.value) {
        text.value = scriptText
      }
    }
  } else {
    scripts.value.push({
      id: generateId(),
      title,
      text: scriptText
    })
  }
  broadcastScripts()
}

function startScript(id) {
  const script = scripts.value.find(s => s.id === id)
  if (!script) return
  activeScriptId.value = id
  text.value = script.text
  startPrompting()
  if (ws.role.value === 'master' && ws.isConnected.value) {
    syncState()
  }
}

watch([fontSize, speed, isMirrored, greenText, highlightStyle, text, mode, countdown], () => {
  if (ws.role.value === 'master') syncState()
})

watch(isPlaying, (val) => {
  if (ws.role.value === 'master' && ws.isConnected.value) {
    ws.sendPlay(val)
  }
  if (!val) displayRef.value?.freezeRemote()
})

function startPrompting() {
  mode.value = 'prompting'
  isPlaying.value = false

  nextTick(() => {
    displayRef.value?.resetScroll()
  })

  countdown.value = 3
  countdownTimer = setInterval(() => {
    countdown.value--
    if (countdown.value <= 0) {
      clearInterval(countdownTimer)
      countdownTimer = null
      isPlaying.value = true
    }
  }, 1000)
}

function stopPrompting() {
  // 从显端点停止：通知主控端停止，自己先退出
  if (isSlave.value && ws.isConnected.value) {
    ws.sendControl('stop')
    exitPromptingAsSlave()
    return
  }
  if (countdownTimer) {
    clearInterval(countdownTimer)
    countdownTimer = null
  }
  countdown.value = 0
  isPlaying.value = false
  exitFullscreen()
  mode.value = 'edit'
}

function enterFullscreen() {
  const el = document.documentElement
  if (el.requestFullscreen) return el.requestFullscreen()
  if (el.webkitRequestFullscreen) return el.webkitRequestFullscreen()
  return Promise.resolve()
}

function exitFullscreen() {
  try {
    if (document.fullscreenElement && document.exitFullscreen) {
      document.exitFullscreen()
    }
    if (screen.orientation && screen.orientation.unlock) {
      screen.orientation.unlock()
    }
  } catch (e) {}
}

function togglePlay() {
  const next = !isPlaying.value
  isPlaying.value = next
  // 从显端点播放/暂停：通知主控端，由主控端同步给所有设备
  if (isSlave.value && ws.isConnected.value) {
    ws.sendControl(next ? 'play' : 'pause')
  }
}
</script>

<style>
:root {
  --bg-primary: #0a0a0a;
  --bg-sidebar: #141414;
  --text-primary: #e8e8e8;
  --accent: #4a9eff;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html, body, #app {
  width: 100%;
  height: 100%;
  overflow: hidden;
  background: var(--bg-primary);
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
}
</style>

<style scoped>
.app-root {
  display: flex;
  width: 100%;
  height: 100%;
  overflow: hidden;
}

.sidebar {
  width: 380px;
  height: 100%;
  flex-shrink: 0;
  position: relative;
  z-index: 10;
  transition: width 0.3s ease;
}

.main-area {
  flex: 1;
  height: 100%;
  position: relative;
  overflow: hidden;
  min-width: 0;
}

.floating-controls {
  position: absolute;
  bottom: 24px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 12px;
  z-index: 50;
  pointer-events: auto;
}

.fullscreen-hint {
  position: absolute;
  top: 16px;
  left: 50%;
  transform: translateX(-50%);
  z-index: 50;
  padding: 6px 14px;
  border-radius: 16px;
  background: rgba(30, 30, 30, 0.85);
  color: #bbb;
  font-size: 13px;
  pointer-events: none;
}

.float-btn {
  width: 52px;
  height: 52px;
  border-radius: 50%;
  border: none;
  background: rgba(30, 30, 30, 0.85);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  color: #fff;
  font-size: 20px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.4);
}

.zoom-btn {
  font-size: 16px;
  font-weight: 600;
}

.zoom-label {
  position: absolute;
  bottom: 64px;
  left: 50%;
  transform: translateX(-50%);
  white-space: nowrap;
  padding: 4px 10px;
  border-radius: 12px;
  background: rgba(30, 30, 30, 0.85);
  color: #ccc;
  font-size: 13px;
  pointer-events: none;
}

.float-btn:active {
  background: rgba(74, 158, 255, 0.3);
}

.btn-icon {
  width: 22px;
  height: 22px;
}

/* Tablet: 768-1023px */
@media (max-width: 1023px) {
  .app-root {
    flex-direction: column;
  }

  .sidebar {
    width: 100%;
    height: auto;
    max-height: 50vh;
    flex-shrink: 0;
  }

  .main-area {
    flex: 1;
  }
}

/* Mobile: < 768px */
@media (max-width: 767px) {
  .app-root.mode-prompting.is-slave .sidebar {
    display: none;
  }

  .sidebar {
    max-height: 55vh;
  }

  /* 主控端提词时：上方控制面板，下方提词文字 */
  .app-root.mode-prompting:not(.is-slave) .sidebar {
    max-height: 45vh;
    overflow-y: auto;
  }

  .app-root:not(.mode-prompting) .main-area {
    display: none;
  }

  .app-root:not(.mode-prompting) .sidebar {
    max-height: 100vh;
  }
}
</style>
