<script setup lang="ts">
import type { PublicPublication } from '../../shared/types/science'

withDefaults(defineProps<{
  featured?: boolean
  issue: PublicPublication
  headingLevel?: 'h2' | 'h3'
  showEditorial?: boolean
}>(), {
  headingLevel: 'h2',
  showEditorial: true,
})
</script>

<template>
  <article class="issue-card" :class="{ 'issue-card--featured': featured }">
    <a
      :href="publicMediaUrl(issue.pdfKey) ?? undefined"
      class="issue-card__cover-link"
      :aria-label="`Open ${issue.title}, ${issue.issueLabel} PDF`"
      target="_blank"
      rel="noopener noreferrer"
    >
      <img
        class="issue-card__cover"
        :src="publicMediaUrl(issue.coverImageKey) ?? undefined"
        :alt="issue.coverImageAlt"
        width="992"
        height="1403"
        :loading="featured ? 'eager' : 'lazy'"
      >
    </a>
    <div class="issue-card__body">
      <component :is="headingLevel">{{ issue.issueLabel }}</component>
      <p class="issue-card__meta">
        <strong v-if="featured">Latest issue · </strong><time :datetime="issue.publicationDate">{{ formatIssueMonth(issue.publicationDate) }}</time> · {{ issue.pageCount }} pages
      </p>
      <slot name="description" />
    </div>

    <div class="issue-card__actions">
      <a class="button button--navy" :href="publicMediaUrl(issue.pdfKey) ?? undefined" download :aria-label="`Download issue: ${issue.issueLabel}`">Download issue</a>
      <a class="text-link" :href="publicMediaUrl(issue.pdfKey) ?? undefined" target="_blank" rel="noopener noreferrer" :aria-label="`Read in browser: ${issue.issueLabel}`">Read in browser <span aria-hidden="true">↗</span></a>
    </div>

    <details v-if="issue.summary || (showEditorial && (issue.editorial || issue.featuredReview))" :open="featured" class="issue-card__notes">
      <summary :aria-label="`Inside this issue: ${issue.issueLabel}`">Inside this issue</summary>
      <p v-if="issue.summary">{{ issue.summary }}</p>
      <div v-if="showEditorial && issue.editorial">
        <h3>Editorial</h3>
        <p>{{ issue.editorial }}</p>
      </div>
      <div v-if="showEditorial && issue.featuredReview">
        <h3>Featured review</h3>
        <p>{{ issue.featuredReview }}</p>
      </div>
    </details>
  </article>
</template>

<style scoped>
.issue-card {
  display: grid;
  grid-template-columns: clamp(4.5rem, 20vw, 8.5rem) minmax(0, 1fr);
  align-items: center;
  gap: 1rem clamp(1rem, 3vw, 2.5rem);
  padding-block: clamp(1.25rem, 3vw, 2rem);
  border-bottom: 1px solid var(--color-border);
}

.issue-card__cover-link {
  display: block;
  width: fit-content;
  max-width: 100%;
}

.issue-card__cover {
  width: 100%;
  height: auto;
  box-shadow: 0 4px 10px rgb(6 26 44 / 14%);
}

.issue-card__body {
  max-width: 63ch;
  overflow-wrap: anywhere;
}

.issue-card__body :is(h2, h3) {
  margin: 0 0 0.5rem;
  font-size: clamp(1.35rem, 3vw, 2.15rem);
}

.issue-card__meta {
  margin: 0;
  color: var(--color-text-muted);
  font-size: 0.95rem;
}

.issue-card__body :slotted(p) {
  margin-block: 0.75rem 0;
}

.issue-card__actions {
  display: flex;
  flex-wrap: wrap;
  grid-column: 1 / -1;
  align-items: center;
  gap: 0.75rem 1.25rem;
}

.issue-card__notes {
  grid-column: 1 / -1;
  width: 100%;
  max-width: 70ch;
}

.issue-card__notes summary {
  width: fit-content;
  padding-block: 0.5rem;
  color: var(--color-navy-800);
  cursor: pointer;
  font-weight: 650;
}

.issue-card__notes[open] summary {
  margin-bottom: 0.5rem;
}

.issue-card__notes h3 {
  margin-bottom: 0.35rem;
  font-size: 1.25rem;
}

.issue-card__notes p {
  white-space: pre-line;
  overflow-wrap: anywhere;
}

.issue-card--featured {
  padding: clamp(1.25rem, 4vw, 3rem);
  background: #f6f3eb;
  border: 0;
  grid-template-columns: minmax(0, 1fr);
}

.issue-card--featured .issue-card__cover-link {
  width: clamp(8rem, 37vw, 15rem);
}

.issue-card--featured .issue-card__body h2 {
  font-size: clamp(1.85rem, 4vw, 3.5rem);
}

@container (min-width: 38rem) {
  .issue-card__cover-link {
    grid-row: 1 / 3;
  }

  .issue-card__body {
    align-self: end;
  }

  .issue-card__actions {
    grid-column: 2;
    align-self: start;
  }

  .issue-card__notes {
    grid-column: 2 / -1;
  }

  .issue-card--featured {
    grid-template-columns: minmax(10rem, 0.55fr) minmax(0, 1.45fr);
  }

  .issue-card--featured .issue-card__cover-link {
    justify-self: center;
  }

  .issue-card--featured:has(.issue-card__notes) .issue-card__cover-link {
    grid-row: 1 / 4;
    align-self: start;
  }
}

@container (min-width: 62rem) {
  .issue-card:not(.issue-card--featured) {
    grid-template-columns: 8rem minmax(0, 1fr) auto;
  }

  .issue-card:not(.issue-card--featured) .issue-card__body {
    grid-column: 2;
  }

  .issue-card:not(.issue-card--featured) .issue-card__notes {
    grid-column: 2;
    align-self: start;
  }

  .issue-card:not(.issue-card--featured) .issue-card__actions {
    grid-column: 3;
    grid-row: 1 / 3;
    align-self: center;
  }
}
</style>
