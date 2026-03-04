<script setup>
import { ref, onMounted, onUnmounted, computed } from 'vue'

const localTime = ref(new Date())
const selectedTimezone = ref('America/New_York')
const customTime = ref('')
const useCustomTime = ref(false)

let timer = null

const timezones = [
  { value: 'Asia/Shanghai', label: '中国北京 (UTC+8)', offset: 8 },
  { value: 'Asia/Tokyo', label: '日本东京 (UTC+9)', offset: 9 },
  { value: 'Asia/Seoul', label: '韩国首尔 (UTC+9)', offset: 9 },
  { value: 'Asia/Singapore', label: '新加坡 (UTC+8)', offset: 8 },
  { value: 'Asia/Hong_Kong', label: '中国香港 (UTC+8)', offset: 8 },
  { value: 'Asia/Dubai', label: '阿联酋迪拜 (UTC+4)', offset: 4 },
  { value: 'Europe/London', label: '英国伦敦 (UTC+0/+1)', offset: 0 },
  { value: 'Europe/Paris', label: '法国巴黎 (UTC+1/+2)', offset: 1 },
  { value: 'Europe/Berlin', label: '德国柏林 (UTC+1/+2)', offset: 1 },
  { value: 'Europe/Moscow', label: '俄罗斯莫斯科 (UTC+3)', offset: 3 },
  { value: 'America/New_York', label: '美国纽约 (UTC-5/-4)', offset: -5 },
  { value: 'America/Los_Angeles', label: '美国洛杉矶 (UTC-8/-7)', offset: -8 },
  { value: 'America/Chicago', label: '美国芝加哥 (UTC-6/-5)', offset: -6 },
  { value: 'America/Toronto', label: '加拿大多伦多 (UTC-5/-4)', offset: -5 },
  { value: 'America/Vancouver', label: '加拿大温哥华 (UTC-8/-7)', offset: -8 },
  { value: 'America/Sao_Paulo', label: '巴西圣保罗 (UTC-3)', offset: -3 },
  { value: 'Australia/Sydney', label: '澳大利亚悉尼 (UTC+10/+11)', offset: 10 },
  { value: 'Australia/Melbourne', label: '澳大利亚墨尔本 (UTC+10/+11)', offset: 10 },
  { value: 'Pacific/Auckland', label: '新西兰奥克兰 (UTC+12/+13)', offset: 12 },
  { value: 'Pacific/Honolulu', label: '美国夏威夷 (UTC-10)', offset: -10 },
  { value: 'UTC', label: '协调世界时 (UTC)', offset: 0 }
]

const formatTime = (date, timezone) => {
  try {
    return date.toLocaleString('zh-CN', {
      timeZone: timezone,
      year: 'numeric',
      month: '2-digit',
      day: '2-digit',
      hour: '2-digit',
      minute: '2-digit',
      second: '2-digit',
      hour12: false
    })
  } catch (e) {
    return '无效时区'
  }
}

const formatTimeOnly = (date, timezone) => {
  try {
    return date.toLocaleTimeString('zh-CN', {
      timeZone: timezone,
      hour: '2-digit',
      minute: '2-digit',
      second: '2-digit',
      hour12: false
    })
  } catch (e) {
    return '--:--:--'
  }
}

const formatDateOnly = (date, timezone) => {
  try {
    return date.toLocaleDateString('zh-CN', {
      timeZone: timezone,
      year: 'numeric',
      month: '2-digit',
      day: '2-digit'
    })
  } catch (e) {
    return '----/--/--'
  }
}

const getWeekday = (date, timezone) => {
  const days = ['周日', '周一', '周二', '周三', '周四', '周五', '周六']
  try {
    const options = { timeZone: timezone, weekday: 'long' }
    const weekday = date.toLocaleDateString('zh-CN', options)
    const dayIndex = ['星期日', '星期一', '星期二', '星期三', '星期四', '星期五', '星期六'].indexOf(weekday)
    return dayIndex >= 0 ? days[dayIndex] : weekday
  } catch (e) {
    return ''
  }
}

const currentTime = computed(() => {
  return useCustomTime.value && customTime.value ? new Date(customTime.value) : localTime.value
})

const localTimezone = computed(() => {
  return Intl.DateTimeFormat().resolvedOptions().timeZone
})

const localTimezoneOffset = computed(() => {
  const offset = -new Date().getTimezoneOffset() / 60
  const sign = offset >= 0 ? '+' : ''
  return `UTC${sign}${offset}`
})

const convertedTime = computed(() => {
  return formatTime(currentTime.value, selectedTimezone.value)
})

const convertedTimeOnly = computed(() => {
  return formatTimeOnly(currentTime.value, selectedTimezone.value)
})

const convertedDateOnly = computed(() => {
  return formatDateOnly(currentTime.value, selectedTimezone.value)
})

const convertedWeekday = computed(() => {
  return getWeekday(currentTime.value, selectedTimezone.value)
})

const selectedTimezoneInfo = computed(() => {
  return timezones.find(tz => tz.value === selectedTimezone.value)
})

const allTimezonesTime = computed(() => {
  return timezones.map(tz => ({
    ...tz,
    time: formatTimeOnly(currentTime.value, tz.value),
    date: formatDateOnly(currentTime.value, tz.value),
    weekday: getWeekday(currentTime.value, tz.value)
  }))
})

const copyToClipboard = (text) => {
  if (window.utools) {
    window.utools.copyText(text)
    window.utools.showNotification('已复制到剪贴板')
  } else {
    navigator.clipboard.writeText(text)
    alert('已复制到剪贴板')
  }
}

const updateTime = () => {
  localTime.value = new Date()
}

onMounted(() => {
  updateTime()
  timer = setInterval(updateTime, 1000)
})

onUnmounted(() => {
  if (timer) {
    clearInterval(timer)
  }
})
</script>

<template>
  <div class="timezone-container">
    <div class="header">
      <h2>🕐 时区转换</h2>
    </div>

    <div class="current-time-section">
      <div class="local-time-card">
        <div class="card-label">当前本地时间</div>
        <div class="card-time">{{ formatTime(currentTime, localTimezone) }}</div>
        <div class="card-info">{{ localTimezone }} ({{ localTimezoneOffset }})</div>
      </div>
    </div>

    <div class="custom-time-section">
      <label class="custom-time-label">
        <input type="checkbox" v-model="useCustomTime" />
        使用自定义时间
      </label>
      <input 
        v-if="useCustomTime"
        type="datetime-local" 
        v-model="customTime"
        class="custom-time-input"
        step="1"
      />
    </div>

    <div class="converter-section">
      <div class="select-wrapper">
        <label>选择目标时区：</label>
        <select v-model="selectedTimezone" class="timezone-select">
          <option v-for="tz in timezones" :key="tz.value" :value="tz.value">
            {{ tz.label }}
          </option>
        </select>
      </div>

      <div class="result-card" v-if="selectedTimezoneInfo">
        <div class="result-header">
          <span class="result-label">{{ selectedTimezoneInfo.label }}</span>
        </div>
        <div class="result-time">{{ convertedTimeOnly }}</div>
        <div class="result-date">{{ convertedDateOnly }} {{ convertedWeekday }}</div>
        <button class="copy-btn" @click="copyToClipboard(convertedTime)">
          📋 复制
        </button>
      </div>
    </div>

    <div class="all-timezones-section">
      <h3>世界各地时间</h3>
      <div class="timezones-grid">
        <div 
          v-for="tz in allTimezonesTime" 
          :key="tz.value" 
          class="timezone-item"
          :class="{ active: tz.value === selectedTimezone }"
          @click="selectedTimezone = tz.value"
        >
          <div class="tz-label">{{ tz.label }}</div>
          <div class="tz-time">{{ tz.time }}</div>
          <div class="tz-date">{{ tz.date }} {{ tz.weekday }}</div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.timezone-container {
  padding: 20px;
  max-width: 800px;
  margin: 0 auto;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
}

.header {
  text-align: center;
  margin-bottom: 24px;
}

.header h2 {
  margin: 0;
  color: #333;
  font-size: 24px;
  font-weight: 600;
}

.current-time-section {
  margin-bottom: 20px;
}

.local-time-card {
  background: #f8f9fa;
  border: 1px solid #e9ecef;
  padding: 20px;
  border-radius: 8px;
  text-align: center;
  box-shadow: 0 2px 4px rgba(0,0,0,0.05);
}

.card-label {
  font-size: 14px;
  color: #666;
  margin-bottom: 8px;
}

.card-time {
  font-size: 28px;
  font-weight: bold;
  margin-bottom: 8px;
  font-family: 'SF Mono', 'Monaco', 'Consolas', monospace;
  color: #333;
}

.card-info {
  font-size: 12px;
  color: #999;
}

.custom-time-section {
  margin-bottom: 20px;
  display: flex;
  align-items: center;
  gap: 12px;
}

.custom-time-label {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
  font-size: 14px;
  color: #555;
}

.custom-time-input {
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 6px;
  font-size: 14px;
  background: white;
  color: #333;
}

.converter-section {
  margin-bottom: 24px;
}

.select-wrapper {
  margin-bottom: 16px;
}

.select-wrapper label {
  display: block;
  margin-bottom: 8px;
  font-weight: 500;
  color: #333;
}

.timezone-select {
  width: 100%;
  padding: 12px;
  border: 1px solid #ddd;
  border-radius: 6px;
  font-size: 14px;
  background: white;
  color: #333;
  cursor: pointer;
  transition: border-color 0.2s;
}

.timezone-select:focus {
  outline: none;
  border-color: #007bff;
  box-shadow: 0 0 0 3px rgba(0,123,255,0.1);
}

.result-card {
  background: #f8f9fa;
  border: 1px solid #e9ecef;
  border-radius: 8px;
  padding: 20px;
  text-align: center;
  box-shadow: 0 2px 4px rgba(0,0,0,0.05);
}

.result-header {
  margin-bottom: 12px;
}

.result-label {
  font-size: 16px;
  font-weight: 600;
  color: #333;
}

.result-time {
  font-size: 36px;
  font-weight: bold;
  color: #007bff;
  font-family: 'SF Mono', 'Monaco', 'Consolas', monospace;
  margin-bottom: 8px;
}

.result-date {
  font-size: 14px;
  color: #666;
  margin-bottom: 12px;
}

.copy-btn {
  background: #007bff;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
  transition: background 0.2s;
}

.copy-btn:hover {
  background: #0069d9;
}

.all-timezones-section h3 {
  margin: 0 0 16px 0;
  font-size: 18px;
  color: #333;
  font-weight: 600;
}

.timezones-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 12px;
}

.timezone-item {
  background: white;
  border: 1px solid #e9ecef;
  border-radius: 6px;
  padding: 12px;
  cursor: pointer;
  transition: all 0.2s;
  box-shadow: 0 1px 3px rgba(0,0,0,0.05);
}

.timezone-item:hover {
  border-color: #007bff;
  box-shadow: 0 2px 8px rgba(0,123,255,0.15);
}

.timezone-item.active {
  border-color: #007bff;
  background: #e7f3ff;
}

.tz-label {
  font-size: 12px;
  color: #666;
  margin-bottom: 4px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.tz-time {
  font-size: 20px;
  font-weight: bold;
  color: #333;
  font-family: 'SF Mono', 'Monaco', 'Consolas', monospace;
  margin-bottom: 4px;
}

.tz-date {
  font-size: 11px;
  color: #888;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .timezone-container {
    padding: 16px;
  }
  
  .timezones-grid {
    grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
  }
  
  .result-time {
    font-size: 28px;
  }
  
  .card-time {
    font-size: 24px;
  }
}

/* 深色模式支持 */
@media (prefers-color-scheme: dark) {
  .timezone-container {
    background-color: #1f2937;
  }
  
  .header h2 {
    color: #f3f4f6;
  }
  
  .local-time-card {
    background: #374151;
    border-color: #4b5563;
    box-shadow: 0 2px 4px rgba(0,0,0,0.3);
  }
  
  .card-label {
    color: #9ca3af;
  }
  
  .card-time {
    color: #f3f4f6;
  }
  
  .card-info {
    color: #d1d5db;
  }
  
  .custom-time-label {
    color: #d1d5db;
  }
  
  .custom-time-input {
    background: #374151;
    border-color: #4b5563;
    color: #f3f4f6;
  }
  
  .select-wrapper label {
    color: #f3f4f6;
  }
  
  .timezone-select {
    background: #374151;
    border-color: #4b5563;
    color: #f3f4f6;
  }
  
  .timezone-select:focus {
    border-color: #3b82f6;
    box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.3);
  }
  
  .result-card {
    background: #374151;
    border-color: #4b5563;
    box-shadow: 0 2px 4px rgba(0,0,0,0.3);
  }
  
  .result-label {
    color: #f3f4f6;
  }
  
  .result-date {
    color: #9ca3af;
  }
  
  .copy-btn {
    background: #3b82f6;
  }
  
  .copy-btn:hover {
    background: #2563eb;
  }
  
  .all-timezones-section h3 {
    color: #f3f4f6;
  }
  
  .timezone-item {
    background: #374151;
    border-color: #4b5563;
    box-shadow: 0 1px 3px rgba(0,0,0,0.3);
  }
  
  .timezone-item:hover {
    border-color: #3b82f6;
    box-shadow: 0 2px 8px rgba(59, 130, 246, 0.3);
  }
  
  .timezone-item.active {
    border-color: #3b82f6;
    background: #1e40af;
  }
  
  .tz-label {
    color: #9ca3af;
  }
  
  .tz-time {
    color: #f3f4f6;
  }
  
  .tz-date {
    color: #d1d5db;
  }
}
</style>
