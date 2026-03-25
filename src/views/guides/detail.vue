<script setup lang="ts">
import { ref, onMounted } from "vue";
import { useRouter, useRoute } from "vue-router";
import { getGuideDetail } from "@/api/guide";
import type { Guide } from "@/types";

const router = useRouter();
const route = useRoute();

const loading = ref(false);
const guide = ref<Guide | null>(null);

const fetchDetail = async () => {
  loading.value = true;
  try {
    const id = parseInt(route.params.id as string);
    const res = await getGuideDetail(id);
    guide.value = res.data || res;
  } catch (error) {
    console.error("获取攻略详情失败:", error);
  } finally {
    loading.value = false;
  }
};

const auditStatusFormatter = (status: string) => {
  const map: Record<string, string> = {
    待审核: "待审核",
    已通过: "已通过",
    已拒绝: "已拒绝",
  };
  return map[status] || status;
};

const auditStatusTagType = (status: string) => {
  const map: Record<string, string> = {
    待审核: "warning",
    已通过: "success",
    已拒绝: "danger",
  };
  return map[status] || "info";
};

const statusFormatter = (status: number) => {
  return status === 1 ? "上架" : "下架";
};

onMounted(() => {
  fetchDetail();
});
</script>

<template>
  <div class="page-container">
    <el-card v-loading="loading" class="detail-card">
      <template #header>
        <div class="card-header">
          <span>攻略详情</span>
          <el-button @click="router.back()">返回</el-button>
        </div>
      </template>

      <div v-if="guide" class="guide-detail">
        <el-descriptions :column="2" border>
          <el-descriptions-item label="攻略ID">{{
            guide.id
          }}</el-descriptions-item>
          <el-descriptions-item label="标题">{{
            guide.title
          }}</el-descriptions-item>
          <el-descriptions-item label="作者">
            {{ guide.user?.nickname || "-" }}
          </el-descriptions-item>
          <el-descriptions-item label="作者手机号">
            {{ guide.user?.phone || "-" }}
          </el-descriptions-item>
          <el-descriptions-item label="审核状态">
            <el-tag :type="auditStatusTagType(guide.auditStatus)">
              {{ auditStatusFormatter(guide.auditStatus) }}
            </el-tag>
          </el-descriptions-item>
          <el-descriptions-item label="上架状态">
            <el-tag :type="guide.status === 1 ? 'success' : 'danger'">
              {{ statusFormatter(guide.status) }}
            </el-tag>
          </el-descriptions-item>
          <el-descriptions-item label="浏览量">{{
            guide.viewCount
          }}</el-descriptions-item>
          <el-descriptions-item label="点赞数">{{
            guide.likeCount
          }}</el-descriptions-item>
          <el-descriptions-item label="收藏数">{{
            guide.favoriteCount
          }}</el-descriptions-item>
          <el-descriptions-item label="评论数">{{
            guide.commentCount
          }}</el-descriptions-item>
          <el-descriptions-item label="是否推荐">
            <el-tag :type="guide.isRecommended ? 'success' : 'info'">
              {{ guide.isRecommended ? "是" : "否" }}
            </el-tag>
          </el-descriptions-item>
          <el-descriptions-item label="封面图" :span="2">
            <el-image v-if="guide.coverImage" :src="guide.coverImage" style="width: 200px" fit="cover"
              :preview-src-list="[guide.coverImage]" :preview-teleported="true" />
            <span v-else>-</span>
          </el-descriptions-item>
          <el-descriptions-item label="审核意见" :span="2">
            {{ guide.auditRemark || "-" }}
          </el-descriptions-item>
          <el-descriptions-item label="内容" :span="2">
            <div class="content" v-html="guide.content"></div>
          </el-descriptions-item>
          <el-descriptions-item label="创建时间" :span="2">
            {{ guide.createTime }}
          </el-descriptions-item>
          <el-descriptions-item label="更新时间" :span="2">
            {{ guide.updateTime }}
          </el-descriptions-item>
        </el-descriptions>
      </div>
    </el-card>
  </div>
</template>

<style scoped>
.page-container {
  padding: 24px;
  background: linear-gradient(135deg, #f8fafc 0%, #f1f5f9 100%);
  min-height: 100vh;
}

.detail-card {
  border-radius: 16px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.05);
  border: none;
  overflow: hidden;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.5);
}

.detail-card:hover {
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.08);
  transform: translateY(-2px);
}

:deep(.el-card__header) {
  padding: 20px 28px;
  background: rgba(255, 255, 255, 0.8);
  border-bottom: 1px solid rgba(226, 232, 240, 0.6);
  backdrop-filter: blur(4px);
  -webkit-backdrop-filter: blur(4px);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.card-header span {
  font-size: 20px;
  font-weight: 600;
  background: linear-gradient(135deg, #1e293b 0%, #334155 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  position: relative;
  padding-left: 20px;
  letter-spacing: 0.5px;
}

.card-header span::before {
  content: '';
  position: absolute;
  left: 0;
  top: 50%;
  transform: translateY(-50%);
  width: 6px;
  height: 24px;
  background: linear-gradient(135deg, #3b82f6, #8b5cf6);
  border-radius: 8px;
  box-shadow: 0 4px 10px rgba(59, 130, 246, 0.3);
}

.card-header .el-button {
  border-radius: 10px;
  padding: 10px 20px;
  font-weight: 500;
  background: linear-gradient(135deg, #f8fafc, #f1f5f9);
  border: 1px solid #e2e8f0;
  color: #475569;
  transition: all 0.3s;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.02);
}

.card-header .el-button:hover {
  background: linear-gradient(135deg, #f1f5f9, #e2e8f0);
  transform: translateY(-2px);
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.08);
  color: #1e293b;
  border-color: #cbd5e1;
}

.guide-detail {
  padding: 28px;
}

:deep(.el-descriptions) {
  --el-descriptions-table-border: #e9eef2;
  --el-descriptions-item-bordered-label-background: #f8fafc;
  border-radius: 14px;
  overflow: hidden;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.02);
}

:deep(.el-descriptions__header) {
  margin-bottom: 24px;
}

:deep(.el-descriptions__title) {
  font-size: 18px;
  font-weight: 600;
  background: linear-gradient(135deg, #1e293b, #475569);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  letter-spacing: 0.3px;
}

:deep(.el-descriptions__label) {
  width: 140px;
  padding: 18px 24px !important;
  background: linear-gradient(135deg, #f8fafc 0%, #f1f5f9 100%) !important;
  color: #475569 !important;
  font-weight: 600 !important;
  font-size: 14px;
  border-right: 1px solid #e9eef2 !important;
  letter-spacing: 0.3px;
  position: relative;
  transition: all 0.2s;
}

:deep(.el-descriptions__label::after) {
  content: '';
  position: absolute;
  right: -1px;
  top: 20%;
  height: 60%;
  width: 2px;
  background: linear-gradient(to bottom, transparent, #94a3b8, transparent);
  opacity: 0;
  transition: opacity 0.2s;
}

:deep(.el-descriptions__row:hover .el-descriptions__label::after) {
  opacity: 0.5;
}

:deep(.el-descriptions__content) {
  padding: 18px 24px !important;
  color: #1e293b !important;
  font-size: 14px;
  background-color: #ffffff;
  line-height: 1.6;
  font-weight: 450;
  transition: all 0.2s;
}

:deep(.el-descriptions__row) {
  transition: all 0.2s;
}

:deep(.el-descriptions__row:hover) {
  background-color: #fafbfc;
}

:deep(.el-descriptions__row:hover .el-descriptions__label) {
  background: linear-gradient(135deg, #f1f5f9 0%, #e9eef2 100%) !important;
}

:deep(.el-tag) {
  border-radius: 20px;
  padding: 6px 16px;
  font-size: 13px;
  font-weight: 500;
  border: none;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.05);
  letter-spacing: 0.3px;
  transition: all 0.3s;
}

:deep(.el-tag:hover) {
  transform: translateY(-1px);
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
}

:deep(.el-tag--success) {
  background: linear-gradient(135deg, #dcfce7 0%, #bbf7d0 100%);
  color: #166534;
  border: 1px solid rgba(34, 197, 94, 0.2);
}

:deep(.el-tag--danger) {
  background: linear-gradient(135deg, #fee2e2 0%, #fecaca 100%);
  color: #991b1b;
  border: 1px solid rgba(239, 68, 68, 0.2);
}

:deep(.el-tag--warning) {
  background: linear-gradient(135deg, #fef3c7 0%, #fde68a 100%);
  color: #92400e;
  border: 1px solid rgba(245, 158, 11, 0.2);
}

:deep(.el-tag--info) {
  background: linear-gradient(135deg, #f1f5f9 0%, #e2e8f0 100%);
  color: #475569;
  border: 1px solid rgba(100, 116, 139, 0.2);
}

:deep(.el-image) {
  border-radius: 12px;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.08);
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  cursor: zoom-in;
  border: 2px solid white;
  outline: 1px solid #e9eef2;
}

:deep(.el-image:hover) {
  transform: scale(1.02) translateY(-2px);
  box-shadow: 0 16px 32px rgba(0, 0, 0, 0.12);
  outline-color: #3b82f6;
}

/* 内容区域样式 */
.content {
  max-height: 500px;
  overflow-y: auto;
  line-height: 1.8;
  font-size: 14px;
  color: #334155;
  padding: 16px;
  background: #f8fafc;
  border-radius: 12px;
  border: 1px solid #e9eef2;
  scroll-behavior: smooth;
}

.content::-webkit-scrollbar {
  width: 8px;
  height: 8px;
}

.content::-webkit-scrollbar-thumb {
  background: linear-gradient(135deg, #cbd5e1, #94a3b8);
  border-radius: 20px;
  border: 2px solid #f1f5f9;
}

.content::-webkit-scrollbar-thumb:hover {
  background: linear-gradient(135deg, #94a3b8, #64748b);
}

.content::-webkit-scrollbar-track {
  background: #f1f5f9;
  border-radius: 20px;
}

/* 数值高亮 */
:deep(.el-descriptions__content) span:contains('¥'),
:deep(.el-descriptions__content) .number {
  color: #3b82f6;
  font-weight: 600;
  font-size: 15px;
  background: linear-gradient(135deg, #3b82f6, #8b5cf6);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

/* 作者信息特殊样式 */
:deep(.el-descriptions__content:has(+ .el-descriptions__label:contains('作者'))) {
  font-weight: 500;
  color: #3b82f6;
}

/* 响应式优化 */
@media screen and (max-width: 768px) {
  .page-container {
    padding: 16px;
  }

  :deep(.el-card__header) {
    padding: 16px 20px;
  }

  .card-header span {
    font-size: 18px;
    padding-left: 16px;
  }

  .card-header span::before {
    width: 4px;
    height: 20px;
  }

  .guide-detail {
    padding: 16px;
  }

  :deep(.el-descriptions__label) {
    width: 100px !important;
    padding: 14px 16px !important;
  }

  :deep(.el-descriptions__content) {
    padding: 14px 16px !important;
  }

  :deep(.el-image) {
    width: 150px !important;
  }

  .content {
    max-height: 350px;
    padding: 12px;
  }
}

/* 添加一些动画效果 */
@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(10px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.guide-detail {
  animation: fadeIn 0.5s ease-out;
}

/* 美化数字显示 */
:deep(.el-descriptions__content) {
  & when (contains({
        {
        guide.viewCount
      }

    })) {
  font-feature-settings: "tnum";
}
}

/* 卡片内分割线优化 */
:deep(.el-descriptions__cell) {
  transition: background-color 0.3s;
}

/* 表格边框圆角 */
:deep(.el-descriptions__body) {
  border-radius: 14px;
  overflow: hidden;
}
</style>
