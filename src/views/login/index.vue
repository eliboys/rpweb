<script setup lang="ts">
import { ref, reactive, onMounted, onUnmounted } from 'vue'
import { useRouter } from 'vue-router'
import { ElMessage } from 'element-plus'
import { useAuthStore } from '@/store'
import type { FormInstance, FormRules } from 'element-plus'

interface LoginForm {
  username: string
  password: string
}

const router = useRouter()
const authStore = useAuthStore()

// 登录表单
const loginForm = reactive<LoginForm>({
  username: '',
  password: ''
})

// 表单验证规则
const rules = reactive<FormRules<LoginForm>>({
  username: [
    { required: true, message: '请输入用户名', trigger: 'blur' },
    { min: 3, max: 20, message: '长度在 3 到 20 个字符', trigger: 'blur' }
  ],
  password: [
    { required: true, message: '请输入密码', trigger: 'blur' },
    { min: 6, max: 20, message: '长度在 6 到 20 个字符', trigger: 'blur' }
  ]
})

// 表单引用
const loginFormRef = ref<FormInstance>()

// 加载状态
const loading = ref(false)

// 记住密码
const rememberPassword = ref(false)

// 记住的密码信息
const rememberKey = 'remembered_login'

// 鼠标跟随效果
const mousePosition = ref({ x: 0, y: 0 })
const trail = ref<Array<{ x: number; y: number }>>([])
const trailLength = 15
const mouseFollowerEnabled = ref(true)

// 更新鼠标位置
const updateMousePosition = (e: MouseEvent) => {
  if (!mouseFollowerEnabled.value) return

  mousePosition.value = { x: e.clientX, y: e.clientY }

  // 添加到轨迹
  trail.value.push({ x: e.clientX, y: e.clientY })
  if (trail.value.length > trailLength) {
    trail.value.shift()
  }
}

// 加载记住的密码
onMounted(() => {
  window.addEventListener('mousemove', updateMousePosition)

  const remembered = localStorage.getItem(rememberKey)
  if (remembered) {
    try {
      const parsed = JSON.parse(remembered)
      loginForm.username = parsed.username
      loginForm.password = parsed.password
      rememberPassword.value = true
    } catch (e) {
      console.warn('Failed to parse remembered login', e)
    }
  }
})

onUnmounted(() => {
  window.removeEventListener('mousemove', updateMousePosition)
})

// 登录处理
const handleLogin = async () => {
  if (!loginFormRef.value) return

  try {
    const valid = await loginFormRef.value.validate()
    if (!valid) return

    loading.value = true
    await authStore.login(loginForm.username, loginForm.password)

    // 如果需要记住密码
    if (rememberPassword.value) {
      localStorage.setItem(rememberKey, JSON.stringify({
        username: loginForm.username,
        password: loginForm.password
      }))
    } else {
      localStorage.removeItem(rememberKey)
    }

    ElMessage.success('登录成功')
    router.push('/dashboard')
  } catch (error) {
    console.error('登录失败:', error)
    ElMessage.error(error.message || '登录失败，请检查用户名和密码')
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <div class="login-container">
    <!-- 科技感背景粒子 -->
    <div class="tech-particles">
      <div v-for="(particle, index) in 20" :key="index" class="particle"></div>
    </div>

    <!-- 鼠标跟随轨迹 -->
    <div v-if="mouseFollowerEnabled" class="mouse-trail">
      <div v-for="(point, index) in trail" :key="index" class="trail-point" :style="{
        left: `${point.x}px`,
        top: `${point.y}px`,
        width: `${(trailLength - index) * 0.8}px`,
        height: `${(trailLength - index) * 0.8}px`,
        opacity: `${(trailLength - index) * 0.05}`
      }"></div>
    </div>

    <!-- 主卡片 -->
    <div class="login-card">
      <div class="login-header">
        <div class="logo-container">
          <el-icon class="login-icon" :size="32" color="#409EFF">
            <ElementPlus />
          </el-icon>
        </div>
        <h2 class="login-title">“饶旅潮风”后台管理系统</h2>
        <p class="login-subtitle">欢迎登录管理系统</p>
      </div>

      <el-form ref="loginFormRef" :model="loginForm" :rules="rules" class="login-form" @keyup.enter="handleLogin">
        <el-form-item prop="username">
          <el-input v-model="loginForm.username" placeholder="用户名" size="large" prefix-icon="User" clearable />
        </el-form-item>

        <el-form-item prop="password">
          <el-input v-model="loginForm.password" type="password" placeholder="密码" size="large" prefix-icon="Lock"
            show-password clearable />
        </el-form-item>

        <el-form-item class="form-footer">
          <el-checkbox v-model="rememberPassword" class="remember-me">
            记住密码
          </el-checkbox>
        </el-form-item>

        <el-form-item>
          <el-button type="primary" size="large" :loading="loading" @click="handleLogin" class="login-button">
            <span v-if="!loading">登 录</span>
            <span v-else>登录中...</span>
          </el-button>
        </el-form-item>
      </el-form>
    </div>
  </div>
</template>

<style scoped>
.login-container {
  --primary-color: #409EFF;
  --primary-hover-color: #66b1ff;
  --card-bg-color: rgba(255, 255, 255, 0.95);
  --text-color: #303133;
  --text-secondary-color: #909399;
  --border-color: #dcdfe6;
  --shadow-color: rgba(0, 0, 0, 0.1);
  --tech-color-1: #667eea;
  --tech-color-2: #764ba2;
  --tech-color-3: #409EFF;
  --tech-color-4: #00f2fe;

  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 100vh;
  width: 100%;
  padding: 20px;
  background: linear-gradient(135deg, var(--tech-color-1) 0%, var(--tech-color-2) 100%);
  background-size: cover;
  background-attachment: fixed;
  position: relative;
  overflow: hidden;
  perspective: 1000px;
}

/* 科技感背景粒子 */
.tech-particles {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  overflow: hidden;
  z-index: 0;
}

.particle {
  position: absolute;
  width: 6px;
  height: 6px;
  background: rgba(255, 255, 255, 0.2);
  border-radius: 50%;
  animation: float 15s infinite linear;
  transform: translateZ(0);
}

.particle:nth-child(even) {
  background: rgba(64, 158, 255, 0.3);
  width: 4px;
  height: 4px;
  animation: float 20s infinite linear reverse;
}

@keyframes float {
  0% {
    transform: translateY(0) translateX(0) rotate(0deg);
    opacity: 0;
  }

  10% {
    opacity: 0.3;
  }

  50% {
    transform: translateY(-200px) translateX(100px) rotate(180deg);
    opacity: 0.8;
  }

  90% {
    opacity: 0.3;
  }

  100% {
    transform: translateY(-400px) translateX(200px) rotate(360deg);
    opacity: 0;
  }
}

/* 随机分布粒子 */
.particle:nth-child(1) {
  top: 10%;
  left: 5%;
  animation-delay: 0s;
}

.particle:nth-child(2) {
  top: 20%;
  left: 80%;
  animation-delay: 1s;
}

.particle:nth-child(3) {
  top: 30%;
  left: 30%;
  animation-delay: 2s;
}

.particle:nth-child(4) {
  top: 40%;
  left: 90%;
  animation-delay: 3s;
}

.particle:nth-child(5) {
  top: 50%;
  left: 10%;
  animation-delay: 4s;
}

.particle:nth-child(6) {
  top: 60%;
  left: 70%;
  animation-delay: 5s;
}

.particle:nth-child(7) {
  top: 70%;
  left: 20%;
  animation-delay: 6s;
}

.particle:nth-child(8) {
  top: 80%;
  left: 85%;
  animation-delay: 7s;
}

.particle:nth-child(9) {
  top: 90%;
  left: 40%;
  animation-delay: 8s;
}

.particle:nth-child(10) {
  top: 15%;
  left: 60%;
  animation-delay: 9s;
}

.particle:nth-child(11) {
  top: 25%;
  left: 25%;
  animation-delay: 10s;
}

.particle:nth-child(12) {
  top: 35%;
  left: 75%;
  animation-delay: 11s;
}

.particle:nth-child(13) {
  top: 45%;
  left: 15%;
  animation-delay: 12s;
}

.particle:nth-child(14) {
  top: 55%;
  left: 85%;
  animation-delay: 13s;
}

.particle:nth-child(15) {
  top: 65%;
  left: 45%;
  animation-delay: 14s;
}

.particle:nth-child(16) {
  top: 75%;
  left: 5%;
  animation-delay: 15s;
}

.particle:nth-child(17) {
  top: 85%;
  left: 65%;
  animation-delay: 16s;
}

.particle:nth-child(18) {
  top: 95%;
  left: 35%;
  animation-delay: 17s;
}

.particle:nth-child(19) {
  top: 5%;
  left: 95%;
  animation-delay: 18s;
}

.particle:nth-child(20) {
  top: 75%;
  left: 50%;
  animation-delay: 19s;
}

/* 鼠标跟随轨迹 */
.mouse-trail {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 1;
}

.trail-point {
  position: absolute;
  background: radial-gradient(circle, var(--tech-color-4) 0%, var(--tech-color-3) 100%);
  border-radius: 50%;
  transform: translate(-50%, -50%);
  transition: all 0.1s ease-out;
  box-shadow: 0 0 10px var(--tech-color-3);
}

.login-card {
  position: relative;
  z-index: 2;
  width: 100%;
  max-width: 420px;
  padding: 40px;
  background: var(--card-bg-color);
  border-radius: 16px;
  box-shadow: 0 12px 40px var(--shadow-color);
  transition: all 0.3s ease;
  animation: fadeIn 0.5s ease;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  overflow: hidden;
}

.login-card::before {
  content: '';
  position: absolute;
  top: -50%;
  left: -50%;
  width: 200%;
  height: 200%;
  background: conic-gradient(from 0deg,
      transparent 0deg,
      rgba(255, 255, 255, 0.1) 90deg,
      transparent 180deg);
  animation: rotateBorder 8s linear infinite;
  pointer-events: none;
}

@keyframes rotateBorder {
  from {
    transform: rotate(0deg);
  }

  to {
    transform: rotate(360deg);
  }
}

.login-card:hover {
  box-shadow: 0 16px 48px rgba(0, 0, 0, 0.15);
  transform: translateY(-5px);
}

.login-header {
  text-align: center;
  margin-bottom: 40px;
  position: relative;
}

.logo-container {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 64px;
  height: 64px;
  border-radius: 50%;
  background-color: rgba(64, 158, 255, 0.1);
  margin-bottom: 20px;
  position: relative;
  overflow: hidden;
}

.logo-container::after {
  content: '';
  position: absolute;
  top: -50%;
  left: -50%;
  width: 200%;
  height: 200%;
  background: conic-gradient(from 0deg,
      transparent 0deg,
      var(--tech-color-4) 90deg,
      transparent 180deg);
  animation: rotateLogo 6s linear infinite;
}

@keyframes rotateLogo {
  from {
    transform: rotate(0deg);
  }

  to {
    transform: rotate(360deg);
  }
}

.login-icon {
  position: relative;
  z-index: 1;
  transition: transform 0.3s ease;
}

.login-card:hover .login-icon {
  transform: rotate(15deg) scale(1.1);
}

.login-title {
  font-size: 24px;
  font-weight: 600;
  color: var(--text-color);
  margin: 0 0 8px 0;
  background: linear-gradient(90deg, var(--tech-color-1), var(--tech-color-2));
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  animation: titleGlow 3s ease-in-out infinite alternate;
}

@keyframes titleGlow {
  from {
    filter: drop-shadow(0 0 2px rgba(102, 126, 234, 0.5));
  }

  to {
    filter: drop-shadow(0 0 6px rgba(102, 126, 234, 0.8));
  }
}

.login-subtitle {
  font-size: 14px;
  color: var(--text-secondary-color);
  margin: 0;
}

.login-form {
  margin-top: 32px;
}

:deep(.el-input__wrapper) {
  padding: 10px 15px;
  border-radius: 8px;
  transition: all 0.3s;
  background-color: rgba(255, 255, 255, 0.8);
  backdrop-filter: blur(5px);
}

:deep(.el-input__wrapper:hover) {
  box-shadow: 0 0 0 1px var(--tech-color-3) inset;
}

:deep(.el-input__wrapper.is-focus) {
  box-shadow: 0 0 0 1px var(--tech-color-3) inset !important;
  background-color: rgba(255, 255, 255, 0.9);
}

:deep(.el-input__inner) {
  color: var(--text-color);
}

.form-footer {
  margin-bottom: 10px;
}

.remember-me {
  color: var(--text-secondary-color);
  margin-right: auto;
}

.login-button {
  width: 100%;
  margin-top: 10px;
  height: 44px;
  border-radius: 8px;
  font-weight: 500;
  background: linear-gradient(90deg, var(--tech-color-1), var(--tech-color-2));
  transition: all 0.3s;
  border: none;
  position: relative;
  overflow: hidden;
}

.login-button::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(120deg,
      transparent,
      rgba(255, 255, 255, 0.3),
      transparent);
  transition: 0.5s;
}

.login-button:hover::before {
  left: 100%;
}

.login-button:hover {
  background: linear-gradient(90deg, var(--tech-color-2), var(--tech-color-1));
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(102, 126, 234, 0.3);
}

.login-button:active {
  transform: translateY(0);
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* 响应式设计 */
@media (max-width: 480px) {
  .login-card {
    padding: 30px 20px;
    backdrop-filter: blur(5px);
  }

  .login-title {
    font-size: 20px;
  }
}
</style>
