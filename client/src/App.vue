<script setup>
import { ref } from "vue"

const count = ref(0)
</script>

<template>
  <main class="page-shell">
    <section class="card">
      <p class="eyebrow">Vue 3 + Vite + Jenkins</p>
      <h1>项目已准备好</h1>
      <p class="description">
        这是一个用于验证 Jenkins 自动构建流程的最小 Vue 3 项目。
      </p>

      <button type="button" @click="count++">
        点击次数：{{ count }}
      </button>

      <p class="hint">执行 npm run build 后，产物会生成在 client/dist。</p>
    </section>
  </main>
</template>
