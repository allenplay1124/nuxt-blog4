<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'

const { data: articles } = await useAsyncData('heatmap-articles', () => {
  return queryCollection('content')
    .where('path', 'LIKE', '/articles/%')
    .where('status', '=', true)
    .select('pubDate')
    .all()
})

// GitHub 熱力圖格點尺寸：15px 方塊、3px 間距
const CELL = 15
const GAP = 3
const PITCH = CELL + GAP

const currentYear = new Date().getFullYear()
const yearEnd = new Date(currentYear, 11, 31)
// 起點往前推回當週日，讓每欄都從「日」開始
const startDate = new Date(currentYear, 0, 1)
startDate.setDate(startDate.getDate() - startDate.getDay())

const pad = (n: number) => String(n).padStart(2, '0')

const postsByDate = computed(() => {
  const counts = new Map<string, number>()
  ;(articles.value || []).forEach((a) => {
    if (!a.pubDate) return
    const date = String(a.pubDate).split(' ')[0]
    counts.set(date, (counts.get(date) || 0) + 1)
  })
  return counts
})

const days = computed(() => {
  const out: Array<{ date: string; count: number; inYear: boolean }> = []
  for (const d = new Date(startDate); d <= yearEnd; d.setDate(d.getDate() + 1)) {
    const inYear = d.getFullYear() === currentYear
    const date = `${d.getFullYear()}-${pad(d.getMonth() + 1)}-${pad(d.getDate())}`
    out.push({ date, inYear, count: inYear ? postsByDate.value.get(date) || 0 : 0 })
  }
  return out
})

const totalWeeks = computed(() => Math.ceil(days.value.length / 7))
const chartWidth = computed(() => totalWeeks.value * PITCH - GAP)

const maxCount = computed(() => Math.max(1, ...days.value.map((d) => d.count)))

// 依當年最高單日篇數等分 4 級，文章少時也看得出深淺
const level = (count: number) =>
  count === 0 ? 0 : Math.min(4, Math.ceil((count / maxCount.value) * 4))

const levelClass = [
  'bg-[#ebedf0] dark:bg-[#161b22]',
  'bg-[#9be9a8] dark:bg-[#0e4429]',
  'bg-[#40c463] dark:bg-[#006d32]',
  'bg-[#30a14e] dark:bg-[#26a641]',
  'bg-[#216e39] dark:bg-[#39d353]',
]

// 月份標籤對齊該月第一週的欄位，間隔太近就跳過避免重疊
const monthLabels = computed(() => {
  const labels: Array<{ col: number; label: string }> = []
  let last = -99
  for (let m = 0; m < 12; m++) {
    const first = new Date(currentYear, m, 1)
    const offsetDays = Math.round((first.getTime() - startDate.getTime()) / 86400000)
    const col = Math.floor(offsetDays / 7)
    if (col - last < 3) continue
    labels.push({ col, label: `${m + 1}月` })
    last = col
  }
  return labels
})

const weekdayLabels = ['日', '一', '二', '三', '四', '五', '六']

// 自製 tooltip：原生 title 有約 1 秒延遲
type Tip = { date: string; count: number; x: number; y: number; below: boolean }

const hoverTip = ref<Tip | null>(null)
const pinnedTip = ref<Tip | null>(null)
const tip = computed(() => hoverTip.value ?? pinnedTip.value)

const makeTip = (e: Event, date: string, count: number): Tip => {
  const r = (e.currentTarget as HTMLElement).getBoundingClientRect()
  // 太靠視窗頂部時改顯示在格子下方
  const below = r.top < 56
  return {
    date,
    count,
    x: r.left + r.width / 2,
    y: below ? r.bottom : r.top,
    below,
  }
}

const closeTip = () => {
  hoverTip.value = null
  pinnedTip.value = null
}

const clickCell = (e: Event, date: string, count: number) => {
  if (pinnedTip.value?.date === date) return closeTip()
  pinnedTip.value = makeTip(e, date, count)
  hoverTip.value = null
}

onMounted(() => window.addEventListener('scroll', closeTip, { passive: true }))
onBeforeUnmount(() => window.removeEventListener('scroll', closeTip))
</script>

<template>
  <section class="mb-10" @click="closeTip">
    <div class="flex items-baseline gap-2 mb-4">
      <h2 class="text-2xl font-bold tracking-tight">{{ currentYear }} 年發文熱力圖</h2>
      <p class="text-xs text-gray-500 dark:text-gray-400">
        今年共 {{ days.filter((d) => d.count > 0).reduce((s, d) => s + d.count, 0) }} 篇
      </p>
    </div>

    <div class="overflow-x-auto pb-1" @scroll.passive="closeTip">
      <div class="inline-flex flex-col min-w-max">
        <!-- 月份標頭 -->
        <div
          class="relative h-4 mb-1 ml-[35px]"
          :style="{ width: `${chartWidth}px` }"
        >
          <span
            v-for="m in monthLabels"
            :key="m.label"
            class="absolute top-0 text-[11px] leading-none whitespace-nowrap text-gray-500 dark:text-gray-400"
            :style="{ left: `${m.col * PITCH}px` }"
          >
            {{ m.label }}
          </span>
        </div>

        <div class="flex" :style="{ gap: `${GAP}px` }">
          <!-- 星期標籤（日～六） -->
          <div
            class="grid w-8 shrink-0"
            :style="{ gridTemplateRows: `repeat(7, ${CELL}px)`, gap: `${GAP}px` }"
          >
            <span
              v-for="(w, i) in weekdayLabels"
              :key="i"
              class="flex items-center text-[11px] leading-none text-gray-500 dark:text-gray-400"
            >
              {{ w }}
            </span>
          </div>

          <!-- 每欄一週、每列一天 -->
          <div
            class="grid grid-flow-col"
            :style="{ gridTemplateRows: `repeat(7, ${CELL}px)`, gap: `${GAP}px` }"
          >
            <template v-for="(day, i) in days" :key="i">
              <button
                v-if="day.inYear"
                type="button"
                class="rounded-[3px] transition-colors hover:ring-1 hover:ring-gray-400 dark:hover:ring-gray-500"
                :class="levelClass[level(day.count)]"
                :style="{ width: `${CELL}px`, height: `${CELL}px` }"
                :aria-label="`${day.date}：${day.count} 篇文章`"
                @mouseenter="hoverTip = makeTip($event, day.date, day.count)"
                @mouseleave="hoverTip = null"
                @focus="hoverTip = makeTip($event, day.date, day.count)"
                @blur="hoverTip = null"
                @click.stop="clickCell($event, day.date, day.count)"
              />
              <span
                v-else
                :style="{ width: `${CELL}px`, height: `${CELL}px` }"
              />
            </template>
          </div>
        </div>

        <!-- 圖例 -->
        <div
          class="flex items-center justify-end gap-1 mt-3 text-[11px] text-gray-500 dark:text-gray-400"
          :style="{ width: `${chartWidth + 35}px` }"
        >
          <span>少</span>
          <span
            v-for="(c, i) in levelClass"
            :key="i"
            class="rounded-[3px]"
            :class="c"
            :style="{ width: `${CELL}px`, height: `${CELL}px` }"
          />
          <span>多</span>
        </div>
      </div>
    </div>

    <!-- 資訊框：fixed 定位，不被 overflow-x-auto 裁切 -->
    <div
      v-if="tip"
      class="pointer-events-none fixed z-50 -translate-x-1/2 text-xs leading-none whitespace-nowrap rounded-md bg-gray-900 px-2.5 py-1.5 text-white shadow-lg dark:bg-gray-700"
      :class="tip.below ? 'translate-y-1.5' : '-translate-y-full -mt-1.5'"
      :style="{ left: `${tip.x}px`, top: `${tip.y}px` }"
    >
      {{ tip.date }}：{{ tip.count }} 篇文章
    </div>
  </section>
</template>
