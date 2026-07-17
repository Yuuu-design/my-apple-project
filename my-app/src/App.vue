<script setup lang="ts">
import { ref, onMounted, onUnmounted, watch } from 'vue'

// ==========================================
// 1. 【终极版 Schema 数据结构】
// 包含了字体选择、背景类型、渐变参数、网络背景图、排版参数等
// ==========================================
const pageSchema = ref({
  posterText: "ART FESTIVAL",      // 海报文字
  fontFamily: "Montserrat",        // 默认可变字体
  textColor: "#ffffff",            // 字体颜色
  
  // 背景配置
  backgroundType: "gradient",      // solid (纯色), gradient (渐变), image (图片)
  backgroundColor: "#111111",      // 纯色背景
  gradientColor1: "#1e3c72",       // 渐变色1
  gradientColor2: "#2a5298",       // 渐变色2
  gradientAngle: 135,              // 渐变角度
  bgImageUrl: "https://images.unsplash.com/photo-1579783900882-c0d3dad7b119?w=800&auto=format&fit=crop", // 默认艺术图片背景
  
  // 字体排版
  fontSize: 48,                    // 字体大小 (px)
  letterSpacing: 2,                // 字间距 (px)
  textYPosition: 120,              // 文字在左侧的上下位置 (px)
  
  scrollRange: {
    start: 0,
    end: 250                       // 动画滚动的终点高度
  },
  animations: [
    {
      property: "fontWeight",
      startValue: 900,             // 初始字重（极粗）
      endValue: 100                // 结束字重（极细）
    },
    {
      property: "opacity",
      startValue: 1.0,
      endValue: 0.2
    }
  ]
})

// ==========================================
// 2. 【实时计算的样式状态】
// ==========================================
const timeStyles = ref({
  fontWeight: pageSchema.value.animations[0].startValue,
  opacity: pageSchema.value.animations[1].startValue
})

// 引用左侧预览容器
const previewRef = ref<HTMLElement | null>(null)

// 滚动计算逻辑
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

// 监听 Schema 的任何改动，保证即便不滚动，预览区也实时刷新
watch(pageSchema, () => {
  handleScroll()
}, { deep: true })

onMounted(() => {
  previewRef.value?.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  previewRef.value?.removeEventListener('scroll', handleScroll)
})

// ==========================================
// 3. 【辅助计算函数：生成动态 CSS 样式】
// ==========================================

// 根据 backgroundType 动态生成左侧海报背景的 CSS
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

// 动态计算海报艺术文字的排版和动画样式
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
  <div class="editor-layout">
    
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
        
        <div class="card">
          <div class="card-title">💡 排版小帖士</div>
          <div class="card-content">当文字很粗时，尝试缩小字间距（Letter Spacing）；当文字变细时，尝试拉大字间距，会非常有设计感。</div>
        </div>
      </div>
    </div>

    <div class="editor-pane">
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
          <label>字号大小 (Size): <span class="highlight">{{ pageSchema.fontSize }}px</span></label>
          <input type="range" min="24" max="80" step="2" v-model.number="pageSchema.fontSize" />
        </div>
        <div class="form-group">
          <label>字距 (Spacing): <span class="highlight">{{ pageSchema.letterSpacing }}px</span></label>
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
        <p class="field-desc">你可以粘贴任何网上的图片地址进行实时替换</p>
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

  </div>
</template>

<style scoped>
/* 引入 Google Fonts 的 Montserrat 和 Playfair Display 两款包含全字重(100-900)的无极可变字体 */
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

/* 电影级暗角遮罩，帮助文字看清 */
.poster-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: radial-gradient(circle, rgba(0,0,0,0) 30%, rgba(0,0,0,0.5) 100%);
  z-index: 2;
  pointer-events: none; /* 穿透鼠标，不影响左侧独立滚动 */
}

/* 海报艺术文字（绑定可变字体） */
.time-display {
  position: fixed;
  text-align: center;
  max-width: 85%;
  line-height: 1.1;
  z-index: 10;
  /* 触发 GPU 加速，让可变字体的过渡丝滑无暇 */
  will-change: font-weight, opacity, font-size, letter-spacing, top;
  -webkit-font-smoothing: antialiased;
  text-transform: uppercase; /* 艺术字一般全大写会更好看 */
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

.field-desc {
  font-size: 11px;
  color: #666;
  margin: -4px 0 0 0;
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
</style>
