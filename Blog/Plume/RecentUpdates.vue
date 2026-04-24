<!--
  ============================================================================
  RecentUpdates.vue — 首页最近更新（自包含）
  ============================================================================

  【功能介绍】
  在首页展示最近一年内更新/创建的文章列表（最多5篇），以横条形式展示
  文章标题和相对时间（今天、昨天、N天前、月-日）。

  【实现思路】
  通过 useRoutes() 获取所有路由，读取 route.meta 中的 createTime/updateTime
  进行排序筛选。异步加载各页面的 frontmatter 来排除目录页（isCatalogPage）。
  标题过长时自动截断并显示省略号。

  【使用步骤】
  1. 在 config.ts 中添加 extendsPage 配置（如已有则确认包含以下字段）：

     export default defineUserConfig({
       extendsPage: (page) => {
         page.routeMeta = {
           title: page.title,
           createTime: page.frontmatter.createTime,
           updateTime: page.frontmatter.updateTime,
         }
       },
     })

  2. 将此文件放入 docs/.vuepress/components/ 目录

  3. 在 client.ts 中注册为全局组件：
     import RecentUpdates from './components/RecentUpdates.vue'
     enhance({ app }) {
       app.component('RecentUpdates', RecentUpdates)
     }

  4. 在 docs/index.md 中使用 <RecentUpdates /> 标签
  ============================================================================
-->

<template>
  <div class="recent-updates">
    <div class="section-header">
      <h2>最近更新</h2>
    </div>

    <div class="updates-bar">
      <a
        v-for="(post, index) in recentPosts"
        :key="post.path"
        :href="post.path"
        class="update-item"
      >
        <span class="update-title" :title="post.title">{{ post.title }}</span>
        <span class="update-date">{{ formatDate(post.createTime) }}</span>
        <span v-if="index < recentPosts.length - 1" class="update-divider">|</span>
      </a>
    </div>
  </div>
</template>

<script setup>
import { computed, ref, onMounted } from 'vue'
import { useRoutes } from 'vuepress/client'

const routes = useRoutes()
const pageFrontmatters = ref({})

onMounted(async () => {
  const promises = Object.entries(routes.value).map(async ([path, route]) => {
    if (route.loader) {
      try {
        const pageChunk = await route.loader()
        if (pageChunk && pageChunk.data && pageChunk.data.frontmatter) {
          return [path, pageChunk.data.frontmatter]
        }
      } catch (e) {
        // ignore errors
      }
    }
    return [path, null]
  })
  
  const results = await Promise.all(promises)
  results.forEach(([path, frontmatter]) => {
    if (frontmatter) {
      pageFrontmatters.value[path] = frontmatter
    }
  })
})

const recentPosts = computed(() => {
  const allPages = []
  const oneYearAgo = new Date()
  oneYearAgo.setFullYear(oneYearAgo.getFullYear() - 1)
  const oneYearAgoTime = oneYearAgo.getTime()
  
  Object.entries(routes.value).forEach(([path, route]) => {
    if (path.includes('/404') || 
        path === '/' ||
        path === '/blog/' ||
        path === '/blog/tags/' ||
        path === '/blog/archives/' ||
        path === '/blog/categories/') {
      return
    }
    
    if (route.meta && route.meta.createTime) {
      const frontmatter = pageFrontmatters.value[path]
      if (frontmatter && frontmatter.isCatalogPage) {
        return
      }
      
      const createTime = route.meta.createTime
      const updateTime = route.meta.updateTime
      
      let finalTime = createTime
      if (updateTime) {
        const createTimestamp = new Date(createTime).getTime()
        const updateTimestamp = new Date(updateTime).getTime()
        if (updateTimestamp > createTimestamp) {
          finalTime = updateTime
        }
      }
      
      const postTime = new Date(finalTime).getTime()
      if (postTime < oneYearAgoTime) {
        return
      }
      
      allPages.push({
        path,
        title: route.meta.title || path,
        createTime: finalTime
      })
    }
  })
  
  return allPages
    .sort((a, b) => {
      const timeA = new Date(a.createTime).getTime()
      const timeB = new Date(b.createTime).getTime()
      return timeB - timeA
    })
    .slice(0, 5)
})

function formatDate(dateStr) {
  if (!dateStr) return ''
  try {
    const date = new Date(dateStr)
    const now = new Date()
    const diffTime = Math.abs(now - date)
    const diffDays = Math.floor(diffTime / (1000 * 60 * 60 * 24))
    
    if (diffDays <= 7) {
      if (diffDays === 0) {
        return '今天'
      } else if (diffDays === 1) {
        return '昨天'
      } else {
        return `${diffDays}天前`
      }
    } else {
      const month = String(date.getMonth() + 1).padStart(2, '0')
      const day = String(date.getDate()).padStart(2, '0')
      return `${month}-${day}`
    }
  } catch {
    return dateStr
  }
}
</script>

<style scoped>
.recent-updates {
  width: 100%;
}

.section-header {
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 25px;
}

.section-header h2 {
  font-size: 22px;
  color: var(--vp-c-text-1);
  font-weight: 600;
  margin: 0;
}

.updates-bar {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 12px 16px;
  background: var(--vp-c-bg-soft);
  border-radius: 8px;
  border: 1px solid var(--vp-c-divider);
  gap: 0;
  overflow: hidden;
  flex-wrap: nowrap;
}

.update-item {
  display: flex;
  align-items: center;
  text-decoration: none;
  padding: 4px 8px;
  border-radius: 4px;
  transition: background-color 0.2s ease;
  min-width: 0;
  flex-shrink: 1;
  max-width: 240px;
}

.update-item:hover {
  background: var(--vp-c-bg);
}

.update-title {
  font-size: 14px;
  font-weight: 500;
  color: var(--vp-c-text-1);
  margin-right: 8px;
  transition: color 0.2s ease;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  max-width: 180px;
  min-width: 0;
  flex-shrink: 1;
}

.update-item:hover .update-title {
  color: #667eea;
}

.update-date {
  font-size: 12px;
  color: var(--vp-c-text-3);
  background: var(--vp-c-bg);
  padding: 2px 6px;
  border-radius: 4px;
  white-space: nowrap;
}

.update-divider {
  color: var(--vp-c-divider);
  margin: 0 4px;
  font-size: 12px;
}

@media (max-width: 768px) {
  .updates-bar {
    flex-direction: column;
    align-items: flex-start;
    padding: 12px;
  }

  .update-item {
    width: 100%;
    padding: 6px 0;
  }

  .update-divider {
    display: none;
  }

  .update-title {
    max-width: 100%;
  }
}
</style>

<style>
.vp-home-box:has(.recent-updates) {
  padding-top: 0 !important;
}
</style>
