<template>
  <nav aria-label="麵包屑導航" class="mb-6">
    <ol class="flex flex-wrap items-center gap-1.5 text-sm">
      <li v-for="(item, index) in items" :key="index" class="inline-flex items-center gap-1.5">
        <NuxtLink
          v-if="item.to && index !== items.length - 1"
          :to="item.to"
          class="text-cyan-600 hover:text-cyan-700 dark:text-cyan-400 dark:hover:text-cyan-300 hover:underline underline-offset-4 transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-cyan-500 rounded-sm"
        >
          {{ item.label }}
        </NuxtLink>
        <span
          v-else
          :aria-current="index === items.length - 1 ? 'page' : undefined"
          :class="index === items.length - 1 ? 'font-medium text-slate-700 dark:text-slate-200' : 'text-slate-500 dark:text-slate-400'"
        >
          {{ item.label }}
        </span>
        <UIcon
          v-if="index < items.length - 1"
          name="i-lucide-chevron-right"
          class="size-3.5 text-slate-400 dark:text-slate-500"
          aria-hidden="true"
        />
      </li>
    </ol>
  </nav>
</template>

<script setup lang="ts">
interface BreadcrumbItem {
  label: string
  to?: string
}

defineProps<{
  items: BreadcrumbItem[]
}>()
</script>
