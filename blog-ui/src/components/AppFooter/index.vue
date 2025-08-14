<template>
  <footer class="app-footer">
    <div class="footer-container">
      <!-- 网站信息 -->
      <div class="footer-section about">
        <h3 class="footer-title">关于Jixer的小屋</h3>
        <p class="footer-description">
          一个专注于Java开发和前沿技术的个人博客，分享编程经验、技术教程和个人项目。
        </p>
        <div class="social-links">
          <a href="https://github.com/yourusername" target="_blank" class="social-link">
            <i class="icon-github">GitHub</i>
          </a>
          <a href="https://twitter.com/yourusername" target="_blank" class="social-link">
            <i class="icon-twitter">Twitter</i>
          </a>
          <a href="mailto:your.email@example.com" class="social-link">
            <i class="icon-email">Email</i>
          </a>
        </div>
      </div>

      <!-- 快速链接 -->
      <div class="footer-section links">
        <h3 class="footer-title">快速链接</h3>
        <ul class="footer-list">
          <li><router-link to="/" class="footer-link">首页</router-link></li>
          <li><router-link to="/articles" class="footer-link">所有文章</router-link></li>
          <li><router-link to="/projects" class="footer-link">项目展示</router-link></li>
          <li><router-link to="/about" class="footer-link">关于作者</router-link></li>
        </ul>
      </div>

      <!-- 分类 -->
      <div class="footer-section categories">
        <h3 class="footer-title">文章分类</h3>
        <ul class="footer-list">
          <li><router-link to="/categories/java" class="footer-link">Java开发</router-link></li>
          <li><router-link to="/categories/spring" class="footer-link">Spring框架</router-link></li>
          <li><router-link to="/categories/database" class="footer-link">数据库</router-link></li>
          <li><router-link to="/categories/architecture" class="footer-link">系统架构</router-link></li>
        </ul>
      </div>

      <!-- 版权信息 -->
      <div class="copyright">
        <p>&copy; {{ currentYear }} Jixer的小屋 - 保留所有权利</p>
        <div class="legal-links">
          <router-link to="/privacy" class="legal-link">隐私政策</router-link>
          <span class="divider">|</span>
          <router-link to="/terms" class="legal-link">服务条款</router-link>
          <span class="divider">|</span>
          <router-link to="/sitemap" class="legal-link">网站地图</router-link>
        </div>
      </div>
    </div>
  </footer>
</template>

<script setup>
import { computed } from 'vue'

const currentYear = computed(() => new Date().getFullYear())
</script>

<style lang="scss" scoped>
.app-footer {
  background-color: #2d2d2d;
  color: #ffffff;
  padding: 2rem 0;
  font-size: 0.95rem;
  position: relative;
  z-index: 100;

  .footer-container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 2rem;
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 2rem;
  }

  .footer-section {
    margin-bottom: 1.5rem;

    &.about {
      .footer-description {
        margin: 0.8rem 0;
        line-height: 1.6;
        color: #b0b0b0;
      }
    }
  }

  .footer-title {
    color: #ffffff;
    font-size: 1.1rem;
    margin-bottom: 1rem;
    position: relative;
    padding-bottom: 0.5rem;

    &::after {
      content: '';
      position: absolute;
      left: 0;
      bottom: 0;
      width: 40px;
      height: 2px;
      background-color: #3498db;
    }
  }

  .footer-list {
    list-style: none;
    padding: 0;
    margin: 0;

    li {
      margin-bottom: 0.6rem;
    }
  }

  .footer-link {
    color: #b0b0b0;
    text-decoration: none;
    transition: color 0.3s;
    display: inline-block;
    padding: 0.2rem 0;

    &:hover {
      color: #3498db;
    }
  }

  .social-links {
    display: flex;
    gap: 1rem;
    margin-top: 1rem;
  }

  .social-link {
    color: #ffffff;
    background-color: #3498db;
    width: 36px;
    height: 36px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    text-decoration: none;
    transition: all 0.3s;

    &:hover {
      background-color: darken(#3498db, 10%);
      transform: translateY(-2px);
    }

    i {
      font-style: normal;
      display: none; // 实际项目中可以使用图标字体或SVG图标
    }
  }

  .copyright {
    grid-column: 1 / -1;
    text-align: center;
    padding-top: 1.5rem;
    margin-top: 1.5rem;
    border-top: 1px solid rgba(255, 255, 255, 0.1);
    color: #b0b0b0;
    font-size: 0.9rem;
  }

  .legal-links {
    display: flex;
    justify-content: center;
    gap: 1rem;
    margin-top: 0.8rem;
  }

  .legal-link {
    color: #b0b0b0;
    text-decoration: none;
    transition: color 0.3s;

    &:hover {
      color: #3498db;
    }
  }

  .divider {
    color: #555;
  }

  @media (max-width: 768px) {
    .footer-container {
      grid-template-columns: 1fr;
      padding: 0 1.5rem;
    }

    .footer-section {
      text-align: center;

      .footer-title::after {
        left: 50%;
        transform: translateX(-50%);
      }
    }

    .social-links {
      justify-content: center;
    }

    .footer-list {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 1rem;
    }
  }
}
</style>