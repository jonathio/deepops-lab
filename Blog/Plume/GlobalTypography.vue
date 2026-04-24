<!--
  ============================================================================
  GlobalTypography.vue — 全局排版样式增强（自包含）
  ============================================================================

  【功能介绍】
  为站点所有页面统一调整文字排版：
    1. 文章段落首行缩进两个中文字符宽度
    2. 有序/无序列表统一左侧缩进
    3. 版权信息区域、侧边栏大纲等特殊区域排除缩进

  【实现思路】
  通过一个无可见 UI 的 Vue 组件，在非 scoped 的 <style> 块中注入全局 CSS。
  利用 #VPContent .vp-doc 等选择器精准控制文档正文区域，同时通过排除规则
  避免影响版权区域、侧边栏大纲等不应缩进的位置。

  【使用步骤】
  1. 将此文件放入 docs/.vuepress/components/ 目录
  2. 在 client.ts 中导入并添加到 rootComponents：
     import GlobalTypography from './components/GlobalTypography.vue'
     rootComponents: [GlobalTypography, ...]
  ============================================================================
-->

<template><span /></template>

<style>
/* ================================================================
   段落首行缩进
   ================================================================ */
#VPContent .vp-doc p {
  text-indent: 2em !important;
  margin: 0.5em 0 !important;
}

/* 版权信息区域排除缩进 */
#VPContent .vp-doc .vp-doc-copyright p {
  text-indent: 0 !important;
}

/* RepoCard 组件排除缩进 */
#VPContent .vp-doc .vp-repo-card p {
  text-indent: 0 !important;
}

/* 目录页排除首行缩进（不依赖父级容器，移动端也生效） */
.vp-catalog p,
.vp-catalog li {
  text-indent: 0 !important;
}

/* ================================================================
   列表缩进（仅作用于正文区域，大纲/侧边栏天然不受影响）
   ================================================================ */
#VPContent .vp-doc ul:not(.vp-catalog-list):not(.vp-child-catalogs) {
  padding-left: 2em;
  margin: 0.5em 0;
}
#VPContent .vp-doc ol {
  padding-left: 2em;
  margin: 0.5em 0;
}
</style>
