<template>
  <section class="products-view">
    <div class="view-header">
      <div>
        <span>{{ $t('page.products.eyebrow') }}</span>
        <h2>{{ $t('page.products.title') }}</h2>
        <p>{{ $t('page.products.description') }}</p>
      </div>
      <pv-button v-if="canWrite" :label="$t('page.products.newProduct')" icon="pi pi-plus" @click="openCreateForm" />
    </div>

    <pv-dialog v-model:visible="showProductForm" modal :header="$t(editingId ? 'page.products.editProduct' : 'page.products.newProduct')" :style="{ width: 'min(520px, calc(100vw - 32px))' }">
      <form class="entity-form" @submit.prevent="saveProduct">
        <label v-if="!editingId">
          {{ $t('common.name') }}
          <pv-input-text v-model.trim="productForm.name" required placeholder="Tomate orgánico" />
        </label>
        <label v-if="!editingId">
          {{ $t('common.category') }}
          <pv-select v-model="productForm.category" :options="categoryOptions" :placeholder="$t('page.products.selectCategory')" />
        </label>
        <label v-if="!editingId && iamStore.isMinimarketAdmin">
          {{ $t('common.supplier') }}
          <pv-select v-model="productForm.supplierId" :options="suppliersStore.activeSuppliers" option-label="businessName" option-value="id" show-clear :placeholder="$t('page.products.selectSupplier')" />
        </label>
        <label v-if="!editingId && iamStore.isSupplier">{{ $t('common.supplier') }}<span class="read-only-value">{{ supplierName(iamStore.currentSupplierId) }}</span></label>
        <label v-if="!editingId">
          {{ $t('common.expiration') }}
          <pv-input-text v-model="productForm.expirationDate" type="date" required />
        </label>
        <div v-if="!editingId" class="form-row">
          <label>
            {{ $t('common.quantity') }}
            <pv-input-text v-model="productForm.quantity" type="number" min="0" step="1" required placeholder="40" />
          </label>
        </div>
        <label>{{ $t('common.price') }}<pv-input-text v-model="productForm.price" type="number" min="0.01" step="0.01" required placeholder="5.80" /></label>
        <label>
          {{ $t('common.description') }}
          <pv-input-text v-model.trim="productForm.description" required placeholder="Producto orgánico fresco" />
        </label>
        <p v-if="formError" class="form-error" role="alert">{{ formError }}</p>
      </form>
      <template #footer>
        <pv-button :label="$t('common.cancel')" text @click="showProductForm = false" />
        <pv-button :label="$t('common.save')" icon="pi pi-save" :loading="productsStore.saving" @click="saveProduct" />
      </template>
    </pv-dialog>

    <pv-dialog v-model:visible="showDeleteDialog" modal :header="$t('page.products.deleteProduct')" :style="{ width: 'min(460px, calc(100vw - 32px))' }">
      <p>{{ $t('page.products.deleteConfirmation', { name: deletingProduct?.name || '' }) }}</p>
      <p v-if="deleteError" class="form-error" role="alert">{{ deleteError }}</p>
      <template #footer>
        <pv-button :label="$t('common.cancel')" text @click="showDeleteDialog = false" />
        <pv-button :label="$t('page.products.deleteProduct')" icon="pi pi-minus-circle" severity="danger" :loading="productsStore.saving" @click="deleteProduct" />
      </template>
    </pv-dialog>

    <div class="products-grid">
      <article v-for="{ product, expiration } in filteredCards" :key="product.id">
        <div class="card-top">
          <span>{{ product.category }}</span>
          <strong>{{ product.formattedPrice }}</strong>
        </div>
        <small v-if="productCodes.has(product.id)" class="product-id">{{ productCodes.get(product.id) }}</small>
        <h3>{{ product.name }}</h3>
        <p>{{ product.description }}</p>
        <p class="supplier-name">{{ $t('common.supplier') }}: {{ supplierName(product.supplierId) }}</p>
        <p class="expiration-date">
          {{ $t('common.expiration') }}:
          <time v-if="expiration" :datetime="expiration">{{ expirationFormatter.format(new Date(expiration + 'T00:00:00Z')) }}</time>
          <span v-else>–</span>
        </p>
        <footer>
          <small v-if="product.quantity !== null">{{ stockForProduct(product) }} {{ $t('page.products.units') }}</small>
          <span :class="['status-badge', product.available ? 'status-approved' : 'status-rejected']">
            {{ product.available ? $t('page.products.available') : $t('page.products.unavailable') }}
          </span>
        </footer>
        <div v-if="canWrite && product.organizationId === iamStore.currentUser?.organizationId" class="card-actions">
          <pv-button :label="$t('common.edit')" icon="pi pi-pencil" size="small" outlined @click="openEditForm(product)" />
          <pv-button :label="$t('page.products.deleteProduct')" icon="pi pi-minus-circle" size="small" severity="danger" text @click="confirmDelete(product)" />
        </div>
      </article>
    </div>
  </section>
</template>

<script setup>
import { computed, reactive, ref, onMounted } from 'vue';
import { useProductsStore } from '../../application/products.store.js';
import { useSearchFilter } from '../../../shared/application/use-search-filter.js';
import { useIamStore } from '../../../iam/application/iam.store.js';
import { useSuppliersStore } from '../../../suppliers/application/suppliers.store.js';
import { useInventoryStore } from '../../../inventory/application/inventory.store.js';
import { useI18n } from 'vue-i18n';
import { daysUntilExpiration } from '../../../inventory/domain/model/expiration-policy.js';

const productsStore = useProductsStore();
const iamStore = useIamStore();
const canWrite = computed(() => iamStore.currentUser?.permissions.includes(iamStore.isSupplier ? 'products:write' : 'inventory:write'));
const suppliersStore = useSuppliersStore();
const inventoryStore = useInventoryStore();
const { t, locale } = useI18n();
const supplierName = (id) => suppliersStore.suppliers.find((supplier) => supplier.supplierOrganizationId === id || supplier.id === id)?.businessName
  || (id === iamStore.currentUser?.organizationId ? iamStore.currentUser?.organizationName : id) || '-';
const visibleProducts = computed(() => productsStore.products.filter((product) =>
  product.organizationId === iamStore.currentUser?.organizationId));
const categoryPrefixes = Object.freeze({ Vegetales: 'VEG', Frutas: 'FRU', Lacteos: 'LCT', Organicos: 'ORG' });
const productCodes = computed(() => {
  const counts = new Map();
  const codes = new Map();
  const products = [...visibleProducts.value].sort((a, b) => a.name.localeCompare(b.name, 'es') || a.id.localeCompare(b.id));
  for (const product of products) {
    const category = product.category?.normalize('NFD').replace(/\p{M}/gu, '');
    const prefix = categoryPrefixes[category];
    if (!prefix) continue;
    const sequence = (counts.get(prefix) ?? 0) + 1;
    counts.set(prefix, sequence);
    codes.set(product.id, `${prefix}-${String(sequence).padStart(3, '0')}`);
  }
  return codes;
});

const stockForProduct = (product) => inventoryStore.loading || inventoryStore.error
  ? product.quantity
  : inventoryStore.items.filter((item) => item.productId === product.id)
    .reduce((total, item) => total + Number(item.stock || 0), 0);
const expirationFormatter = computed(() => new Intl.DateTimeFormat(locale.value === 'es' ? 'es-PE' : 'en-US', {
  dateStyle: 'medium',
  timeZone: 'UTC',
}));
const inventoryExpirations = computed(() => {
  const dates = new Map();
  for (const { productId, stock, expirationDate } of inventoryStore.items) {
    if (!(Number(stock) > 0) || daysUntilExpiration(expirationDate) === null) continue;
    const earliest = dates.get(productId);
    if (!earliest || expirationDate < earliest) dates.set(productId, expirationDate);
  }
  return dates;
});
const displayedExpiration = (product) => inventoryExpirations.value.get(product.id)
  ?? (daysUntilExpiration(product.expirationDate) !== null ? product.expirationDate : null);
const matchingProducts = useSearchFilter(() => visibleProducts.value, [
  'name', 'category', 'description', 'price', 'quantity',
  (product) => productCodes.value.get(product.id),
  (product) => supplierName(product.supplierId),
  (product) => t(product.available ? 'page.products.available' : 'page.products.unavailable'),
  displayedExpiration,
]);
const filteredCards = computed(() => matchingProducts.value.map((product) => ({
  product, expiration: displayedExpiration(product),
})));
const showProductForm = ref(false);
const showDeleteDialog = ref(false);
const editingId = ref(null);
const deletingProduct = ref(null);
const formError = ref('');
const deleteError = ref('');
const categoryOptions = ['Vegetales', 'Frutas', 'Lacteos', 'Organicos'];
const productForm = reactive({
  name: '',
  category: '',
  expirationDate: '',
  quantity: '',
  price: '',
  description: '',
  supplierId: null,
});

const openCreateForm = () => {
  editingId.value = null;
  Object.assign(productForm, { name: '', category: '', expirationDate: '', quantity: '', price: '', description: '', supplierId: iamStore.isSupplier ? iamStore.currentSupplierId : null });
  formError.value = '';
  showProductForm.value = true;
};
const openEditForm = (product) => {
  editingId.value = product.id;
  Object.assign(productForm, { price: String(product.price), description: product.description });
  formError.value = '';
  showProductForm.value = true;
};
const saveProduct = async () => {
  const price = Number(productForm.price);
  const description = productForm.description.trim();
  const quantity = Number(productForm.quantity);
  if (!description || !Number.isFinite(price) || price <= 0 || (!editingId.value && (
    !productForm.name.trim() || !categoryOptions.includes(productForm.category) || (productForm.supplierId && !iamStore.isSupplier && !suppliersStore.activeSuppliers.some((supplier) => supplier.id === productForm.supplierId)) ||
    !/^\d{4}-\d{2}-\d{2}$/.test(productForm.expirationDate) || !Number.isInteger(quantity) || quantity < 0
  ))) {
    formError.value = t('page.products.invalidForm');
    return;
  }
  formError.value = '';
  try {
    if (editingId.value) {
      await productsStore.updateProduct(editingId.value, { price, description });
    } else {
      await productsStore.createProduct({ name: productForm.name.trim(), category: productForm.category, supplierId: productForm.supplierId, expirationDate: productForm.expirationDate, quantity, price, description, available: true });
      await inventoryStore.fetchInventory();
    }
    showProductForm.value = false;
  } catch {
    formError.value = t('common.errorSaving');
  }
};
const confirmDelete = (product) => {
  deletingProduct.value = product;
  deleteError.value = '';
  showDeleteDialog.value = true;
};
const deleteProduct = async () => {
  if (!deletingProduct.value) return;
  try {
    await productsStore.deleteProduct(deletingProduct.value.id);
    showDeleteDialog.value = false;
  } catch {
    deleteError.value = t('common.errorSaving');
  }
};

onMounted(() => {
  productsStore.fetchProducts();
  inventoryStore.fetchInventory();
  if (iamStore.isMinimarketAdmin) suppliersStore.fetchSuppliers();
});
</script>

<style scoped>
.products-view {
  display: grid;
  gap: 18px;
}

.view-header,
.products-grid article {
  background: #ffffff;
  border: 1px solid #d9e5f6;
  border-radius: 8px;
  box-shadow: 0 12px 26px rgba(15, 23, 42, 0.05);
}

.view-header {
  align-items: center;
  display: flex;
  justify-content: space-between;
  padding: 24px;
}

.view-header span,
.card-top span {
  color: #0d8cfb;
  font-size: 12px;
  font-weight: 900;
  text-transform: uppercase;
}

.view-header h2,
.products-grid h3 {
  color: #021c45;
  font-weight: 950;
  margin: 6px 0;
}

.view-header p,
.products-grid p,
footer small {
  color: #526780;
  font-weight: 700;
}

.products-grid {
  display: grid;
  gap: 18px;
  grid-template-columns: repeat(3, minmax(0, 1fr));
}

.products-grid article {
  display: grid;
  gap: 12px;
  padding: 22px;
  align-content: start;
}

.card-top,
footer {
  align-items: center;
  display: flex;
  justify-content: space-between;
}

.card-top strong {
  color: #fc6910;
  font-size: 18px;
  font-weight: 950;
}
.product-id { color: #526780; font-size: 12px; font-weight: 800; }
.supplier-name, .expiration-date { margin: 0; }
.card-actions { display: flex; gap: 8px; flex-wrap: wrap; border-top: 1px solid #d9e5f6; padding-top: 10px; }
.form-error { color: #bc2d2d; font-weight: 700; margin: 0; }
.read-only-value { background: #eff3fa; border: 1px solid #d9e5f6; border-radius: 8px; color: #023192; min-height: 42px; padding: 10px 12px; }

.entity-form {
  display: grid;
  gap: 14px;
}

.entity-form label {
  color: #023192;
  display: grid;
  font-size: 13px;
  font-weight: 800;
  gap: 6px;
}

.form-row {
  display: grid;
  gap: 12px;
  grid-template-columns: repeat(2, minmax(0, 1fr));
}
@media (max-width: 980px) {
  .products-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
}
@media (max-width: 650px) {
  .view-header { align-items: flex-start; flex-direction: column; gap: 16px; }
  .products-grid { grid-template-columns: 1fr; }
}
</style>
