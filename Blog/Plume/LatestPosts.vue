<!--
  ============================================================================
  LatestPosts.vue — 首页最新文章分类展示（自包含）
  ============================================================================

  【功能介绍】
  在首页以卡片网格形式展示各分类下的最新文章（每个分类最多3篇）。
  每张卡片包含分类名称（可点击跳转到分类页）和文章列表（标题 + 相对时间）。

  【实现思路】
  通过 useRoutes() 获取所有页面路由，读取 route.meta 中的 createTime 进行排序。
  异步加载各页面的 frontmatter 来排除目录页（isCatalogPage）。
  按预定义的 categoryConfig 数组将文章归类，每个分类取最新的3篇。
  时间格式化支持"今天/昨天/N天前"和"月-日"两种显示。

  【使用步骤】
  1. 在 config.ts 中添加 extendsPage 配置（如已有则确认包含以下字段）：

     export default defineUserConfig({
       extendsPage: (page) => {
         page.routeMeta = {
           title: page.title,
           createTime: page.frontmatter.createTime,
         }
       },
     })

  2. 将此文件放入 docs/.vuepress/components/ 目录

  3. 修改下方 categoryConfig 数组，配置要展示的分类名称和对应路径：
     const categoryConfig = [
       { name: '路由交换', path: '/network/routing-switching/' },
       { name: 'Kubernetes', path: '/compute/kubernetes/' },
       ...
     ]

  4. 在 client.ts 中注册为全局组件：
     import LatestPosts from './components/LatestPosts.vue'
     enhance({ app }) {
       app.component('LatestPosts', LatestPosts)
     }

  5. 在 docs/index.md 中使用 <LatestPosts /> 标签
  ============================================================================
-->

<template>
  <div class="latest-posts">
    <div class="section-header">
      <h2>最新文章</h2>
    </div>

    <div class="articles-grid">
      <div
        v-for="category in categoriesWithPosts"
        :key="category.name"
        class="category-card"
      >
        <a :href="category.path" class="category-title-link">
          <h3 class="category-title">{{ category.name }}</h3>
        </a>
        <ul class="article-list">
          <li v-for="post in category.posts" :key="post.path" class="article-item">
            <a :href="post.path" class="article-link">{{ post.title }}</a>
            <span class="article-date">{{ formatDate(post.createTime) }}</span>
          </li>
        </ul>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed, ref, onMounted } from 'vue'
import { useRoutes } from 'vuepress/client'

const routes = useRoutes()
const pageFrontmatters = ref({})

const categoryConfig = [
  { name: '路由交换', path: '/network/routing-switching/' },
  { name: 'Kubernetes', path: '/compute/kubernetes/' },
  { name: 'OpenStack', path: '/compute/openstack/' },
  { name: 'Ceph', path: '/storage/ceph/' },
  { name: 'Prometheus', path: '/observability/prometheus/' },
  { name: 'Ansible', path: '/automation/ansible/' }
]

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

const allPosts = computed(() => {
  const allPages = []
  
  Object.entries(routes.value).forEach(([path, route]) => {
    if (path.includes('/blog/') || 
        path.includes('/404') || 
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
      
      allPages.push({
        path,
        title: route.meta.title || path,
        createTime: route.meta.createTime
      })
    }
  })
  
  return allPages.sort((a, b) => {
    const timeA = new Date(a.createTime).getTime()
    const timeB = new Date(b.createTime).getTime()
    return timeB - timeA
  })
})

const categoriesWithPosts = computed(() => {
  return categoryConfig.map(config => {
    const posts = allPosts.value
      .filter(post => post.path.startsWith(config.path))
      .slice(0, 3)
    
    return {
      name: config.name,
      path: config.path,
      posts
    }
  })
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
.latest-posts {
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

.articles-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

.category-card {
  background: var(--vp-c-bg-soft);
  border-radius: 12px;
  padding: 16px;
  /* border: 1px solid var(--vp-c-divider); */
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.category-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.1);
}

.category-title-link {
  text-decoration: none;
  display: block;
}

.category-title {
  font-size: 18px;
  font-weight: 600;
  color: var(--vp-c-text-1);
  padding-bottom: 10px;
  margin: 0 0 12px 0;
  border-bottom: 2px solid var(--vp-c-divider);
  display: flex;
  align-items: center;
  transition: color 0.2s ease;
}

.category-title::before {
  content: "";
  display: inline-block;
  width: 4px;
  height: 16px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 2px;
  margin-right: 10px;
}

.category-title-link:hover .category-title {
  color: #667eea;
}

.article-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.article-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px;
  border-bottom: 1px solid var(--vp-c-divider);
  transition: background-color 0.2s ease;
}

.article-item:last-child {
  border-bottom: none;
}

.article-item:hover {
  background: var(--vp-c-bg-soft);
  border-radius: 6px;
}

.article-link {
  color: var(--vp-c-text-1);
  text-decoration: none;
  font-size: 14px;
  font-weight: 500;
  flex-grow: 1;
  transition: color 0.2s ease;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  margin-right: 12px;
}

.article-link:hover {
  color: #667eea;
}

.article-date {
  color: var(--vp-c-text-3);
  font-size: 12px;
  white-space: nowrap;
  background: var(--vp-c-bg-soft);
  padding: 3px 8px;
  border-radius: 10px;
  font-weight: 400;
  flex-shrink: 0;
}

@media (max-width: 768px) {
  .articles-grid {
    grid-template-columns: 1fr;
  }

  .section-header h2 {
    font-size: 20px;
  }

  .category-card {
    padding: 12px;
  }

  .article-item {
    flex-direction: column;
    align-items: flex-start;
  }

  .article-date {
    margin-top: 5px;
    align-self: flex-start;
  }
}

@media (min-width: 769px) and (max-width: 1024px) {
  .articles-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}
</style>

<style>
.vp-home-box:has(.latest-posts) {
  padding-top: 0 !important;
}
</style>
