<script setup lang="ts">
const props = defineProps<{
  scrollable?: boolean
}>()

const sourceEl = ref<HTMLElement | null>(null)
const targetEl = ref<HTMLElement | null>(null)
const error = ref('')
const colorMode = useColorMode()
const instanceId = useId()
let renderCount = 0

async function renderDiagram() {
  if (!sourceEl.value || !targetEl.value) {
    return
  }

  const code = sourceEl.value.textContent?.trim() ?? ''
  if (!code) {
    return
  }

  try {
    const mermaid = (await import('mermaid')).default
    const theme = colorMode.value === 'dark' ? 'dark' : 'default'
    mermaid.initialize({
      startOnLoad: false,
      securityLevel: 'strict',
      theme,
      themeVariables: {
        fontSize: '18px',
      },
      flowchart: {
        useMaxWidth: false,
        curve: 'basis',
        nodeSpacing: 50,
        rankSpacing: 60,
        padding: 18,
      },
      sequence: {
        useMaxWidth: !props.scrollable,
      },
    })

    const id = `mermaid-${instanceId.replace(/:/g, '')}-${++renderCount}`
    const { svg } = await mermaid.render(id, code)
    targetEl.value.innerHTML = svg
    error.value = ''
  }
  catch (err) {
    error.value = err instanceof Error ? err.message : 'Failed to render diagram'
  }
}

onMounted(renderDiagram)
watch(() => colorMode.value, renderDiagram)
</script>

<template>
  <figure
    class="my-8 mx-auto w-[92%] max-w-4xl"
    :class="{ 'mermaid-wide': scrollable }"
  >
    <div
      ref="sourceEl"
      class="hidden"
      aria-hidden="true"
    >
      <slot />
    </div>
    <div
      ref="targetEl"
      class="overflow-x-auto"
      :class="scrollable ? 'mermaid-scrollable' : 'flex justify-center'"
      :tabindex="scrollable ? 0 : undefined"
      :role="scrollable ? 'region' : undefined"
      :aria-label="scrollable ? 'Scrollable diagram' : undefined"
    />
    <figcaption
      v-if="scrollable"
      class="text-sm text-muted text-center"
    >
      On smaller screens, scroll sideways to view the full diagram.
    </figcaption>
    <p
      v-if="error"
      class="text-sm text-red-500 text-center"
    >
      Mermaid error: {{ error }}
    </p>
  </figure>
</template>

<style scoped>
:deep(svg) {
  display: block;
  width: auto;
  max-width: 100% !important;
  height: auto;
}

.mermaid-scrollable :deep(svg) {
  margin-inline: auto;
  max-width: none !important;
}

.mermaid-wide {
  position: relative;
  left: 50%;
  width: min(94vw, 90rem);
  max-width: none;
  transform: translateX(-50%);
}

@media (min-width: 1024px) {
  .mermaid-wide {
    width: min(calc(100vw - 27rem), 90rem);
  }
}
</style>
