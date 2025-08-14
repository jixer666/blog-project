<template>
  <div class="home-page">
    <main class="main-content">
    </main>
  </div>
</template>

<script setup>
// 导入导航栏组件
</script>

<style lang="scss" scoped>
.home-page {
  padding-top: 60px;
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

.main-content {
  flex: 1;
  padding: 2rem;
  max-width: 1200px;
  margin: 0 auto;
  width: 100%;

  h1 {
    color: #2d2d2d;
    margin-bottom: 1rem;
  }

  p {
    color: #666;
    font-size: 1.1rem;
  }
}

.featured-posts {
  margin-top: 3rem;

  h2 {
    color: #5382a1; /* Java蓝 */
    border-bottom: 2px solid #f89820; /* Java橙 */
    padding-bottom: 0.5rem;
    display: inline-block;
  }
}

.site-footer {
  background-color: #2d2d2d;
  color: white;
  text-align: center;
  padding: 0.8rem;
  margin-top: auto;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .main-content {
    padding: 1rem;
  }
}
</style>