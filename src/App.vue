<script lang="ts" setup>
import { onMounted, ref } from 'vue';
import TimeZone from './TimeZone/index.vue'

const route = ref('')
const enterAction = ref({})

onMounted(() => {
  if (window.utools) {
    window.utools.onPluginEnter((action) => {
      route.value = action.code
      enterAction.value = action
    })
    window.utools.onPluginOut((isKill) => {
      route.value = ''
    })
  } else {
    // 浏览器预览模式，默认显示时区转换功能
    route.value = 'timezone'
  }
})
</script>

<template>
  <template v-if="route === 'timezone'">
    <TimeZone :enterAction="enterAction"></TimeZone>
  </template>
</template>
