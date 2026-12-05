<script setup>
import { computed } from 'vue'
import {
  mdiOpenInNew,
  mdiCheckCircle,
  mdiCloseCircle,
  mdiInformationOutline,
  mdiAlertOutline,
} from '@mdi/js'

const props = defineProps({
  metadata: { type: Object, default: () => ({}) },
  // Contest `rules` echoed by /evaluate (or the contest's own rules), used to
  // show each stat against its requirement. Optional.
  rules: { type: Object, default: () => ({}) },
})

const m = computed(() => props.metadata || {})
const r = computed(() => props.rules || {})
const num = (n) => (n ?? 0).toLocaleString('en-US')

// Build a requirement check for a stat: null when no minimum is set, otherwise
// { min, meets } so the row can render a pass/fail chip.
const req = (min, value) =>
  min > 0 ? { min, meets: (value ?? 0) >= min } : null
const dateUTC = (v) =>
  v
    ? new Date(v).toLocaleDateString('en-US', {
        year: 'numeric',
        month: 'short',
        day: 'numeric',
        timeZone: 'UTC',
      })
    : '—'
// References and links come from XTools, which the backend treats as optional:
// when it is down or times out these fields are stored as null (not 0). Surface
// that honestly instead of rendering a misleading zero.
const refsUnavailable = computed(
  () => m.value.ref_new_count == null && m.value.ref_reused_count == null,
)
const linksUnavailable = computed(
  () => m.value.outgoing_links == null && m.value.incoming_links == null,
)
const statsUnavailable = computed(
  () => refsUnavailable.value || linksUnavailable.value,
)
const totalRefs = computed(() =>
  refsUnavailable.value
    ? null
    : (m.value.ref_new_count || 0) + (m.value.ref_reused_count || 0),
)

// Permanent link to the exact evaluated revision on the source wiki.
const revisionUrl = computed(() => {
  const { article_url, revision_id } = m.value
  if (!article_url || !revision_id) return null
  try {
    return `${new URL(article_url).origin}/wiki/Special:PermanentLink/${revision_id}`
  } catch {
    return null
  }
})

const rows = computed(() => [
  {
    label: 'Byte count',
    value: num(m.value.byte_count),
    req: req(r.value.min_byte_count, m.value.byte_count),
  },
  {
    label: 'Word count',
    value: num(m.value.word_count),
    req: req(r.value.min_word_count, m.value.word_count),
    hint: 'Total readable-prose words in the current article.',
  },
  // The submitter's authored words during the contest window (per-user delta) —
  // shown only when computed (present on newer submissions).
  ...(m.value.submitter_contribution
    ? [
        {
          label: 'Words added',
          value: num(m.value.submitter_contribution.words_net),
          hint: 'Words the submitter authored in this article during the contest period.',
          highlight: true,
        },
      ]
    : []),
  {
    label: 'References',
    value: refsUnavailable.value
      ? 'Unavailable'
      : `${num(totalRefs.value)} (${num(m.value.ref_new_count)} new, ${num(m.value.ref_reused_count)} reused)`,
    req: refsUnavailable.value ? null : req(r.value.min_reference_count, totalRefs.value),
    unavailable: refsUnavailable.value,
  },
  {
    label: 'Images',
    value: m.value.image_count == null ? 'Unavailable' : m.value.image_count_scope === 'submitter_campaign' ? `${num(m.value.image_count)} new` : num(m.value.image_count),
    req: m.value.image_count == null ? null : req(r.value.min_image_count, m.value.image_count),
    unavailable: m.value.image_count == null,
    hint: m.value.image_count_scope === 'submitter_campaign' ? 'Images added by the submitter during the campaign and still present in the article.' : 'Images recorded when this article was evaluated.',
  },
  { label: 'Creator', value: m.value.creator || '—' },
  { label: 'Created', value: dateUTC(m.value.created_at) },
  {
    label: 'Links',
    value: linksUnavailable.value
      ? 'Unavailable'
      : `${num(m.value.outgoing_links)} out · ${num(m.value.incoming_links)} in`,
    unavailable: linksUnavailable.value,
  },
])
</script>

<template>
  <div>
    <div class="d-flex align-center ga-1 mb-2">
      <a
        v-if="m.article_url"
        :href="m.article_url"
        target="_blank"
        rel="noopener noreferrer"
        class="text-h6"
      >
        {{ m.display_title || m.article_title }}
      </a>
      <span v-else class="text-h6">
        {{ m.display_title || m.article_title }}
      </span>
      <v-icon v-if="m.article_url" :icon="mdiOpenInNew" size="x-small" />
    </div>

    <v-alert
      v-if="statsUnavailable"
      type="warning"
      variant="tonal"
      density="compact"
      class="mb-3"
      :icon="mdiAlertOutline"
    >
      Reference and link counts could not be fetched because the XTools
      service did not respond. They are recorded as unavailable, not zero.
      Re-evaluating the article later will fill them in.
    </v-alert>

    <v-table density="comfortable">
      <tbody>
        <tr>
          <td class="text-medium-emphasis" style="width: 40%">Revision</td>
          <td class="font-weight-medium">
            <a
              v-if="revisionUrl"
              :href="revisionUrl"
              target="_blank"
              rel="noopener noreferrer"
            >
              {{ m.revision_id }}
            </a>
            <span v-else>{{ m.revision_id ?? '—' }}</span>
          </td>
        </tr>
        <tr v-for="row in rows" :key="row.label" :class="{ 'bg-primary-lighten-5': row.highlight }">
          <td class="text-medium-emphasis">
            <span class="d-inline-flex align-center ga-1">
              {{ row.label }}
              <v-tooltip v-if="row.hint" location="top" :text="row.hint" max-width="280">
                <template #activator="{ props: tip }">
                  <v-icon
                    v-bind="tip"
                    :icon="mdiInformationOutline"
                    size="13"
                    color="medium-emphasis"
                    style="cursor: help"
                  />
                </template>
              </v-tooltip>
            </span>
          </td>
          <td
            :class="
              row.unavailable
                ? 'text-warning font-weight-medium'
                : row.highlight
                  ? 'font-weight-bold text-primary'
                  : 'font-weight-medium'
            "
          >
            <span class="d-inline-flex align-center ga-2">
              {{ row.value }}
              <v-chip
                v-if="row.req"
                :color="row.req.meets ? 'success' : 'error'"
                size="x-small"
                variant="tonal"
                :prepend-icon="row.req.meets ? mdiCheckCircle : mdiCloseCircle"
              >
                min {{ num(row.req.min) }}
              </v-chip>
            </span>
          </td>
        </tr>
      </tbody>
    </v-table>
  </div>
</template>
