<script setup lang="ts">
useSeo({
  title: '標籤雲',
  description: '瀏覽艾玩不累格所有文章標籤，探索感興趣的主題'
})

const { data: articles } = await useAsyncData("tags", () => {
  return queryCollection("content")
    .where("path", "LIKE", "/articles/%")
    .where("status", "=", true)
    .select("tags")
    .all();
});

const tags = computed(() => {
  if (!articles.value) return [];

  const counts = articles.value.reduce(
    (acc, article) => {
      for (const tag of article.tags || []) {
        acc[tag] = (acc[tag] || 0) + 1;
      }
      return acc;
    },
    {} as Record<string, number>,
  );

  return Object.entries(counts)
    .map(([tag, count]) => ({ tag, count }))
    .sort((a, b) => b.count - a.count);
});

const minCount = computed(() => tags.value[tags.value.length - 1]?.count || 1);
const maxCount = computed(() => tags.value[0]?.count || 1);

const tagRatio = (count: number) => {
  if (maxCount.value === minCount.value) return 0.5;
  return (count - minCount.value) / (maxCount.value - minCount.value);
};

const tagTierClass = (count: number) => {
  const ratio = tagRatio(count);
  if (ratio >= 0.6) {
    return "tag-item--core font-bold text-cyan-800 bg-cyan-500/10 border-cyan-500/35 hover:bg-cyan-500/15 hover:border-cyan-500 hover:text-cyan-700 dark:text-cyan-300 dark:bg-cyan-500/15 dark:border-cyan-400/45 dark:hover:bg-cyan-500/25 dark:hover:border-cyan-300 dark:hover:text-cyan-200";
  }
  if (ratio >= 0.25) {
    return "font-semibold text-slate-800 bg-slate-50/90 border-slate-300/70 hover:bg-cyan-500/10 hover:border-cyan-500 hover:text-cyan-700 dark:text-slate-100 dark:bg-slate-800/80 dark:border-slate-600/60 dark:hover:bg-cyan-500/15 dark:hover:border-cyan-400 dark:hover:text-cyan-200";
  }
  return "font-medium text-slate-600 bg-transparent border-slate-300/60 hover:bg-cyan-500/10 hover:border-cyan-500 hover:text-cyan-700 dark:text-slate-300 dark:bg-slate-900/40 dark:border-slate-700/80 dark:hover:bg-cyan-500/15 dark:hover:border-cyan-400 dark:hover:text-cyan-200";
};

const tagSize = (count: number) => {
  const min = 0.92;
  const max = 1.85;
  return `${(min + (max - min) * tagRatio(count)).toFixed(3)}rem`;
};
</script>

<template>
  <main>
    <JsonLd />
    <UContainer class="container mx-auto px-4 py-8">
      <Breadcrumb :items="[{ label: '首頁', to: '/' }, { label: '標籤雲' }]" />

      <header class="flex flex-wrap items-baseline justify-between gap-4 mb-8">
        <h1 class="tag-heading text-3xl sm:text-4xl font-black tracking-tight text-slate-900 dark:text-slate-50">
          標籤雲
        </h1>
        <p v-if="tags.length" class="text-sm text-slate-500 dark:text-slate-400 tabular-nums">
          共 {{ tags.length }} 個標籤
        </p>
      </header>

      <div v-if="!tags.length" class="tag-empty rounded-2xl border border-slate-200 dark:border-slate-800 p-10 text-center">
        <p class="text-slate-600 dark:text-slate-400 mb-3">目前還沒有建立任何文章標籤。</p>
        <NuxtLink to="/" class="text-sm font-medium text-cyan-600 dark:text-cyan-400 hover:underline">
          回到首頁瀏覽文章
        </NuxtLink>
      </div>

      <section v-else class="tag-cloud" aria-label="文章標籤雲">
        <div class="tag-cloud__grid" aria-hidden="true"></div>
        <div class="tag-cloud__items">
          <NuxtLink
            v-for="tag in tags"
            :key="tag.tag"
            :to="`/tags/${tag.tag}`"
            :style="{ '--tag-size': tagSize(tag.count) }"
            :class="[
              'tag-item inline-flex items-baseline gap-[0.35em] px-[0.75em] py-[0.35em] rounded-xl border transition duration-200 hover:-translate-y-0.5 hover:shadow-md hover:shadow-cyan-500/20 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-cyan-500 motion-reduce:transition-none motion-reduce:hover:translate-y-0',
              tagTierClass(tag.count),
            ]"
          >
            <span class="font-medium text-cyan-600/75 dark:text-cyan-400/80" aria-hidden="true">#</span>
            <span>{{ tag.tag }}</span>
            <span class="tag-item__count font-sans font-semibold tabular-nums opacity-75">{{ tag.count }}</span>
          </NuxtLink>
        </div>
      </section>
    </UContainer>
  </main>
</template>

<style scoped>
.tag-heading,
.tag-item--core {
  font-family: "Noto Serif TC", serif;
}

.tag-cloud {
  position: relative;
  overflow: hidden;
  border-radius: 1.25rem;
  border: 1px solid color-mix(in oklab, #06b6d4 22%, rgba(148, 163, 184, 0.25));
  padding: clamp(1.5rem, 4vw, 3rem);
  background:
    radial-gradient(
      90% 80% at 95% 0%,
      color-mix(in oklab, #06b6d4 12%, transparent) 0%,
      transparent 55%
    ),
    radial-gradient(
      70% 70% at 5% 100%,
      color-mix(in oklab, #06b6d4 8%, transparent) 0%,
      transparent 55%
    );
}

.tag-cloud__grid {
  position: absolute;
  inset: 0;
  pointer-events: none;
  background-image:
    linear-gradient(to right, color-mix(in oklab, #06b6d4 8%, transparent) 1px, transparent 1px),
    linear-gradient(to bottom, color-mix(in oklab, #06b6d4 8%, transparent) 1px, transparent 1px);
  background-size: 40px 40px;
  mask-image: radial-gradient(110% 100% at 50% 40%, #000 0%, transparent 80%);
  opacity: 0.6;
}

.tag-cloud__items {
  position: relative;
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  gap: 0.75rem 1rem;
}

.tag-item {
  font-size: var(--tag-size);
  line-height: 1.35;
}

.tag-item__count {
  font-size: 0.68em;
}
</style>
