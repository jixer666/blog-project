<template>
  <div class="app-layout">
    <!-- 顶部导航栏 -->
    <header class="header">
      <AppNav />
    </header>

    <!-- 主内容区域 - 使用 router-view -->
    <main class="main-content">
      <router-view v-slot="{ Component }">
        <transition name="fade" mode="out-in">
          <component :is="Component" />
        </transition>
      </router-view>
    </main>

    <!-- 底部 -->
    <footer class="footer">
      <AppFooter />
    </footer>
  </div>
</template>

<script setup>
import AppNav from '@/components/AppNav'
import AppFooter from '@/components/AppFooter'
</script>

<style lang="scss" scoped>
.app-layout {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

.header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  height: 70px;

  @media (max-width: 768px) {
    height: 60px;
  }
}

.main-content {
  flex: 1;
  padding-top: 70px;  /* 等于header高度 */
  padding-bottom: 60px; /* 等于footer高度 */

  @media (max-width: 768px) {
    padding-top: 60px;
    padding-bottom: 50px;
  }
}

.footer {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  height: 60px;

  @media (max-width: 768px) {
    height: 50px;
  }
}

/* 页面过渡动画 */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>