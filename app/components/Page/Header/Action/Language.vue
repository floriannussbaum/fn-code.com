<template>
  <a
    :href="target.path"
    :hreflang="target.locale"
    rel="alternate"
    :aria-label="$t('ariaLabel.nav.action.language')"
    class="page-header-button"
    @click.prevent="action('toggleLanguage')"
  >
    <LanguageIcon class="h-full w-auto" />
  </a>
</template>

<script setup lang="ts">
import { computed, inject } from 'vue'
import { LanguageIcon } from '@heroicons/vue/24/outline'
import type { ActionType } from '~/components/ActionTransition.vue'

const action = inject<(type: ActionType) => void>('action', () => {})

const { locale } = useI18n()
const switchLocalePath = useSwitchLocalePath()

const target = computed(() => {
  const localeCode = locale.value === 'de' ? 'en' : 'de'
  return {
    locale: localeCode,
    path: switchLocalePath(localeCode).replace(/#.*$/, ''),
  }
})
</script>
