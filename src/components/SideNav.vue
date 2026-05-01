<template>
  <aside class="side-nav">
    <div class="logo-area">
      <div class="cti-brand">
        <span class="cti-main">CTI</span>
        <div class="divider"></div>
        <div class="brand-text">
          <span class="cn">华测检测</span>
          <span class="en">AI PLATFORM</span>
        </div>
      </div>
    </div>

    <nav class="nav-menu">
      <ul>
        <li v-for="(item, index) in menuItems" :key="index"
            :class="['menu-item', { active: activeIndex === index }]"
            @click="setActive(index)">
          <div class="icon-box">
            <i :class="item.icon"></i>
          </div>
          <span class="label">{{ item.name }}</span>
          <div class="active-indicator" v-if="activeIndex === index"></div>
        </li>
      </ul>
    </nav>
  </aside>
</template>

<script setup>
import { ref } from 'vue'

const activeIndex = ref(0)
const menuItems = ref([
  { name: 'AI 智能客服', icon: 'fa-solid fa-headset' },
  { name: '现场数据采集', icon: 'fa-solid fa-layer-group' },
  { name: '技术方案管理', icon: 'fa-solid fa-microchip' },
  { name: 'AI 辅助报价', icon: 'fa-solid fa-coins' },
  { name: '人员排单管理', icon: 'fa-solid fa-calendar-check' },
  { name: '电子原始记录', icon: 'fa-solid fa-database' },
  { name: '智能报告管理', icon: 'fa-solid fa-file-contract' }
])

const setActive = (index) => { activeIndex.value = index }
</script>

<style scoped>
.side-nav {
  width: 280px;
  height: 100vh;
  background: #FFFFFF;
  position: fixed;
  left: 0;
  top: 0;
  box-shadow: 10px 0 30px rgba(42, 63, 122, 0.03);
  display: flex;
  flex-direction: column;
  z-index: 1000;
}

.logo-area {
  padding: 45px 30px;
}

.cti-brand {
  display: flex;
  align-items: center;
  gap: 12px;
}

.cti-main {
  font-size: 32px;
  font-weight: 900;
  color: #2A3F7A; /* 华测蓝 */
  letter-spacing: -1.5px;
}

.divider {
  width: 2px;
  height: 30px;
  background: #E2E8F0;
}

.brand-text {
  display: flex;
  flex-direction: column;
}

.cn {
  font-size: 16px;
  font-weight: 700;
  color: #1E293B;
  line-height: 1;
}

.en {
  font-size: 9px;
  color: #E30012; /* 华测红 */
  font-weight: 800;
  margin-top: 4px;
}

.nav-menu {
  flex: 1;
  padding: 0 16px;
}

.menu-item {
  display: flex;
  align-items: center;
  padding: 16px 20px;
  margin-bottom: 8px;
  border-radius: 16px;
  cursor: pointer;
  color: #64748B;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  position: relative;
}

.icon-box {
  width: 32px;
  font-size: 18px;
  transition: transform 0.3s;
}

.label {
  font-size: 15px;
  font-weight: 500;
}

.menu-item:hover {
  background: #F8FAFC;
  color: #2A3F7A;
  transform: translateX(4px);
}

.menu-item.active {
  background: #2A3F7A;
  color: #FFFFFF;
  box-shadow: 0 12px 24px rgba(42, 63, 122, 0.2);
}

.active-indicator {
  position: absolute;
  right: 12px;
  width: 4px;
  height: 4px;
  background: #FFFFFF;
  border-radius: 50%;
}
</style>