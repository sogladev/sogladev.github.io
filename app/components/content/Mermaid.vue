<script setup lang="ts">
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
        fontSize: '16px',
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
  <figure class="my-6">
    <div
      ref="sourceEl"
      class="hidden"
      aria-hidden="true"
    >
      <slot />
    </div>
    <div
      ref="targetEl"
      class="flex justify-center overflow-x-auto"
    />
    <p
      v-if="error"
      class="text-sm text-red-500 text-center"
    >
      Mermaid error: {{ error }}
    </p>
  </figure>
</template>
