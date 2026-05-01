<template>
  <div class="layout">
    <SideNav />
    <div class="main-content">
      <TopNav />
      <main class="page-body">
        <div class="viewport-card">
          <slot>
            <div class="empty-state">
              <div class="icon-circle">
                <i class="fa-solid fa-wand-magic-sparkles"></i>
              </div>
              <h2>欢迎进入 CTI AI 数字化实验室</h2>
              <p>请从左侧菜单选择业务模块以开始</p>
            </div>
          </slot>
        </div>
      </main>
    </div>
  </div>
</template>

<script setup>
import SideNav from './SideNav.vue'
import TopNav from './TopNav.vue'
</script>

<style scoped>
.layout {
  min-height: 100vh;
  background: #F4F7FB;
}

.page-body {
  margin-left: 280px;
  padding: 32px 40px;
}

.viewport-card {
  background: #FFFFFF;
  border-radius: 24px;
  min-height: calc(100vh - 144px);
  box-shadow: 0 20px 60px rgba(42, 63, 122, 0.04);
  padding: 40px;
  display: flex;
  flex-direction: column;
}

.empty-state {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: #64748B;
}

.icon-circle {
  width: 80px;
  height: 80px;
  background: #F1F5F9;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 32px;
  color: #2A3F7A;
  margin-bottom: 24px;
  animation: float 3s ease-in-out infinite;
}

@keyframes float {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}

h2 { color: #1E293B; margin-bottom: 8px; font-weight: 700; }
</style>