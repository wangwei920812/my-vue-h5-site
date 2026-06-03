<script setup>
import { ElCard } from 'element-plus'
import { ref } from 'vue'

const blogs = [
  {
    id: 1,
    title: 'Vue 3 组合式 API 详解',
    desc: '深入了解 Vue 3 的组合式 API，掌握现代前端开发技巧',
    tags: ['Vue', 'JavaScript', '前端'],
    date: '2024-01-15',
    author: '张三'
  },
  {
    id: 2,
    title: 'Element Plus 快速入门',
    desc: '使用 Element Plus 构建优雅的企业级应用界面',
    tags: ['Element Plus', 'UI组件', 'Vue'],
    date: '2024-01-10',
    author: '李四'
  },
  {
    id: 3,
    title: 'Vite 性能优化指南',
    desc: '优化 Vite 构建速度，提升开发体验',
    tags: ['Vite', '性能优化', '构建工具'],
    date: '2024-01-05',
    author: '王五'
  },
  {
    id: 4,
    title: '响应式设计最佳实践',
    desc: '打造适配各种设备的响应式网站',
    tags: ['响应式', 'CSS', '移动端'],
    date: '2023-12-28',
    author: '张三'
  },
  {
    id: 5,
    title: '前端工程化实践',
    desc: '从开发到部署的完整流程优化',
    tags: ['工程化', 'CI/CD', 'DevOps'],
    date: '2023-12-20',
    author: '李四'
  },
  {
    id: 6,
    title: 'TypeScript 进阶教程',
    desc: '掌握 TypeScript 高级特性，提升代码质量',
    tags: ['TypeScript', '类型系统', '进阶'],
    date: '2023-12-15',
    author: '王五'
  }
]

const currentPage = ref(1)
const pageSize = ref(3)
</script>

<template>
  <div class="blog-page">
    <header class="page-header">
      <div class="container">
        <h1>博客</h1>
        <p>分享技术心得和行业动态</p>
      </div>
    </header>

    <section class="blog-content">
      <div class="container">
        <div class="blog-grid">
          <ElCard v-for="blog in blogs" :key="blog.id" class="blog-card">
            <h3 class="blog-title">{{ blog.title }}</h3>
            <p class="blog-desc">{{ blog.desc }}</p>
            <div class="blog-tags">
              <ElTag v-for="tag in blog.tags" :key="tag" type="info" size="small">
                {{ tag }}
              </ElTag>
            </div>
            <div class="blog-meta">
              <span>{{ blog.date }}</span>
              <span>作者: {{ blog.author }}</span>
            </div>
            <ElButton type="text" class="read-more">阅读更多 →</ElButton>
          </ElCard>
        </div>

        <div class="pagination-wrapper">
          <ElPagination v-model:current-page="currentPage" :page-size="pageSize" :total="blogs.length"
            layout="prev, pager, next" />
        </div>
      </div>
    </section>

    <footer class="footer">
      <div class="container">
        <div class="copyright">
          <p>© 2024 H5 Website. All rights reserved.</p>
        </div>
      </div>
    </footer>
  </div>
</template>

<style scoped>
.blog-page {
  min-height: 100vh;
  background: #f5f5f5;
}

.page-header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: #fff;
  padding: 60px 0;
  text-align: center;
}

.page-header h1 {
  font-size: 2.5rem;
  margin-bottom: 0.5rem;
}

.blog-content {
  padding: 50px 0;
}

.blog-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 20px;
  margin-bottom: 30px;
}

.blog-card {
  padding: 1.5rem;
  transition: transform 0.3s, box-shadow 0.3s;
}

.blog-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
}

.blog-title {
  color: #333;
  margin-bottom: 1rem;
  font-size: 1.3rem;
}

.blog-desc {
  color: #666;
  margin-bottom: 1rem;
  line-height: 1.6;
}

.blog-tags {
  margin-bottom: 1rem;
}

.blog-meta {
  display: flex;
  gap: 1rem;
  color: #999;
  font-size: 0.9rem;
  margin-bottom: 1rem;
}

.read-more {
  color: #409eff;
  padding: 0;
}

.read-more:hover {
  color: #66b1ff;
}

.pagination-wrapper {
  display: flex;
  justify-content: center;
  margin-top: 30px;
}

.footer {
  background: #333;
  color: #fff;
  padding: 30px 0;
  margin-top: 50px;
}

.copyright {
  text-align: center;
  color: #888;
}
</style>