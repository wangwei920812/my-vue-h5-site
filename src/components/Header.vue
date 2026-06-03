<script setup>
import { ElButton } from 'element-plus'
</script>

<template>
  <header class="header">
    <div class="container">
      <div class="logo">
        <span>H5 Website</span>
      </div>
      <nav class="nav">
        <router-link to="/" class="nav-link" :class="{ active: $route.path === '/' }">首页</router-link>
        <router-link to="/about" class="nav-link" :class="{ active: $route.path === '/about' }">关于我们</router-link>
        <router-link to="/blog" class="nav-link" :class="{ active: $route.path === '/blog' }">博客</router-link>
        <router-link to="/contact" class="nav-link" :class="{ active: $route.path === '/contact' }">联系我们</router-link>
      </nav>
      <ElButton type="primary" class="header-btn">立即开始</ElButton>
    </div>
  </header>
</template>

<style scoped>
.header {
  background: #fff;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.1);
  position: sticky;
  top: 0;
  z-index: 100;
}

.header .container {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1rem 20px;
}

.logo {
  font-size: 1.5rem;
  font-weight: bold;
  color: #409eff;
}

.nav {
  display: flex;
  gap: 2rem;
}

.nav-link {
  color: #666;
  transition: color 0.3s;
}

.nav-link:hover,
.nav-link.active {
  color: #409eff;
}

.header-btn {
  padding: 8px 20px;
}

@media (max-width: 768px) {
  .nav {
    display: none;
  }
  
  .header-btn {
    display: none;
  }
}
</style>