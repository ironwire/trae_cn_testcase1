<template>
  <PageLayout title="Product Management">
    <div class="flex justify-between items-center mb-6">
      <h1 class="text-3xl font-bold text-gray-800">Product Management</h1>
      <el-button type="primary" @click="$router.push('/products/add')" :icon="Plus" size="large">
        Add New Product
      </el-button>
    </div>

    <!-- Search and Filter Section -->
    <el-card class="mb-6" shadow="never">
      <div class="flex gap-4 items-center">
        <el-input
          v-model="searchQuery"
          placeholder="Search products..."
          :prefix-icon="Search"
          style="width: 300px"
          clearable
        />
        <el-select
          v-model="selectedCategory"
          placeholder="Filter by category"
          style="width: 200px"
          clearable
        >
          <el-option label="All Categories" value="" />
          <el-option label="Electronics" value="Electronics" />
          <el-option label="Clothing" value="Clothing" />
          <el-option label="Books" value="Books" />
          <el-option label="Home" value="Home" />
        </el-select>
        <el-select
          v-model="selectedStatus"
          placeholder="Filter by status"
          style="width: 150px"
          clearable
        >
          <el-option label="All Status" value="" />
          <el-option label="Active" value="active" />
          <el-option label="Inactive" value="inactive" />
        </el-select>
      </div>
    </el-card>

    <!-- Products Table -->
    <el-card shadow="never">
      <el-table
        :data="filteredProducts"
        style="width: 100%"
        stripe
        :header-cell-style="{ backgroundColor: '#f5f7fa' }"
      >
        <el-table-column prop="id" label="ID" width="80" />

        <el-table-column prop="name" label="Name" min-width="200">
          <template #default="{ row }">
            <div class="flex items-center gap-3">
              <el-avatar
                :size="40"
                shape="square"
                :src="row.image || 'https://via.placeholder.com/40'"
                fit="cover"
              />
              <div>
                <div class="font-medium">{{ row.name }}</div>
                <div class="text-sm text-gray-500">SKU: {{ row.sku }}</div>
              </div>
            </div>
          </template>
        </el-table-column>

        <el-table-column prop="category" label="Category" width="120">
          <template #default="{ row }">
            <el-tag :type="getCategoryTagType(row.category)">
              {{ row.category }}
            </el-tag>
          </template>
        </el-table-column>

        <el-table-column prop="price" label="Price" width="100">
          <template #default="{ row }">
            <span class="font-semibold text-green-600">${{ row.price }}</span>
          </template>
        </el-table-column>

        <el-table-column prop="stock" label="Stock" width="100">
          <template #default="{ row }">
            <el-tag :type="row.stock > 50 ? 'success' : row.stock > 10 ? 'warning' : 'danger'">
              {{ row.stock }}
            </el-tag>
          </template>
        </el-table-column>

        <el-table-column label="Status" width="100">
          <template #default="{ row }">
            <el-switch
              v-model="row.active"
              @change="toggleProductStatus(row)"
              active-text="Active"
              inactive-text="Inactive"
            />
          </template>
        </el-table-column>

        <el-table-column label="Actions" width="150" fixed="right">
          <template #default="{ row }">
            <div class="flex gap-2">
              <el-button
                type="primary"
                :icon="Edit"
                size="small"
                @click="editProduct(row)"
                circle
              />
              <el-button type="info" :icon="View" size="small" @click="viewProduct(row)" circle />
              <el-popconfirm
                title="Are you sure you want to delete this product?"
                @confirm="deleteProduct(row.id)"
                confirm-button-text="Yes"
                cancel-button-text="No"
              >
                <template #reference>
                  <el-button type="danger" :icon="Delete" size="small" circle />
                </template>
              </el-popconfirm>
            </div>
          </template>
        </el-table-column>
      </el-table>

      <!-- Pagination -->
      <div class="flex justify-center mt-6">
        <el-pagination
          v-model:current-page="currentPage"
          v-model:page-size="pageSize"
          :page-sizes="[10, 20, 50, 100]"
          :total="filteredProducts.length"
          layout="total, sizes, prev, pager, next, jumper"
          background
        />
      </div>
    </el-card>

    <!-- Product Detail Dialog -->
    <el-dialog
      v-model="showDetailDialog"
      title="Product Details"
      width="600px"
      :before-close="closeDetailDialog"
    >
      <div v-if="selectedProduct" class="space-y-4">
        <div class="flex gap-4">
          <el-image
            :src="selectedProduct.image || 'https://via.placeholder.com/150'"
            style="width: 150px; height: 150px"
            fit="cover"
            class="rounded-lg"
          />
          <div class="flex-1">
            <h3 class="text-xl font-bold mb-2">{{ selectedProduct.name }}</h3>
            <el-descriptions :column="1" border>
              <el-descriptions-item label="SKU">{{ selectedProduct.sku }}</el-descriptions-item>
              <el-descriptions-item label="Category">
                <el-tag :type="getCategoryTagType(selectedProduct.category)">
                  {{ selectedProduct.category }}
                </el-tag>
              </el-descriptions-item>
              <el-descriptions-item label="Price">
                <span class="text-green-600 font-semibold">${{ selectedProduct.price }}</span>
              </el-descriptions-item>
              <el-descriptions-item label="Stock">{{ selectedProduct.stock }}</el-descriptions-item>
              <el-descriptions-item label="Status">
                <el-tag :type="selectedProduct.active ? 'success' : 'danger'">
                  {{ selectedProduct.active ? 'Active' : 'Inactive' }}
                </el-tag>
              </el-descriptions-item>
            </el-descriptions>
          </div>
        </div>
        <div v-if="selectedProduct.description">
          <h4 class="font-semibold mb-2">Description</h4>
          <p class="text-gray-600">{{ selectedProduct.description }}</p>
        </div>
      </div>

      <template #footer>
        <el-button @click="closeDetailDialog">Close</el-button>
        <el-button type="primary" @click="editProduct(selectedProduct)"> Edit Product </el-button>
      </template>
    </el-dialog>
  </PageLayout>
</template>

<script setup>
import PageLayout from '@/components/PageLayout.vue'
import { ref, computed } from 'vue'
import { Plus, Edit, Delete, Search, View } from '@element-plus/icons-vue'
import { ElMessage } from 'element-plus'

const products = ref([
  {
    id: 1,
    name: 'Laptop Pro 15',
    sku: 'LP-001',
    category: 'Electronics',
    price: 1299.99,
    stock: 45,
    active: true,
    image: 'https://images.unsplash.com/photo-1496181133206-80ce9b88a853?w=150',
    description:
      'High-performance laptop with 15-inch display, perfect for professionals and gamers.',
  },
  {
    id: 2,
    name: 'Wireless Mouse',
    sku: 'WM-002',
    category: 'Electronics',
    price: 29.99,
    stock: 120,
    active: true,
    image: 'https://images.unsplash.com/photo-1527864550417-7fd91fc51a46?w=150',
    description: 'Ergonomic wireless mouse with precision tracking and long battery life.',
  },
  {
    id: 3,
    name: 'Cotton T-Shirt',
    sku: 'CT-003',
    category: 'Clothing',
    price: 19.99,
    stock: 200,
    active: true,
    image: 'https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=150',
    description: '100% cotton comfortable t-shirt available in multiple colors and sizes.',
  },
  {
    id: 4,
    name: 'Programming Book',
    sku: 'PB-004',
    category: 'Books',
    price: 49.99,
    stock: 80,
    active: false,
    image: 'https://images.unsplash.com/photo-1544716278-ca5e3f4abd8c?w=150',
    description: 'Comprehensive guide to modern programming techniques and best practices.',
  },
  {
    id: 5,
    name: 'Coffee Maker',
    sku: 'CM-005',
    category: 'Home',
    price: 89.99,
    stock: 35,
    active: true,
    image: 'https://images.unsplash.com/photo-1495474472287-4d71bcdd2085?w=150',
    description: 'Automatic drip coffee maker with programmable timer and thermal carafe.',
  },
])

const searchQuery = ref('')
const selectedCategory = ref('')
const selectedStatus = ref('')
const currentPage = ref(1)
const pageSize = ref(10)
const showDetailDialog = ref(false)
const selectedProduct = ref(null)

const filteredProducts = computed(() => {
  let filtered = products.value

  // Filter by search query
  if (searchQuery.value) {
    const query = searchQuery.value.toLowerCase()
    filtered = filtered.filter(
      (product) =>
        product.name.toLowerCase().includes(query) ||
        product.sku.toLowerCase().includes(query) ||
        product.category.toLowerCase().includes(query)
    )
  }

  // Filter by category
  if (selectedCategory.value) {
    filtered = filtered.filter((product) => product.category === selectedCategory.value)
  }

  // Filter by status
  if (selectedStatus.value) {
    const isActive = selectedStatus.value === 'active'
    filtered = filtered.filter((product) => product.active === isActive)
  }

  return filtered
})

const getCategoryTagType = (category) => {
  const types = {
    Electronics: 'primary',
    Clothing: 'success',
    Books: 'warning',
    Home: 'info',
  }
  return types[category] || 'default'
}

const editProduct = (product) => {
  // Navigate to edit page
  console.log('Edit product:', product)
  ElMessage.info(`Edit functionality for ${product.name} - Coming soon!`)
}

const viewProduct = (product) => {
  selectedProduct.value = product
  showDetailDialog.value = true
}

const deleteProduct = (id) => {
  products.value = products.value.filter((p) => p.id !== id)
  ElMessage.success('Product deleted successfully!')
}

const toggleProductStatus = (product) => {
  const status = product.active ? 'activated' : 'deactivated'
  ElMessage.success(`Product ${status} successfully!`)
}

const closeDetailDialog = () => {
  showDetailDialog.value = false
  selectedProduct.value = null
}
</script>
