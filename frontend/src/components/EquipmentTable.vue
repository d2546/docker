<template>
    <div class="container py-5">
  
      <div class="text-center mb-4">
        <h1 class="fw-bold text-primary">📋 ระบบรายการเบิกอุปกรณ์</h1>
        <p class="text-muted">ข้อมูลอัปเดตล่าสุดจากระบบงาน</p>
      </div>
  
      <div class="card shadow-lg border-0 rounded-4">
        <div class="card-body p-4">
  
          <div class="d-flex justify-content-between align-items-center mb-3">
            <h5 class="mb-0 fw-bold">รายการล่าสุด</h5>
            <button class="btn btn-primary shadow-sm" @click="fetchData" :disabled="loading">
              <span v-if="loading" class="spinner-border spinner-border-sm me-2"></span>
              🔄 โหลดข้อมูล
            </button>
          </div>
  
          <div v-if="loading" class="text-center my-5">
            <div class="spinner-border text-primary"></div>
            <p class="mt-2 text-secondary">กำลังดึงข้อมูล...</p>
          </div>
  
          <div class="table-responsive" v-else-if="equipment.length">
            <table class="table table-hover align-middle">
              <thead class="table-primary text-center">
                <tr>
                  <th style="width: 5%">#</th>
                  <th style="width: 20%">ชื่อ-นามสกุล</th>
                  <th style="width: 15%">แผนก</th>
                  <th style="width: 25%">รายการอุปกรณ์</th>
                  <th style="width: 10%">จำนวน</th>
                  <th style="width: 25%">วัน-เวลาที่เบิก</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="(item, index) in equipment" :key="index">
                  <td class="text-center fw-bold">{{ index + 1 }}</td>
                  <td>{{ item["  ชื่อ–นามสกุล  "] }}</td>
                  <td class="text-center">
                    <span class="badge bg-info text-dark">{{ item["  แผนก  "] }}</span>
                  </td>
                  <td>{{ item["  รายการอุปกรณ์  "] }}</td>
                  <td class="text-center">
                    <span class="fw-bold">{{ item["  จำนวนที่เบิก  "] }}</span>
                  </td>
                  <td class="text-center small text-muted">
                    {{ item["  วันที่เบิก  "] }} <br>
                    <span class="text-primary">{{ item["ประทับเวลา"] }}</span>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>
  
          <div v-else class="text-center text-muted py-5">
            <div class="display-1 mb-3">📭</div>
            <h5>ไม่พบข้อมูลในระบบ</h5>
          </div>
        </div>
      </div>
    </div>
  </template>
  
  <script setup>
  import { ref, onMounted } from 'vue'
  
  const equipment = ref([])
  const loading = ref(false)
  
  const fetchData = async () => {
    loading.value = true
    try {
      const response = await fetch('http://localhost:5678/webhook/get-equipment')
      const data = await response.json()
      
      // ตรวจสอบว่าเป็น Array หรือไม่ก่อนใช้งาน
      equipment.value = Array.isArray(data) ? data : []
      console.log('Data loaded successfully')
    } catch (error) {
      console.error('Error:', error)
      alert('ไม่สามารถเชื่อมต่อกับ Server ได้')
    } finally {
      loading.value = false
    }
  }
  
  onMounted(() => {
    fetchData()
  })
  </script>
  
  <style scoped>
  body {
    background-color: #f8f9fa;
  }
  .table thead th {
    border: none;
    font-weight: 600;
  }
  .badge {
    font-weight: 500;
  }
  </style>