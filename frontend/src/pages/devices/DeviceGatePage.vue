<template>
  <PageLayout
    :breadcrumbs="[
      { label: t('device.label', 2), to: '/devices' },
      { label: device?.name, to: `/devices/${deviceId}` },
      { label: 'Gate', to: `/devices/${deviceId}/gate` },
    ]"
  >
    <template v-if="device" #actions>
      <q-btn
        class="shadow bg-white"
        unelevated
        no-caps
        size="15px"
        text-color="grey-color"
        :icon="mdiTune"
        label="Settings"
        @click="settingsOpen = !settingsOpen"
      />
    </template>

    <template v-if="device" #default>
      <q-slide-transition>
        <div v-if="settingsOpen" class="settings-panel shadow bg-white q-pa-lg q-mb-lg">
          <div class="text-subtitle1 text-weight-medium q-mb-sm">Thresholds</div>
          <div class="row q-gutter-md items-end q-mb-md">
            <q-input
              v-model.number="threshold1"
              type="number"
              label="Threshold 1 — Orange"
              outlined
              dense
              class="threshold-input"
            />
            <q-input
              v-model.number="threshold2"
              type="number"
              label="Threshold 2 — Red"
              outlined
              dense
              class="threshold-input"
            />
          </div>
          <div v-if="allGroups.length > 0">
            <div class="text-subtitle1 text-weight-medium q-mb-sm">Sensor per Node</div>
            <div class="row q-gutter-md">
              <q-select
                v-for="group in allGroups"
                :key="group.name"
                v-model="selectedSensorTags[group.name]"
                :options="group.sensors.map((s) => ({ label: s.name, value: s.tag }))"
                :label="group.name"
                outlined
                dense
                emit-value
                map-options
                class="sensor-select"
              />
            </div>
          </div>
          <div class="row q-gutter-md items-center q-mt-md">
            <div class="legend-item">
              <div class="legend-dot" style="background: #4caf50"></div>
              <span>Normal (≤ TH1)</span>
            </div>
            <div class="legend-item">
              <div class="legend-dot" style="background: #ff9800"></div>
              <span>Warning (TH1 &lt; value ≤ TH2)</span>
            </div>
            <div class="legend-item">
              <div class="legend-dot" style="background: #f44336"></div>
              <span>Critical (&gt; TH2)</span>
            </div>
            <div class="legend-item">
              <div class="legend-dot" style="background: #2196f3"></div>
              <span>Offline / No data</span>
            </div>
          </div>
        </div>
      </q-slide-transition>

      <div v-if="allGroups.length === 0" class="q-mt-lg">
        <q-banner class="bg-grey-2 text-grey-8">
          No sensor groups configured. Assign a group name to sensors in the device template to use the gate view.
        </q-banner>
      </div>

      <div class="gate-layout">
        <!-- Left nodes -->
        <div class="gate-side gate-side--left">
          <template v-for="idx in 4" :key="`left-${idx}`">
            <div
              v-if="leftGroups[idx - 1]"
              class="gate-node shadow"
              :style="{ backgroundColor: getNodeColor(getGroupValue(leftGroups[idx - 1])) }"
            >
              <div class="gate-node__name">{{ leftGroups[idx - 1].name }}</div>
              <div class="gate-node__value">
                {{ formatValue(getGroupValue(leftGroups[idx - 1]), getGroupSensor(leftGroups[idx - 1])) }}
              </div>
              <div class="gate-node__status">{{ getStatusLabel(getGroupValue(leftGroups[idx - 1])) }}</div>
            </div>
            <div v-else class="gate-node gate-node--empty" />
          </template>
        </div>

        <!-- Center: gate pillars + person -->
        <div class="gate-center">
          <div class="gate-pillar-left"></div>
          <div class="gate-person-wrap">
            <div class="gate-label text-grey-7">Radiation Gate</div>
            <svg class="gate-person-svg" viewBox="0 0 60 155" xmlns="http://www.w3.org/2000/svg">
              <!-- Head -->
              <circle cx="30" cy="13" r="12" fill="none" stroke="#555" stroke-width="2.5" />
              <!-- Body -->
              <line x1="30" y1="25" x2="30" y2="82" stroke="#555" stroke-width="2.5" stroke-linecap="round" />
              <!-- Left arm -->
              <line x1="30" y1="44" x2="6" y2="62" stroke="#555" stroke-width="2.5" stroke-linecap="round" />
              <!-- Right arm -->
              <line x1="30" y1="44" x2="54" y2="62" stroke="#555" stroke-width="2.5" stroke-linecap="round" />
              <!-- Left leg -->
              <line x1="30" y1="82" x2="14" y2="138" stroke="#555" stroke-width="2.5" stroke-linecap="round" />
              <!-- Right leg -->
              <line x1="30" y1="82" x2="46" y2="138" stroke="#555" stroke-width="2.5" stroke-linecap="round" />
            </svg>
          </div>
          <div class="gate-pillar-right"></div>
        </div>

        <!-- Right nodes -->
        <div class="gate-side gate-side--right">
          <template v-for="idx in 4" :key="`right-${idx}`">
            <div
              v-if="rightGroups[idx - 1]"
              class="gate-node shadow"
              :style="{ backgroundColor: getNodeColor(getGroupValue(rightGroups[idx - 1])) }"
            >
              <div class="gate-node__name">{{ rightGroups[idx - 1].name }}</div>
              <div class="gate-node__value">
                {{ formatValue(getGroupValue(rightGroups[idx - 1]), getGroupSensor(rightGroups[idx - 1])) }}
              </div>
              <div class="gate-node__status">{{ getStatusLabel(getGroupValue(rightGroups[idx - 1])) }}</div>
            </div>
            <div v-else class="gate-node gate-node--empty" />
          </template>
        </div>
      </div>
    </template>
  </PageLayout>
</template>

<script setup lang="ts">
import { useRoute } from 'vue-router';
import { computed, onUnmounted, reactive, ref } from 'vue';
import { useStorage } from '@vueuse/core';
import DeviceService from '@/api/services/DeviceService';
import DataPointService from '@/api/services/DataPointService';
import { useI18n } from 'vue-i18n';
import { mdiTune } from '@quasar/extras/mdi-v7';
import PageLayout from '@/layouts/PageLayout.vue';
import { handleError } from '@/utils/error-handler';
import type { DeviceResponse } from '@/api/services/DeviceService';
import { useSignalR } from '@/composables/useSignalR';
import type { LastDataPoint } from '@/models/LastDataPoint';
import type { SensorData } from '@/models/SensorData';
import {
  subscribeToDeviceDataPoints,
  subscribeToLastDataPointEvents,
  unsubscribeFromDeviceDataPoints,
} from '@/utils/signalrDataPoints';

const { t } = useI18n();
const { connection, connect } = useSignalR();
const route = useRoute();

const deviceId = route.params.id.toString();
const device = ref<DeviceResponse>();
const settingsOpen = ref(false);

const threshold1 = useStorage<number>(`gateThreshold1_${deviceId}`, 100);
const threshold2 = useStorage<number>(`gateThreshold2_${deviceId}`, 1000);
const selectedSensorTags = useStorage<Record<string, string>>(`gateSelectedSensors_${deviceId}`, {});

const lastDataPointValues = reactive(new Map<string, number | null | undefined>());

function getLastValue(devId: string, sensorTag: string) {
  return lastDataPointValues.get(`${devId}-${sensorTag}`);
}

function setLastDataPointValue(dataPoint: LastDataPoint) {
  lastDataPointValues.set(`${dataPoint.deviceId}-${dataPoint.tag}`, dataPoint.value);
}

const sensors = computed<SensorData[]>(() => {
  return (
    device.value?.deviceTemplate?.sensors.map((sensor) => ({
      id: sensor.id,
      deviceId: device.value?.id ?? '',
      tag: sensor.tag,
      name: sensor.name,
      unit: sensor.unit,
      accuracyDecimals: sensor.accuracyDecimals,
      group: sensor.group,
    })) ?? []
  );
});

interface SensorGroup {
  name: string;
  sensors: SensorData[];
}

const allGroups = computed<SensorGroup[]>(() => {
  const groupMap = new Map<string, SensorData[]>();
  for (const sensor of sensors.value) {
    if (sensor.group) {
      if (!groupMap.has(sensor.group)) {
        groupMap.set(sensor.group, []);
      }
      groupMap.get(sensor.group)!.push(sensor);
    }
  }
  return Array.from(groupMap.entries()).map(([name, sensorList]) => ({ name, sensors: sensorList }));
});

const leftGroups = computed(() => allGroups.value.slice(0, 4));
const rightGroups = computed(() => allGroups.value.slice(4, 8));

function getGroupSensor(group: SensorGroup): SensorData | null {
  const selectedTag = selectedSensorTags.value[group.name];
  const found = selectedTag ? group.sensors.find((s) => s.tag === selectedTag) : null;
  return found ?? group.sensors[0] ?? null;
}

function getGroupValue(group: SensorGroup): number | null | undefined {
  const sensor = getGroupSensor(group);
  if (!sensor) return undefined;
  return getLastValue(sensor.deviceId, sensor.tag);
}

function formatValue(value: number | null | undefined, sensor: SensorData | null): string {
  if (value === null || value === undefined || !sensor) return '-';
  const decimals = sensor.accuracyDecimals ?? 2;
  return `${value.toFixed(decimals)} ${sensor.unit ?? ''}`.trim();
}

function getNodeColor(value: number | null | undefined): string {
  if (value === null || value === undefined) return '#2196f3';
  if (value > threshold2.value) return '#f44336';
  if (value > threshold1.value) return '#ff9800';
  return '#4caf50';
}

function getStatusLabel(value: number | null | undefined): string {
  if (value === null || value === undefined) return 'Offline';
  if (value > threshold2.value) return 'Critical';
  if (value > threshold1.value) return 'Warning';
  return 'Normal';
}

async function getDevice() {
  const { data, error } = await DeviceService.getDevice(deviceId);
  if (error) {
    handleError(error, t('device.toasts.loading_failed'));
    return;
  }
  device.value = data;
  await getLastDataPoints();
}
void getDevice();

async function getLastDataPoints() {
  for (const sensor of sensors.value) {
    const { data } = await DataPointService.getLatestDataPoints(deviceId, sensor.tag);
    if (!data) continue;
    setLastDataPointValue({
      deviceId,
      tag: sensor.tag,
      value: data.value ?? null,
      ts: data.ts ?? null,
      latitude: data.latitude ?? null,
      longitude: data.longitude ?? null,
      gridX: data.gridX ?? null,
      gridY: data.gridY ?? null,
    });
  }
}

async function subscribeDeviceUpdates() {
  await connect();
  await subscribeToDeviceDataPoints(connection, deviceId);
}
void subscribeDeviceUpdates();

const unsubscribeFromLastDataPointUpdates = subscribeToLastDataPointEvents(connection, setLastDataPointValue);

onUnmounted(() => {
  void unsubscribeFromDeviceDataPoints(connection, deviceId);
  unsubscribeFromLastDataPointUpdates();
});
</script>

<style lang="scss" scoped>
.settings-panel {
  border-radius: 8px;
}

.threshold-input,
.sensor-select {
  min-width: 180px;
}

.legend-item {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  font-size: 0.82rem;
  color: #555;
}

.legend-dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  flex-shrink: 0;
}

.gate-layout {
  display: grid;
  grid-template-columns: 1fr auto 1fr;
  gap: 1.5rem;
  align-items: stretch;
  min-height: 440px;
}

.gate-side {
  display: flex;
  flex-direction: column;
  gap: 0.85rem;
  justify-content: center;
}

.gate-node {
  border-radius: 10px;
  padding: 1rem 1.25rem;
  color: #ffffff;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 92px;
  transition: background-color 0.4s ease;
  text-align: center;
}

.gate-node--empty {
  background-color: #f0f0f0 !important;
  border: 2px dashed #ddd;
  border-radius: 10px;
  min-height: 92px;
  box-shadow: none !important;
}

.gate-node__name {
  font-size: 0.78rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  opacity: 0.9;
  line-height: 1.2;
}

.gate-node__value {
  font-size: 1.55rem;
  font-weight: 700;
  margin-top: 0.3rem;
  line-height: 1.1;
}

.gate-node__status {
  font-size: 0.72rem;
  font-weight: 500;
  opacity: 0.88;
  margin-top: 0.25rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.gate-center {
  display: flex;
  flex-direction: row;
  align-items: stretch;
  gap: 0;
}

.gate-pillar-left,
.gate-pillar-right {
  width: 6px;
  background: linear-gradient(180deg, #9e9e9e, #757575);
  border-radius: 4px;
  align-self: stretch;
  flex-shrink: 0;
}

.gate-person-wrap {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 0 1.25rem;
  gap: 0.5rem;
}

.gate-label {
  font-size: 0.72rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  white-space: nowrap;
}

.gate-person-svg {
  width: 80px;
  height: 208px;
}

@media (max-width: 768px) {
  .gate-layout {
    grid-template-columns: 1fr 50px 1fr;
    gap: 0.6rem;
  }

  .gate-person-svg {
    width: 44px;
    height: 120px;
  }

  .gate-person-wrap {
    padding: 0 0.3rem;
  }

  .gate-node__value {
    font-size: 1.1rem;
  }

  .gate-node__name {
    font-size: 0.68rem;
  }

  .gate-pillar-left,
  .gate-pillar-right {
    width: 4px;
  }
}

@media (max-width: 480px) {
  .gate-layout {
    grid-template-columns: 1fr 36px 1fr;
    gap: 0.35rem;
  }

  .gate-person-svg {
    display: none;
  }

  .gate-label {
    writing-mode: vertical-rl;
    text-orientation: mixed;
    font-size: 0.6rem;
  }
}
</style>
