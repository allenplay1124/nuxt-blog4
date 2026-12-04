<script setup lang="ts">
import { formatDate } from '~/utils/date'
import { computed } from 'vue'

useSeo({
  title: '歸檔',
  description: '按年份瀏覽所有文章歸檔'
})

const { data: articles } = await useAsyncData('archive', () => {
  return queryCollection('content')
    .where('path', 'LIKE', '/articles/%')
    .where('status', '=', true)
    .select('title', 'pubDate', 'path', 'category', 'tags')
    .order('pubDate', 'DESC')
    .all()
})

const groups = computed(() => {
  if (!articles.value) return []
  const grouped: Record<number, typeof articles.value> = {}
  articles.value.forEach((a) => {
    const year = new Date(a.pubDate).getFullYear()
    if (!grouped[year]) grouped[year] = []
    grouped[year].push(a)
  })
  return Object.entries(grouped)
    .map(([year, arts]) => ({
      year: Number(year),
      articles: arts.sort(
        (a, b) => new Date(b.pubDate).getTime() - new Date(a.pubDate).getTime()
      ),
    }))
    .sort((a, b) => b.year - a.year)
})
</script>

<template>
  <main class="container mx-auto px-4 py-8">
    <JsonLd />
    <Breadcrumb :items="[{ label: '首頁', to: '/' }, { label: '歸檔' }]" />
    <h1 class="text-3xl font-bold tracking-tight mb-8">歸檔</h1>

    <Heatmap />

    <template v-if="groups.length">
      <div v-for="group in groups" :key="group.year" class="mb-12">
        <div class="flex items-center justify-between mb-4">
          <span class="text-2xl font-bold tracking-tight">{{ group.year }} 年</span>
          <NuxtLink
            :to="`/archive/${group.year}`"
            class="text-sm text-cyan-500 hover:text-cyan-700 transition-colors"
          >
            查看全部 ({{ group.articles.length }} 篇)
          </NuxtLink>
        </div>
        <UTimeline
          :items="group.articles.map((a) => ({
            date: formatDate(a.pubDate),
            title: a.title,
            path: a.path,
            icon: 'i-lucide-file-text',
          }))"
        >
          <template #title="{ item }">
            <span v-if="item.category" class="text-xs font-medium bg-cyan-50 text-cyan-600 rounded px-1.5 py-0.5 mr-1">
              {{ item.category }}
            </span>
            <NuxtLink
              :to="item.path"
              class="text-blue-600 hover:text-blue-800 dark:text-cyan-400 dark:hover:text-cyan-300 transition-colors"
            >
              {{ item.title }}
            </NuxtLink>
            <div class="flex flex-wrap gap-1 text-sm text-gray-500 dark:text-gray-300 mt-1">
              <span
                v-for="tag in (item.tags || [])"
                :key="tag"
                class="bg-gray-100 text-gray-700 text-xs px-1.5 py-0.5 rounded"
              >
                {{ tag }}
              </span>
            </div>
          </template>
        </UTimeline>
      </div>
    </template>

    <p v-else class="text-gray-500">目前沒有文章</p>
  </main>
</template>
