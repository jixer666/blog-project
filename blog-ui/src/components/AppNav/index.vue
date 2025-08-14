<template>
  <div class="head-nav">
    <!-- 网站Logo/标题 -->
    <div class="logo">
      <router-link to="/">
        <span class="logo-text">Jixer的小屋</span>
      </router-link>
    </div>

    <!-- 主导航 -->
    <nav class="main-nav">
      <ul class="nav-list">
        <li v-for="item in navItems" :key="item.path" class="nav-item">
          <router-link
              :to="item.path"
              class="nav-link"
              :class="{ 'active': isActive(item.path) }"
          >
            {{ item.text }}
            <span v-if="item.children" class="dropdown-icon">▼</span>
          </router-link>

          <!-- 二级菜单 -->
          <ul v-if="item.children" class="sub-menu">
            <li v-for="subItem in item.children" :key="subItem.path" class="sub-item">
              <router-link :to="subItem.path" class="sub-link">
                {{ subItem.text }}
              </router-link>
            </li>
          </ul>
        </li>
      </ul>
    </nav>

    <!-- 右侧功能区 -->
    <div class="nav-right">
      <!-- 搜索框 -->
      <div class="search-box">
        <input
            type="text"
            placeholder="搜索文章..."
            v-model="searchQuery"
            @keyup.enter="performSearch"
        >
        <button class="search-btn" @click="performSearch">
          <i class="icon-search">🔍</i>
        </button>
      </div>

      <!-- 用户区域 -->
      <div class="user-area" v-if="isLoggedIn">
        <div class="user-avatar" @click="toggleUserMenu">
          <img :src="userAvatar" alt="用户头像">
        </div>
        <ul class="user-menu" v-show="showUserMenu">
          <li><router-link to="/profile">个人中心</router-link></li>
          <li><router-link to="/settings">设置</router-link></li>
          <li><button @click="logout">退出登录</button></li>
        </ul>
      </div>
      <div class="auth-buttons" v-else>
        <router-link to="/login" class="login-btn">登录</router-link>
        <router-link to="/register" class="register-btn">注册</router-link>
      </div>

      <!-- 移动端菜单按钮 -->
      <button class="mobile-menu-btn" @click="toggleMobileMenu">
        ☰
      </button>
    </div>

    <!-- 移动端菜单 -->
    <div class="mobile-menu" v-show="showMobileMenu">
      <ul>
        <li v-for="item in navItems" :key="item.path" @click="showMobileMenu = false">
          <router-link :to="item.path">
            {{ item.text }}
          </router-link>
        </li>
      </ul>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { useRoute } from 'vue-router'

const route = useRoute()

// 导航数据
const navItems = ref([
  { path: '/', text: '首页' },
  { path: '/articles', text: '文章' },
  {
    path: '/categories',
    text: '分类',
    children: [
      { path: '/categories/java', text: 'Java' },
      { path: '/categories/spring', text: 'Spring' },
      { path: '/categories/database', text: '数据库' }
    ]
  },
  { path: '/tags', text: '标签' },
  { path: '/projects', text: '项目' },
  { path: '/about', text: '关于' }
])

// 搜索功能
const searchQuery = ref('')
const performSearch = () => {
  if (searchQuery.value.trim()) {
    // 这里实现搜索逻辑，比如跳转到搜索页面
    console.log('搜索:', searchQuery.value)
  }
}

// 用户相关状态
const isLoggedIn = ref(true) // 根据实际登录状态修改
const userAvatar = ref('https://via.placeholder.com/40') // 替换为实际头像URL
const showUserMenu = ref(false)
const toggleUserMenu = () => {
  showUserMenu.value = !showUserMenu.value
}
const logout = () => {
  // 实现退出登录逻辑
  isLoggedIn.value = false
  showUserMenu.value = false
}

// 移动端菜单状态
const showMobileMenu = ref(false)
const toggleMobileMenu = () => {
  showMobileMenu.value = !showMobileMenu.value
}

// 检查当前路由是否激活
const isActive = (path) => {
  return route.path === path ||
      (path !== '/' && route.path.startsWith(path))
}
</script>

<style lang="scss" scoped>
.head-nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 2rem;
  height: 60px;
  background-color: #ffffff;
  color: #333;
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  box-shadow: 0 2px 15px rgba(0, 0, 0, 0.08);
  font-family: 'Segoe UI', 'PingFang SC', 'Microsoft YaHei', sans-serif;
  transition: all 0.3s ease;

  &:hover {
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.12);
  }

  .logo {
    a {
      display: flex;
      align-items: center;
      text-decoration: none;
      color: inherit;

      .logo-text {
        font-size: 1.6rem;
        font-weight: 700;
        color: #2c3e50;
        letter-spacing: -0.5px;
        transition: color 0.3s;

        &:hover {
          color: #3498db;
        }
      }

      .logo-sub {
        font-size: 0.85rem;
        margin-left: 0.8rem;
        opacity: 0.7;
        font-weight: 400;
      }
    }
  }

  .main-nav {
    .nav-list {
      display: flex;
      list-style: none;
      margin: 0;
      padding: 0;

      .nav-item {
        position: relative;
        margin: 0 0.8rem;

        &:hover .sub-menu {
          opacity: 1;
          visibility: visible;
          transform: translateY(0);
        }

        .nav-link {
          color: #2c3e50;
          text-decoration: none;
          padding: 0.8rem 0.5rem;
          position: relative;
          display: flex;
          align-items: center;
          font-weight: 500;
          font-size: 1rem;
          transition: all 0.2s ease;

          &.active {
            color: #3498db;
            font-weight: 600;

            &::after {
              content: '';
              position: absolute;
              bottom: 0;
              left: 50%;
              transform: translateX(-50%);
              width: 60%;
              height: 3px;
              background-color: #3498db;
              border-radius: 3px 3px 0 0;
            }
          }

          &:hover:not(.active) {
            color: #3498db;
          }

          .dropdown-icon {
            font-size: 0.5rem;
            margin-left: 0.3rem;
            transition: transform 0.2s;
          }
        }

        .sub-menu {
          opacity: 0;
          visibility: hidden;
          transform: translateY(10px);
          transition: all 0.2s ease;
          position: absolute;
          top: 100%;
          left: 0;
          background-color: white;
          min-width: 220px;
          box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
          border-radius: 8px;
          z-index: 100;
          list-style: none;
          padding: 0.8rem 0;
          margin: 0.5rem 0 0;

          &::before {
            content: '';
            position: absolute;
            top: -6px;
            left: 20px;
            width: 12px;
            height: 12px;
            background: white;
            transform: rotate(45deg);
            box-shadow: -3px -3px 5px rgba(0, 0, 0, 0.05);
          }

          .sub-item {
            .sub-link {
              display: block;
              padding: 0.6rem 1.5rem;
              color: #555;
              text-decoration: none;
              font-size: 0.95rem;
              transition: all 0.2s;

              &:hover {
                background-color: #f8f9fa;
                color: #3498db;
                padding-left: 1.7rem;
              }
            }
          }
        }
      }
    }
  }

  .nav-right {
    display: flex;
    align-items: center;
    gap: 1.2rem;

    .search-box {
      display: flex;
      align-items: center;
      position: relative;

      input {
        padding: 0.6rem 1.2rem;
        border: 1px solid #e0e3e7;
        border-radius: 30px;
        outline: none;
        width: 200px;
        font-size: 0.95rem;
        transition: all 0.3s;
        background-color: #f8f9fa;

        &:focus {
          width: 220px;
          border-color: #3498db;
          background-color: white;
          box-shadow: 0 0 0 3px rgba(52, 152, 219, 0.2);
        }

        &::placeholder {
          color: #95a5a6;
        }
      }

      .search-btn {
        position: absolute;
        right: 12px;
        background: none;
        border: none;
        color: #7f8c8d;
        cursor: pointer;
        transition: color 0.2s;

        &:hover {
          color: #3498db;
        }
      }
    }

    .user-area {
      position: relative;

      .user-avatar {
        width: 42px;
        height: 42px;
        border-radius: 50%;
        overflow: hidden;
        cursor: pointer;
        border: 2px solid #e0e3e7;
        transition: all 0.3s;

        &:hover {
          border-color: #3498db;
          transform: scale(1.05);
        }

        img {
          width: 100%;
          height: 100%;
          object-fit: cover;
        }
      }

      .user-menu {
        position: absolute;
        right: 0;
        top: 60px;
        background-color: white;
        min-width: 180px;
        box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
        border-radius: 8px;
        z-index: 100;
        list-style: none;
        padding: 0.8rem 0;
        margin: 0;
        opacity: 0;
        visibility: hidden;
        transform: translateY(10px);
        transition: all 0.2s ease;

        &.show {
          opacity: 1;
          visibility: visible;
          transform: translateY(0);
        }

        &::before {
          content: '';
          position: absolute;
          top: -6px;
          right: 15px;
          width: 12px;
          height: 12px;
          background: white;
          transform: rotate(45deg);
          box-shadow: -3px -3px 5px rgba(0, 0, 0, 0.05);
        }

        li {
          a, button {
            display: block;
            padding: 0.7rem 1.5rem;
            color: #555;
            text-decoration: none;
            background: none;
            border: none;
            width: 100%;
            text-align: left;
            cursor: pointer;
            font-size: 0.95rem;
            transition: all 0.2s;

            &:hover {
              background-color: #f8f9fa;
              color: #3498db;
              padding-left: 1.7rem;
            }
          }
        }
      }
    }

    .auth-buttons {
      display: flex;
      gap: 0.8rem;

      .login-btn, .register-btn {
        padding: 0.6rem 1.2rem;
        border-radius: 30px;
        text-decoration: none;
        font-size: 0.95rem;
        font-weight: 500;
        transition: all 0.3s;
      }

      .login-btn {
        color: #3498db;
        border: 1px solid #3498db;

        &:hover {
          background-color: rgba(52, 152, 219, 0.1);
          box-shadow: 0 2px 10px rgba(52, 152, 219, 0.2);
        }
      }

      .register-btn {
        background-color: #3498db;
        color: white;
        box-shadow: 0 2px 10px rgba(52, 152, 219, 0.3);

        &:hover {
          background-color: darken(#3498db, 8%);
          transform: translateY(-2px);
          box-shadow: 0 4px 15px rgba(52, 152, 219, 0.4);
        }
      }
    }

    .mobile-menu-btn {
      display: none;
      background: none;
      border: none;
      color: #2c3e50;
      font-size: 1.5rem;
      cursor: pointer;
      padding: 0.5rem;
      border-radius: 50%;
      transition: all 0.3s;

      &:hover {
        background-color: #f8f9fa;
        color: #3498db;
      }
    }
  }

  .mobile-menu {
    display: none;
    position: fixed;
    top: 70px;
    left: 0;
    right: 0;
    bottom: 0;
    background-color: white;
    z-index: 999;
    overflow-y: auto;
    transform: translateX(100%);
    transition: transform 0.3s ease;

    &.show {
      transform: translateX(0);
    }

    ul {
      list-style: none;
      padding: 0;
      margin: 0;

      li {
        border-bottom: 1px solid #f1f3f5;

        a {
          display: block;
          padding: 1.2rem 2rem;
          color: #2c3e50;
          text-decoration: none;
          font-size: 1.1rem;
          transition: all 0.2s;

          &:hover {
            background-color: #f8f9fa;
            color: #3498db;
            padding-left: 2.3rem;
          }
        }
      }
    }
  }

  @media (max-width: 1080px) {
    padding: 0 1.5rem;

    .main-nav .nav-list .nav-item {
      margin: 0 0.5rem;
    }

    .nav-right .search-box input {
      width: 180px;

      &:focus {
        width: 200px;
      }
    }
  }

  @media (max-width: 992px) {
    .main-nav {
      display: none;
    }

    .nav-right {
      .search-box {
        input {
          width: 160px;

          &:focus {
            width: 180px;
          }
        }
      }

      .auth-buttons {
        .login-btn, .register-btn {
          padding: 0.5rem 1rem;
        }
      }

      .mobile-menu-btn {
        display: block;
      }
    }
  }

  @media (max-width: 768px) {
    padding: 0 1rem;
    height: 60px;

    .logo a .logo-text {
      font-size: 1.4rem;
    }

    .nav-right {
      .search-box {
        display: none;
      }

      .auth-buttons {
        display: none;
      }
    }

    .mobile-menu {
      top: 60px;
    }
  }
}
</style>