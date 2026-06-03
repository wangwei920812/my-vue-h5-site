<script setup>
import { ElMessage } from 'element-plus'
import { ref } from 'vue'

const form = ref({
  name: '',
  email: '',
  phone: '',
  message: ''
})

const rules = {
  name: [
    { required: true, message: '请输入姓名', trigger: 'blur' }
  ],
  email: [
    { required: true, message: '请输入邮箱', trigger: 'blur' },
    { type: 'email', message: '请输入正确的邮箱格式', trigger: 'blur' }
  ],
  message: [
    { required: true, message: '请输入留言内容', trigger: 'blur' },
    { min: 10, message: '留言内容至少10个字符', trigger: 'blur' }
  ]
}

const handleSubmit = () => {
  ElMessage.success('留言提交成功！我们会尽快回复您。')
  form.value = {
    name: '',
    email: '',
    phone: '',
    message: ''
  }
}

const contactInfo = [
  { icon: '📧', label: '邮箱', value: 'contact@example.com' },
  { icon: '📞', label: '电话', value: '400-123-4567' },
  { icon: '📍', label: '地址', value: '北京市朝阳区xxx路xxx号' },
  { icon: '⏰', label: '营业时间', value: '周一至周五 9:00-18:00' }
]
</script>

<template>
  <div class="contact-page">
    <header class="page-header">
      <div class="container">
        <h1>联系我们</h1>
        <p>有任何问题或建议，欢迎与我们联系</p>
      </div>
    </header>

    <section class="contact-content">
      <div class="container">
        <div class="contact-grid">
          <div class="contact-info">
            <h2>联系方式</h2>
            <div class="info-list">
              <div v-for="info in contactInfo" :key="info.label" class="info-item">
                <span class="info-icon">{{ info.icon }}</span>
                <div class="info-content">
                  <span class="info-label">{{ info.label }}</span>
                  <span class="info-value">{{ info.value }}</span>
                </div>
              </div>
            </div>
          </div>

          <div class="contact-form">
            <ElCard>
              <h2>在线留言</h2>
              <ElForm :model="form" :rules="rules" ref="formRef" label-width="80px">
                <ElFormItem label="姓名" prop="name">
                  <ElInput v-model="form.name" placeholder="请输入您的姓名" />
                </ElFormItem>
                <ElFormItem label="邮箱" prop="email">
                  <ElInput v-model="form.email" placeholder="请输入您的邮箱" />
                </ElFormItem>
                <ElFormItem label="电话">
                  <ElInput v-model="form.phone" placeholder="请输入您的电话（选填）" />
                </ElFormItem>
                <ElFormItem label="留言" prop="message">
                  <ElTextarea v-model="form.message" placeholder="请输入您的留言内容" :rows="4" />
                </ElFormItem>
                <ElFormItem>
                  <ElButton type="primary" @click="handleSubmit">提交留言</ElButton>
                </ElFormItem>
              </ElForm>
            </ElCard>
          </div>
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
.contact-page {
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

.contact-content {
  padding: 50px 0;
}

.contact-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 30px;
}

.contact-info h2 {
  color: #333;
  margin-bottom: 30px;
  font-size: 1.5rem;
}

.info-list {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.info-item {
  display: flex;
  align-items: flex-start;
  gap: 15px;
  padding: 20px;
  background: #fff;
  border-radius: 8px;
}

.info-icon {
  font-size: 1.5rem;
  color: #409eff;
  flex-shrink: 0;
}

.info-content {
  display: flex;
  flex-direction: column;
}

.info-label {
  color: #999;
  font-size: 0.9rem;
}

.info-value {
  color: #333;
  font-weight: bold;
}

.contact-form h2 {
  color: #333;
  margin-bottom: 20px;
  font-size: 1.5rem;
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

@media (max-width: 768px) {
  .contact-grid {
    grid-template-columns: 1fr;
  }
}
</style>