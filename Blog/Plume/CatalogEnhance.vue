<!--
  ============================================================================
  CatalogEnhance.vue — 目录页面增强（自包含）
  ============================================================================

  【功能介绍】
  增强 @vuepress/plugin-catalog 自动生成的目录页面：
    1. 时间显示：每个目录条目右侧展示创建/更新时间，标题和时间之间用虚线连接
    2. 折叠功能：文件夹类目录可点击折叠/展开，带旋转箭头图标
    3. 侧边栏自动折叠：进入目录页时自动折叠侧边栏，给目录更多展示空间
    4. 纯文本目录样式：去除默认装饰，呈现简洁的纯文本目录风格

  【实现思路】
  - 时间显示：通过 defineCatalogInfoGetter 自定义渲染函数，用 h() 渲染
    标题文本 + 虚线 + 时间的 flex 布局
  - 折叠功能：在 onMounted 中通过 MutationObserver 为 .has-children 元素
    动态插入折叠图标和点击事件，通过 CSS 的相邻兄弟选择器控制子目录显隐
  - 侧边栏折叠：watch 路由变化，检测到 .vp-catalog 时自动调用
    toggleSidebarCollapse(true)

  【使用步骤】
  1. 安装依赖：
     pnpm add @vuepress/plugin-catalog

  2. 在 config.ts 中添加 catalogPlugin 插件和 extendsPage 配置：

     import { catalogPlugin } from '@vuepress/plugin-catalog'

     export default defineUserConfig({
       // 将页面元数据注入路由（供本组件读取时间信息）
       extendsPage: (page) => {
         page.routeMeta = {
           title: page.title,
           order: page.frontmatter.order,
           createTime: page.frontmatter.createTime,
           updateTime: page.frontmatter.updateTime,
         }
       },

       plugins: [
         catalogPlugin({
           frontmatter: (path) => ({
             pageLayout: 'page',
             copyright: false,
             isCatalogPage: true,
           }),
           exclude: [/^\/Blog\//], // 按需排除不需要目录的路径
         }),
       ],
     })

  3. 将此文件放入 docs/.vuepress/components/ 目录

  4. 在 client.ts 中导入并添加到 rootComponents：
     import CatalogEnhance from './components/CatalogEnhance.vue'
     rootComponents: [..., CatalogEnhance]
  ============================================================================
-->

<!-- 模块级代码：注册目录信息获取器（在模块导入时执行一次） -->
<script lang="ts">
import { defineCatalogInfoGetter } from '@vuepress/plugin-catalog/client'
import { h } from 'vue'

/**
 * 手动维护：目录名映射（优先级高于自动检测）
 * key 为文件系统中目录的原始名称，value 为期望显示的名称
 * 适用于需要中文化或特殊命名的目录
 */
const titleMap: Record<string, string> = {
  // 例：'Routing-switching': '路由交换',
  'Routing-switching': '路由交换',
  'Security': '网络安全',
  'Firewall': '防火墙'
}

/**
 * 在构建时扫描所有 .md 文件路径，提取真实目录名（保留原始大小写）
 * 构建 lowercase → 原始名称 的映射，用于还原 VuePress 小写化的路径片段
 * 例：h3c → H3C，cas → CAS
 */
const dirNameMap: Record<string, string> = {}
Object.keys((import.meta as any).glob(['../../**/*.md', '!../../.vuepress/**'])).forEach((filePath: string) => {
  filePath.split('/').slice(2, -1).forEach(seg => {
    dirNameMap[seg.toLowerCase()] = seg
  })
})

defineCatalogInfoGetter((meta) => {
  const rawTitle = meta.title as string | undefined
  // 1. 通过 dirNameMap 将 URL 小写片段还原为文件系统原始大小写（如 h3c → H3C）
  const autoTitle = (rawTitle && dirNameMap[rawTitle.toLowerCase()]) || rawTitle || ''
  // 2. 手动 titleMap 优先（如 Routing-switching → 路由交换）
  const title = titleMap[autoTitle] || autoTitle
  const createTime = meta.createTime as string | undefined
  const updateTime = meta.updateTime as string | undefined

  let finalTime = createTime
  if (updateTime && createTime) {
    const createTimestamp = new Date(createTime).getTime()
    const updateTimestamp = new Date(updateTime).getTime()
    if (updateTimestamp > createTimestamp) {
      finalTime = updateTime
    }
  }

  const formattedTime = finalTime ? finalTime.split(/\s|T/)[0].replace(/\//g, '-') : ''

  return {
    title,
    order: meta.order as number | undefined,
    content: () => h('span', { class: 'vp-catalog-title-wrapper' }, [
      h('span', { class: 'vp-catalog-title-text' }, title),
      h('span', { class: 'vp-catalog-dotted-line' }),
      formattedTime ? h('span', { class: 'vp-catalog-create-time' }, formattedTime) : null,
    ]),
  }
})
</script>

<script setup lang="ts">
import { onMounted, onBeforeUnmount, watch, nextTick } from 'vue'
import { useRoute } from 'vuepress/client'
import { useSidebarControl } from 'vuepress-theme-plume/client'

let mo: MutationObserver | null = null

onMounted(() => {
  // 为目录文件夹添加折叠图标和折叠/展开功能
  const initCatalogCollapse = () => {
    const folders = document.querySelectorAll('.vp-catalog-child-title.has-children, .vp-catalog-sub-title.has-children')
    folders.forEach((folder) => {
      const el = folder instanceof HTMLElement ? folder : null
      if (!el) return
      if (el.dataset.collapseInit === '1') return

      const wrapper = el.querySelector('.vp-catalog-title-wrapper')
      if (wrapper && wrapper.firstChild) {
        const icon = document.createElement('span')
        icon.className = 'vp-catalog-collapse-icon vpi-chevron-down'
        wrapper.insertBefore(icon, wrapper.firstChild)
      }

      el.style.cursor = 'pointer'
      el.addEventListener('click', (e) => {
        e.preventDefault()
        e.stopPropagation()
        const isCollapsed = el.classList.contains('collapsed')
        if (isCollapsed) {
          el.classList.remove('collapsed')
          el.classList.add('expanded')
        } else {
          el.classList.remove('expanded')
          el.classList.add('collapsed')
        }
      })

      el.classList.add('expanded')
      el.dataset.collapseInit = '1'
    })
  }

  setTimeout(initCatalogCollapse, 70)
  try {
    mo = new MutationObserver(initCatalogCollapse)
    mo.observe(document.body, { childList: true, subtree: true })
  } catch (e) { /* ignore */ }
})

onBeforeUnmount(() => {
  if (mo) mo.disconnect()
})

// 目录页自动折叠侧边栏（无闪烁）
const route = useRoute()
const { toggleSidebarCollapse } = useSidebarControl()

watch(() => route.path, () => {
  if (typeof document === 'undefined') return
  // 立即禁用侧边栏过渡动画，防止"先展开再折叠"的闪烁
  document.documentElement.classList.add('catalog-transition-lock')

  nextTick(() => {
    if (document.querySelector('.vp-catalog')) {
      toggleSidebarCollapse(true)
    }
    // 等布局稳定后恢复过渡动画
    requestAnimationFrame(() => {
      requestAnimationFrame(() => {
        document.documentElement.classList.remove('catalog-transition-lock')
      })
    })
  })
}, { immediate: true })
</script>

<template><span /></template>

<style>
/* ================================================================
   目录页面自定义样式
   ================================================================ */

:root {
  --catalog-c-accent: var(--vp-c-accent);
  --catalog-c-accent-text: var(--vp-c-accent-text);
  --catalog-c-control: var(--vp-c-bg-alt);
  --catalog-c-control-hover: var(--vp-c-bg-alt);
  --catalog-c-divider: var(--vp-c-divider);
  --catalog-header-offset: var(--header-offset, 3.6rem);
}

/* 隐藏所有锚点链接 */
.vp-catalog-header-anchor {
  display: none !important;
}

/* 目录容器 - 简洁无装饰，限制宽度并居中 */
.vp-catalog {
  padding: 0.5rem 0;
  margin: 0 auto;
  font-family: inherit;
  text-align: left;
  max-width: 60%;
  width: 100%;
}

/* 主标题 */
.vp-catalog-main-title {
  font-size: 2rem !important;
  font-weight: 700 !important;
  color: var(--vp-c-text-1) !important;
  margin: 30px 30px 1rem 0 !important;
  padding: 0 !important;
  border: none !important;
  text-align: center !important;
  letter-spacing: 0.05em !important;
}

/* 目录列表 */
.vp-catalog-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.vp-catalog-item {
  margin: 0;
  padding: 0;
  list-style: none;
}

/* 子目录标题（文件夹） */
.vp-catalog-child-title {
  font-size: 1rem !important;
  font-weight: 600 !important;
  color: var(--vp-c-text-1) !important;
  margin: 0.05rem 0 !important;
  padding: 0 !important;
  border: none !important;
  list-style: none;
  position: relative;
  line-height: 1.6;
  height: auto;
  overflow: visible;
  min-height: 1.6em;
  display: block;
  box-sizing: border-box;
  font-family: inherit;
  text-align: left;
  background: none;
  outline: none;
}

h3.vp-catalog-child-title {
  font-size: 1rem !important;
  margin: 0.05rem 0 !important;
  padding: 0.05rem 0 !important;
  line-height: 1.6;
  height: auto;
  min-height: 1.6em;
  display: block;
  box-sizing: border-box;
}

.vp-catalog-child-title.has-children {
  font-size: 1rem !important;
  margin: 0.05rem 0;
  position: relative;
  z-index: 2;
}

.vp-catalog-child-title.has-children.collapsed {
  font-size: 1rem !important;
  margin: 0.05rem 0;
  position: relative;
  z-index: 2;
}

/* 标题链接 - 纯文本样式 */
.vp-catalog-title {
  color: var(--vp-c-text-1) !important;
  text-decoration: none !important;
  font-weight: inherit;
  font-size: inherit;
  transition: none !important;
  background: none !important;
  display: block;
}

.vp-catalog-title:hover {
  color: var(--vp-c-text-1) !important;
  text-decoration: none !important;
  background: none !important;
}

/* 子目录列表 - 缩进 */
.vp-child-catalogs {
  list-style: none;
  padding: 0;
  margin: 0;
  margin-left: 1.5em;
  width: 100%;
  box-sizing: border-box;
}

.vp-child-catalog {
  margin: 0;
  padding: 0;
  list-style: none;
}

/* 二级目录标题 */
.vp-catalog-sub-title {
  font-size: 1rem !important;
  font-weight: 500 !important;
  color: var(--vp-c-text-1) !important;
  margin: 0.05rem 0 !important;
  padding: 0.05rem 0 !important;
  list-style: none;
  display: block;
  cursor: pointer;
}

/* 三级目录容器 */
.vp-sub-catalogs-wrapper {
  margin: 0.05rem 0 0.05rem 1.5em;
  padding: 0;
}

/* 三级目录链接 */
.vp-sub-catalog-link {
  color: var(--vp-c-text-1) !important;
  text-decoration: none !important;
  font-size: 1rem !important;
  font-weight: 400;
  display: block !important;
  padding: 0.05rem 0;
  margin: 0;
  transition: none !important;
  background: none !important;
  width: 100%;
}

.vp-sub-catalog-link:hover {
  color: var(--vp-c-text-1) !important;
  text-decoration: none !important;
  background: none !important;
}

/* 隐藏列表标记 */
.vp-catalog-list,
.vp-catalog-item,
.vp-child-catalogs,
.vp-child-catalog {
  list-style: none !important;
}

.vp-catalog-list::marker,
.vp-catalog-item::marker,
.vp-child-catalogs::marker,
.vp-child-catalog::marker {
  display: none !important;
}

.vp-catalog-item::before,
.vp-child-catalog::before {
  display: none !important;
}

.vp-catalog-child-title::after,
.vp-catalog-sub-title::after {
  display: none !important;
}

/* 响应式 */
.vp-content:not(.has-sidebar) .vp-catalog {
  max-width: 45%;
}

@media (max-width: 1200px) {
  .vp-content:not(.has-sidebar) .vp-catalog {
    max-width: 90%;
  }
}

@media (max-width: 768px) {
  .vp-catalog {
    max-width: 90%;
    padding: 1rem 0;
  }
  .vp-catalog-main-title {
    font-size: 1.8rem;
    margin: 0 0 1.5rem 0;
  }
  .vp-catalog-child-title {
    font-size: 1rem;
    margin: 0.5rem 0 !important;
    padding: 0.3rem 0 !important;
  }
  .vp-catalog-sub-title {
    font-size: 1rem;
    margin: 0.4rem 0;
    padding: 0.3rem 0;
  }
  .vp-sub-catalogs-wrapper {
    margin-left: 1em;
  }
  .vp-sub-catalog-link {
    font-size: 1rem;
    padding: 0.3rem 0;
  }
}

/* 深色模式适配 */
@media (prefers-color-scheme: dark) {
  .vp-catalog-main-title,
  .vp-catalog-child-title,
  .vp-catalog-title,
  .vp-catalog-sub-title,
  .vp-sub-catalog-link {
    color: var(--vp-c-text-1) !important;
  }
}

/* 禁用包含子目录的父目录点击 */
.vp-catalog-sub-title.has-children .vp-catalog-title,
.vp-catalog-child-title.has-children .vp-catalog-title {
  pointer-events: none;
  cursor: default;
}

.vp-catalog-sub-title.has-children .vp-catalog-title:hover,
.vp-catalog-child-title.has-children .vp-catalog-title:hover {
  color: var(--vp-c-text-1) !important;
}

/* 目录标题和时间容器 */
.vp-catalog-title-wrapper {
  display: flex !important;
  align-items: center;
  width: 100%;
  box-sizing: border-box;
}

.vp-catalog-title-text {
  flex-shrink: 0;
  align-self: baseline;
  font-size: 1.1rem;
  line-height: 1.6;
}

/* 虚线 */
.vp-catalog-dotted-line {
  flex: 1;
  min-width: 1em;
  border-bottom: 1px dotted var(--vp-c-divider);
  margin: 0 0.5em;
  align-self: center;
}

/* 目录时间 */
.vp-catalog-create-time {
  flex-shrink: 0;
  margin-left: auto;
  font-size: 0.85em;
  color: var(--vp-c-text-3) !important;
  font-weight: 400;
  align-self: baseline;
}

/* 有子目录的文件夹不显示时间和虚线 */
.vp-catalog-child-title.has-children .vp-catalog-create-time,
.vp-catalog-sub-title.has-children .vp-catalog-create-time {
  display: none;
}

.vp-catalog-child-title.has-children .vp-catalog-dotted-line,
.vp-catalog-sub-title.has-children .vp-catalog-dotted-line {
  display: none;
}

/* 折叠图标 */
.vp-catalog-collapse-icon {
  display: inline-block;
  margin-right: 0.3em;
  transition: transform 0.2s ease;
  font-size: 0.8em;
  color: var(--vp-c-text-2);
  vertical-align: middle;
}

/* 展开状态 */
.vp-catalog-child-title.expanded .vp-catalog-collapse-icon,
.vp-catalog-sub-title.expanded .vp-catalog-collapse-icon {
  transform: rotate(90deg);
}

/* 折叠状态 */
.vp-catalog-child-title.collapsed .vp-catalog-collapse-icon,
.vp-catalog-sub-title.collapsed .vp-catalog-collapse-icon {
  transform: rotate(0deg);
}

/* 折叠时隐藏子目录 */
.vp-catalog-child-title.collapsed + .vp-child-catalogs,
.vp-catalog-sub-title.collapsed + .vp-sub-catalogs-wrapper {
  display: none;
}

/* 目录页切换时禁用侧边栏过渡动画，防止折叠闪烁 */
html.catalog-transition-lock .vp-sidebar,
html.catalog-transition-lock .vp-content,
html.catalog-transition-lock .content {
  transition: none !important;
}
</style>
