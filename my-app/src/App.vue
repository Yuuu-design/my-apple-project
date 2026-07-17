<script setup lang="ts">
import { ref, onMounted, onUnmounted, watch } from 'vue'

// ==========================================
// 1. 【双向绑定的 Schema 数据】
// 我们用 ref 包裹它，这样右侧表单修改时，左侧海报会立刻同步更新！
// ==========================================
const pageSchema = ref({
  posterText: "DESIGN THE FUTURE", // 海报文字
  backgroundColor: "#111111",      // 背景颜色
  textColor: "#ffffff",            // 文字颜色
  scrollRange: {
    start: 0,
    end: 250                      // 滚到多少像素时动画完成
  },
  animations: [
    {
      property: "fontWeight",
      startValue: 800,            // 初始字重
      endValue: 100               // 结束字重
    },
    {
      property: "opacity",
      startValue: 1.0,            // 初始透明度
      endValue: 0.15              // 结束透明度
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

// 引用左侧预览窗口的 DOM 节点，用来监听左侧窗口的局部滚动
const previewRef = ref<HTMLElement | null>(null)

// ==========================================
// 3. 【核心动效计算函数】
// ==========================================
const handleScroll = () => {
  if (!previewRef.value) return
  
  // 注意：我们现在监听的是左侧预览容器的滚动高度 (scrollTop)，而不是整个窗口
  const currentScroll = previewRef.value.scrollTop
  const { start, end } = pageSchema.value.scrollRange

  // 计算滚动比例 (0.0 ~ 1.0)
  let ratio = (currentScroll - start) / (end - start)
  ratio = Math.max(0, Math.min(1, ratio))
  
  const nextStyles: Record<string, any> = {}
  
  // 动态计算所有关联的动画属性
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
  
  
  // 更新左侧预览中字体的实时样式
  timeStyles.value = {
    fontWeight: nextStyles.fontWeight ?? 800,
    opacity: nextStyles.opacity ?? 1
  }
}

// ==========================================
// 4. 【Vue 的深度监听监听器（Watch）】
// 这是一步神奇的操作：即使你不滚动页面，只要你在右侧修改了数值，
// 页面也会立刻调用 handleScroll() 重新计算一次，让预览区域立刻反馈最新状态！
// ==========================================
watch(pageSchema, () => {
  handleScroll()
}, { deep: true })

onMounted(() => {
  // 将滚动监听器绑定在左侧的预览容器上
  previewRef.value?.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  previewRef.value?.removeEventListener('scroll', handleScroll)
})
</script>

<template>
  <div class="editor-layout">
    
    <div class="preview-pane" ref="previewRef">
      <div 
        class="poster-background" 
        :style="{ backgroundColor: pageSchema.backgroundColor }"
      ></div>
      
      <div 
        class="time-display" 
        :style="{ 
          fontWeight: timeStyles.fontWeight, 
          opacity: timeStyles.opacity,
          color: pageSchema.textColor
        }"
      >
        {{ pageSchema.posterText }}
      </div>
      
      <div class="scroll-tip" :style="{ opacity: timeStyles.opacity, color: pageSchema.textColor }">
        <span>↑ 向上滑动预览动效</span>
      </div>

      <div class="notification-list">
        <div class="card">
          <div class="card-title">✨ 我的第一张动态海报</div>
          <div class="card-content">试着在右边修改文字，或者拖动滑块改变初始字重和结束字重。</div>
        </div>
        
        <div class="card">
          <div class="card-title">🎨 无需写代码的定制</div>
          <div class="card-content">你现在所处的环境，就是一个极简版的“低代码无代码设计器”。</div>
        </div>
        
        <div class="card">
          <div class="card-title">💡 恭喜你！</div>
          <div class="card-content">你已经掌握了最核心的：Schema配置 -> 数据绑定 -> 渲染引擎 -> 滚动计算 的完整链路！</div>
        </div>
      </div>
    </div>

    <div class="editor-pane">
      <h2 class="panel-title">动态海报配置面板</h2>
      <p class="panel-desc">零代码实时设计你的滚动美学海报</p>

      <div class="form-group">
        <label>海报文案</label>
        <input type="text" v-model="pageSchema.posterText" placeholder="请输入海报主题文字" class="form-control" />
      </div>

      <div class="form-row">
        <div class="form-group">
          <label>背景颜色</label>
          <div class="color-picker-wrapper">
            <input type="color" v-model="pageSchema.backgroundColor" />
            <span>{{ pageSchema.backgroundColor }}</span>
          </div>
        </div>
        
        <div class="form-group">
          <label>文字颜色</label>
          <div class="color-picker-wrapper">
            <input type="color" v-model="pageSchema.textColor" />
            <span>{{ pageSchema.textColor }}</span>
          </div>
        </div>
      </div>

      <div class="form-group">
        <label>初始字重 (不滚动时): <span class="highlight">{{ pageSchema.animations[0].startValue }}</span></label>
        <input type="range" min="100" max="900" step="100" v-model.number="pageSchema.animations[0].startValue" />
      </div>

      <div class="form-group">
        <label>结束字重 (滑到底时): <span class="highlight">{{ pageSchema.animations[0].endValue }}</span></label>
        <input type="range" min="100" max="900" step="100" v-model.number="pageSchema.animations[0].endValue" />
      </div>

      <div class="form-group">
        <label>文字淡出终点 (不透明度): <span class="highlight">{{ pageSchema.animations[1].endValue }}</span></label>
        <input type="range" min="0" max="1" step="0.05" v-model.number="pageSchema.animations[1].endValue" />
      </div>

      <div class="form-group">
        <label>触发动效滚动高度: <span class="highlight">{{ pageSchema.scrollRange.end }}px</span></label>
        <input type="range" min="100" max="500" step="50" v-model.number="pageSchema.scrollRange.end" />
      </div>

      <div class="tips-box">
        <h4>💡 体验玩法：</h4>
        <ol>
          <li>在右侧将文案改为 “ART FESTIVAL”。</li>
          <li>将背景改为一个你喜欢的深蓝色，文字改为亮黄色。</li>
          <li>将初始字重设为 900（极粗），结束字重设为 100（极细）。</li>
          <li>鼠标在左侧窗口向下滚动，感受海报文字的呼吸感。</li>
        </ol>
      </div>
    </div>

  </div>
</template>

<style scoped>
/* 整体布局：左右分栏 */
.editor-layout {
  display: flex;
  width: 100vw;
  height: 100vh;
  overflow: hidden;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  background-color: #121212;
}

/* 🟢 左半边：手机海报预览区 */
.preview-pane {
  flex: 1;
  height: 100%;
  overflow-y: scroll; /* 独立滚动 */
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding-top: 80px;
}

/* 预览区背景色，随数据实时变色 */
.poster-background {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  z-index: 1;
  transition: background-color 0.2s ease;
}

/* 海报艺术文字 */
.time-display {
  position: fixed; /* 相对屏幕固定，滚动时原地进行渐变 */
  top: 120px;
  font-size: 48px; /* 海报艺术字的合适大小 */
  text-align: center;
  max-width: 80%;
  letter-spacing: -1px;
  z-index: 10;
  will-change: font-weight, opacity;
  -webkit-font-smoothing: antialiased;
  text-transform: uppercase; /* 自动英文大写，让版面更好看 */
}

.scroll-tip {
  position: fixed;
  top: 220px;
  font-size: 13px;
  opacity: 0.6;
  z-index: 9;
}

.notification-list {
  margin-top: 260px; /* 空出文字区 */
  width: 85%;
  max-width: 360px;
  display: flex;
  flex-direction: column;
  gap: 16px;
  z-index: 2;
  padding-bottom: 200px; /* 增加底部空白保证能滚完 */
}

.card {
  background: rgba(255, 255, 255, 0.08);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 16px;
  padding: 16px;
  color: #fff;
}

.card-title {
  font-weight: 600;
  font-size: 14px;
  margin-bottom: 6px;
}

.card-content {
  font-size: 12px;
  color: rgba(255, 255, 255, 0.6);
  line-height: 1.5;
}

/* 🔴 右半边：控制台面板 */
.editor-pane {
  width: 380px;
  height: 100%;
  background: #1a1a1a;
  border-left: 1px solid #2a2a2a;
  padding: 24px;
  box-sizing: border-box;
  overflow-y: auto; /* 面板高度不够时支持内部滚动 */
  color: #e0e0e0;
  z-index: 20; /* 确保盖在滚动元素上 */
  box-shadow: -5px 0 25px rgba(0,0,0,0.5);
}

.panel-title {
  font-size: 20px;
  font-weight: 700;
  margin: 0 0 4px 0;
  color: #fff;
}

.panel-desc {
  font-size: 12px;
  color: #888;
  margin: 0 0 24px 0;
}

.form-group {
  margin-bottom: 20px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.form-group label {
  font-size: 13px;
  font-weight: 600;
  color: #aaa;
}

.highlight {
  color: #3b82f6; /* 蓝色加亮 */
  font-weight: bold;
}

.form-control {
  background: #262626;
  border: 1px solid #363636;
  border-radius: 6px;
  padding: 8px 12px;
  color: #fff;
  font-size: 14px;
  outline: none;
}

.form-control:focus {
  border-color: #3b82f6;
}

.form-row {
  display: flex;
  gap: 16px;
}

.form-row .form-group {
  flex: 1;
}

.color-picker-wrapper {
  display: flex;
  align-items: center;
  gap: 10px;
  background: #262626;
  border: 1px solid #363636;
  border-radius: 6px;
  padding: 4px 8px;
}

.color-picker-wrapper input[type="color"] {
  border: none;
  background: none;
  width: 30px;
  height: 30px;
  cursor: pointer;
  padding: 0;
}

.color-picker-wrapper span {
  font-size: 12px;
  font-family: monospace;
  color: #ccc;
}

input[type="range"] {
  -webkit-appearance: none;
  width: 100%;
  height: 6px;
  background: #333;
  border-radius: 3px;
  outline: none;
}

input[type="range"]::-webkit-slider-thumb {
  -webkit-appearance: none;
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: #3b82f6;
  cursor: pointer;
  transition: transform 0.1s;
}

input[type="range"]::-webkit-slider-thumb:hover {
  transform: scale(1.2);
}

.tips-box {
  background: rgba(59, 130, 246, 0.1);
  border: 1px solid rgba(59, 130, 246, 0.2);
  border-radius: 8px;
  padding: 16px;
  margin-top: 24px;
}

.tips-box h4 {
  margin: 0 0 8px 0;
  color: #60a5fa;
  font-size: 14px;
}

.tips-box ol {
  margin: 0;
  padding-left: 16px;
  font-size: 12px;
  color: #93c5fd;
  line-height: 1.6;
}
</style>
