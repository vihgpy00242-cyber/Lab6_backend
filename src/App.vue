<template>
  <div id="app">
    <nav class="navbar navbar-expand-lg navbar-light bg-light mb-4">
      <div class="container">
        <span class="navbar-brand">LAB 6 - VUEJS</span>
        <div class="collapse navbar-collapse">
          <ul class="navbar-nav me-auto mb-2 mb-lg-0">
            <li class="nav-item">
              <a class="nav-link" href="#" @click.prevent="currentBai = 'Bai1'">Bài 1 (Xếp loại)</a>
            </li>
            <li class="nav-item">
              <a class="nav-link" href="#" @click.prevent="currentBai = 'Bai2'">Bài 2 (Xác định Mùa)</a>
            </li>
            <li class="nav-item">
              <a class="nav-link" href="#" @click.prevent="currentBai = 'Bai3'">Bài 3 (List Bài viết)</a>
            </li>
            <li class="nav-item">
              <a class="nav-link" href="#" @click.prevent="currentBai = 'Bai4'">Bài 4 (CRUD Học sinh)</a>
            </li>
          </ul>
        </div>
      </div>
    </nav>
    
    <div class="container">
      <Bai1 v-if="currentBai === 'Bai1'" />
      <Bai2 v-else-if="currentBai === 'Bai2'" />
      <Bai3 v-else-if="currentBai === 'Bai3'" />
      <Bai4 v-else-if="currentBai === 'Bai4'" />
      
      <div v-else class="text-center mt-5">
        <h2>Chào mừng đến với Lab 6</h2>
        <p>Chọn một bài tập từ thanh điều hướng ở trên để bắt đầu.</p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';

// 1. Import các component bài tập
import Bai1 from './components/Bai1.vue';
import Bai2 from './components/Bai2.vue';
import Bai3 from './components/Bai3.vue';
import Bai4 from './components/Bai4.vue';

// 2. Khai báo biến trạng thái để quản lý component nào đang hiển thị
// Giá trị ban đầu là null hoặc một thông báo chào mừng
const currentBai = ref(null); 
</script>

<style scoped>
/* 1. Thiết lập CSS cơ bản cho ứng dụng */
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  color: #2c3e50;
  min-height: 100vh; /* Đảm bảo chiều cao tối thiểu để body có thể co giãn */
  background-color: #f8f9fa; /* Màu nền nhẹ cho toàn bộ ứng dụng */
}

/* 2. Tùy chỉnh cho Thanh điều hướng (Navbar) */
.navbar {
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1); /* Tạo hiệu ứng đổ bóng */
}

.navbar-brand {
  font-weight: bold;
  color: #007bff !important; /* Màu xanh nổi bật */
}

.nav-link {
  cursor: pointer;
  padding: 0.5rem 1rem;
  border-radius: 5px;
  transition: background-color 0.3s ease;
  color: #343a40 !important; /* Màu chữ mặc định */
}

.nav-link:hover {
  background-color: #e9ecef; /* Màu nền khi hover */
  color: #000 !important;
}

/* 3. Tùy chỉnh cho nội dung chính */
.container {
  padding-top: 20px;
  padding-bottom: 50px;
}

/* 4. Tùy chỉnh cho thông báo chào mừng */
.text-center {
    padding: 50px;
    border: 1px dashed #ced4da;
    border-radius: 8px;
    background-color: #fff;
    margin-top: 20px;
}
</style>