<script setup lang="ts">
const route = useRoute()

useHead({
  title: 'Articles - Articles & Tutorials',
  meta: [
    {
      name: 'description',
      content:
          'Technical articles, guides, and tutorials on software development.',
    },
  ],
})

defineOgImage('Article.takumi', {
  title: 'Articles',
  description: 'Technical articles, guides, and tutorials on software development.',
  labels: ['Sogladev'],
  url: withSiteUrl(route.path).value,
})
</script>

<template>
  <UContainer>
    <UPageHeader
      title="Articles"
      description="Technical articles, guides, and tutorials"
      :ui="{ root: 'relative border-b border-default py-0' }"
    />

    <UPageBody>
      <ListPage
        collection="articles"
        card-variant="compact"
      />
    </UPageBody>
  </UContainer>
</template>
