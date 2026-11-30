<script setup lang="ts">
import { computed } from 'vue'
import { toIsoDateTime } from '~/utils/date'

const SITE_URL = 'https://allenplay.net'
const SITE_NAME = '艾玩不累格'
const AUTHOR_NAME = '吳佳霖'

const stringifyJsonLd = (value: unknown) =>
  JSON.stringify(value).replace(/</g, '\\u003c')

interface ArticleSchema {
  title: string
  description: string
  image?: string
  publishedTime: string
  modifiedTime?: string
  author?: string
  url?: string
  tags?: string[]
}

interface BreadcrumbItem {
  name: string
  url: string
}

const props = defineProps<{
  article?: ArticleSchema
  breadcrumbs?: BreadcrumbItem[]
}>()

const websiteSchema = computed(() => ({
  '@context': 'https://schema.org',
  '@type': 'WebSite',
  name: SITE_NAME,
  url: SITE_URL,
  author: {
    '@type': 'Person',
    name: AUTHOR_NAME,
    sameAs: ['https://github.com/allenplay1124', 'https://www.facebook.com/520allenplay']
  }
}))

const organizationSchema = computed(() => ({
  '@context': 'https://schema.org',
  '@type': 'Organization',
  name: SITE_NAME,
  url: SITE_URL,
  logo: `${SITE_URL}/favicon.ico`,
  sameAs: ['https://github.com/allenplay1124', 'https://www.facebook.com/520allenplay']
}))

const articleSchema = computed(() => {
  if (!props.article) return null
  
  return {
    '@context': 'https://schema.org',
    '@type': 'Article',
    headline: props.article.title,
    description: props.article.description,
    image: props.article.image
      ? (props.article.image.startsWith('http') ? props.article.image : `${SITE_URL}${props.article.image}`)
      : `${SITE_URL}/favicon.ico`,
    datePublished: toIsoDateTime(props.article.publishedTime) || props.article.publishedTime,
    dateModified: toIsoDateTime(props.article.modifiedTime) || toIsoDateTime(props.article.publishedTime) || props.article.publishedTime,
    author: {
      '@type': 'Person',
      name: props.article.author || AUTHOR_NAME,
      sameAs: ['https://github.com/allenplay1124', 'https://www.facebook.com/520allenplay']
    },
    publisher: {
      '@type': 'Organization',
      name: SITE_NAME,
      logo: {
        '@type': 'ImageObject',
        url: `${SITE_URL}/favicon.ico`
      }
    },
    mainEntityOfPage: {
      '@type': 'WebPage',
      '@id': props.article.url ? `${SITE_URL}${props.article.url}` : SITE_URL
    },
    keywords: props.article.tags?.join(', ')
  }
})

const breadcrumbSchema = computed(() => {
  if (!props.breadcrumbs || props.breadcrumbs.length === 0) return null
  
  return {
    '@context': 'https://schema.org',
    '@type': 'BreadcrumbList',
    itemListElement: props.breadcrumbs.map((item, index) => ({
      '@type': 'ListItem',
      position: index + 1,
      name: item.name,
      item: `${SITE_URL}${item.url}`
    }))
  }
})

useHead(() => ({
  script: [
    {
      key: 'ld-website',
      type: 'application/ld+json',
      innerHTML: stringifyJsonLd(websiteSchema.value)
    },
    {
      key: 'ld-organization',
      type: 'application/ld+json',
      innerHTML: stringifyJsonLd(organizationSchema.value)
    },
    ...(articleSchema.value ? [{
      key: 'ld-article',
      type: 'application/ld+json',
      innerHTML: stringifyJsonLd(articleSchema.value)
    }] : []),
    ...(breadcrumbSchema.value ? [{
      key: 'ld-breadcrumb',
      type: 'application/ld+json',
      innerHTML: stringifyJsonLd(breadcrumbSchema.value)
    }] : [])
  ]
}))
</script>
