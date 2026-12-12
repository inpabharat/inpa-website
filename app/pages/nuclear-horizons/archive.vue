<script setup lang="ts">
import type { PublicPublication } from '../../../shared/types/science'

const { data: response, error, status, refresh } = await useFetch<{ data: PublicPublication[] }>('/api/public/publications')
const issues = computed(() => response.value?.data ?? [])

useSeoMeta({
  title: 'Nuclear Horizons archive',
  description: 'Browse and download published issues of Nuclear Horizons from the Indian Nuclear Physics Association.',
  robots: () => issues.value.length ? 'index, follow' : 'noindex, follow',
})
</script>

<template>
  <div>
    <header class="container bulletin-masthead">
      <NuxtLink class="text-link archive-back" to="/nuclear-horizons">← Nuclear Horizons</NuxtLink>
      <h1>Nuclear Horizons archive</h1>
      <p>Browse published issues and download each complete bulletin as a PDF.</p>
    </header>

    <section class="container archive-list" aria-label="Published issues">
      <p v-if="status === 'pending'" class="placeholder-notice" role="status">Loading published issues…</p>
      <div v-else-if="error" class="archive-state" role="alert">
        <h2>The archive could not be loaded</h2>
        <p>Please try again in a moment.</p>
        <button class="button button--navy" type="button" @click="refresh()">Try again</button>
      </div>
      <div v-else-if="issues.length">
        <PublicationIssueCard v-for="issue in issues" :key="issue.id" :issue="issue" heading-level="h2" />
      </div>
      <PlaceholderNotice v-else message="No Nuclear Horizons issues are currently published." />
    </section>
  </div>
</template>

<style scoped>
.archive-back {
  margin-bottom: 0.75rem;
}

.archive-list {
  container-type: inline-size;
  padding-block: 0.5rem var(--section-space);
}

.archive-state {
  max-width: 44rem;
  padding: clamp(1.25rem, 4vw, 2.5rem);
  border: 1px solid var(--color-border);
  background: var(--color-surface-subtle);
}
</style>
