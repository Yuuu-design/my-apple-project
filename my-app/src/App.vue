<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

// ==========================================
// 1. 【核心：JSON Schema】
// 模拟未来从“配置面板”保存下来的数据。
// 如果你想改动动画效果，只需要修改下面这个配置对象，完全不用动底层的计算代码！
// ==========================================
const pageSchema = {
  timeComponent: {
    text: "21:06",
    // 触发的滚动区间
    scrollRange: {
      start: 0,
      end: 300
    },
    // 要关联的动画属性
    animations: [
      {
        property: "fontWeight", // 控制字重
        startValue: 800,        // 滚到 0px 时的初始值
        endValue: 100           // 滚到 300px 时的终点值
      },
      {
        property: "opacity",    // 控制透明度
        startValue: 1.0,
        endValue: 0.1
      }
    ]
  }
}

// ==========================================
// 2. 【核心：动态样式变量】
// 用一个对象来存储当前时间组件的实时样式
// ==========================================
const timeStyles = ref({
  fontWeight: pageSchema.timeComponent.animations[0].startValue,
  opacity: pageSchema.timeComponent.animations[1].startValue
})

// ==========================================
// 3. 【核心：通用解析器（Parser）】
// 无论你配置什么属性，它都能自动计算
// ==========================================
const handleScroll = () => {
  const currentScroll = window.scrollY
  const { start, end } = pageSchema.timeComponent.scrollRange

  // 1. 计算滚动比例 ratio (0.0 ~ 1.0)
  let ratio = (currentScroll - start) / (end - start)
  ratio = Math.max(0, Math.min(1, ratio)) // 限制在 0 到 1 之间

  // 2. 创建一个临时样式对象，用来收集计算结果
  const nextStyles: Record<string, any> = {}

  // 3. 自动遍历配置里的所有动画，根据比例计算出当前值
  pageSchema.timeComponent.animations.forEach((anim) => {
    // 线性插值公式： 起点值 + 变化量 * 比例
    const currentValue = anim.startValue + (anim.endValue - anim.startValue) * ratio
    
    // 如果是字重，我们需要取整（字重必须是整数，比如 100, 200）
    if (anim.property === 'fontWeight') {
      nextStyles[anim.property] = Math.round(currentValue)
    } else {
      nextStyles[anim.property] = currentValue
    }
  })

  // 4. 更新响应式变量，触发网页视图更新
  timeStyles.value = {
    fontWeight: nextStyles.fontWeight ?? 800,
    opacity: nextStyles.opacity ?? 1
  }
}

// 4. 绑定滚动监听
onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<template>
  <div class="lock-screen-container">
    <div class="background-glass"></div>
    
    <div 
      class="time-display" 
      :style="timeStyles"
    >
      {{ pageSchema.timeComponent.text }}
    </div>
    
    <div class="scroll-tip" :style="{ opacity: timeStyles.opacity }">
      <span>↑ 向上滑动查看通知</span>
    </div>
    <div class="notification-list">
      <div class="card">
        <div class="card-title">🔔 恭喜通关第三关！</div>
        <div class="card-content">你现在看到的动画，不再是写死的，而是由顶部的 `pageSchema` JSON 数据驱动的！</div>
      </div>
      
      <div class="card">
        <div class="card-title">🧪 动手实验一下</div>
        <div class="card-content">试着把代码最上方的 pageSchema 里的 startValue 和 endValue 改成别的值，保存后看看效果！</div>
      </div>
      <div class="card">
        <div class="card-title">🚀 下一步预告</div>
        <div class="card-content">我们将制作第四关（终极挑战）：在左边显示预览，右边做一个真的输入框面板，让你在网页里就能修改这个 JSON 配置！</div>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* 样式与上一关完全一致，保持美观 */
.lock-screen-container {
  position: relative;
  min-height: 200vh;
  background: #111111;
  color: #ffffff;
  font-family: -apple-system, BlinkMacSystemFont, sans-serif;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding-top: 60px;
  overflow-x: hidden;
}

.time-display {
  position: fixed;
  top: 80px;
  font-size: 96px;
  letter-spacing: -2px;
  z-index: 10;
  will-change: font-weight, opacity;
  -webkit-font-smoothing: antialiased;
}

.scroll-tip {
  position: fixed;
  top: 200px;
  font-size: 14px;
  color: rgba(255, 255, 255, 0.4);
  z-index: 9;
}

.notification-list {
  margin-top: 240px;
  width: 90%;
  max-width: 400px;
  display: flex;
  flex-direction: column;
  gap: 16px;
  z-index: 2;
  padding-bottom: 100px;
}

.card {
  background: rgba(255, 255, 255, 0.08);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 18px;
  padding: 16px;
}

.card-title {
  font-weight: 600;
  font-size: 15px;
  margin-bottom: 6px;
  color: rgba(255, 255, 255, 0.9);
}

.card-content {
  font-size: 13px;
  color: rgba(255, 255, 255, 0.6);
  line-height: 1.5;
}
</style>
