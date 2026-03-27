<template>
  <el-aside width="200px">
    <el-menu
      class="el-menu-vertical-demo"
      @open="handleOpen"
      @close="handleClose"
    >     
    <div class="brand">
      <el-image :src="logo" alt="logo" class="logo-image" />
      <div class="info-card">
        <h1 class="brand-title">心里健康ai助手</h1>
        <p class="brand-subtitle">管理后台</p>
      </div>
    </div>
        <el-menu-item v-for="(item, index) in router.options.routes[0].children" 
        :key="item.path" 
        :index="String(index)">
       
          <el-icon>
            <component :is="item.meta?.icon" />
          </el-icon>
       
          <span>{{ item.meta?.title || item.name }}</span>
        </el-menu-item>
    </el-menu>
  </el-aside>
</template>
<script setup>
import { useRouter } from 'vue-router'
import logo from '@/assets/images/机器人.png'

const router = useRouter()
console.log(router)

const handleOpen = (key) => {
  console.log(key)
}

const handleClose = (key) => {
  console.log(key)
}  
</script>
<style lang="scss" scoped>
.el-aside {
  height: 100vh;
  background-color: #fff;
  border-right: 1px solid #e6e6e6;
}

.el-menu {
  border-right: none;
}

.brand {
  padding: 20px;
  display: flex;
  align-items: center;
  gap: 12px;
  border-bottom: 1px solid #f0f0f0;
  margin-bottom: 10px;

  .logo-image {
    width: 40px;
    height: 40px;
  }

  .info-card {
    .brand-title {
      font-size: 16px;
      font-weight: 600;
      margin: 0;
      color: #333;
    }
    .brand-subtitle {
      font-size: 12px;
      margin: 4px 0 0;
      color: #999;
    }
  }
}
</style>