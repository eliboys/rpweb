<template>
  <div class="ticket-management">
    <el-card class="main-card" shadow="hover">
      <template #header>
        <div class="card-header">
          <span class="header-title">门票管理</span>
          <el-button type="primary" @click="handleCreate" :icon="Plus">新增门票类型</el-button>
        </div>
      </template>

      <!-- 搜索区域 - 优化布局 -->
      <div class="search-wrapper">
        <el-form :inline="true" :model="searchForm" class="search-form">
          <el-form-item label="门票名称">
            <el-input v-model="searchForm.name" placeholder="请输入门票名称" clearable />
          </el-form-item>
          <el-form-item label="所属景点">
            <el-select v-model="searchForm.attractionId" placeholder="请选择景点" clearable filterable>
              <el-option v-for="attraction in attractions" :key="attraction.id" :label="attraction.name"
                :value="attraction.id" />
            </el-select>
          </el-form-item>
          <el-form-item label="状态">
            <el-select v-model="searchForm.status" placeholder="请选择状态" clearable style="width: 120px">
              <el-option label="上架" :value="1" />
              <el-option label="下架" :value="0" />
            </el-select>
          </el-form-item>
          <el-form-item>
            <el-button type="primary" @click="handleSearch" :icon="Search">搜索</el-button>
            <el-button @click="handleReset" :icon="Refresh">重置</el-button>
          </el-form-item>
        </el-form>
      </div>

      <!-- 统计信息 -->
      <div class="stats-wrapper">
        <el-row :gutter="20">
          <el-col :span="6">
            <div class="stat-item">
              <div class="stat-label">总门票数</div>
              <div class="stat-value">{{ pagination.total }}</div>
            </div>
          </el-col>
          <el-col :span="6">
            <div class="stat-item">
              <div class="stat-label">已上架</div>
              <div class="stat-value success-color">{{ onlineCount }}</div>
            </div>
          </el-col>
          <el-col :span="6">
            <div class="stat-item">
              <div class="stat-label">已下架</div>
              <div class="stat-value danger-color">{{ offlineCount }}</div>
            </div>
          </el-col>
          <el-col :span="6">
            <div class="stat-item">
              <div class="stat-label">低库存(&lt;10)</div>
              <div class="stat-value warning-color">{{ lowStockCount }}</div>
            </div>
          </el-col>
        </el-row>
      </div>

      <!-- 表格 - 增加操作栏宽度和间距 -->
      <el-table :data="ticketList" stripe style="width: 100%" v-loading="loading" border>
        <el-table-column prop="id" label="ID" width="70" align="center" />
        <el-table-column prop="name" label="门票名称" min-width="140" show-overflow-tooltip />
        <el-table-column prop="attractionName" label="所属景点" min-width="140" show-overflow-tooltip />
        <el-table-column prop="description" label="描述" min-width="200" show-overflow-tooltip />
        <el-table-column prop="price" label="价格" width="100" align="center">
          <template #default="{ row }">
            <span class="price-text">¥{{ row.price.toFixed(2) }}</span>
          </template>
        </el-table-column>
        <el-table-column prop="stock" label="库存" width="100" align="center">
          <template #default="{ row }">
            <el-tag :type="row.stock > 10 ? 'success' : row.stock > 0 ? 'warning' : 'danger'" effect="light" round>
              {{ row.stock }}
            </el-tag>
          </template>
        </el-table-column>
        <el-table-column prop="status" label="状态" width="90" align="center">
          <template #default="{ row }">
            <el-tag :type="row.status === 1 ? 'success' : 'info'" effect="dark" size="small">
              {{ row.status === 1 ? "上架" : "下架" }}
            </el-tag>
          </template>
        </el-table-column>
        <el-table-column prop="sort" label="排序" width="70" align="center" />
        <el-table-column prop="createTime" label="创建时间" width="160" align="center" />
        <el-table-column label="操作" width="350" fixed="right" align="center">
          <template #default="{ row }">
            <el-button size="small" type="primary" plain @click="handleEdit(row)" :icon="Edit">编辑</el-button>
            <el-button size="small" :type="row.status === 1 ? 'warning' : 'success'" plain @click="toggleStatus(row)">
              {{ row.status === 1 ? "下架" : "上架" }}
            </el-button>
            <el-button size="small" type="success" plain @click="adjustStock(row)" :icon="Edit">
              调库存
            </el-button>
            <el-button size="small" type="danger" plain @click="handleDelete(row)" :icon="Edit">删除</el-button>
          </template>
        </el-table-column>
      </el-table>

      <!-- 分页 - 增加边距 -->
      <div class="pagination-wrapper">
        <el-pagination :current-page="pagination.page" :page-size="pagination.size" :page-sizes="[10, 20, 50, 100]"
          :total="pagination.total" layout="total, sizes, prev, pager, next, jumper" @size-change="handleSizeChange"
          @current-change="handleCurrentChange" background />
      </div>
    </el-card>

    <!-- 编辑弹窗 - 优化样式 -->
    <el-dialog :title="dialogTitle" v-model="dialogVisible" width="600px" destroy-on-close>
      <el-form :model="form" :rules="formRules" ref="formRef" label-width="100px" class="dialog-form">
        <el-form-item label="门票名称" prop="name">
          <el-input v-model="form.name" placeholder="请输入门票名称" />
        </el-form-item>
        <el-form-item label="所属景点" prop="attractionId">
          <el-select v-model="form.attractionId" placeholder="请选择所属景点" style="width: 100%" filterable>
            <el-option v-for="attraction in attractions" :key="attraction.id" :label="attraction.name"
              :value="attraction.id" />
          </el-select>
        </el-form-item>
        <el-form-item label="描述">
          <el-input v-model="form.description" type="textarea" :rows="3" placeholder="请输入门票描述" />
        </el-form-item>
        <el-row :gutter="20">
          <el-col :span="12">
            <el-form-item label="价格" prop="price" label-width="60px">
              <el-input-number v-model="form.price" :min="0" :step="0.1" :precision="2" placeholder="价格"
                style="width: 100%" />
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item label="库存" prop="stock" label-width="60px">
              <el-input-number v-model="form.stock" :min="0" placeholder="数量" style="width: 100%" />
            </el-form-item>
          </el-col>
        </el-row>
        <el-row :gutter="20">
          <el-col :span="12">
            <el-form-item label="状态" prop="status" label-width="60px">
              <el-radio-group v-model="form.status">
                <el-radio-button :label="1">上架</el-radio-button>
                <el-radio-button :label="0">下架</el-radio-button>
              </el-radio-group>
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item label="排序" label-width="60px">
              <el-input-number v-model="form.sort" :min="0" placeholder="排序值" style="width: 100%" />
            </el-form-item>
          </el-col>
        </el-row>
      </el-form>
      <template #footer>
        <div class="dialog-footer">
          <el-button @click="dialogVisible = false" :icon="Close">取消</el-button>
          <el-button type="primary" @click="handleSubmit" :loading="submitting" :icon="Check">确定</el-button>
        </div>
      </template>
    </el-dialog>

    <!-- 库存调整弹窗 - 优化样式 -->
    <el-dialog title="调整库存" v-model="stockDialogVisible" width="450px" destroy-on-close>
      <el-form :model="stockForm" label-width="90px" class="dialog-form">
        <el-form-item label="门票名称">
          <el-input v-model="stockForm.name" disabled />
        </el-form-item>
        <el-form-item label="当前库存">
          <el-input-number v-model="stockForm.currentStock" disabled style="width: 100%" />
        </el-form-item>
        <el-form-item label="调整数量">
          <el-input-number v-model="stockForm.adjustment" :min="-stockForm.currentStock" :max="10000"
            style="width: 100%" />
          <div class="adjust-hint">正数增加，负数减少</div>
        </el-form-item>
        <el-form-item label="备注">
          <el-input v-model="stockForm.remark" type="textarea" :rows="3" placeholder="可选，填写调整原因" />
        </el-form-item>
      </el-form>
      <template #footer>
        <div class="dialog-footer">
          <el-button @click="stockDialogVisible = false" :icon="Close">取消</el-button>
          <el-button type="primary" @click="handleStockSubmit" :loading="stockSubmitting" :icon="Check">确定</el-button>
        </div>
      </template>
    </el-dialog>
  </div>
</template>

<script setup lang="ts">
import { ref, reactive, onMounted, computed } from "vue";
import { ElMessage, ElMessageBox } from "element-plus";
import { Plus, Search, Refresh, Edit, Close, Check } from '@element-plus/icons-vue'
import {
  getAllTicketTypes,
  createTicketType,
  updateTicketType,
  deleteTicketType,
  updateTicketTypeStatus,
  updateTicketStock,
} from "@/api/ticket";
import { getAttractionList } from "@/api/attraction";

// 响应式数据
const loading = ref(false);
const dialogVisible = ref(false);
const stockDialogVisible = ref(false);
const submitting = ref(false);
const stockSubmitting = ref(false);
const formRef = ref();

// 表单数据
const form = reactive({
  id: undefined,
  name: "",
  attractionId: undefined,
  description: "",
  price: 0,
  stock: 0,
  status: 1,
  sort: 0,
});

// 库存调整表单
const stockForm = reactive({
  id: 0,
  name: "",
  currentStock: 0,
  adjustment: 0,
  remark: "",
});

// 搜索表单
const searchForm = reactive({
  name: "",
  attractionId: undefined,
  status: undefined,
});

// 分页数据
const pagination = reactive({
  page: 1,
  size: 10,
  total: 0,
});

// 其他数据
const ticketList = ref<any[]>([]);
const attractions = ref<any[]>([]);
const dialogTitle = computed(() => (form.id ? "编辑门票类型" : "新增门票类型"));

// 统计计算属性
const onlineCount = computed(() => {
  return ticketList.value.filter(t => t.status === 1).length
})

const offlineCount = computed(() => {
  return ticketList.value.filter(t => t.status === 0).length
})

const lowStockCount = computed(() => {
  return ticketList.value.filter(t => t.stock < 10).length
})

// 表单验证规则
const formRules = {
  name: [
    { required: true, message: "请输入门票名称", trigger: "blur" },
    {
      min: 1,
      max: 50,
      message: "门票名称长度应在1-50个字符之间",
      trigger: "blur",
    },
  ],
  attractionId: [
    { required: true, message: "请选择所属景点", trigger: "change" },
  ],
  price: [
    { required: true, message: "请输入价格", trigger: "blur" },
    { type: "number", min: 0, message: "价格不能小于0", trigger: "blur" },
  ],
  stock: [
    { required: true, message: "请输入库存数量", trigger: "blur" },
    { type: "number", min: 0, message: "库存不能小于0", trigger: "blur" },
  ],
  status: [{ required: true, message: "请选择状态", trigger: "change" }],
};

// 获取门票列表
const fetchTicketList = async () => {
  loading.value = true;
  try {
    // 当前getAllTicketTypes API不支持分页和搜索参数，我们先获取全部数据再进行前端过滤
    const response = await getAllTicketTypes();
    let allTickets = response.data || [];

    // 根据搜索条件过滤数据
    if (searchForm.name) {
      allTickets = allTickets.filter((ticket) =>
        ticket.name.includes(searchForm.name)
      );
    }
    if (searchForm.attractionId) {
      allTickets = allTickets.filter(
        (ticket) => ticket.attractionId === searchForm.attractionId
      );
    }
    if (searchForm.status !== undefined) {
      allTickets = allTickets.filter(
        (ticket) => ticket.status === searchForm.status
      );
    }

    // 计算分页数据
    const startIndex = (pagination.page - 1) * pagination.size;
    const endIndex = startIndex + pagination.size;
    ticketList.value = allTickets.slice(startIndex, endIndex);
    pagination.total = allTickets.length;
  } catch (error) {
    console.error("获取门票列表失败:", error);
    ElMessage.error("获取门票列表失败");
  } finally {
    loading.value = false;
  }
};

// 获取景点列表
const fetchAttractions = async () => {
  try {
    const response = await getAttractionList({ page: 0, size: 100 });
    attractions.value = response.data?.content || [];
  } catch (error) {
    console.error("获取景点列表失败:", error);
    ElMessage.error("获取景点列表失败");
  }
};

// 处理搜索
const handleSearch = () => {
  pagination.page = 1;
  fetchTicketList();
};

// 处理重置
const handleReset = () => {
  Object.assign(searchForm, {
    name: "",
    attractionId: undefined,
    status: undefined,
  });
  pagination.page = 1;
  fetchTicketList();
};

// 处理分页大小变化
const handleSizeChange = (size: number) => {
  pagination.size = size;
  pagination.page = 1;
  fetchTicketList();
};

// 处理当前页变化
const handleCurrentChange = (page: number) => {
  pagination.page = page;
  fetchTicketList();
};

// 新增门票
const handleCreate = () => {
  Object.assign(form, {
    id: undefined,
    name: "",
    attractionId: undefined,
    description: "",
    price: 0,
    stock: 0,
    status: 1,
    sort: 0,
  });
  dialogVisible.value = true;
};

// 编辑门票
const handleEdit = (row: any) => {
  Object.assign(form, { ...row });
  dialogVisible.value = true;
};

// 提交表单
const handleSubmit = async () => {
  if (!formRef.value) return;

  try {
    await formRef.value.validate();
    submitting.value = true;

    if (form.id) {
      // 更新门票
      await updateTicketType(form.id, {
        name: form.name,
        attractionId: form.attractionId,
        description: form.description,
        price: form.price,
        stock: form.stock,
        status: form.status,
        sort: form.sort,
      });
      ElMessage.success("更新门票成功");
    } else {
      // 创建门票
      await createTicketType({
        name: form.name,
        attractionId: form.attractionId,
        description: form.description,
        price: form.price,
        stock: form.stock,
        status: form.status,
        sort: form.sort,
      });
      ElMessage.success("创建门票成功");
    }

    dialogVisible.value = false;
    fetchTicketList();
  } catch (error) {
    console.error("提交失败:", error);
    ElMessage.error("提交失败");
  } finally {
    submitting.value = false;
  }
};

// 删除门票
const handleDelete = async (row: any) => {
  try {
    await ElMessageBox.confirm(`确定要删除门票 "${row.name}" 吗？删除后不可恢复。`, "提示", {
      confirmButtonText: "确定",
      cancelButtonText: "取消",
      type: "warning",
    });

    await deleteTicketType(row.id);
    ElMessage.success("删除成功");
    fetchTicketList();
  } catch (error) {
    if (error !== "cancel") {
      console.error("删除失败:", error);
      ElMessage.error("删除失败");
    }
  }
};

// 切换状态
const toggleStatus = async (row: any) => {
  try {
    const newStatus = row.status === 1 ? 0 : 1;
    await updateTicketTypeStatus(row.id, newStatus);
    ElMessage.success(`${row.status === 1 ? "下架" : "上架"}成功`);
    fetchTicketList();
  } catch (error) {
    console.error("状态切换失败:", error);
    ElMessage.error("状态切换失败");
  }
};

// 调整库存
const adjustStock = (row: any) => {
  Object.assign(stockForm, {
    id: row.id,
    name: row.name,
    currentStock: row.stock,
    adjustment: 0,
    remark: "",
  });
  stockDialogVisible.value = true;
};

// 提交库存调整
const handleStockSubmit = async () => {
  try {
    stockSubmitting.value = true;
    const newStock = stockForm.currentStock + stockForm.adjustment;

    if (newStock < 0) {
      ElMessage.error("调整后库存不能小于0");
      return;
    }

    await updateTicketStock(stockForm.id, newStock);
    ElMessage.success("库存调整成功");
    stockDialogVisible.value = false;
    fetchTicketList();
  } catch (error) {
    console.error("库存调整失败:", error);
    ElMessage.error("库存调整失败");
  } finally {
    stockSubmitting.value = false;
  }
};

onMounted(() => {
  fetchTicketList();
  fetchAttractions();
});
</script>

<style scoped>
.ticket-management {
  padding: 20px;
  background-color: #f5f7fa;
  min-height: 100vh;
}

.main-card {
  border-radius: 12px;
  box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.05);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px 0;
}

.header-title {
  font-size: 18px;
  font-weight: 600;
  color: #303133;
  position: relative;
  padding-left: 12px;
}

.header-title::before {
  content: '';
  position: absolute;
  left: 0;
  top: 50%;
  transform: translateY(-50%);
  width: 4px;
  height: 18px;
  background-color: #409eff;
  border-radius: 2px;
}

.search-wrapper {
  background-color: #f9f9fc;
  padding: 20px;
  border-radius: 8px;
  margin-bottom: 20px;
  border: 1px solid #ebeef5;
}

.search-form {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 5px;
}

.search-form :deep(.el-form-item) {
  margin-bottom: 0;
}

.stats-wrapper {
  margin-bottom: 10px;
}

.stat-item {
  background-color: #f9f9fc;
  padding: 16px;
  border-radius: 8px;
  text-align: center;
  border: 1px solid #ebeef5;
  transition: all 0.3s;
}

.stat-item:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
}

.stat-label {
  font-size: 14px;
  color: #909399;
  margin-bottom: 8px;
}

.stat-value {
  font-size: 24px;
  font-weight: 600;
  color: #303133;
}

.success-color {
  color: #67c23a;
}

.danger-color {
  color: #f56c6c;
}

.warning-color {
  color: #e6a23c;
}

.price-text {
  color: #f56c6c;
  font-weight: 600;
}

.pagination-wrapper {
  margin-top: 30px;
  display: flex;
  justify-content: flex-end;
  padding: 10px 0;
}

.dialog-form {
  padding: 20px 20px 0 20px;
}

.dialog-footer {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
  padding: 0 20px 20px 20px;
}

.adjust-hint {
  font-size: 12px;
  color: #909399;
  margin-top: 4px;
}

:deep(.el-dialog__header) {
  border-bottom: 1px solid #ebeef5;
  padding: 16px 20px;
  margin-right: 0;
}

:deep(.el-dialog__title) {
  font-size: 16px;
  font-weight: 600;
}

:deep(.el-dialog__body) {
  padding: 20px;
}

:deep(.el-table th) {
  background-color: #f5f7fa;
  font-weight: 600;
  color: #303133;
}

:deep(.el-table--striped) .el-table__row--striped td {
  background-color: #f9f9fc;
}

:deep(.el-tag) {
  font-weight: 500;
}

:deep(.el-button) {
  font-weight: 500;
}

/* 响应式调整 */
@media screen and (max-width: 768px) {
  .ticket-management {
    padding: 10px;
  }

  .stat-item {
    margin-bottom: 10px;
  }

  .search-form {
    flex-direction: column;
    align-items: stretch;
  }

  .search-form :deep(.el-form-item) {
    width: 100%;
    margin-right: 0;
  }
}
</style>