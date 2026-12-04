<script setup lang="ts">
import { computed } from 'vue'

const { data: articles } = await useAsyncData('heatmap-articles', () => {
  return queryCollection('content')
    .where('path', 'LIKE', '/articles/%')
    .where('status', '=', true)
    .select('pubDate')
    .all()
})

const postsByDate = computed(() => {
  const counts = new Map<string, number>()
  ;(articles.value || []).forEach((a) => {
    if (!a.pubDate) return
    const date = String(a.pubDate).split(' ')[0]
    counts.set(date, (counts.get(date) || 0) + 1)
  })
  return counts
})

const today = new Date()
today.setHours(0, 0, 0, 0)
const currentSunday = new Date(today)
currentSunday.setDate(today.getDate() - today.getDay())
const startDate = new Date(currentSunday)
startDate.setDate(currentSunday.getDate() - 52 * 7)

const weeks = computed(() => {
  const result: Array<Array<{ date: string; count: number }>> = []
  for (let w = 0; w < 53; w++) {
    const week: Array<{ date: string; count: number }> = []
    for (let d = 0; d < 7; d++) {
      const date = new Date(startDate)
      date.setDate(startDate.getDate() + w * 7 + d)
      const iso = date.toISOString().split('T')[0]
      week.push({ date: iso, count: postsByDate.value.get(iso) || 0 })
    }
    result.push(week)
  }
  return result
})

const levelColor = (count: number) => {
  if (count === 0) return 'bg-[#ebedf0] dark:bg-[#161b22]'
  if (count === 1) return 'bg-[#9be9a8]'
  if (count === 2) return 'bg-[#40c463]'
  return 'bg-[#30a14e]'
}

const weekdays = ['日', '一', '二', '三', '四', '五', '六']
</script>

<template>
  <section class="mb-10">
    <div class="flex items-center gap-2 mb-4">
      <h2 class="text-2xl font-bold tracking-tight">年度發文熱力圖</h2>
      <p class="text-xs text-gray-500 dark:text-gray-400">過去 12 個月發布頻率</p>
    </div>

    <div class="overflow-x-auto pb-6">
      <div class="inline-block min-w-full">
        <div class="flex items-end mb-2">
          <span
            v-for="d in 7"
            :key="d"
            class="w-8 text-[10px] text-gray-400 dark:text-gray-500 text-right pr-2"
          >
            {{ weekdays[d - 1] }}
          </span>
        </div>

        <div class="flex gap-1">
          <div
            v-for="(week, w) in weeks"
            :key="w"
            class="flex flex-col gap-1"
          >
            <div
              v-for="(cell, d) in week"
              :key="d"
              class="flex flex-col gap-1"
            >
              <button
                :key="cell.date"
                type="button"
                class="w-3 h-3 rounded border border-transparent transition-colors"
                :class="levelColor(cell.count)"
                :title="`${cell.date}：${cell.count} 篇文章`"
                aria-hidden="true"
              />
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="flex flex-wrap items-center gap-3 mt-3 text-xs text-gray-500 dark:text-gray-400">
      <span class="flex items-center gap-1">
        <span class="w-2 h-2 rounded bg-[#ebedf0] dark:bg-[#161b22]" /> 0
      </span>
      <span class="flex items-center gap-1">
        <span class="w-2 h-2 rounded bg-[#9be9a8]" /> 1
      </span>
      <span class="flex items-center gap-1">
        <span class="w-2 h-2 rounded bg-[#40c463]" /> 2
      </span>
      <span class="flex items-center gap-1">
        <span class="w-2 h-2 rounded bg-[#30a14e]" /> 3+
      </span>
    </div>
  </section>
</template>
