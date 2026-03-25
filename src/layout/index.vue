<script setup lang="ts">
import { ref, computed } from "vue";
import { useRouter, useRoute } from "vue-router";
import { ElMessageBox } from "element-plus";
import { useAuthStore, useAppStore } from "@/store";

const router = useRouter();
const route = useRoute();
const authStore = useAuthStore();
const appStore = useAppStore();

// 侧边栏折叠
const isCollapse = computed(() => appStore.sidebarCollapsed);

// 菜单列表
const menuList = computed(() => {
  return router
    .getRoutes()
    .filter((route) => route.meta?.title && !route.meta?.hidden)
    .filter((route) => route.path.startsWith("/"))
    .map((route) => ({
      path: route.path,
      title: route.meta?.title as string,
      icon: route.meta?.icon as string,
    }));
});

// 当前激活的菜单
const activeMenu = computed(() => {
  const path = route.path;
  const matched = route.matched;
  if (matched.length > 0) {
    return matched[matched.length - 1].path;
  }
  return path;
});

// 菜单图标映射
const iconMap: Record<string, string> = {
  Dashboard: "Odometer",
  Users: "User",
  Map: "Location",
  ShoppingCart: "ShoppingCart",
  FileText: "Document",
  MessageSquare: "ChatDotRound",
  Image: "Picture",
  Settings: "Setting",
  Shield: "UserFilled",
  Ticket: "Ticket",
};

// 获取图标组件名
const getIcon = (icon: string) => {
  return iconMap[icon] || "Menu";
};

// 跳转菜单
const handleMenuSelect = (index: string) => {
  router.push(index);
};

// 切换侧边栏
const toggleSidebar = () => {
  appStore.toggleSidebar();
};

// 退出登录
const handleLogout = () => {
  ElMessageBox.confirm("确定要退出登录吗？", "提示", {
    confirmButtonText: "确定",
    cancelButtonText: "取消",
    type: "warning",
  })
    .then(() => {
      authStore.logout();
      router.push("/login");
    })
    .catch(() => { });
};
</script>

<template>
  <el-container class="layout-container">
    <!-- 侧边栏 -->
    <el-aside :width="isCollapse ? '64px' : '240px'" class="sidebar" :class="{ 'sidebar-collapsed': isCollapse }">
      <div class="logo-container">
        <el-icon class="logo-icon">
          <ElementPlus />
        </el-icon>
        <span v-if="!isCollapse" class="logo-text">"饶旅潮风"管理系统</span>
      </div>
      <el-menu :default-active="activeMenu" :collapse="isCollapse" :unique-opened="true" @select="handleMenuSelect"
        class="sidebar-menu" background-color="#253344" text-color="#e5e9f2" active-text-color="#81a1c1">
        <el-menu-item v-for="menu in menuList" :key="menu.path" :index="menu.path" class="menu-item">
          <el-icon class="menu-icon">
            <component :is="getIcon(menu.icon)" />
          </el-icon>
          <template #title>{{ menu.title }}</template>
        </el-menu-item>
      </el-menu>
    </el-aside>

    <!-- 主体内容 -->
    <el-container class="main-container">
      <!-- 顶部栏 -->
      <el-header class="header">
        <div class="header-left">
          <el-icon class="collapse-icon" @click="toggleSidebar">
            <component :is="isCollapse ? 'Expand' : 'Fold'" />
          </el-icon>
          <el-breadcrumb separator="/" class="breadcrumb">
            <el-breadcrumb-item :to="{ path: '/dashboard' }">
              首页
            </el-breadcrumb-item>
            <el-breadcrumb-item v-for="item in route.matched.filter(r => r.meta?.title && r.path !== '/')"
              :key="item.path" :to="item.path !== route.path ? { path: item.path } : undefined">
              {{ item.meta?.title }}
            </el-breadcrumb-item>
          </el-breadcrumb>
        </div>
        <div class="header-right">
          <el-dropdown @command="handleLogout" class="user-dropdown">
            <div class="user-info">
              <el-avatar :size="32" :src="authStore.admin?.avatar" class="user-avatar">
                <template #fallback>
                  {{ (authStore.admin?.nickname || authStore.admin?.username)?.charAt(0) }}
                </template>
              </el-avatar>
              <span class="username">{{
                authStore.admin?.nickname || authStore.admin?.username
                }}</span>
              <el-icon class="arrow-icon">
                <ArrowDown />
              </el-icon>
            </div>
            <template #dropdown>
              <el-dropdown-menu>
                <el-dropdown-item command="logout" class="logout-item">
                  <el-icon class="logout-icon">
                    <SwitchButton />
                  </el-icon>
                  退出登录
                </el-dropdown-item>
              </el-dropdown-menu>
            </template>
          </el-dropdown>
        </div>
      </el-header>

      <!-- 内容区域 -->
      <el-main class="main-content">
        <RouterView />
      </el-main>
    </el-container>
  </el-container>
</template>

<style scoped>
/* 全局布局基础 */
.layout-container {
  width: 100%;
  height: 100vh;
  font-size: 14px;
  color: #2e3440;
}

/* 侧边栏样式优化 */
.sidebar {
  background-color: #253344;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  overflow-x: hidden;
  box-shadow: 2px 0 8px rgba(0, 0, 0, 0.08);
  z-index: 10;
}

.sidebar-collapsed {
  box-shadow: 1px 0 4px rgba(0, 0, 0, 0.05);
}

.logo-container {
  height: 60px;
  display: flex;
  align-items: center;
  justify-content: flex-start;
  padding: 0 16px;
  background-color: #1e2a38;
  color: #42cdec;
  overflow: hidden;
  border-bottom: 1px solid #2c3e50;
}

.logo-icon {
  font-size: 24px;
  color: #81a1c1;
  flex-shrink: 0;
}

.logo-text {
  margin-left: 12px;
  font-size: 18px;
  font-weight: 600;
  white-space: nowrap;
  letter-spacing: 0.5px;
  transition: opacity 0.3s;
}

/* 侧边栏菜单优化 */
.sidebar-menu {
  border: none;
  height: calc(100% - 60px);
  padding-top: 8px;
}

:deep(.menu-item) {
  height: 48px;
  line-height: 48px;
  margin: 0 8px;
  border-radius: 6px;
  transition: all 0.2s;
  position: relative;
}

/* 激活态装饰线 */
:deep(.menu-item.is-active)::before {
  content: "";
  position: absolute;
  left: 0;
  top: 50%;
  transform: translateY(-50%);
  width: 4px;
  height: 24px;
  background-color: #81a1c1;
  border-radius: 0 2px 2px 0;
}

:deep(.menu-item:hover) {
  background-color: rgba(129, 161, 193, 0.1);
}

:deep(.menu-item.is-active) {
  background-color: rgba(129, 161, 193, 0.15);
}

.menu-icon {
  font-size: 16px;
  margin-right: 12px;
}

/* 主体容器样式 */
.main-container {
  display: flex;
  flex-direction: column;
  background-color: #f5f8fa;
}

/* 顶部栏样式优化 */
.header {
  background-color: #ffffff;
  border-bottom: 1px solid #e8ecef;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 24px;
  height: 60px;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.05);
  z-index: 5;
}

.header-left {
  display: flex;
  align-items: center;
  gap: 20px;
}

.collapse-icon {
  font-size: 40px;
  cursor: pointer;
  color: #4c566a;
  transition: all 0.2s;
  padding: 8px;
  border-radius: 4px;
}

.collapse-icon:hover {
  color: #81a1c1;
  background-color: rgba(129, 161, 193, 0.1);
}

/* 面包屑样式优化 */
.breadcrumb {
  font-size: 13px;
}

:deep(.el-breadcrumb__item) {
  &:last-child .el-breadcrumb__inner {
    color: #4c566a;
    font-weight: 500;
  }
}

:deep(.el-breadcrumb__inner) {
  color: #7b8794;
}

:deep(.el-breadcrumb__separator) {
  color: #d8dee9;
  margin: 0 8px;
}

/* 用户信息区域优化 */
.header-right {
  display: flex;
  align-items: center;
}

.user-dropdown {
  cursor: pointer;
}

.user-info {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 6px 12px;
  border-radius: 8px;
  transition: background-color 0.2s;
}

.user-info:hover {
  background-color: #f5f8fa;
}

.user-avatar {
  border: 2px solid #f0f4f8;
}

.username {
  font-size: 15px;
  color: #2e3440;
  font-weight: 500;
}

.arrow-icon {
  font-size: 12px;
  color: #7b8794;
  transition: transform 0.2s;
}

:deep(.el-dropdown:hover .arrow-icon) {
  transform: rotate(180deg);
}

/* 退出登录菜单样式 */
:deep(.logout-item) {
  padding: 0 16px;
}

:deep(.logout-icon) {
  margin-right: 8px;
  font-size: 14px;
}

/* 主内容区域样式优化 */
.main-content {
  flex: 1;
  padding: 24px;
  overflow-y: auto;
  background-color: #f5f8fa;
  /* 滚动条优化 */
  scrollbar-width: thin;
  scrollbar-color: #d8dee9 #f5f8fa;
}

.main-content::-webkit-scrollbar {
  width: 6px;
  height: 6px;
}

.main-content::-webkit-scrollbar-thumb {
  background-color: #d8dee9;
  border-radius: 3px;
}

.main-content::-webkit-scrollbar-track {
  background-color: #f5f8fa;
}

/* 响应式适配 */
@media (max-width: 768px) {
  .sidebar {
    position: fixed;
    height: 100vh;
    z-index: 99;
  }

  .header-left {
    gap: 12px;
  }

  .breadcrumb {
    display: none;
  }

  .main-content {
    padding: 16px;
  }

  .username {
    display: none;
  }
}
</style>