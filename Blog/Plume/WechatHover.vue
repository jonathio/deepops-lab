<!--
  ============================================================================
  WechatHover.vue — 导航栏微信悬停二维码（自包含）
  ============================================================================

  【功能介绍】
  为导航栏中的微信社交图标添加鼠标悬停弹出层，展示微信公众号二维码和名称。

  【实现思路】
  在 onMounted 中通过 MutationObserver 监听 DOM，找到
  .vp-social-link[aria-label="wechat"] 元素后，动态创建一个绝对定位的弹出层
  容器插入其中。CSS 通过 :hover 伪类控制弹出层的显示/隐藏，无需 JS 事件。

  【使用步骤】
  1. 将此文件放入 docs/.vuepress/components/ 目录
  2. 修改下方配置项：qrCodeSrc（二维码图片路径）和 accountName（公众号名称）
  3. 确保 plume.config.ts 中 social 配置了 wechat 图标：
     social: [{ icon: 'wechat', link: '' }]
  4. 在 client.ts 中导入并添加到 rootComponents：
     import WechatHover from './components/WechatHover.vue'
     rootComponents: [..., WechatHover]
  ============================================================================
-->

<template><span /></template>

<script setup>
import { onMounted, onBeforeUnmount } from 'vue'

// ===== 配置项 =====
const qrCodeSrc = '/wechat-qrcode.jpg'
const accountName = '深度运维探索'
// =================

let mo = null

onMounted(() => {
  const ensureWechatHover = () => {
    const el = document.querySelector('.vp-social-link[aria-label="wechat"]')
    if (!el) return
    if (el.dataset.hoverInit === '1') return

    const container = document.createElement('div')
    container.className = 'wechat-hover-content'
    container.setAttribute('aria-hidden', 'true')
    container.innerHTML = `
      <div class="wechat-qr-wrap">
        <img src="${qrCodeSrc}" alt="微信二维码" class="wechat-qr-img" />
        <div class="wechat-qr-text">公众号名称: <strong>${accountName}</strong></div>
      </div>
    `
    el.appendChild(container)
    el.dataset.hoverInit = '1'
  }

  setTimeout(ensureWechatHover, 60)
  try {
    mo = new MutationObserver(ensureWechatHover)
    mo.observe(document.body, { childList: true, subtree: true })
  } catch (e) { /* ignore */ }
})

onBeforeUnmount(() => {
  if (mo) mo.disconnect()
})
</script>

<style>
/* ================================================================
   微信社交图标悬停显示二维码
   ================================================================ */
.vp-social-link[aria-label="wechat"] {
  position: relative;
}

.vp-social-link[aria-label="wechat"] .wechat-hover-content {
  display: none;
  position: absolute;
  left: 50%;
  transform: translateX(-50%);
  top: calc(100% + 8px);
  background: var(--vp-c-bg, #fff);
  color: var(--vp-c-text, #222);
  padding: 8px 10px;
  border-radius: 6px;
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.12);
  z-index: 9999;
  max-width: 360px;
  overflow: auto;
  font-family: Menlo, Monaco, "Courier New", monospace;
  font-size: 14px;
}

.vp-social-link[aria-label="wechat"]:hover .wechat-hover-content {
  display: block;
}

.wechat-qr-wrap {
  text-align: center;
}
.wechat-qr-img {
  max-width: 220px;
  height: auto;
  display: block;
  margin: 0 auto 6px;
}
.wechat-qr-text {
  font-size: 14px !important;
}

/* 深色模式适配 */
html[data-theme="dark"] .vp-social-link[aria-label="wechat"] .wechat-hover-content {
  background: #141414;
  color: #ddd;
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.6);
}
</style>
