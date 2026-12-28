<script setup lang="ts">
const props = withDefaults(defineProps<{
  title?: string
  description?: string
  image?: string
  labels?: string[]
  tags?: string[]
  url?: string
}>(), {
  title: 'Untitled',
  description: '',
  image: '',
  labels: () => [],
  tags: () => [],
  url: 'https://sogladev.github.io',
})

const showImage = computed(() => !!props.image && !props.image.toLowerCase().endsWith('.svg'))
</script>

<template>
  <div class="w-full h-full flex flex-col bg-[#171e2c] text-white">
    <div class="flex flex-row flex-1 items-center px-16 pt-14 pb-8">
      <div class="flex flex-col flex-1 pr-12">
        <div
          v-if="labels.length"
          class="flex flex-row flex-wrap gap-3 mb-5"
        >
          <div
            v-for="label in labels"
            :key="label"
            class="flex px-4 py-2 rounded-lg border border-solid border-[#1f4a7a] bg-[#172a45] text-[#4da3ff] text-[20px]"
          >
            {{ label }}
          </div>
        </div>
        <div class="text-[48px] font-bold leading-tight line-clamp-3">
          {{ title }}
        </div>
        <div
          v-if="description"
          class="mt-4 text-[24px] leading-normal text-[#9aa3b2] line-clamp-2"
        >
          {{ description }}
        </div>
        <div
          v-if="tags.length"
          class="flex flex-row flex-wrap gap-2 mt-6"
        >
          <div
            v-for="tag in tags.slice(0, 4)"
            :key="tag"
            class="flex px-3 py-1.5 rounded-lg bg-[#252d3d] text-[#d5dae3] text-[18px]"
          >
            {{ tag }}
          </div>
        </div>
      </div>
      <img
        v-if="showImage"
        :src="image"
        width="420"
        height="315"
        class="rounded-2xl"
        style="object-fit: contain"
      >
    </div>
    <div class="flex flex-row items-center justify-between px-16 py-5 border-t border-solid border-[#252d3d]">
      <div class="flex flex-row items-center gap-3">
        <img
          src="/images/avatar.jpg"
          width="44"
          height="44"
          class="rounded-full"
        >
        <span class="text-[22px] font-bold">sogladev</span>
      </div>
      <div class="text-[18px] text-[#7f8a9b] line-clamp-1">
        {{ url }}
      </div>
    </div>
  </div>
</template>
