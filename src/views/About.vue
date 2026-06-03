<script setup>
import { ElCard } from 'element-plus';

const teamMembers = [
  { name: '张三', role: 'CEO', desc: '创始人，10年行业经验' },
  { name: '李四', role: 'CTO', desc: '技术负责人，8年技术经验' },
  { name: '王五', role: 'COO', desc: '运营总监，6年管理经验' }
]

const milestones = [
  { time: '2020年', title: '公司成立', desc: '正式注册成立' },
  { time: '2021年', title: '产品上线', desc: '首款产品正式发布' },
  { time: '2022年', title: '团队扩张', desc: '团队规模突破50人' },
  { time: '2023年', title: '市场拓展', desc: '业务覆盖全国' },
  { time: '2024年', title: '创新升级', desc: '推出新一代产品' }
]
</script>

<template>
  <div class="about-page">
    <header class="page-header">
      <div class="container">
        <h1>关于我们</h1>
        <p>了解我们的故事和团队</p>
      </div>
    </header>

    <section class="about-content">
      <div class="container">
        <ElCard class="about-card">
          <h2>我们的使命</h2>
          <p>致力于为客户提供最优质的数字化解决方案，帮助企业实现转型升级，创造更大价值。</p>
        </ElCard>

        <ElCard class="about-card">
          <h2>我们的愿景</h2>
          <p>成为行业领先的数字化服务提供商，推动行业创新发展。</p>
        </ElCard>
      </div>
    </section>

    <section class="team">
      <div class="container">
        <h2 class="section-title">核心团队</h2>
        <div class="team-grid">
          <ElCard v-for="member in teamMembers" :key="member.name" class="team-card">
            <div class="member-avatar">
              <span>{{ member.name.charAt(0) }}</span>
            </div>
            <h3>{{ member.name }}</h3>
            <p class="member-role">{{ member.role }}</p>
            <p class="member-desc">{{ member.desc }}</p>
          </ElCard>
        </div>
      </div>
    </section>

    <section class="timeline-section">
      <div class="container">
        <h2 class="section-title">发展历程</h2>
        <ElTimeline>
          <ElTimelineItem v-for="milestone in milestones" :key="milestone.time" :timestamp="milestone.time">
            <h4>{{ milestone.title }}</h4>
            <p>{{ milestone.desc }}</p>
          </ElTimelineItem>
        </ElTimeline>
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
.about-page {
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

.about-content {
  padding: 50px 0;
}

.about-card {
  margin-bottom: 20px;
  padding: 2rem;
}

.about-card h2 {
  color: #409eff;
  margin-bottom: 1rem;
}

.team {
  padding: 50px 0;
  background: #fff;
}

.section-title {
  text-align: center;
  font-size: 2rem;
  margin-bottom: 30px;
  color: #333;
}

.team-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
}

.team-card {
  text-align: center;
  padding: 2rem;
}

.member-avatar {
  width: 80px;
  height: 80px;
  border-radius: 50%;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 1rem;
  color: #fff;
  font-size: 1.5rem;
  font-weight: bold;
}

.member-role {
  color: #409eff;
  font-weight: bold;
  margin-bottom: 0.5rem;
}

.member-desc {
  color: #666;
}

.timeline-section {
  padding: 50px 0;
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