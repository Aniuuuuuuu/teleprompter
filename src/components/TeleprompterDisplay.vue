<template>
  <div
    ref="containerRef"
    class="teleprompter-display"
    :class="{ mirrored: isMirrored, 'green-text': greenText }"
    :style="{ fontSize: fontSize + 'px' }"
    @click="onClick"
    @pointerdown="onPointerDown"
    @pointermove="onPointerMove"
    @pointerup="onPointerUp"
    @pointerleave="onPointerUp"
    @wheel.stop.prevent="onWheel"
  >
    <div ref="contentRef" class="teleprompter-content">
      <div ref="textRef" class="teleprompter-text">
        <template v-for="(token, i) in tokens" :key="i">
          <br v-if="token.br" />
          <span v-else>{{ token.text }}</span>
        </template>
      </div>
    </div>
    <div v-if="!isPlaying && !countdownActive" class="play-overlay">
      <div class="play-icon">&#9654;</div>
      <div class="play-hint">单击暂停 · 滑动调速 · 三连击调试</div>
    </div>
    <div v-if="isPlaying" class="reading-line"></div>
    <div v-if="countdownActive" class="countdown-overlay">
      <div class="countdown-number" :key="countdown">{{ countdown }}</div>
    </div>
    <div v-if="debugVisible" class="debug-panel" @click.stop>
      <div class="debug-row">
        <span class="debug-label">滚动进度</span>
        <span class="debug-value">{{ scrollPercent }}%</span>
      </div>
      <div class="debug-row">
        <span class="debug-label">已读 / 总字</span>
        <span class="debug-value">{{ scrollReadIndex }} / {{ tokens.length }}</span>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, watch, onMounted, onUnmounted, computed, nextTick } from 'vue'

const emit = defineEmits(['progress'])

const props = defineProps({
  text: { type: String, default: '' },
  fontSize: { type: Number, default: 64 },
  speed: { type: Number, default: 5 },
  isPlaying: { type: Boolean, default: false },
  isMirrored: { type: Boolean, default: false },
  greenText: { type: Boolean, default: false },
  countdown: { type: Number, default: 0 },
  tokens: { type: Array, default: () => [] },
  readIndex: { type: Number, default: 0 },
  highlightStyle: { type: String, default: 'green' }
})

const containerRef = ref(null)
const contentRef = ref(null)
const textRef = ref(null)
let animationId = null

// 位置同步（位置单位：阅读线所在的第几个字 pos，速度单位：字/秒 vel）
// - 从显端：播放时自己按速度匀速滚动；只有主控端拖动(seek)或暂停对齐(align)时才被“拉”到指定位置
// - 主控端：预览跟随领读从显端上报的位置(setRemoteProgress)，没有从显端时自己滚动
const REMOTE_STALE_MS = 800
const FOLLOW_HOLD_MS = 600
const ALIGN_JUMP_CHARS = 40
let pull = null
let followHoldUntil = 0
let interactionMoved = false
const MAX_PREDICT_SEC = 0.3
let remotePos = null
let remoteVel = 0
let remoteStamp = 0
let lastFrameTime = 0
let lastEmitTime = 0
let lastEmittedPos = null
let layoutChangedSinceEmit = false

function getTextHeight() {
  return textRef.value?.offsetHeight || 0
}

// 主控端暂停时立即停止推算，避免多滚一点再退回
function freezeRemote() {
  if (remotePos === null) return
  const elapsed = Math.min((performance.now() - remoteStamp) / 1000, MAX_PREDICT_SEC)
  remotePos += remoteVel * elapsed
  remoteVel = 0
  remoteStamp = performance.now()
}

// 从显端：执行主控端发来的拖动/对齐
function pullTo(msg, playing) {
  if (!msg || typeof msg.pos !== 'number') return
  if (layoutDirty) rebuildLayout()
  if (!lines.length) return
  const now = performance.now()
  if (msg.kind === 'seek') {
    // 主控端正在拖动：实时跟随；松手(final)后到位就恢复自己匀速滚动
    pull = { pos: msg.pos, vel: msg.final ? 0 : (msg.vel || 0), stamp: now, until: now + (msg.final ? 350 : 700) }
  } else if (msg.kind === 'align') {
    if (!playing) {
      // 暂停时对齐到同一个字（静止状态下对齐，看不出跳动）
      pull = { pos: msg.pos, vel: 0, stamp: now, until: now + 700 }
    } else if (Math.abs(msg.pos - offsetToPos(scrollOffset.value)) > ALIGN_JUMP_CHARS) {
      // 播放中只在差得很远时（比如中途加入）直接跳过去，小误差不管，保证匀速
      scrollOffset.value = Math.max(0, Math.min(posToOffset(msg.pos), maxOffset.value))
    }
  }
}

function setRemoteProgress(msg) {
  if (!msg || typeof msg !== 'object' || typeof msg.pos !== 'number') return
  remotePos = msg.pos
  remoteVel = typeof msg.vel === 'number' ? msg.vel : 0
  remoteStamp = performance.now()
}

const countdownActive = computed(() => props.countdown > 0)
const debugVisible = ref(false)
const scrollReadIndex = ref(0)
const scrollPercent = ref(0)
const isUserInteracting = ref(false)
const scrollOffset = ref(0)
const layoutVersion = ref(0)

const scrollH = computed(() => {
  void layoutVersion.value
  return contentRef.value?.offsetHeight || 0
})
const clientH = computed(() => {
  void layoutVersion.value
  return containerRef.value?.clientHeight || 0
})
const maxOffset = computed(() => Math.max(scrollH.value - clientH.value, 0))
const canScroll = computed(() => maxOffset.value > 0)

let clickCount = 0
let clickTimer = null
let lastReadCheck = 0
let interactionTimer = null
let isDragging = false
let dragStartY = 0
let dragStartScroll = 0

function onClick() {
  if (countdownActive.value) return
  clickCount++
  if (clickCount >= 3) {
    clickCount = 0
    debugVisible.value = !debugVisible.value
  } else {
    clearTimeout(clickTimer)
    clickTimer = setTimeout(() => { clickCount = 0 }, 500)
  }
}

function animate(timestamp) {
  if (!containerRef.value) {
    animationId = requestAnimationFrame(animate)
    return
  }

  const dt = lastFrameTime ? Math.min(timestamp - lastFrameTime, 100) : 16
  lastFrameTime = timestamp
  if (layoutDirty) rebuildLayout()
  const now = performance.now()
  const interacting = isUserInteracting.value
  const pulling = !interacting && pull !== null && now < pull.until && lines.length > 0
  const following = !pulling && !interacting && remotePos !== null && lines.length > 0 &&
    now - remoteStamp < REMOTE_STALE_MS && now > followHoldUntil

  if (pulling || following) {
    // 按对方速度推算当前应在的字，再平滑移过去
    const base = pulling ? pull : { pos: remotePos, vel: remoteVel, stamp: remoteStamp }
    const elapsed = Math.min((now - base.stamp) / 1000, MAX_PREDICT_SEC)
    const target = Math.max(0, Math.min(posToOffset(base.pos + base.vel * elapsed), maxOffset.value))
    const diff = target - scrollOffset.value
    if (Math.abs(diff) > clientH.value) {
      scrollOffset.value = target
    } else {
      scrollOffset.value += diff * (1 - Math.exp(-dt / 100))
    }
  } else if (props.isPlaying && !isUserInteracting.value) {
    // 按时间计算滚动距离（速度 1 = 6px/秒），60Hz/120Hz 屏幕速度一致
    scrollOffset.value = Math.min(scrollOffset.value + props.speed * 0.1 * (dt / (1000 / 60)), maxOffset.value)
  }

  if (scrollOffset.value > maxOffset.value) {
    scrollOffset.value = maxOffset.value
  }

  // 直接写 DOM，避免每帧重新渲染整段文字
  if (scrollOffset.value !== appliedOffset && contentRef.value) {
    contentRef.value.style.transform = `translateY(${-scrollOffset.value}px)`
    appliedOffset = scrollOffset.value
  }

  applyHighlight(false)

  if (lines.length > 0 && timestamp - lastEmitTime > 80) {
    const pos = offsetToPos(scrollOffset.value)
    // 位置变化时发送；没变化也每 0.5 秒发一次，让暂停时新加入的从显端也能对齐
    if (lastEmittedPos === null || Math.abs(pos - lastEmittedPos) > 1e-4 || timestamp - lastEmitTime > 500) {
      let vel = 0
      if (lastEmittedPos !== null && !layoutChangedSinceEmit) {
        vel = (pos - lastEmittedPos) / ((timestamp - lastEmitTime) / 1000)
        if (!isFinite(vel) || Math.abs(vel) > 200) vel = 0
      }
      emit('progress', { pos, vel, interacting: interacting && interactionMoved })
      lastEmittedPos = pos
      lastEmitTime = timestamp
      layoutChangedSinceEmit = false
    }
  }

  if (timestamp - lastReadCheck > 250) {
    updateScrollReadIndex()
    lastReadCheck = timestamp
  }

  animationId = requestAnimationFrame(animate)
}

function updateScrollReadIndex() {
  const max = maxOffset.value
  if (max <= 0) return
  scrollPercent.value = Math.round(Math.min(scrollOffset.value / max, 1) * 100)
  scrollReadIndex.value = Math.floor(appliedReadPos || 0)
}

// ===== 渐变高亮 =====
// 读到哪由“阅读线”经过哪一行决定：行顶碰到阅读线时从行首开始，到下一行顶时扫完整行。
// 阅读点之前约 3 个字做颜色渐变，而不是逐字硬切换。
const READING_LINE_RATIO = 0.33
const FADE_WIDTH = 3
const WHITE = [232, 232, 232]
const GREEN_UNREAD = [0, 255, 65]
let appliedOffset = null
let tokenEls = []
let lines = []
let tCache = []
let layoutDirty = true
let appliedReadPos = null

function rebuildLayout() {
  const textEl = textRef.value
  if (!textEl) return
  // 每个 token 渲染成一个元素（<br> 或 <span>），与 children 一一对应
  const children = textEl.children
  tokenEls = props.tokens.map((tk, i) => (tk.br ? null : children[i] || null))
  lines = []
  let cur = null
  for (let i = 0; i < tokenEls.length; i++) {
    const el = tokenEls[i]
    if (!el) continue
    const top = el.offsetTop
    const bottom = top + el.offsetHeight
    if (!cur || Math.abs(top - cur.top) > 2) {
      cur = { top, bottom, start: i, end: i }
      lines.push(cur)
    } else {
      cur.end = i
      cur.bottom = Math.max(cur.bottom, bottom)
    }
  }
  tCache = new Array(tokenEls.length).fill(-1)
  appliedReadPos = null
  layoutDirty = false
  layoutChangedSinceEmit = true
}

function readingLineY() {
  return clientH.value * READING_LINE_RATIO - (textRef.value?.offsetTop || 0)
}

// 第一行的行距（用于阅读线还没碰到第一行时的位置，单位“行”，取负值）
function firstLineHeight() {
  const first = lines[0]
  return Math.max((lines.length > 1 ? lines[1].top : first.bottom) - first.top, 1)
}

// 滚动距离 → 阅读线所在的字序号（小数）
function offsetToPos(offset) {
  if (!lines.length) return 0
  const y = offset + readingLineY()
  if (y < lines[0].top) return (y - lines[0].top) / firstLineHeight()
  let lo = 0
  let hi = lines.length - 1
  while (lo < hi) {
    const mid = (lo + hi + 1) >> 1
    if (lines[mid].top <= y) lo = mid
    else hi = mid - 1
  }
  const line = lines[lo]
  const nextTop = lo + 1 < lines.length ? lines[lo + 1].top : line.bottom
  const frac = Math.max(0, Math.min((y - line.top) / Math.max(nextTop - line.top, 1), 1))
  return line.start + frac * (line.end - line.start + 1)
}

// 字序号 → 让阅读线正好落在这个字上所需的滚动距离
function posToOffset(pos) {
  if (!lines.length) return 0
  let y
  if (pos < 0) {
    y = lines[0].top + pos * firstLineHeight()
  } else {
    let lo = 0
    let hi = lines.length - 1
    while (lo < hi) {
      const mid = (lo + hi + 1) >> 1
      if (lines[mid].start <= pos) lo = mid
      else hi = mid - 1
    }
    const line = lines[lo]
    const nextTop = lo + 1 < lines.length ? lines[lo + 1].top : line.bottom
    const frac = Math.max(0, Math.min((pos - line.start) / (line.end - line.start + 1), 1))
    y = line.top + frac * (nextTop - line.top)
  }
  return y - readingLineY()
}

function computeReadPos() {
  return Math.max(0, offsetToPos(scrollOffset.value))
}

function paintToken(el, t) {
  const mode = props.highlightStyle
  if (mode === 'none' || t <= 0) {
    el.style.color = ''
    el.style.opacity = ''
    return
  }
  if (mode === 'fade') {
    el.style.color = ''
    el.style.opacity = (1 - 0.65 * t).toFixed(3)
    return
  }
  const from = props.greenText ? GREEN_UNREAD : WHITE
  const to = mode === 'green' ? (props.greenText ? [0, 160, 40] : [74, 222, 128]) : [85, 85, 85]
  const c = from.map((v, k) => Math.round(v + (to[k] - v) * t))
  el.style.opacity = ''
  el.style.color = `rgb(${c[0]}, ${c[1]}, ${c[2]})`
}

function applyHighlight(force) {
  if (layoutDirty) {
    rebuildLayout()
    force = true
  }
  if (!tokenEls.length) return
  const pos = computeReadPos()
  if (!force && appliedReadPos !== null && Math.abs(pos - appliedReadPos) < 0.02) return
  let from = 0
  let to = tokenEls.length - 1
  if (!force && appliedReadPos !== null) {
    from = Math.max(0, Math.floor(Math.min(pos, appliedReadPos) - FADE_WIDTH - 1))
    to = Math.min(tokenEls.length - 1, Math.ceil(Math.max(pos, appliedReadPos) + 1))
  }
  for (let i = from; i <= to; i++) {
    const el = tokenEls[i]
    if (!el) continue
    const t = Math.max(0, Math.min((pos - i) / FADE_WIDTH, 1))
    if (t !== tCache[i]) {
      paintToken(el, t)
      tCache[i] = t
    }
  }
  appliedReadPos = pos
}

function invalidateLayout() {
  layoutDirty = true
}

// 文字变了：等 DOM 更新后重建
watch(() => props.tokens, () => {
  nextTick(invalidateLayout)
})

// 高亮样式/绿色字体变了：全部重画
watch(() => [props.highlightStyle, props.greenText], () => {
  tCache = new Array(tokenEls.length).fill(-1)
  applyHighlight(true)
})

// 字号变了：保持阅读线上还是同一个字
watch(() => props.fontSize, () => {
  if (layoutDirty) rebuildLayout()
  const pos = lines.length ? offsetToPos(scrollOffset.value) : null
  nextTick(() => {
    layoutVersion.value++
    rebuildLayout()
    if (pos !== null) {
      scrollOffset.value = Math.max(0, Math.min(posToOffset(pos), maxOffset.value))
    }
  })
})

function onPointerDown(e) {
  isUserInteracting.value = true
  interactionMoved = false
  if (containerRef.value) {
    dragStartY = e.clientY
    dragStartScroll = scrollOffset.value
    isDragging = true
    containerRef.value.setPointerCapture(e.pointerId)
  }
}

function onPointerMove(e) {
  if (!isDragging) return
  const delta = dragStartY - e.clientY
  if (Math.abs(delta) > 3) interactionMoved = true
  scrollOffset.value = Math.max(0, Math.min(dragStartScroll + delta, maxOffset.value))
}

function onPointerUp() {
  isDragging = false
  endInteraction()
}

// 手指/滚轮操作结束：发一次最终位置；主控端短暂不跟随领读端，等从显端到位
function endInteraction() {
  if (!isUserInteracting.value) return
  isUserInteracting.value = false
  if (!interactionMoved) return
  interactionMoved = false
  followHoldUntil = performance.now() + FOLLOW_HOLD_MS
  if (layoutDirty) rebuildLayout()
  if (lines.length) {
    emit('progress', { pos: offsetToPos(scrollOffset.value), vel: 0, interacting: false, final: true })
  }
}

function onWheel(e) {
  isUserInteracting.value = true
  interactionMoved = true
  scrollOffset.value = Math.max(0, Math.min(scrollOffset.value + e.deltaY, maxOffset.value))
  clearTimeout(interactionTimer)
  interactionTimer = setTimeout(endInteraction, 200)
}

function startAnimation() {
  if (animationId) return
  animationId = requestAnimationFrame(animate)
}

function stopAnimation() {
  if (animationId) {
    cancelAnimationFrame(animationId)
    animationId = null
  }
}

function resetScroll() {
  scrollOffset.value = 0
  scrollReadIndex.value = 0
  scrollPercent.value = 0
}

watch(() => props.isPlaying, (playing) => {
  if (playing) {
    stopAnimation()
    startAnimation()
  }
})

let resizeObserver = null

onMounted(() => {
  startAnimation()
  if (contentRef.value) {
    resizeObserver = new ResizeObserver(() => {
      layoutVersion.value++
      invalidateLayout()
    })
    resizeObserver.observe(contentRef.value)
    if (containerRef.value) resizeObserver.observe(containerRef.value)
  }
})

onUnmounted(() => {
  stopAnimation()
  if (resizeObserver) {
    resizeObserver.disconnect()
    resizeObserver = null
  }
})

defineExpose({ resetScroll, scrollReadIndex, setRemoteProgress, freezeRemote, pullTo })
</script>

<style scoped>
.teleprompter-display {
  position: relative;
  width: 100%;
  height: 100%;
  background: #0a0a0a;
  color: #e8e8e8;
  overflow: hidden;
  cursor: pointer;
  user-select: none;
  -webkit-user-select: none;
}

.teleprompter-display.mirrored {
  transform: scaleX(-1);
}

.teleprompter-display.green-text {
  color: #00ff41;
}

.teleprompter-content {
  padding: 40vh 8% 60vh 8%;
  line-height: 1.4;
  min-height: 100%;
  word-wrap: break-word;
  overflow-wrap: break-word;
  will-change: transform;
}

.teleprompter-text {
  position: relative;
  max-width: 900px;
  margin: 0 auto;
  text-align: left;
  font-weight: 500;
  letter-spacing: 0.02em;
}

.play-overlay {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: rgba(0, 0, 0, 0.4);
  pointer-events: none;
}

.play-icon {
  font-size: 64px;
  opacity: 0.6;
}

.play-hint {
  margin-top: 16px;
  font-size: 14px;
  opacity: 0.5;
}

.reading-line {
  position: absolute;
  left: 8%;
  right: 8%;
  top: 33%;
  height: 2px;
  background: rgba(74, 158, 255, 0.3);
  pointer-events: none;
  box-shadow: 0 0 12px rgba(74, 158, 255, 0.15);
}

.countdown-overlay {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(0, 0, 0, 0.55);
  z-index: 30;
  pointer-events: none;
}

.countdown-number {
  font-size: 60vh;
  font-weight: 700;
  color: #fff;
  text-shadow: 0 0 40px rgba(255, 255, 255, 0.3);
  animation: countdown-pop 0.4s ease-out;
}

@keyframes countdown-pop {
  0% { transform: scale(1.8); opacity: 0; }
  100% { transform: scale(1); opacity: 1; }
}

.debug-panel {
  position: absolute;
  bottom: 12px;
  left: 12px;
  right: 12px;
  background: rgba(0, 0, 0, 0.85);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  border: 1px solid rgba(74, 158, 255, 0.3);
  border-radius: 10px;
  padding: 10px 14px;
  z-index: 50;
  font-size: 12px;
  line-height: 1.6;
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.debug-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.debug-label {
  color: #888;
}

.debug-value {
  color: #ccc;
  font-variant-numeric: tabular-nums;
}

.debug-value.active {
  color: #4ade80;
}

.debug-value.error {
  color: #f87171;
}

.diag-panel {
  position: absolute;
  top: 8px;
  right: 8px;
  background: rgba(0, 0, 0, 0.8);
  border: 1px solid rgba(234, 179, 8, 0.5);
  border-radius: 8px;
  padding: 8px 12px;
  z-index: 50;
  font-size: 11px;
  line-height: 1.8;
  display: flex;
  flex-direction: column;
  gap: 2px;
  min-width: 160px;
}

@media (max-width: 767px) {
  .teleprompter-content {
    padding: 40vh 5% 60vh 5%;
  }
}
</style>
