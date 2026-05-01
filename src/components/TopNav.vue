<template>
  <header class="top-nav">
    <div class="search-section">
      <div class="search-input">
        <i class="fa-solid fa-magnifying-glass"></i>
        <input type="text" placeholder="搜索检测报告、委托单或客户信息..." />
      </div>
    </div>

    <div class="util-section">
      <div class="icon-btn">
        <i class="fa-regular fa-bell"></i>
        <span class="badge"></span>
      </div>
      <div class="icon-btn">
        <i class="fa-solid fa-gear"></i>
      </div>
      <div class="profile">
        <div class="info">
          <span class="role">高级审核员</span>
          <span class="name">华测工程师</span>
        </div>
        <div class="avatar">
          <i class="fa-solid fa-user-check"></i>
        </div>
      </div>
    </div>
  </header>
</template>

<style scoped>
.top-nav {
  height: 80px;
  background: rgba(255, 255, 255, 0.7);
  backdrop-filter: blur(20px);
  position: sticky;
  top: 0;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 40px;
  margin-left: 280px;
  z-index: 999;
  border-bottom: 1px solid rgba(42, 63, 122, 0.05);
}

.search-input {
  background: #F1F5F9;
  padding: 10px 24px;
  border-radius: 100px;
  display: flex;
  align-items: center;
  width: 400px;
  border: 1px solid transparent;
  transition: all 0.3s;
}

.search-input:focus-within {
  background: #FFFFFF;
  border-color: #2A3F7A;
  box-shadow: 0 0 0 4px rgba(42, 63, 122, 0.1);
}

.search-input i { color: #94A3B8; margin-right: 12px; }
.search-input input { border: none; background: none; outline: none; width: 100%; font-size: 14px; }

.util-section { display: flex; align-items: center; gap: 24px; }

.icon-btn {
  font-size: 20px;
  color: #64748B;
  cursor: pointer;
  position: relative;
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 12px;
  transition: 0.3s;
}

.icon-btn:hover { background: #F1F5F9; color: #2A3F7A; }

.badge {
  position: absolute;
  top: 8px;
  right: 8px;
  width: 8px;
  height: 8px;
  background: #E30012;
  border-radius: 50%;
  border: 2px solid #FFF;
}

.profile {
  display: flex;
  align-items: center;
  gap: 16px;
  padding-left: 24px;
  border-left: 2px solid #F1F5F9;
}

.info { display: flex; flex-direction: column; text-align: right; }
.role { font-size: 11px; color: #94A3B8; font-weight: 600; }
.name { font-size: 14px; color: #1E293B; font-weight: 700; }

.avatar {
  width: 44px;
  height: 44px;
  background: #2A3F7A;
  color: #FFF;
  border-radius: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 18px;
}
</style>