<template>
  <div class="container mt-5">
    <h1 class="text-center">Kiến thức sức khỏe cộng đồng</h1>
    <div class="row">
      <div class="col-sm-4 mb-4" v-for="(item, index) in items" :key="index">
        <div class="card">
          <img :src="item.image" class="img-fluid" :alt="item.title" /> 
          <div class="card-body">
            <h3 class="card-title">{{ item.title }}</h3>
            <p class="card-text">{{ item.content }}</p>
            <button class="btn btn-info">Xem chi tiết</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
// ⚠️ IMPORT CÁC TỆP ẢNH TỪ THƯ MỤC assets
import anh1 from '../assets/anh1.jpg';
import anh2 from '../assets/anh2.jpg';
import anh3 from '../assets/anh3.jpeg'; // Chú ý đuôi .jpeg

// Khai báo mảng dữ liệu cho các bài viết, sử dụng biến đã import
const items = ref([
  {
    // Gán biến import vào thuộc tính 'image'
    image: anh1, 
    title: '8 loại rau củ quả giàu canxi',
    content: 'Canxi là khoáng chất cần thiết đối với cơ thể người. Có nhiều cách để bổ sung canxi, trong đó bổ sung qua đường ăn uống là cách tốt nhất. Có 8 loại rau củ giàu canxi...'
  },
  {
    image: anh2,
    title: 'Các loại gia vị tốt cho sức khỏe',
    content: 'Một số loại gia vị cung cấp nhiều polyphenol chống oxy hóa cao hơn các loại gia vị quen thuộc khác. Với một lượng nhỏ các món ăn đã thêm hương thơm và vị hấp dẫn...'
  },
  {
    image: anh3, // Gán biến import vào thuộc tính 'image'
    title: '9 loại đậu bổ dưỡng nên dùng nhiều',
    content: 'Đậu làng, đậu nành, đậu phộng, đậu Hà Lan giàu chất xơ, protein cùng nhiều vitamin và khoáng chất giúp giảm lượng đường trang màu, tốt cho tim...'
  }
]);
</script>