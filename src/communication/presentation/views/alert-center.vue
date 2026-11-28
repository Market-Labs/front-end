<template>
  <section class="communication-view">
    <div class="view-header">
      <div>
        <span>{{ $t('page.alerts.eyebrow') }}</span>
        <h2>{{ $t('page.alerts.title') }}</h2>
        <p>{{ $t('page.alerts.description') }}</p>
      </div>
      <div class="header-actions">
        <pv-button :label="iamStore.isSupplier ? $t('option.clients') : $t('page.alerts.viewSuppliers')" icon="pi pi-users" severity="secondary" @click="router.push(iamStore.isSupplier ? '/clients' : '/suppliers')" />
        <pv-button :label="$t('page.alerts.unread', { count: unreadCount })" icon="pi pi-bell" />
      </div>
    </div>

    <div class="message-list">
      <article v-for="message in filteredMessages" :key="message.id" :class="{ unread: !message.read }">
        <button type="button" class="star-button" :aria-label="$t(message.starred ? 'page.alerts.removeStar' : 'page.alerts.addStar', { subject: message.subject })" :aria-pressed="message.starred" @click="toggleStarred(message)">
          <i :class="message.starred ? 'pi pi-star-fill' : 'pi pi-star'" aria-hidden="true"></i>
        </button>
        <div>
          <small v-if="isHistorical(message.sentAt)" class="historical-label">{{ $t('page.alerts.historical') }}</small>
          <strong>{{ message.subject }}</strong>
          <p>{{ message.body }}</p>
          <small>{{ message.sender }} - <time :datetime="toIsoDateTime(message.sentAt)">{{ formatDateTime(message.sentAt, locale) }}</time></small>
        </div>
        <pv-button v-if="!message.read" class="read-action" :label="$t('page.alerts.markRead')" text @click="markAsRead(message)" />
      </article>
    </div>
  </section>
</template>

<script setup>
import { computed, onMounted, ref, watch } from 'vue';
import { useI18n } from 'vue-i18n';
import { useRouter } from 'vue-router';
import { useCommunicationStore } from '../../application/communication.store.js';
import { operationalAlerts } from '../../domain/model/operational-alerts.js';
import { useInventoryStore } from '../../../inventory/application/inventory.store.js';
import { useSearchFilter } from '../../../shared/application/use-search-filter.js';
import { useIamStore } from '../../../iam/application/iam.store.js';
import { formatDateTime, parseDateTime } from '../../../shared/domain/model/date-time.js';

const communicationStore = useCommunicationStore();
const iamStore = useIamStore();
const inventoryStore = useInventoryStore();
const router = useRouter();
const { locale, t } = useI18n();
const inventoryReady = ref(false);
const storageKey = `marketgo.inventory-alert-state.${iamStore.currentUser?.organizationId}.${iamStore.currentUser?.id}`;
const readInventoryState = () => {
  try {
    return JSON.parse(localStorage.getItem(storageKey)) ?? {};
  } catch {
    return {};
  }
};
const inventoryState = ref(readInventoryState());
const messages = computed(() => {
  const alerts = inventoryReady.value
    ? operationalAlerts(inventoryStore.items, [], t)
    : [];
  return [
    ...alerts.map((alert) => ({ ...alert, ...inventoryState.value[alert.id], fromInventory: true })),
    ...communicationStore.messages,
  ];
});
const unreadCount = computed(() => messages.value.filter((message) => !message.read).length);
const filteredMessages = useSearchFilter(() => messages.value);

const saveInventoryState = (message, changes) => {
  inventoryState.value = {
    ...inventoryState.value,
    [message.id]: { read: message.read, starred: message.starred, ...changes },
  };
  try {
    localStorage.setItem(storageKey, JSON.stringify(inventoryState.value));
  } catch {
    // The updated state remains available during this visit.
  }
};
const markAsRead = (message) => message.fromInventory
  ? saveInventoryState(message, { read: true })
  : communicationStore.markAsRead(message.id);
const toggleStarred = (message) => message.fromInventory
  ? saveInventoryState(message, { starred: !message.starred })
  : communicationStore.toggleStarred(message.id);
const toIsoDateTime = (value) => parseDateTime(value)?.toISOString();
const isHistorical = (value) => {
  const date = parseDateTime(value);
  return date && Date.now() - date.getTime() > 7 * 24 * 60 * 60 * 1000;
};

onMounted(async () => {
  await Promise.all([
    communicationStore.fetchMessages(iamStore.isSupplier),
    inventoryStore.fetchInventory(iamStore.isSupplier),
  ]);
  inventoryReady.value = !inventoryStore.error;
});
watch(locale, () => communicationStore.fetchMessages(iamStore.isSupplier));
</script>

<style scoped>
.communication-view {
  display: grid;
  gap: 18px;
}

.view-header,
.message-list article {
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

.header-actions {
  align-items: center;
  display: flex;
  gap: 10px;
}

.view-header span {
  color: #0d8cfb;
  font-size: 12px;
  font-weight: 900;
  text-transform: uppercase;
}

.view-header h2 {
  color: #021c45;
  font-size: 26px;
  font-weight: 950;
  margin: 6px 0;
}

.view-header p {
  color: #526780;
  font-weight: 700;
  margin: 0;
}

.message-list {
  display: grid;
  gap: 12px;
}

.message-list article {
  align-items: center;
  display: flex;
  gap: 16px;
  padding: 18px;
}

.message-list article.unread {
  border-color: #fc6910;
}

.message-list .star-button {
  background: #eff3fa;
  border: 1px solid #d9e5f6;
  border-radius: 8px;
  color: #fc6910;
  cursor: pointer;
  height: 40px;
  width: 40px;
  flex: 0 0 40px;
}

.message-list article > div {
  flex: 1;
  min-width: 0;
}

.message-list .read-action {
  flex: 0 0 auto;
  white-space: nowrap;
}

@media (max-width: 600px) {
  .message-list article {
    flex-wrap: wrap;
  }
  .message-list .read-action {
    margin-left: 56px;
  }
}

.message-list strong {
  color: #021c45;
  font-weight: 950;
}

.message-list .historical-label {
  color: #7a5a20;
  font-size: 12px;
  margin: 0 0 4px;
}

.message-list p,
.message-list small {
  color: #526780;
  display: block;
  font-weight: 700;
  margin: 4px 0 0;
}
</style>
