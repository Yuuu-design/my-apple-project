<script setup lang="ts">
import { ref, onMounted, onUnmounted, watch } from 'vue'

// ==========================================
// 1. 【默认海报配置（用于重置）】
// ==========================================
const DEFAULT_SCHEMA = {
  posterText: "ART FESTIVAL",
  fontFamily: "Montserrat",
  textColor: "#ffffff",
  backgroundType: "gradient",
  backgroundColor: "#111111",
  gradientColor1: "#1e3c72",
  gradientColor2: "#2a5298",
  gradientAngle: 135,
  bgImageUrl: "https://images.unsplash.com/photo-1579783900882-c0d3dad7b119?w=800&auto=format&fit=crop",
  fontSize: 48,
  letterSpacing: 2,
  textYPosition: 120,
  scrollRange: {
    start: 0,
    end: 250
n  },
  animations: [
    {
      property: "fontWeight",
      startValue: 900,
      endValue: 100
    },
    {
      property: "opacity",
      startValue: 1.0,
      endValue: 0.2
    }
  ]
}

// ==========================================
// 2. 【响应式状态定义】
// ==========================================
const pageSchema = ref({ ...DEFAULT_SCHEMA })
const isPreviewMode = ref(false) // 是否开启“纯享预览模式”

// 实时计算的样式状态
const timeStyles = ref({
  fontWeight: pageSchema.value.animations[0].startValue,
  opacity: pageSchema.value.animations[1].startValue
})

// 引用左侧预览容器
const previewRef = ref<HTMLElement | null>(null)

// ==========================================
// 3. 【Base64 安全编码转换（支持中文等 UTF-8 字符）】
// 用来将 Schema 编码成无乱码的 URL 字符串
// ==========================================
const utf8ToB64 = (str: string) => {
  return window.btoa(unescape(encodeURIComponent(str)))
}

const b64ToUtf8 = (str: string) => {
  return decodeURIComponent(escape(window.atob(str)))
}

// ==========================================
// 4. 【核心加载与保存生命周期】
// ==========================================
onMounted(() => {
  // ① 优先检测：URL 链接中是否带有分享者的海报 schema 数据
  const params = new URLSearchParams(window.location.search)
  const sharedData = params.get('poster')
  
  if (sharedData) {
    try {
      // 成功解析出好友分享的海报
      const decodedSchema = JSON.parse(b64ToUtf8(sharedData))
      pageSchema.value = decodedSchema
      isPreviewMode.value = true // 被分享者默认直接打开“纯享预览模式”
    } catch (e) {
      console.error("解析分享链接失败:", e)
    }
  } else {
    // ② 若没有分享数据，则读取本地保存的设计
    const saved = localStorage.getItem('dynamic-poster-schema')
    if (saved) {
      try {
        pageSchema.value = JSON.parse(saved)
      } catch (e) {}
    }
  }

  // 初始化绑定滚动
  previewRef.value?.addEventListener('scroll', handleScroll)
  handleScroll()
})

onUnmounted(() => {
  previewRef.value?.removeEventListener('scroll', handleScroll)
})

// ==========================================
// 5. 【动画映射计算逻辑】
// ==========================================
const handleScroll = () => {
  if (!previewRef.value) return
  
  const currentScroll = previewRef.value.scrollTop
  const { start, end } = pageSchema.value.scrollRange

  let ratio = (currentScroll - start) / (end - start)
  ratio = Math.max(0, Math.min(1, ratio))

  const nextStyles: Record<string, any> = {}

  pageSchema.value.animations.forEach((anim) => {
    const startVal = Number(anim.startValue)
    const endVal = Number(anim.endValue)
    const currentValue = startVal + (endVal - startVal) * ratio
    
    if (anim.property === 'fontWeight') {
      nextStyles[anim.property] = Math.round(currentValue)
    } else {
      nextStyles[anim.property] = currentValue
    }
  })

  timeStyles.value = {
    fontWeight: nextStyles.fontWeight ?? 900,
    opacity: nextStyles.opacity ?? 1
  }
}

// 深度监听 Schema：实时计算动效，且“自动保存到本地”
watch(pageSchema, (newVal) => {
  handleScroll()
  // 如果不是预览他人分享的链接，就自动存入 LocalStorage
  const params = new URLSearchParams(window.location.search)
  if (!params.get('poster')) {
    localStorage.setItem('dynamic-poster-schema', JSON.stringify(newVal))
  }
}, { deep: true })

// ==========================================
// 6. 【功能函数：重置、分享、切换预览】
// ==========================================

// 恢复默认设置
const handleReset = () => {
  if (confirm("确定要恢复默认设置吗？这会清除你当前修改的背景和文字样式哦。")) {
    pageSchema.value = JSON.parse(JSON.stringify(DEFAULT_SCHEMA))
    localStorage.removeItem('dynamic-poster-schema')
    // 清除 URL 里的分享参数
    window.history.replaceState({}, document.title, window.location.pathname)
  }
}

// 复制分享链接
const handleShare = () => {
  try {
    const schemaStr = JSON.stringify(pageSchema.value)
    const encoded = utf8ToB64(schemaStr)
    const shareUrl = `${window.location.origin}${window.location.pathname}?poster=${encoded}`
    
    // 写入剪贴板
    navigator.clipboard.writeText(shareUrl).then(() => {
      alert("🎉 分享链接已成功复制到剪贴板！\n快发送给你的朋友，让他们直接滑动欣赏你的海报神作吧！")
    })
  } catch (err) {
    alert("生成链接失败，请重试！")
  }
}

// 退出分享模式，去往编辑
const exitSharedView = () => {
  window.history.replaceState({}, document.title, window.location.pathname)
  isPreviewMode.value = false
}

// ==========================================
// 7. 【样式生成辅助】
// ==========================================
const getBackgroundStyle = () => {
  const type = pageSchema.value.backgroundType
  if (type === 'solid') {
    return { backgroundColor: pageSchema.value.backgroundColor }
  } else if (type === 'gradient') {
    return {
      background: `linear-gradient(${pageSchema.value.gradientAngle}deg, ${pageSchema.value.gradientColor1}, ${pageSchema.value.gradientColor2})`
    }
  } else if (type === 'image') {
    return {
      backgroundImage: `url(${pageSchema.value.bgImageUrl})`,
      backgroundSize: 'cover',
      backgroundPosition: 'center'
    }
  }
  return {}
}

const getTextStyle = () => {
  return {
    fontWeight: timeStyles.value.fontWeight,
    opacity: timeStyles.value.opacity,
    color: pageSchema.value.textColor,
    fontFamily: pageSchema.value.fontFamily,
    fontSize: `${pageSchema.value.fontSize}px`,
    letterSpacing: `${pageSchema.value.letterSpacing}px`,
    top: `${pageSchema.value.textYPosition}px`
  }
}
</script>

<template>
  <div class="editor-layout" :class="{ 'pure-preview-mode': isPreviewMode }">
    
    <div class="preview-pane" ref="previewRef">
      <div class="poster-background" :style="getBackgroundStyle()"></div>
      
      <div class="poster-overlay"></div>
      
      <div class="time-display" :style="getTextStyle()">
        {{ pageSchema.posterText }}
      </div>
      
      <div class="scroll-tip" :style="{ opacity: timeStyles.opacity, color: pageSchema.textColor }">
        <span>↑ 向上滑动预览动效</span>
      </div>

      <div class="notification-list">
        <div class="card">
          <div class="card-title">🎭 动态艺术海报</div>
          <div class="card-content">通过滚动，让字体在粗细、虚实之间完成呼吸过渡。这是高级网页和数字杂志常用的排版交互。</div>
        </div>
        
        <div class="card" v-if="!isPreviewMode">
          <div class="card-title">💾 自动保存已开启</div>
          <div class="card-content">你在右侧做出的任何改动，都会默默保存在你的电脑本地。即便刷新网页也不会丢失！</div>
        </div>

        <div class="card" v-if="isPreviewMode">
          <div class="card-title">✨ 纯享模式</div>
          <div class="card-content">如果你看到的是朋友发来的海报，试着在左侧往下滑动。点击右下角可以回到你自己的编辑器。</div>
        </div>
      </div>
    </div>

    <div class="editor-pane" v-if="!isPreviewMode">
      
      <div class="top-action-bar">
        <button class="btn btn-primary" @click="handleShare">🔗 分享</button>
        <button class="btn btn-secondary" @click="isPreviewMode = true">👁️ 预览</button>
        <button class="btn btn-danger" @click="handleReset">🔄 重置</button>
      </div>

      <h2 class="panel-title">艺术海报设计器</h2>
      <p class="panel-desc">支持无极可变字体的动效生成工具</p>

      <div class="section-title">A. 文字与排版</div>
      
      <div class="form-group">
        <label>海报文案</label>
        <input type="text" v-model="pageSchema.posterText" placeholder="请输入海报主题文字" class="form-control" />
      </div>

      <div class="form-row">
        <div class="form-group">
          <label>字体族 (Variable Font)</label>
          <select v-model="pageSchema.fontFamily" class="form-control select-control">
            <option value="Montserrat">Montserrat (现代潮流无衬线)</option>
            <option value="Playfair Display">Playfair Display (复古高雅衬线)</option>
          </select>
        </div>
        <div class="form-group">
          <label>文字颜色</label>
          <div class="color-picker-wrapper">
            <input type="color" v-model="pageSchema.textColor" />
            <span>{{ pageSchema.textColor }}</span>
          </div>
        </div>
      </div>

      <div class="form-row">
        <div class="form-group">
          <label>字号大小: <span class="highlight">{{ pageSchema.fontSize }}px</span></label>
          <input type="range" min="24" max="80" step="2" v-model.number="pageSchema.fontSize" />
        </div>
        <div class="form-group">
          <label>字距: <span class="highlight">{{ pageSchema.letterSpacing }}px</span></label>
          <input type="range" min="-5" max="20" step="1" v-model.number="pageSchema.letterSpacing" />
        </div>
      </div>

      <div class="form-group">
        <label>文字上下高度 (Y轴): <span class="highlight">{{ pageSchema.textYPosition }}px</span></label>
        <input type="range" min="40" max="300" step="5" v-model.number="pageSchema.textYPosition" />
      </div>

      <div class="section-title">B. 海报背景视觉</div>
      
      <div class="form-group">
        <label>背景模式</label>
        <div class="radio-group">
          <label class="radio-label">
            <input type="radio" value="solid" v-model="pageSchema.backgroundType" /> 纯色
          </label>
          <label class="radio-label">
            <input type="radio" value="gradient" v-model="pageSchema.backgroundType" /> 渐变色
          </label>
          <label class="radio-label">
            <input type="radio" value="image" v-model="pageSchema.backgroundType" /> 艺术图片
          </label>
        </div>
      </div>

      <div v-if="pageSchema.backgroundType === 'solid'" class="form-group animated-field">
        <label>选择底色</label>
        <div class="color-picker-wrapper">
          <input type="color" v-model="pageSchema.backgroundColor" />
          <span>{{ pageSchema.backgroundColor }}</span>
        </div>
      </div>

      <div v-if="pageSchema.backgroundType === 'gradient'" class="animated-field">
        <div class="form-row">
          <div class="form-group">
            <label>色彩一</label>
            <div class="color-picker-wrapper">
              <input type="color" v-model="pageSchema.gradientColor1" />
            </div>
          </div>
          <div class="form-group">
            <label>色彩二</label>
            <div class="color-picker-wrapper">
              <input type="color" v-model="pageSchema.gradientColor2" />
            </div>
          </div>
        </div>
        <div class="form-group" style="margin-top: 10px;">
          <label>渐变角度: <span class="highlight">{{ pageSchema.gradientAngle }}°</span></label>
          <input type="range" min="0" max="360" step="5" v-model.number="pageSchema.gradientAngle" />
        </div>
      </div>

      <div v-if="pageSchema.backgroundType === 'image'" class="form-group animated-field">
        <label>网络背景图链接 (Unsplash URL)</label>
        <input type="text" v-model="pageSchema.bgImageUrl" placeholder="请粘贴网络图片链接" class="form-control" />
      </div>

      <div class="section-title">C. 滚动动效微调</div>

      <div class="form-row">
        <div class="form-group">
          <label>初始粗细: <span class="highlight">{{ pageSchema.animations[0].startValue }}</span></label>
          <input type="range" min="100" max="900" step="100" v-model.number="pageSchema.animations[0].startValue" />
        </div>
        <div class="form-group">
          <label>终点粗细: <span class="highlight">{{ pageSchema.animations[0].endValue }}</span></label>
          <input type="range" min="100" max="900" step="100" v-model.number="pageSchema.animations[0].endValue" />
        </div>
      </div>

      <div class="form-group">
        <label>动效响应滚动高度: <span class="highlight">{{ pageSchema.scrollRange.end }}px</span></label>
        <input type="range" min="100" max="500" step="50" v-model.number="pageSchema.scrollRange.end" />
      </div>

    </div>

    <button 
      class="float-exit-btn" 
      v-if="isPreviewMode" 
      @click="exitSharedView"
    >
      ⚙️ 打开/返回编辑器
    </button>

  </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@100..900&family=Playfair+Display:wght@400..900&display=swap');

/* 整体布局 */
.editor-layout {
  display: flex;
  width: 100vw;
  height: 100vh;
  overflow: hidden;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  background-color: #0f0f0f;
}

/* 🟢 左半边：海报预览区 */
.preview-pane {
  flex: 1;
  height: 100%;
  overflow-y: scroll;
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding-top: 80px;
}

/* 当开启纯享预览模式时，预览区直接铺满全屏 */
.pure-preview-mode .preview-pane {
  width: 100vw;
  flex: none;
}

/* 动态背景层 */
.poster-background {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  z-index: 1;
  transition: all 0.3s ease;
}

/* 电影级暗角遮罩 */
.poster-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: radial-gradient(circle, rgba(0,0,0,0) 30%, rgba(0,0,0,0.5) 100%);
  z-index: 2;
  pointer-events: none;
}

/* 海报艺术文字 */
.time-display {
  position: fixed;
  text-align: center;
  max-width: 85%;
  line-height: 1.1;
  z-index: 10;
  will-change: font-weight, opacity, font-size, letter-spacing, top;
  -webkit-font-smoothing: antialiased;
  text-transform: uppercase;
  text-shadow: 0 4px 15px rgba(0,0,0,0.3);
}

.scroll-tip {
  position: fixed;
  top: 360px;
  font-size: 13px;
  opacity: 0.6;
  z-index: 9;
  font-weight: 500;
  letter-spacing: 1px;
}

/* 左侧提示卡片 */
.notification-list {
  margin-top: 420px;
  width: 80%;
  max-width: 360px;
  display: flex;
  flex-direction: column;
  gap: 16px;
  z-index: 5;
  padding-bottom: 250px;
}

.card {
  background: rgba(0, 0, 0, 0.4);
  backdrop-filter: blur(25px);
  -webkit-backdrop-filter: blur(25px);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 16px;
  padding: 16px;
  color: #fff;
  box-shadow: 0 8px 32px rgba(0,0,0,0.3);
}

.card-title {
  font-weight: 600;
  font-size: 14px;
  margin-bottom: 6px;
  color: rgba(255, 255, 255, 0.9);
}

.card-content {
  font-size: 12px;
  color: rgba(255, 255, 255, 0.6);
  line-height: 1.5;
}

/* 🔴 右半边：控制台面板 */
.editor-pane {
  width: 420px;
  height: 100%;
  background: #161616;
  border-left: 1px solid #222;
  padding: 24px;
  box-sizing: border-box;
  overflow-y: auto;
  color: #ddd;
  z-index: 20;
  box-shadow: -10px 0 30px rgba(0,0,0,0.6);
}

/* 顶栏控制按钮 */
.top-action-bar {
  display: flex;
  gap: 10px;
  margin-bottom: 24px;
}

.btn {
  flex: 1;
  padding: 8px 12px;
  border: none;
  border-radius: 6px;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  transition: opacity 0.2s;
}

.btn:hover {
  opacity: 0.9;
}

.btn-primary {
  background: #3b82f6;
  color: #fff;
}

.btn-secondary {
  background: #333;
  color: #fff;
}

.btn-danger {
  background: rgba(239, 68, 68, 0.2);
  color: #f87171;
  border: 1px solid rgba(239, 68, 68, 0.3);
}

.panel-title {
  font-size: 20px;
  font-weight: 700;
  margin: 0 0 4px 0;
  color: #fff;
  letter-spacing: 0.5px;
}

.panel-desc {
  font-size: 12px;
  color: #777;
  margin: 0 0 24px 0;
}

.section-title {
  font-size: 11px;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 1.5px;
  color: #3b82f6;
  margin: 24px 0 16px 0;
  padding-bottom: 6px;
  border-bottom: 1px solid #2a2a2a;
}

.form-group {
  margin-bottom: 18px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.form-group label {
  font-size: 12px;
  font-weight: 600;
  color: #aaa;
}

.highlight {
  color: #3b82f6;
  font-weight: bold;
}

.form-control {
  background: #202020;
  border: 1px solid #2d2d2d;
  border-radius: 6px;
  padding: 8px 12px;
  color: #fff;
  font-size: 14px;
  outline: none;
}

.form-control:focus {
  border-color: #3b82f6;
}

.select-control {
  cursor: pointer;
  appearance: none;
  background-image: url("data:image/svg+xml;utf8,<svg fill='white' height='24' viewBox='0 0 24 24' width='24' xmlns='http://www.w3.org/2000/svg'><path d='M7 10l5 5 5-5z'/><path d='M0 0h24v24H0z' fill='none'/></svg>");
  background-repeat: no-repeat;
  background-position: right 8px center;
  padding-right: 30px;
}

.form-row {
  display: flex;
  gap: 16px;
}

.form-row .form-group {
  flex: 1;
}

/* 颜色选择器包装 */
.color-picker-wrapper {
  display: flex;
  align-items: center;
  gap: 10px;
  background: #202020;
  border: 1px solid #2d2d2d;
  border-radius: 6px;
  padding: 4px 8px;
  width: 100%;
  box-sizing: border-box;
}

.color-picker-wrapper input[type="color"] {
  border: none;
  background: none;
  width: 24px;
  height: 24px;
  cursor: pointer;
  padding: 0;
}

.color-picker-wrapper span {
  font-size: 12px;
  font-family: monospace;
  color: #999;
}

/* 选项按钮组 */
.radio-group {
  display: flex;
  background: #202020;
  padding: 4px;
  border-radius: 8px;
  border: 1px solid #2d2d2d;
}

.radio-label {
  flex: 1;
  text-align: center;
  font-size: 12px;
  padding: 6px 0;
  cursor: pointer;
  color: #aaa;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
}

.radio-label input[type="radio"] {
  margin: 0;
}

/* 滑动条样式 */
input[type="range"] {
  -webkit-appearance: none;
  width: 100%;
  height: 4px;
  background: #2d2d2d;
  border-radius: 2px;
  outline: none;
}

input[type="range"]::-webkit-slider-thumb {
  -webkit-appearance: none;
  width: 14px;
  height: 14px;
  border-radius: 50%;
  background: #3b82f6;
  cursor: pointer;
  transition: transform 0.1s;
}

input[type="range"]::-webkit-slider-thumb:hover {
  transform: scale(1.25);
}

/* 简单淡入动画 */
.animated-field {
  animation: fadeIn 0.3s ease-out;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(-5px); }
  to { opacity: 1; transform: translateY(0); }
}

/* 浮动退出预览按钮 */
.float-exit-btn {
  position: fixed;
  bottom: 24px;
  right: 24px;
  background: #3b82f6;
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 30px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  box-shadow: 0 4px 15px rgba(59, 130, 246, 0.4);
  z-index: 100;
  transition: transform 0.2s;
}

.float-exit-btn:hover {
  transform: scale(1.05);
}
</style>
