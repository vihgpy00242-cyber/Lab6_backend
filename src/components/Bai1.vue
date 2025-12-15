<template>
  <div>
    <h3>Nhập điểm của bạn:</h3>
    <input type="number" v-model.number="dtb" min="0" max="10" />
    <p v-if="dtb < 5.0" style="color: red">Xếp loại: Yếu</p>
    <p v-else-if="dtb < 6.5" style="color: orange">Xếp loại: Trung bình</p>
    <p v-else-if="dtb < 8.0" style="color: blue">Xếp loại: Khá</p>
    <p v-else-if="dtb < 9.0" style="color: green">Xếp loại: Giỏi</p>
    <p v-else-if="dtb >= 9.0" style="color: purple">Xếp loại: Xuất sắc</p>
    </div>
</template>

<script setup>
import { ref } from 'vue';
const dtb = ref(null); // Khởi tạo điểm trung bình
</script>