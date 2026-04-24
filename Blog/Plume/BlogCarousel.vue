<!--
  ============================================================================
  BlogCarousel.vue — 博客轮播图（自包含）
  ============================================================================

  【功能介绍】
  在博客文章列表页顶部展示一个自动轮播的图片滑块：
    - 桌面端：中间卡片居中，左右露出相邻卡片的一部分（70%/20px 间距）
    - 移动端/平板：全宽单张轮播
    - 支持自动播放、手动前后切换、底部指示点
    - 支持在每张幻灯片上叠加描述文字

  【实现思路】
  采用「前后各克隆一张」的无限循环方案：loopImages = [最后一张, ...原始, 第一张]。
  当滑动到克隆项时，在 transitionend 回调中通过 nextTick 无动画跳回真实位置。
  通过 inline transition 样式控制动画开关，避免 CSS class 切换的时序问题。
  桌面端通过计算 translateX 像素值实现居中效果，移动端通过像素偏移。
  通过 ResizeObserver 监听内容区域宽度变化，使轮播宽度与文章列表对齐。

  【使用步骤】
  1. 将此文件放入 docs/.vuepress/components/ 目录
  2. 修改下方 images 数组配置轮播内容（src/link/description 等）
  3. 在 client.ts 中通过 Layout 插槽插入：
     import BlogCarousel from './components/BlogCarousel.vue'
     layouts: {
       Layout: () => h(Layout, null, {
         'posts-top': () => h(BlogCarousel),
       }),
     }
  ============================================================================
-->

<template>
  <div ref="wrap" class="blog-carousel" @mouseenter="pause" @mouseleave="play">
    <div class="carousel-left">
      <div ref="wrapperEl" class="carousel-wrapper">
        <div
          ref="inner"
          class="carousel-inner"
          :style="innerStyle"
          @transitionend="onTransitionEnd"
        >
          <div class="carousel-item" v-for="(it, i) in loopImages" :key="'slide-' + i">
            <a v-if="it.link" :href="it.link" class="item-link" :target="it.target || '_self'">
              <img :src="it.src" :alt="it.alt || `slide-${i}`" />
            </a>
            <img v-else :src="it.src" :alt="it.alt || `slide-${i}`" />
            
            <div class="carousel-mask"></div>
            <div class="carousel-description">
              <a v-if="it.link" :href="it.link" class="desc-text" :target="it.target || '_self'">{{ it.description }}</a>
              <span v-else class="desc-text">{{ it.description }}</span>
              <div v-if="it.caption" class="desc-tag">
                <span class="desc-tag-icon">★</span>{{ it.caption }}
              </div>
            </div>
          </div>
        </div>

        <button class="arrow prev" @click="prev" aria-label="previous">‹</button>
        <button class="arrow next" @click="next" aria-label="next">›</button>
      </div>
    </div>

    <div class="dots">
      <button v-for="(_, i) in images" :key="i" :class="{ active: i === realIndex }" @click="go(i)"></button>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onBeforeUnmount, nextTick } from 'vue'

const images = [
  { src: '/cover/index_add_recent_updates_module.png', link: '/blog/index_add_recent_updates_module/', caption: 'Plume主题增强之首页增加最近更新模块', description: '为Plume主题首页添加最近更新模块' },
  { src: '/cover/index_add_latest_posts_module.png', link: '/blog/index_add_latest_posts_module/', caption: 'Plume主题增强之首页增加最新文章模块', description: '为Plume主题首页添加最新文章模块' },
  { src: '/cover/blog_page_layout_adjustment.png', link: '/blog/blog_page_layout_adjustment/', caption: 'Plume主题增强之博客页面布局调整', description: '调整Plume主题博客页面布局' },
  { src: '/cover/nav_hover_display_qrcode.png', link: '/blog/nav_hover_display_qrcode/', caption: 'Plume主题增强之导航悬停显示二维码', description: '导航栏微信图标悬停时显示公众号二维码' },
  { src: '/cover/catalog_optimize.png', link: '/blog/catalog_optimize/', caption: 'Plume主题增强之目录功能引入和样式优化', description: 'Plume主题添加目录功能并优化样式' },
]

const N = images.length
const loopImages = computed(() => {
  if (N === 0) return []
  return [images[N - 1], ...images, images[0]]
})

const currentIndex = ref(1) // 1 = 第一张真实图片（index 0 是最后一张的克隆）
const animated = ref(true)
const locked = ref(false)
const wrap = ref(null)
const wrapperEl = ref(null)
const inner = ref(null)
const isMobile = ref(false)
const wrapperWidth = ref(0)
let timer = null
const interval = 4500

const realIndex = computed(() => {
  const i = currentIndex.value - 1
  return ((i % N) + N) % N
})

const innerStyle = computed(() => {
  const w = wrapperWidth.value
  if (w === 0) return {}
  const trans = animated.value ? 'transform 0.6s cubic-bezier(.22,.9,.32,1)' : 'none'
  if (isMobile.value) {
    const tx = currentIndex.value * w
    return { transform: `translateX(-${tx}px)`, transition: trans }
  }
  const slideWidth = w * 0.7
  const gap = 20
  const step = slideWidth + gap
  const centerOffset = (w - slideWidth) / 2
  const tx = currentIndex.value * step - centerOffset
  return { transform: `translateX(-${tx}px)`, transition: trans }
})

// Edge 有时不触发 transitionend（GPU 合成层漏事件）。
// unlock() 与 onTransitionEnd 执行完全相同的逻辑，确保即使事件丢失，
// 克隆帧的跳回 + 解锁也能正常完成。
let lockTimer = null
const TRANSITION_MS = 600 // 与 CSS transition 0.6s 保持一致

function applyLoopJump() {
  if (currentIndex.value >= N + 1) {
    animated.value = false
    currentIndex.value = 1
    nextTick(() => {
      void inner.value?.offsetHeight // 强制回流，确保无动画位置已应用
      animated.value = true
      locked.value = false
    })
  } else if (currentIndex.value <= 0) {
    animated.value = false
    currentIndex.value = N
    nextTick(() => {
      void inner.value?.offsetHeight
      animated.value = true
      locked.value = false
    })
  } else {
    locked.value = false
  }
}

function onTransitionEnd(e) {
  if (e.target !== inner.value) return
  clearTimeout(lockTimer)
  applyLoopJump()
}

function next() {
  if (locked.value) return
  locked.value = true
  lockTimer = setTimeout(applyLoopJump, TRANSITION_MS + 100)
  currentIndex.value++
}
function prev() {
  if (locked.value) return
  locked.value = true
  lockTimer = setTimeout(applyLoopJump, TRANSITION_MS + 100)
  currentIndex.value--
}
function go(i) {
  if (locked.value) return
  currentIndex.value = i + 1
}
function play() { clearInterval(timer); timer = setInterval(next, interval) }
function pause() { clearInterval(timer) }

function updateIsMobile() {
  isMobile.value = window.innerWidth <= 1024
}

function syncWidth() {
  if (!wrap.value) return
  const container = document.querySelector('.posts-container') ||
                    document.querySelector('#VPContent .vp-doc .container') ||
                    document.querySelector('#VPContent .vp-doc') ||
                    document.querySelector('.vp-doc')
  if (container) {
    const rect = container.getBoundingClientRect()
    if (rect.width > 0) {
      wrap.value.style.maxWidth = rect.width + 'px'
      wrap.value.style.marginLeft = 'auto'
      wrap.value.style.marginRight = 'auto'
      wrapperWidth.value = rect.width
      return
    }
  }
  const el = wrapperEl.value || wrap.value
  const w = el.offsetWidth || el.clientWidth || 0
  if (w > 0) wrapperWidth.value = w
}

let resizeObserver = null
const onPopState = () => setTimeout(syncWidth, 300)

// 修复 Edge 浏览器窗口无法最小化 + 箭头按钮点击无效的问题：
// Vue Router 在 visibilitychange 回调中调用 history.replaceState({...state}, "")，
// Edge 将携带非空 state 的 replaceState 视为页面激活信号，导致最小化后立即复原。
let _origReplaceState = null

onMounted(() => {
  animated.value = false // 初始不动画，避免从 0 滑到 1
  updateIsMobile()
  window.addEventListener('resize', updateIsMobile)
  window.addEventListener('resize', syncWidth)

  _origReplaceState = window.history.replaceState.bind(window.history)
  window.history.replaceState = function (...args) {
    if (document.visibilityState === 'hidden') return
    _origReplaceState(...args)
  }
  setTimeout(() => {
    syncWidth()
    nextTick(() => {
      void inner.value?.offsetHeight
      animated.value = true
    })
  }, 150)

  const contentEl = document.querySelector('.posts-container') ||
                    document.querySelector('#VPContent .vp-doc .container') ||
                    document.querySelector('#VPContent .vp-doc') ||
                    document.querySelector('.vp-doc')
  if (contentEl && window.ResizeObserver) {
    resizeObserver = new ResizeObserver(syncWidth)
    resizeObserver.observe(contentEl)
  }

  window.addEventListener('popstate', onPopState)
  if (document.readyState === 'loading') {
    window.addEventListener('DOMContentLoaded', syncWidth)
  }

  play()
})

onBeforeUnmount(() => {
  pause()
  clearTimeout(lockTimer)
  window.removeEventListener('resize', syncWidth)
  window.removeEventListener('resize', updateIsMobile)
  window.removeEventListener('popstate', onPopState)
  if (resizeObserver) resizeObserver.disconnect()
  if (_origReplaceState) window.history.replaceState = _origReplaceState
})
</script>

<style scoped>
.blog-carousel {
  width: 100% ;
  max-width: 100%;
  height: 420px;
  margin: 0 auto 24px;
  box-sizing: border-box;
  padding: 0;
  display: flex;
  gap: 0;
}

.carousel-left {
  flex: 1;
  display: flex;
  flex-direction: column;
}

.carousel-wrapper {
  flex: 1;
  position: relative;
  overflow: hidden;
  height: 420px;
  border-radius: 10px;
  box-shadow: 0 6px 18px rgba(26,32,44,0.06);
  /* 创建独立层叠上下文，防止 will-change:transform 的合成层在 Edge 中覆盖箭头按钮 */
  isolation: isolate;
}

.carousel-inner {
  display: flex;
  flex-direction: row;
  align-items: center;
  height: 100%;
  will-change: transform;
}

.carousel-item {
  width: 70%;
  height: 100%;
  flex-shrink: 0;
  position: relative;
  overflow: hidden;
  margin-right: 20px;
  border-radius: 10px;
}

.carousel-item img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  border-radius: 10px;
}

.item-link { 
  display: block; 
  width: 100%; 
  height: 100%; 
}

.carousel-description {
  position: absolute;
  bottom: 32px;
  left: 32px;
  width: 80%;
  max-width: 80%;
  z-index: 10;
  text-align: left;
  pointer-events: none;
  display: flex;
  flex-direction: column;
  gap: 4px;
}



/* .carousel-item:hover .carousel-description {
  background: linear-gradient(to top, rgba(0, 0, 0, 0.55) 0%, rgba(0, 0, 0, 0.25) 70%, transparent 100%);
} */

.desc-text {
  color: #fff;
  font-size: 28px;
  font-weight: 700;
  line-height: 1.4;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
  word-break: break-word;
  text-decoration: none;
  pointer-events: auto;
  text-shadow: 0 2px 12px rgba(0, 0, 0, 0.3);
}

a.desc-text:hover {
  color: #fff;
  opacity: 0.85;
}

.desc-tag {
  font-size: 12px;
  color: #fff;
  opacity: 0.8;
  text-shadow: 0 2px 20px rgba(0, 0, 0, 0.15);
  display: flex;
  align-items: center;
  gap: 4px;
}

.desc-tag-icon {
  font-size: 12px;
}

.carousel-mask {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  height: 150px;
  background: linear-gradient(to top, rgba(0, 0, 0, 0.45) 0%, transparent 100%);
  z-index: 5;
  pointer-events: none;
  border-radius: 0 0 10px 10px;
}



.arrow {
  display: flex;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  width: 40px;
  height: 40px;
  border-radius: 50%;
  border: 0;
  background: rgba(20, 25, 35, 0.25);
  color: rgba(255, 255, 255, 0.8);
  font-size: 22px;
  cursor: pointer;
  transition: all 0.2s ease;
  z-index: 10;
  backdrop-filter: blur(4px);
  border: 1px solid rgba(255, 255, 255, 0.15);
}

.arrow:hover {
  background: rgba(20, 25, 35, 0.45);
  color: #fff;
  border-color: rgba(255, 255, 255, 0.25);
}

.arrow.prev {
  left: 12px;
}

.arrow.next {
  right: 12px;
}

/* .dots {
  position: absolute;
  right: 10px;
  top: 50%;
  transform: translateY(-50%);
  display: flex;
  flex-direction: column;
  gap: 8px;
  z-index: 7;
} */

/* .dots button {
  width: 8px; 
  height: 8px; 
  border-radius: 50%; 
  border: 0; 
  background: rgba(255,255,255,0.4); 
  cursor: pointer;
  transition: background 0.3s;
}

.dots button:hover {
  background: rgba(255,255,255,0.6);
}

.dots button.active { 
  background: #fff;
} */

/* 平板端专用样式 - 高度200px */
@media (max-width: 1024px) {
  .blog-carousel { 
    /* flex-direction: column; */
    gap: 0;
    height: 380px;
  }

  .carousel-left {
    width: 100%;
    height: 380px;
  }

  .carousel-wrapper {
    height: 380px;
    border-radius: 10px;
    width: 100% ;
  }

  .carousel-inner {
    flex-direction: row;
  }

  .carousel-item {
    width: 100%;
    margin-right: 0;
    border-radius: 10px;
  }


  .prev { 
    top: 50% !important;
    bottom: auto !important;
    left: 8px !important;
    transform: translateY(-50%) !important;
  }

  .next { 
    top: 50% !important;
    bottom: auto !important;
    right: 8px !important;
    left: auto !important;
    transform: translateY(-50%) !important;
  }


  .carousel-description {
    display: block;
    bottom: 24px;
    left: 24px;
    width: 80%;
  }

  .desc-text {
    font-size: 22px;
  }

  .dots {
    position: absolute;
    left: 50%;
    right: auto;
    transform: translateX(-50%);
    bottom: 12px;
    top: auto;
    flex-direction: row;
    gap: 6px;
  }
}

/* 手机端专用样式 - 高度200px */
@media (max-width: 768px) {
  .blog-carousel {
    height: 200px;
  }

  .carousel-left {
    height: 200px;
  }

  .carousel-wrapper {
    height: 200px;
  }

  .carousel-description {
    bottom: 16px;
    left: 16px;
  }

  .desc-tag {
    font-size: 16px;
  }

  .desc-text {
    display: none;
  }

  .desc-tag-icon {
    display: none;
  }
}
</style>

<!-- 轮播图在博客页面中的间距调整（非 scoped，影响外部布局） -->
<style>
.blog-carousel + .vp-post-list {
  margin-top: 20px !important;
}
.blog-carousel {
  margin-bottom: 10px !important;
}
#VPContent .blog-carousel + .vp-post-list {
  margin-top: 20px !important;
}
#VPContent .blog-carousel {
  margin-top: 0 !important;
  padding-top: 0 !important;
  padding-bottom: 0 !important;
}
#VPContent .vp-blog-page .blog-carousel,
#VPContent .vp-blog-posts .blog-carousel {
  margin-top: 5px !important;
  margin-bottom: 10px !important;
}
#VPContent .navbar {
  margin-bottom: 0 !important;
}
</style>