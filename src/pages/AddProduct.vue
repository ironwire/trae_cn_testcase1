<template>
  <PageLayout title="Add New Product">
    <div class="mb-6">
      <el-breadcrumb separator="/">
        <el-breadcrumb-item>
          <router-link to="/products" class="hover:text-blue-600">Products</router-link>
        </el-breadcrumb-item>
        <el-breadcrumb-item>Add New Product</el-breadcrumb-item>
      </el-breadcrumb>
      <h1 class="text-3xl font-bold text-gray-800 mt-4">Add New Product</h1>
    </div>

    <el-form
      ref="productFormRef"
      :model="product"
      :rules="rules"
      @submit.prevent="saveProduct"
      class="max-w-6xl"
      label-width="140px"
      label-position="left"
    >
      <el-row :gutter="24">
        <!-- Left Column - Product Details -->
        <el-col :lg="16" :md="24">
          <!-- Basic Information -->
          <el-card class="mb-6" shadow="never">
            <template #header>
              <div class="flex items-center gap-2">
                <el-icon><InfoFilled /></el-icon>
                <span class="text-lg font-semibold">Basic Information</span>
              </div>
            </template>

            <el-row :gutter="16">
              <el-col :md="12" :sm="24">
                <el-form-item label="Product Name" prop="name" required>
                  <el-input v-model="product.name" placeholder="Enter product name" clearable />
                </el-form-item>
              </el-col>

              <el-col :md="12" :sm="24">
                <el-form-item label="SKU" prop="sku" required>
                  <el-input v-model="product.sku" placeholder="Enter SKU" clearable />
                </el-form-item>
              </el-col>

              <el-col :md="12" :sm="24">
                <el-form-item label="Unit Price" prop="unit_price" required>
                  <el-input-number
                    v-model="product.unit_price"
                    :min="0"
                    :precision="2"
                    :step="0.01"
                    placeholder="0.00"
                    style="width: 100%"
                  >
                    <template #prefix>$</template>
                  </el-input-number>
                </el-form-item>
              </el-col>

              <el-col :md="12" :sm="24">
                <el-form-item label="Units in Stock" prop="units_in_stock" required>
                  <el-input-number
                    v-model="product.units_in_stock"
                    :min="0"
                    placeholder="0"
                    style="width: 100%"
                  />
                </el-form-item>
              </el-col>

              <el-col :span="24">
                <el-form-item label="Category" prop="category_id" required>
                  <el-select
                    v-model="product.category_id"
                    placeholder="Select a category"
                    style="width: 100%"
                    clearable
                  >
                    <el-option label="Electronics" value="1" />
                    <el-option label="Clothing" value="2" />
                    <el-option label="Books" value="3" />
                    <el-option label="Home & Garden" value="4" />
                    <el-option label="Sports & Outdoors" value="5" />
                  </el-select>
                </el-form-item>
              </el-col>

              <el-col :span="24">
                <el-form-item label="Description" prop="description">
                  <el-input
                    v-model="product.description"
                    type="textarea"
                    :rows="4"
                    placeholder="Enter product description..."
                    show-word-limit
                    maxlength="500"
                  />
                </el-form-item>
              </el-col>
            </el-row>
          </el-card>

          <!-- Status -->
          <el-card shadow="never">
            <template #header>
              <div class="flex items-center gap-2">
                <el-icon><Setting /></el-icon>
                <span class="text-lg font-semibold">Status</span>
              </div>
            </template>

            <el-form-item label="Product Status">
              <el-switch
                v-model="product.active"
                active-text="Active"
                inactive-text="Inactive"
                active-color="#13ce66"
                inactive-color="#ff4949"
              />
              <div class="text-sm text-gray-500 mt-1">
                Active products will be visible to customers
              </div>
            </el-form-item>
          </el-card>
        </el-col>

        <!-- Right Column - Product Image -->
        <el-col :lg="8" :md="24">
          <el-card shadow="never" class="mt-6 lg:mt-0">
            <template #header>
              <div class="flex items-center gap-2">
                <el-icon><Picture /></el-icon>
                <span class="text-lg font-semibold">Product Image</span>
              </div>
            </template>

            <!-- Image Upload Area -->
            <el-upload
              ref="uploadRef"
              class="upload-demo"
              drag
              :auto-upload="false"
              :show-file-list="false"
              accept="image/*"
              :on-change="handleFileChange"
            >
              <div v-if="imagePreview" class="image-preview">
                <el-image
                  :src="imagePreview"
                  alt="Product preview"
                  style="width: 200px; height: 200px"
                  fit="cover"
                  class="rounded-lg"
                />
                <div class="mt-3">
                  <el-button type="danger" size="small" @click.stop="removeImage" :icon="Delete">
                    Remove Image
                  </el-button>
                </div>
              </div>

              <div v-else class="upload-area">
                <el-icon class="el-icon--upload"><upload-filled /></el-icon>
                <div class="el-upload__text">Drop image here or <em>click to upload</em></div>
                <div class="el-upload__tip">PNG, JPG, GIF up to 10MB</div>
              </div>
            </el-upload>

            <!-- Image URL Input -->
            <el-divider>OR</el-divider>
            <el-form-item label="Image URL" prop="image_url">
              <el-input
                v-model="product.image_url"
                placeholder="https://example.com/image.jpg"
                clearable
              >
                <template #prefix>
                  <el-icon><Link /></el-icon>
                </template>
              </el-input>
            </el-form-item>
          </el-card>
        </el-col>
      </el-row>

      <!-- Action Buttons -->
      <el-card class="mt-6" shadow="never">
        <div class="flex gap-4 justify-end">
          <el-button size="large" @click="$router.push('/products')">
            <el-icon><Close /></el-icon>
            Cancel
          </el-button>
          <el-button type="primary" size="large" @click="saveProduct" :loading="saving">
            <el-icon><Check /></el-icon>
            Save Product
          </el-button>
        </div>
      </el-card>
    </el-form>
  </PageLayout>
</template>

<script setup>
import PageLayout from '@/components/PageLayout.vue'
import { ref, watch } from 'vue'
import { useRouter } from 'vue-router'
import {
  InfoFilled,
  Setting,
  Picture,
  UploadFilled,
  Link,
  Delete,
  Check,
  Close,
} from '@element-plus/icons-vue'
import { ElMessage } from 'element-plus'

const router = useRouter()
const productFormRef = ref()
const uploadRef = ref()
const saving = ref(false)

const product = ref({
  sku: '',
  name: '',
  description: '',
  unit_price: 0,
  image_url: '',
  active: true,
  units_in_stock: 0,
  category_id: '',
})

const imagePreview = ref('')

// Form validation rules
const rules = {
  name: [
    { required: true, message: 'Please enter product name', trigger: 'blur' },
    { min: 2, max: 255, message: 'Length should be 2 to 255 characters', trigger: 'blur' },
  ],
  sku: [
    { required: true, message: 'Please enter SKU', trigger: 'blur' },
    { min: 2, max: 255, message: 'Length should be 2 to 255 characters', trigger: 'blur' },
  ],
  unit_price: [
    { required: true, message: 'Please enter unit price', trigger: 'blur' },
    { type: 'number', min: 0, message: 'Price must be greater than 0', trigger: 'blur' },
  ],
  units_in_stock: [
    { required: true, message: 'Please enter units in stock', trigger: 'blur' },
    { type: 'number', min: 0, message: 'Stock must be 0 or greater', trigger: 'blur' },
  ],
  category_id: [{ required: true, message: 'Please select a category', trigger: 'change' }],
}

// Watch for image_url changes to update preview
watch(
  () => product.value.image_url,
  (newUrl) => {
    if (newUrl && (newUrl.startsWith('http') || newUrl.startsWith('data:'))) {
      imagePreview.value = newUrl
    }
  }
)

const handleFileChange = (file) => {
  if (file.raw && file.raw.type.startsWith('image/')) {
    // Check file size (10MB limit)
    if (file.raw.size > 10 * 1024 * 1024) {
      ElMessage.error('File size cannot exceed 10MB')
      return
    }

    const reader = new FileReader()
    reader.onload = (e) => {
      imagePreview.value = e.target.result
      product.value.image_url = e.target.result
    }
    reader.readAsDataURL(file.raw)
  } else {
    ElMessage.error('Please select a valid image file')
  }
}

const removeImage = () => {
  imagePreview.value = ''
  product.value.image_url = ''
  if (uploadRef.value) {
    uploadRef.value.clearFiles()
  }
}

const saveProduct = async () => {
  if (!productFormRef.value) return

  try {
    const valid = await productFormRef.value.validate()
    if (!valid) return

    saving.value = true

    // Here you would typically send the data to your backend API
    console.log('Saving product:', product.value)

    // Simulate API call
    await new Promise((resolve) => setTimeout(resolve, 1000))

    ElMessage.success('Product saved successfully!')
    router.push('/products')
  } catch (error) {
    console.error('Validation failed:', error)
    ElMessage.error('Please check the form for errors')
  } finally {
    saving.value = false
  }
}
</script>

<style scoped>
.upload-area {
  text-align: center;
  padding: 40px 0;
}

.image-preview {
  text-align: center;
}

.el-icon--upload {
  font-size: 67px;
  color: #c0c4cc;
  margin-bottom: 16px;
}

.el-upload__text {
  color: #606266;
  font-size: 14px;
}

.el-upload__tip {
  font-size: 12px;
  color: #909399;
  margin-top: 7px;
}
</style>
