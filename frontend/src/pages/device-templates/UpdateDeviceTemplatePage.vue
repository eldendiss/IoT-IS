<template>
  <q-banner v-if="!templateCanEdit" class="q-mb-md" rounded dense color="warning" text-color="black">
    {{ t('device_template.read_only_synced') }}
  </q-banner>
  <DeviceTemplateForm
    v-if="templateData && sensorsData"
    v-model:template="templateData"
    v-model:sensors="sensorsData"
    :loading="submitting"
    :read-only="!templateCanEdit"
    @on-submit="submitForm"
  />
</template>

<script setup lang="ts">
import type { DeviceTemplateFormData } from '@/components/device-templates/DeviceTemplateForm.vue';
import DeviceTemplateForm from '@/components/device-templates/DeviceTemplateForm.vue';
import { ref } from 'vue';
import DeviceTemplateService from '@/api/services/DeviceTemplateService';
import SensorService from '@/api/services/SensorService';
import { toast } from 'vue3-toastify';
import { useRoute, useRouter } from 'vue-router';
import { handleError } from '@/utils/error-handler';
import type { SensorFormData } from '@/components/device-templates/SensorForm.vue';
import type { UpdateDeviceTemplateRequest } from '@/api/services/DeviceTemplateService';
import { useI18n } from 'vue-i18n';

const router = useRouter();
const route = useRoute();
const { t } = useI18n();

const templateData = ref<DeviceTemplateFormData>();
const sensorsData = ref<SensorFormData[]>([]);
const submitting = ref(false);
const templateCanEdit = ref(true);

const templateId = route.params.id as string;

async function getDeviceTemplate() {
  const { data, error } = await DeviceTemplateService.getDeviceTemplate(templateId);
  if (error) {
    handleError(error, 'Error fetching device template');
    return;
  }

  templateData.value = {
    name: data.name,
    deviceType: data.deviceType,
    isGlobal: data.isGlobal,
    enableMap: data.enableMap,
    enableGrid: data.enableGrid,
    enableGate: data.enableGate,
    gridRowSpan: data.enableGrid ? data.gridRowSpan ?? 1 : null,
    gridColumnSpan: data.enableGrid ? data.gridColumnSpan ?? 1 : null,
  };
  templateCanEdit.value = data.canEdit ?? true;
}
getDeviceTemplate();

async function getDeviceSensors() {
  const { data, error } = await SensorService.getTemplateSensors(templateId);
  if (error) {
    handleError(error, 'Error fetching sensors');
    return;
  }
  sensorsData.value = data.map((sensor) => ({
    id: sensor.id,
    tag: sensor.tag,
    name: sensor.name,
    unit: sensor.unit,
    accuracyDecimals: sensor.accuracyDecimals,
    group: sensor.group,
  }));
}
getDeviceSensors();

async function submitForm() {
  if (!templateCanEdit.value) {
    toast.error(t('device_template.read_only_synced'));
    return;
  }

  if (!templateData.value || !sensorsData.value) {
    console.error('Invalid form data');
    return;
  }

  submitting.value = true;

  const payload: UpdateDeviceTemplateRequest = {
    name: templateData.value.name,
    deviceType: templateData.value.deviceType,
    isGlobal: templateData.value.isGlobal,
    enableMap: templateData.value.enableMap,
    enableGrid: templateData.value.enableGrid,
    enableGate: templateData.value.enableGate,
    gridRowSpan: templateData.value.enableGrid ? templateData.value.gridRowSpan : null,
    gridColumnSpan: templateData.value.enableGrid ? templateData.value.gridColumnSpan : null,
  };

  const templateRes = await DeviceTemplateService.updateDeviceTemplate(templateId, payload);
  if (templateRes.error) {
    submitting.value = false;
    handleError(templateRes.error, 'Error updating device template');
    return;
  }

  const sensorRes = await SensorService.updateTemplateSensors(templateId, sensorsData.value);
  submitting.value = false;

  if (sensorRes.error) {
    handleError(sensorRes.error, 'Error updating sensors');
    return;
  }

  toast.success('Device template updated successfully');
  router.push('/device-templates');
}
</script>

<style lang="scss" scoped></style>
