<!--
  ============================================================================
  BlogEnhance.vue — 博客页面增强（自包含）
  ============================================================================

  【功能介绍】
  针对博客文章列表页面的两项增强：
    1. 双列布局：将默认的单列文章列表改为双列网格布局，移动端自动回退为单列
    2. 封面可点击：为文章封面图添加点击跳转功能，点击封面即可进入文章

  【实现思路】
  - 双列布局：通过全局 CSS 将 .vp-post-list 改为 CSS Grid 双列，
    并覆盖 Plume 主题的容器宽度限制，使列表占满可用空间
  - 封面点击：在 onMounted 中通过 MutationObserver 监听 DOM 变化，
    自动为每个 .vp-post-item 的封面绑定点击事件，跳转到对应文章链接

  【使用步骤】
  1. 将此文件放入 docs/.vuepress/components/ 目录
  2. 在 client.ts 中导入并添加到 rootComponents：
     import BlogEnhance from './components/BlogEnhance.vue'
     rootComponents: [..., BlogEnhance]
  ============================================================================
-->

<template><span /></template>

<script setup>
import { onMounted, onBeforeUnmount } from 'vue'

let mo = null

onMounted(() => {
  // 文章封面可点击：点击封面跳转到文章
  const attachCoverLinks = () => {
    const items = document.querySelectorAll('.vp-post-item')
    items.forEach((it) => {
      const el = it instanceof HTMLElement ? it : null
      if (!el) return
      if (el.dataset.coverLinked === '1') return
      const anchor = el.querySelector('a[href]')
      const cover = el.querySelector('.post-cover')
      if (anchor && cover instanceof HTMLElement) {
        const href = anchor.getAttribute('href')
        if (href) {
          cover.style.cursor = 'pointer'
          cover.addEventListener('click', (e) => {
            if (e.ctrlKey || e.metaKey || e.shiftKey || e.button === 1) return
            window.location.href = href
          })
          el.dataset.coverLinked = '1'
        }
      }
    })
  }

  setTimeout(attachCoverLinks, 50)
  try {
    mo = new MutationObserver(attachCoverLinks)
    mo.observe(document.body, { childList: true, subtree: true })
  } catch (e) { /* ignore */ }
})

onBeforeUnmount(() => {
  if (mo) mo.disconnect()
})
</script>

<style>
/* ================================================================
   博客页面文章由单列改成双列
   ================================================================ */
.vp-post-list {
  display: grid !important;
  grid-template-columns: repeat(2, 1fr) !important;
  gap: 20px !important;
  align-items: stretch !important;
  margin-top: 0px !important;
  max-width: 100% !important;
  width: 100% !important;
  padding: 0 !important;
  box-sizing: border-box !important;
  margin-left: auto !important;
  margin-right: auto !important;
  margin: auto;
}

.posts-container.no-profile {
  display: block;
  max-width: 1280px;
}
.posts-container {
  max-width: 100%;
}

.vp-profile {
  padding: 24px 20px;
  margin-bottom: 24px;
  margin-top: 0px !important;
  max-width: 1280px;
  width: 100% !important;
  background-color: var(--vp-c-bg);
  border-radius: 8px;
  box-shadow: var(--vp-shadow-1);
  transition: var(--vp-t-color);
  transition-property: background-color, color, box-shadow;
}

.vp-post-list > .vp-post-item {
  display: block !important;
  box-sizing: border-box !important;
  width: 100% !important;
}

.vp-post-item .post,
.vp-post-item .post-inner {
  display: flex !important;
  flex-direction: column !important;
}

.vp-post-item .post-cover {
  height: auto !important;
  padding-bottom: 56% !important;
  overflow: hidden !important;
}
.vp-post-item .post-cover img {
  width: 100% !important;
  height: auto !important;
  object-fit: cover !important;
  display: block !important;
}

@media (max-width: 768px) {
  .vp-post-list {
    grid-template-columns: 1fr !important;
    justify-items: center !important;
    padding-left: 0 !important;
    padding-right: 0 !important;
    margin-top: 10px !important;
    padding: 0 !important;
    max-width: 100% !important;
  }
}

/* 内容区域间距调整 */
#VPContent .content {
  margin-top: 0 !important;
}
#VPContent .vp-blog-page .content,
#VPContent .vp-blog-posts .content {
  margin-top: 0 !important;
}

.vp-post,
#VPContent .vp-post {
  margin-top: 0 !important;
  margin-bottom: 0 !important;
}

.vp-post-list .vp-post,
#VPContent .vp-post-list .vp-post {
  margin-top: 0 !important;
}

/* 博客列表容器宽度覆盖 */
#VPContent .vp-blog-page .vp-doc,
#VPContent .vp-blog-posts .vp-doc,
#VPContent .page[data-page="/blog/"] .vp-doc,
#VPContent .page[data-page^="/blog"] .vp-doc,
#VPContent .page[data-path="/blog/"] .vp-doc,
#VPContent .page[data-path^="/blog"] .vp-doc {
  max-width: 100% !important;
  margin: 0 auto !important;
  padding: 0 !important;
  box-sizing: border-box !important;
}

#VPContent .vp-blog-page .vp-post-list,
#VPContent .vp-blog-posts .vp-post-list,
#VPContent .page[data-page="/blog/"] .vp-post-list,
#VPContent .page[data-page^="/blog"] .vp-post-list,
#VPContent .page[data-path="/blog/"] .vp-post-list,
#VPContent .page[data-path^="/blog"] .vp-post-list {
  max-width: 100% !important;
  width: 100% !important;
  padding: 0 !important;
  margin: 0 auto !important;
  box-sizing: border-box !important;
}

#VPContent .vp-doc .container,
#VPContent .vp-blog-page .container,
#VPContent .vp-blog-posts .container {
  max-width: 100% !important;
  width: 100% !important;
  padding: 0 !important;
  margin: 0 !important;
  box-sizing: border-box !important;
}

#VPContent .vp-blog-page .vp-post-list,
#VPContent .vp-blog-posts .vp-post-list {
  width: 100% !important;
  max-width: 100% !important;
  margin-left: 0 !important;
  margin-right: 0 !important;
  padding-left: 0 !important;
  padding-right: 0 !important;
}

#VPContent .vp-blog-page .vp-doc .vp-post-list,
#VPContent .vp-blog-posts .vp-doc .vp-post-list,
#VPContent .page[data-page="/blog/"] .vp-doc .vp-post-list,
#VPContent .page[data-page^="/blog"] .vp-doc .vp-post-list,
#VPContent .page[data-path="/blog/"] .vp-doc .vp-post-list,
#VPContent .page[data-path^="/blog"] .vp-doc .vp-post-list {
  width: 100% !important;
  max-width: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  box-sizing: border-box !important;
}

#VPContent [data-page="/blog/"] .vp-post-list,
#VPContent [data-page^="/blog"] .vp-post-list,
#VPContent [data-path="/blog/"] .vp-post-list,
#VPContent [data-path^="/blog"] .vp-post-list {
  width: 100% !important;
  max-width: 100% !important;
  box-sizing: border-box !important;
}

@media (min-width: 960px) {
  .vp-posts {
    min-height: calc(100vh - var(--vp-nav-height) - var(--vp-footer-height, 0px));
    padding: 10px 24px !important;
  }
}

@media (min-width: 1440px) {
  .posts-container {
    max-width: 1280px !important;
  }
}
</style>
