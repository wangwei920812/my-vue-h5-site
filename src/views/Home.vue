<script setup>
import { ElButton, ElCard, ElCarousel, ElCarouselItem } from 'element-plus';

const carouselItems = [
  { id: 1, title: '欢迎来到我们的网站', desc: '探索更多精彩内容' },
  { id: 2, title: '专业的服务团队', desc: '为您提供优质服务' },
  { id: 3, title: '创新的解决方案', desc: '引领行业前沿' }
]

const features = [
  { icon: '💡', title: '创新理念', desc: '不断创新，追求卓越' },
  { icon: '🛡️', title: '安全可靠', desc: '数据安全，值得信赖' },
  { icon: '⚡', title: '高效便捷', desc: '高效服务，便捷体验' },
  { icon: '❤️', title: '用心服务', desc: '用心对待每一位客户' }
]
</script>

<template>
  <div class="home-page">
    <section class="hero">
      <ElCarousel height="400px" :autoplay="true" indicator-position="bottom">
        <ElCarouselItem v-for="item in carouselItems" :key="item.id">
          <div class="hero-content">
            <h1>{{ item.title }}</h1>
            <p>{{ item.desc }}</p>
            <ElButton type="primary" size="large">了解更多</ElButton>
          </div>
        </ElCarouselItem>
      </ElCarousel>
    </section>

    <section class="features">
      <div class="container">
        <h2 class="section-title">核心优势</h2>
        <div class="features-grid">
          <ElCard v-for="feature in features" :key="feature.title" class="feature-card">
            <div class="feature-icon">
              {{ feature.icon }}
            </div>
            <h3>{{ feature.title }}</h3>
            <p>{{ feature.desc }}</p>
          </ElCard>
        </div>
      </div>
    </section>

    <section class="about-preview">
      <div class="container">
        <div class="about-content">
          <h2>关于我们</h2>
          <p>我们是一家专注于创新技术的公司，致力于为客户提供最优质的解决方案。</p>
          <router-link to="/about" class="btn-link">
            <ElButton type="primary">了解详情</ElButton>
          </router-link>
        </div>
      </div>
    </section>

    <footer class="footer">
      <div class="container">
        <div class="footer-content">
          <div class="footer-section">
            <h4>H5 Website</h4>
            <p>专注于提供优质的数字化解决方案</p>
          </div>
          <div class="footer-section">
            <h4>快速链接</h4>
            <ul>
              <li><router-link to="/">首页</router-link></li>
              <li><router-link to="/about">关于我们</router-link></li>
              <li><router-link to="/blog">博客</router-link></li>
              <li><router-link to="/contact">联系我们</router-link></li>
            </ul>
          </div>
          <div class="footer-section">
            <h4>联系方式</h4>
            <p>邮箱: contact@example.com</p>
            <p>电话: 400-123-4567</p>
          </div>
        </div>
        <div class="copyright">
          <p>© 2024 H5 Website. All rights reserved.</p>
        </div>
      </div>
    </footer>
  </div>
</template>

<style scoped>
.home-page {
  min-height: 100vh;
}

.hero {
  margin-top: 0;
}

.hero-content {
  height: 400px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: #fff;
}

.hero-content h1 {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.hero-content p {
  font-size: 1.2rem;
  margin-bottom: 1.5rem;
}

.features {
  padding: 50px 0;
  background: #f8f9fa;
}

.section-title {
  text-align: center;
  font-size: 2rem;
  margin-bottom: 30px;
  color: #333;
}

.features-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
}

.feature-card {
  text-align: center;
  padding: 2rem;
  transition: transform 0.3s, box-shadow 0.3s;
}

.feature-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
}

.feature-icon {
  font-size: 2.5rem;
  color: #409eff;
  margin-bottom: 1rem;
}

.about-preview {
  padding: 50px 0;
  background: #409eff;
  color: #fff;
}

.about-content {
  text-align: center;
}

.about-content h2 {
  font-size: 2rem;
  margin-bottom: 1rem;
}

.about-content p {
  font-size: 1.1rem;
  margin-bottom: 1.5rem;
  opacity: 0.9;
}

.footer {
  background: #333;
  color: #fff;
  padding: 50px 0 20px;
}

.footer-content {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 30px;
  margin-bottom: 30px;
}

.footer-section h4 {
  margin-bottom: 1rem;
  color: #409eff;
}

.footer-section ul {
  list-style: none;
}

.footer-section ul li {
  margin-bottom: 0.5rem;
}

.footer-section ul li a:hover {
  color: #409eff;
}

.copyright {
  text-align: center;
  padding-top: 20px;
  border-top: 1px solid #444;
  color: #888;
}

@media (max-width: 768px) {
  .nav {
    display: none;
  }

  .hero-content h1 {
    font-size: 2rem;
  }

  .header-btn {
    display: none;
  }
}
</style>