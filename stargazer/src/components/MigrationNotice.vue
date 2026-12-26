<template>
  <div class="migration-screen" :class="{ crt: crt }">
    <q-card class="migration-card">
      <q-card-section class="row items-center justify-between q-pb-sm">
        <div class="row items-center q-gutter-sm text-warning">
          <q-icon name="warning" size="md" />
          <span class="text-subtitle2 text-weight-bold sf-header">
            {{ t('migration.badge') }}
          </span>
        </div>
        <div class="row q-gutter-xs">
          <q-btn
            flat
            dense
            size="sm"
            label="PT-BR"
            :color="currentLocale === 'pt-BR' ? 'primary' : 'grey-5'"
            @click="switchLocale('pt-BR')"
          />
          <q-btn
            flat
            dense
            size="sm"
            label="EN"
            :color="currentLocale === 'en-US' ? 'primary' : 'grey-5'"
            @click="switchLocale('en-US')"
          />
        </div>
      </q-card-section>

      <q-separator />

      <q-card-section class="q-gutter-y-sm">
        <div class="text-h5 text-weight-bold sf-header text-primary">
          {{ t('migration.title') }}
        </div>
        <div class="text-subtitle1 text-warning text-weight-medium">
          {{ t('migration.subtitle', { appName }) }}
        </div>
        <p class="text-body1 q-mb-none">
          {{ t('migration.body') }}
        </p>
        <div class="migration-deadline q-pa-sm text-body2">
          <q-icon name="event_busy" color="negative" size="xs" class="q-mr-xs" />
          <strong>{{ t('migration.deadline') }}</strong>
        </div>
      </q-card-section>

      <q-separator />

      <q-card-section class="q-gutter-y-xs">
        <div class="text-subtitle2 text-weight-bold text-primary sf-header">
          {{ t('migration.backupTitle') }}
        </div>
        <ol class="migration-steps q-pl-md q-my-xs text-body2">
          <li>{{ t('migration.step1') }}</li>
          <li>{{ t('migration.step2') }}</li>
          <li>{{ t('migration.step3') }}</li>
        </ol>
      </q-card-section>

      <q-separator />

      <q-card-section class="q-gutter-y-md">
        <div class="row q-gutter-sm wrap">
          <q-btn
            outline
            color="primary"
            icon="open_in_new"
            :label="t('migration.openWorldforged')"
            type="a"
            href="https://caiotome.github.io/worldforged/"
            target="_blank"
            rel="noopener noreferrer"
          />
          <q-btn
            flat
            color="grey-4"
            icon="code"
            :label="t('migration.openRepo')"
            type="a"
            href="https://github.com/CaioTome/worldforged"
            target="_blank"
            rel="noopener noreferrer"
          />
        </div>

        <q-checkbox
          v-model="confirmed"
          color="warning"
          :label="t('migration.confirmLabel')"
        />

        <div class="row justify-end">
          <q-btn
            color="primary"
            text-color="dark"
            icon-right="arrow_forward"
            class="text-weight-bold"
            :disable="!confirmed"
            :label="t('migration.continueButton')"
            @click="$emit('confirm')"
          />
        </div>
      </q-card-section>
    </q-card>
  </div>
</template>

<script lang="ts">
import { computed, defineComponent, ref } from 'vue';
import { useI18n } from 'vue-i18n';
import { AppLocale, isAppLocale } from 'src/components/models';
import { applyRuntimeLocale } from 'src/i18n';
import { useConfig } from 'src/store/config';

export default defineComponent({
  name: 'MigrationNotice',
  props: {
    appName: {
      type: String,
      required: true,
    },
    crt: {
      type: Boolean,
      default: false,
    },
  },
  emits: ['confirm'],
  setup() {
    const { t } = useI18n();
    const config = useConfig();
    const confirmed = ref(false);

    const currentLocale = computed<AppLocale>(() =>
      isAppLocale(config.data.locale) ? config.data.locale : 'pt-BR'
    );

    const switchLocale = (locale: AppLocale) => {
      config.data.locale = locale;
      applyRuntimeLocale(locale);
    };

    return {
      t,
      confirmed,
      currentLocale,
      switchLocale,
    };
  },
});
</script>

<style scoped lang="sass">
.migration-screen
  min-height: 100vh
  width: 100%
  display: flex
  align-items: center
  justify-content: center
  padding: 16px
  overflow-y: auto
  background: var(--sf-dark-bg, #040c06)
  color: var(--sf-text-color, #eceff4)

.migration-card
  width: 100%
  max-width: 640px
  background: var(--sf-card-bg, #09170c)
  border: 2px solid var(--wf-hazard-color, #ebcb8b)

.migration-deadline
  border: 1px solid #ff4d36
  background: rgba(255, 77, 54, 0.12)
  border-radius: 2px

.migration-steps > li
  margin-bottom: 6px
  line-height: 1.45
</style>
