<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { useRouter, useRoute } from 'vue-router'
import { getAttractionDetail, getAttractionTickets } from '@/api/attraction'
import type { Attraction, TicketType } from '@/types'

const router = useRouter()
const route = useRoute()

const loading = ref(false)
const attraction = ref<Attraction | null>(null)
const tickets = ref<TicketType[]>([])

const fetchDetail = async () => {
  loading.value = true
  try {
    const id = parseInt(route.params.id as string)
    const [attractionRes, ticketsRes] = await Promise.all([
      getAttractionDetail(id),
      getAttractionTickets(id)
    ])
    attraction.value = attractionRes.data
    tickets.value = ticketsRes.data
  } catch (error) {
    console.error('获取景点详情失败:', error)
  } finally {
    loading.value = false
  }
}

const statusFormatter = (status: number) => {
  return status === 1 ? '上线' : '下线'
}

onMounted(() => {
  fetchDetail()
})
</script>

<template>
  <div class="page-container">
    <el-card v-loading="loading" class="detail-card">
      <template #header>
        <div class="card-header">
          <span>景点详情</span>
          <el-button @click="router.back()">返回</el-button>
        </div>
      </template>

      <div v-if="attraction" class="attraction-detail">
        <el-descriptions :column="2" border>
          <el-descriptions-item label="景点ID">{{ attraction.id }}</el-descriptions-item>
          <el-descriptions-item label="景点名称">{{ attraction.name }}</el-descriptions-item>
          <el-descriptions-item label="分类">{{ attraction.category }}</el-descriptions-item>
          <el-descriptions-item label="状态">
            <el-tag :type="attraction.status === 1 ? 'success' : 'danger'">
              {{ statusFormatter(attraction.status) }}
            </el-tag>
          </el-descriptions-item>
          <el-descriptions-item label="最低价格">
            ¥{{ attraction.minPrice }}
          </el-descriptions-item>
          <el-descriptions-item label="评分">{{ attraction.rating }}</el-descriptions-item>
          <el-descriptions-item label="浏览量">{{ attraction.viewCount }}</el-descriptions-item>
          <el-descriptions-item label="预订量">{{ attraction.bookingCount }}</el-descriptions-item>
          <el-descriptions-item label="地址" :span="2">
            {{ attraction.address }}
          </el-descriptions-item>
          <!-- <el-descriptions-item label="经度">{{ attraction.longitude }}</el-descriptions-item>
          <el-descriptions-item label="纬度">{{ attraction.latitude }}</el-descriptions-item> -->
          <el-descriptions-item label="联系电话" :span="2">
            {{ attraction.phone }}
          </el-descriptions-item>
          <el-descriptions-item label="开放时间" :span="2">
            {{ attraction.openTime }}
          </el-descriptions-item>
          <el-descriptions-item label="标签" :span="2">
            {{ attraction.tags }}
          </el-descriptions-item>
          <el-descriptions-item label="封面图" :span="2">
            <el-image v-if="attraction.coverImage" :src="attraction.coverImage" style="width: 200px" fit="cover"
              :preview-src-list="[attraction.coverImage]" :preview-teleported="true" />
            <span v-else>-</span>
          </el-descriptions-item>
          <el-descriptions-item label="介绍" :span="2">
            {{ attraction.description }}
          </el-descriptions-item>
          <el-descriptions-item label="注意事项" :span="2">
            {{ attraction.notes }}
          </el-descriptions-item>
          <el-descriptions-item label="创建时间" :span="2">
            {{ attraction.createTime }}
          </el-descriptions-item>
          <el-descriptions-item label="更新时间" :span="2">
            {{ attraction.updateTime }}
          </el-descriptions-item>
        </el-descriptions>
      </div>
    </el-card>

    <el-card class="tickets-card">
      <template #header>
        <div class="card-header">
          <span>门票类型</span>
        </div>
      </template>

      <el-table :data="tickets" stripe>
        <el-table-column prop="id" label="ID" width="60" />
        <el-table-column prop="name" label="门票名称" />
        <el-table-column prop="description" label="描述" />
        <el-table-column prop="price" label="价格" width="100">
          <template #default="{ row }">
            ¥{{ row.price }}
          </template>
        </el-table-column>
        <el-table-column prop="stock" label="库存" width="80" />
        <el-table-column prop="status" label="状态" width="80">
          <template #default="{ row }">
            <el-tag :type="row.status === 1 ? 'success' : 'danger'">
              {{ row.status === 1 ? '上架' : '下架' }}
            </el-tag>
          </template>
        </el-table-column>
        <el-table-column prop="sort" label="排序" width="80" />
      </el-table>
    </el-card>
  </div>
</template>

<style scoped>
.page-container {
  padding: 24px;
  background-color: #f5f7fa;
  min-height: 100vh;
}

/* 卡片基础样式 */
.detail-card,
.tickets-card {
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
  border: none;
  transition: all 0.3s ease;
  margin-bottom: 24px;
}

.detail-card:hover,
.tickets-card:hover {
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.08);
}

/* 卡片头部样式 */
:deep(.el-card__header) {
  padding: 18px 24px;
  border-bottom: 1px solid #f0f2f5;
  background: linear-gradient(to right, #ffffff, #fafbfc);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.card-header span {
  font-size: 18px;
  font-weight: 600;
  color: #1e293b;
  position: relative;
  padding-left: 12px;
}

.card-header span::before {
  content: '';
  position: absolute;
  left: 0;
  top: 50%;
  transform: translateY(-50%);
  width: 4px;
  height: 20px;
  background: linear-gradient(135deg, #409eff 0%, #79bbff 100%);
  border-radius: 4px;
}

.card-header .el-button {
  border-radius: 8px;
  padding: 8px 16px;
  transition: all 0.3s;
}

.card-header .el-button:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(64, 158, 255, 0.3);
}

/* 内容区域 */
.attraction-detail {
  padding: 24px;
}

/* 描述列表样式 */
:deep(.el-descriptions) {
  --el-descriptions-table-border: #e9eef2;
  --el-descriptions-item-bordered-label-background: #f8fafc;
}

:deep(.el-descriptions__header) {
  margin-bottom: 20px;
}

:deep(.el-descriptions__title) {
  font-size: 16px;
  font-weight: 600;
  color: #334155;
}

:deep(.el-descriptions__label) {
  width: 140px;
  padding: 16px 20px !important;
  background-color: #f8fafc !important;
  color: #475569 !important;
  font-weight: 500 !important;
  font-size: 14px;
  border-right: 1px solid #e9eef2 !important;
}

:deep(.el-descriptions__content) {
  padding: 16px 20px !important;
  color: #1e293b !important;
  font-size: 14px;
  background-color: #ffffff;
}

/* 标签样式 */
:deep(.el-tag) {
  border-radius: 6px;
  padding: 4px 10px;
  font-size: 13px;
  font-weight: 500;
  border: none;
}

:deep(.el-tag--success) {
  background: linear-gradient(135deg, #e1f7e3 0%, #d1f0d5 100%);
  color: #2e7d32;
}

:deep(.el-tag--danger) {
  background: linear-gradient(135deg, #ffe8e8 0%, #ffd9d9 100%);
  color: #c62828;
}

/* 图片样式 */
:deep(.el-image) {
  border-radius: 10px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
  transition: transform 0.3s ease;
  cursor: zoom-in;
  border: 1px solid #f0f2f5;
}

:deep(.el-image:hover) {
  transform: scale(1.02);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.12);
}

/* 价格文字 */
:deep(.el-descriptions__content) span:contains('¥') {
  color: #f97316;
  font-weight: 600;
  font-size: 16px;
}

/* 表格样式 */
:deep(.el-table) {
  border-radius: 10px;
  overflow: hidden;
  border: 1px solid #e9eef2;
}

:deep(.el-table th) {
  background: linear-gradient(to bottom, #f8fafc, #f1f5f9) !important;
  color: #475569 !important;
  font-weight: 600 !important;
  font-size: 14px;
  padding: 14px 0 !important;
}

:deep(.el-table td) {
  padding: 12px 0 !important;
  color: #334155;
}

:deep(.el-table--striped) .el-table__row.striped-row {
  background-color: #fafbfc;
}

:deep(.el-table__row:hover) {
  background-color: #f0f7ff !important;
}

/* 门票卡片中的标签样式 */
.tickets-card :deep(.el-tag) {
  border-radius: 4px;
  padding: 2px 8px;
}

/* 响应式 */
@media screen and (max-width: 768px) {
  .page-container {
    padding: 16px;
  }

  :deep(.el-card__header) {
    padding: 14px 16px;
  }

  .card-header span {
    font-size: 16px;
    padding-left: 10px;
  }

  .attraction-detail {
    padding: 16px;
  }

  :deep(.el-descriptions__label) {
    width: 100px !important;
    padding: 12px !important;
  }

  :deep(.el-descriptions__content) {
    padding: 12px !important;
  }

  :deep(.el-image) {
    width: 150px !important;
  }
}

/* 美化滚动条 */
:deep(.el-table__body-wrapper::-webkit-scrollbar) {
  width: 8px;
  height: 8px;
}

:deep(.el-table__body-wrapper::-webkit-scrollbar-thumb) {
  background: #cbd5e1;
  border-radius: 4px;
}

:deep(.el-table__body-wrapper::-webkit-scrollbar-thumb:hover) {
  background: #94a3b8;
}

:deep(.el-table__body-wrapper::-webkit-scrollbar-track) {
  background: #f1f5f9;
}

/* 分割线 */
:deep(.el-descriptions__cell) {
  transition: background-color 0.6s;
}

:deep(.el-descriptions__row:hover .el-descriptions__label) {
  background-color: #f1f5f9 !important;
}

:deep(.el-descriptions__row:hover .el-descriptions__content) {
  background-color: #fafbfc !important;
}

/* 门票卡片头部间距 */
.tickets-card {
  margin-top: 24px;
}

/* 卡片内容间距 */
.attraction-detail>*:last-child {
  margin-bottom: 0;
}
</style>
