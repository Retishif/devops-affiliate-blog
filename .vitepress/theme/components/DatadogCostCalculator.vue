<script setup>
import { computed, onMounted, reactive, ref, watch } from 'vue'

/*
  Datadog cost calculator — Cloud Native Craft
  Prices: Datadog US list prices, checked 7 December 2026.
  Update PRICES when Datadog changes list pricing, and update the
  "prices checked" date in datadog-cost-calculator.md at the same time.
*/
const PRICES = {
  infra: {
    pro: { annual: 15, monthly: 18, ondemand: 18 },
    enterprise: { annual: 23, monthly: 27, ondemand: 27 },
  },
  apm: { annual: 31, monthly: 36, ondemand: 36 },
  apmStandaloneAnnual: 36,
  logIngestionPerGb: 0.10,
  logIndexPerMillion: {
    15: { annual: 1.70, monthly: 2.04, ondemand: 2.55 },
    30: { annual: 2.50, monthly: 3.00, ondemand: 3.75 },
  },
  containerExtraPrepaid: 1,
  containerExtraOnDemandPerHour: 0.002,
  hoursPerMonth: 730,
  customMetricsPer100: 5,
  included: {
    pro: { containersPerHost: 5, customMetricsPerHost: 100 },
    enterprise: { containersPerHost: 10, customMetricsPerHost: 200 },
  },
}

const DEFAULTS = {
  hosts: 200,
  plan: 'pro',
  billing: 'annual',
  apmHosts: 80,
  logGb: 3000,
  indexedMillions: 500,
  retention: 15,
  containers: 1000,
  customMetrics: 20000,
  // Option A: optimise
  indexReductionPct: 40,
  apmHostsToRemove: 20,
  optimiseHours: 40,
  // Options B/C: self-hosted
  infraLogsOnly: 800,
  infraHybrid: 1200,
  maintenanceLogsOnly: 10,
  maintenanceHybrid: 20,
  migrationHours: 200,
  engineerRate: 100,
}

const CHOICES = {
  plan: ['pro', 'enterprise'],
  billing: ['annual', 'monthly', 'ondemand'],
  retention: [15, 30],
}

const state = reactive({ ...DEFAULTS })
const copied = ref(false)

const num = (v) => {
  const n = Number(v)
  return Number.isFinite(n) && n > 0 ? n : 0
}
const money = (v) =>
  new Intl.NumberFormat('en-US', {
    style: 'currency',
    currency: 'USD',
    maximumFractionDigits: 0,
  }).format(v)
const signedMoney = (v) => (v >= 0 ? money(v) : `−${money(Math.abs(v))}`)

const calc = computed(() => {
  const hosts = num(state.hosts)
  const apmHosts = Math.min(num(state.apmHosts), hosts || num(state.apmHosts))
  const billing = state.billing
  const included = PRICES.included[state.plan]

  const infraRate = PRICES.infra[state.plan][billing]
  const apmRate = PRICES.apm[billing]
  const indexRate = PRICES.logIndexPerMillion[state.retention][billing]

  const infra = hosts * infraRate
  const apm = apmHosts * apmRate
  const ingestion = num(state.logGb) * PRICES.logIngestionPerGb
  const indexing = num(state.indexedMillions) * indexRate

  const containerAllowance = hosts * included.containersPerHost
  const extraContainers = Math.max(0, num(state.containers) - containerAllowance)
  const containerRate =
    billing === 'ondemand'
      ? PRICES.containerExtraOnDemandPerHour * PRICES.hoursPerMonth
      : PRICES.containerExtraPrepaid
  const containersCost = extraContainers * containerRate

  const metricsAllowance = hosts * included.customMetricsPerHost
  const extraMetrics = Math.max(0, num(state.customMetrics) - metricsAllowance)
  const metricsCost = (extraMetrics / 100) * PRICES.customMetricsPer100

  const total = infra + apm + ingestion + indexing + containersCost + metricsCost
  const logsTotal = ingestion + indexing
  const rate = num(state.engineerRate)

  // Option A — optimise inside Datadog
  const aSaving =
    indexing * (Math.min(num(state.indexReductionPct), 100) / 100) +
    Math.min(num(state.apmHostsToRemove), apmHosts) * apmRate
  const aOneTime = num(state.optimiseHours) * rate
  const aPayback = aSaving > 0 ? aOneTime / aSaving : Infinity

  // Option B — move logs to self-hosted Loki
  const bNet = logsTotal - num(state.infraLogsOnly) - num(state.maintenanceLogsOnly) * rate

  // Option C — hybrid: self-host metrics + logs, keep Datadog APM standalone
  const cDatadogAfter = apmHosts * PRICES.apmStandaloneAnnual
  const cVendorReduction = total - cDatadogAfter
  const cNet = cVendorReduction - num(state.infraHybrid) - num(state.maintenanceHybrid) * rate
  const cMigration = num(state.migrationHours) * rate
  const cBreakEven = cNet > 0 ? cMigration / cNet : Infinity

  return {
    hosts, apmHosts, infraRate, apmRate, indexRate,
    infra, apm, ingestion, indexing,
    containerAllowance, extraContainers, containersCost,
    metricsAllowance, extraMetrics, metricsCost,
    total, annualTotal: total * 12, logsTotal,
    aSaving, aOneTime, aPayback,
    bNet, cDatadogAfter, cVendorReduction, cNet, cMigration, cBreakEven,
  }
})

const rows = computed(() => [
  { label: 'Infrastructure Monitoring', detail: `${count(calc.value.hosts)} hosts × ${money(calc.value.infraRate)}`, cost: calc.value.infra },
  { label: 'APM', detail: `${count(calc.value.apmHosts)} APM hosts × ${money(calc.value.apmRate)}`, cost: calc.value.apm },
  { label: 'Log ingestion', detail: `${num(state.logGb).toLocaleString('en-US')} GB × $0.10`, cost: calc.value.ingestion },
  { label: `Log indexing (${state.retention}-day)`, detail: `${num(state.indexedMillions).toLocaleString('en-US')}M events × $${calc.value.indexRate.toFixed(2)}`, cost: calc.value.indexing },
  { label: 'Containers over allotment', detail: `${calc.value.extraContainers.toLocaleString('en-US')} extra (allowance ${calc.value.containerAllowance.toLocaleString('en-US')})`, cost: calc.value.containersCost },
  { label: 'Custom metrics over allotment', detail: `${calc.value.extraMetrics.toLocaleString('en-US')} extra (allowance ${calc.value.metricsAllowance.toLocaleString('en-US')})`, cost: calc.value.metricsCost },
])

const count = (v) => v.toLocaleString('en-US')
const share = (cost) => (calc.value.total > 0 ? Math.round((cost / calc.value.total) * 100) : 0)
const months = (v, digits) => (Number.isFinite(v) ? `${v.toFixed(digits)} months` : 'Never')

// Form layout
const PLAN_SEGMENTS = [
  { key: 'plan', label: 'Infrastructure plan', options: [
    { value: 'pro', label: 'Pro' }, { value: 'enterprise', label: 'Enterprise' },
  ] },
  { key: 'billing', label: 'Billing', options: [
    { value: 'annual', label: 'Annual' }, { value: 'monthly', label: 'Monthly' }, { value: 'ondemand', label: 'On-demand' },
  ] },
  { key: 'retention', label: 'Indexed log retention', options: [
    { value: 15, label: '15 days' }, { value: 30, label: '30 days' },
  ] },
]
const USAGE_GROUPS = [
  { title: 'Hosts', fields: [
    { key: 'hosts', label: 'Infrastructure hosts' },
    { key: 'apmHosts', label: 'APM hosts' },
  ] },
  { title: 'Logs per month', fields: [
    { key: 'logGb', label: 'Ingested', unit: 'GB' },
    { key: 'indexedMillions', label: 'Indexed events', unit: 'million' },
  ] },
  { title: 'Containers and metrics', fields: [
    { key: 'containers', label: 'Average containers' },
    { key: 'customMetrics', label: 'Custom metrics' },
  ] },
]
const ASSUMPTION_GROUPS = [
  { title: 'A. Optimize Datadog', fields: [
    { key: 'indexReductionPct', label: 'Indexed events you can drop', unit: '%', max: 100 },
    { key: 'apmHostsToRemove', label: 'APM hosts to remove', unit: 'hosts' },
    { key: 'optimiseHours', label: 'One-time effort', unit: 'hours' },
  ] },
  { title: 'B. Self-hosted logs', fields: [
    { key: 'infraLogsOnly', label: 'Infrastructure', unit: '$ / month' },
    { key: 'maintenanceLogsOnly', label: 'Maintenance', unit: 'hours / month' },
  ] },
  { title: 'C. Hybrid', fields: [
    { key: 'infraHybrid', label: 'Infrastructure', unit: '$ / month' },
    { key: 'maintenanceHybrid', label: 'Maintenance', unit: 'hours / month' },
    { key: 'migrationHours', label: 'Migration effort', unit: 'hours' },
  ] },
]

const options = computed(() => {
  const c = calc.value
  const rate = num(state.engineerRate)
  return [
    {
      id: 'A', title: 'Optimize Datadog', net: c.aSaving,
      stats: [
        { label: 'One-time effort', value: money(c.aOneTime) },
        { label: 'Payback', value: months(c.aPayback, 1) },
      ],
      verdict: 'Lowest risk. Usually do this first.',
    },
    {
      id: 'B', title: 'Move logs to self-hosted Loki', net: c.bNet,
      stats: [
        { label: 'Datadog logs removed', value: money(c.logsTotal) },
        { label: 'Infra + maintenance', value: money(num(state.infraLogsOnly) + num(state.maintenanceLogsOnly) * rate) },
      ],
      verdict: c.bNet <= 0
        ? 'At this log volume, self-hosting logs costs more than it saves. Migration effort is not included.'
        : 'Logs are a large enough line for this to pay at your volume. Migration effort is not included.',
    },
    {
      id: 'C', title: 'Hybrid: keep Datadog APM only', net: c.cNet,
      stats: [
        { label: 'Datadog after', value: money(c.cDatadogAfter) },
        { label: 'Infra + maintenance', value: money(num(state.infraHybrid) + num(state.maintenanceHybrid) * rate) },
        { label: 'Migration', value: money(c.cMigration) },
        { label: 'Break-even', value: months(c.cBreakEven, 0) },
      ],
      verdict: 'Self-hosts metrics and logs. Only worth it if your team will happily own the pager for the new stack.',
    },
  ]
})
const bestOption = computed(() => {
  const best = options.value.reduce((a, b) => (b.net > a.net ? b : a))
  return best.net > 0 ? best.id : null
})

const PRESETS = [50, 200, 500]
const presetValues = (hosts) => {
  const scale = hosts / 200
  return Object.fromEntries(
    ['hosts', 'apmHosts', 'logGb', 'indexedMillions', 'containers', 'customMetrics']
      .map((key) => [key, Math.round(DEFAULTS[key] * scale)]),
  )
}
const activePreset = computed(() =>
  PRESETS.find((n) => Object.entries(presetValues(n)).every(([key, v]) => state[key] === v)),
)
function applyPreset(hosts) {
  Object.assign(state, presetValues(hosts))
}

function reset() {
  Object.assign(state, DEFAULTS)
}

// Shareable scenario links: state <-> URL query parameters
onMounted(() => {
  const params = new URLSearchParams(window.location.search)
  for (const key of Object.keys(DEFAULTS)) {
    if (!params.has(key)) continue
    const raw = params.get(key)
    // Ignore malformed or unknown values so a bad link cannot break the page.
    if (key in CHOICES) {
      const match = CHOICES[key].find((choice) => String(choice) === raw)
      if (match !== undefined) state[key] = match
    } else {
      const n = Number(raw)
      if (raw !== '' && Number.isFinite(n) && n >= 0) state[key] = n
    }
  }
})

watch(
  state,
  () => {
    if (typeof window === 'undefined') return
    const params = new URLSearchParams()
    for (const [key, value] of Object.entries(state)) {
      if (value !== DEFAULTS[key]) params.set(key, String(value))
    }
    const qs = params.toString()
    const { pathname, hash } = window.location
    // Keep history.state: VitePress ignores back/forward to entries with null state.
    window.history.replaceState(window.history.state, '', pathname + (qs ? `?${qs}` : '') + hash)
  },
  { deep: true },
)

async function copyLink() {
  try {
    await navigator.clipboard.writeText(window.location.href)
    copied.value = true
    setTimeout(() => (copied.value = false), 2000)
  } catch {
    copied.value = false
  }
}
</script>

<template>
  <section class="ddc" aria-label="Datadog cost calculator">
    <div class="ddc-toolbar">
      <div class="ddc-presets" role="group" aria-label="Start from a preset">
        <span class="ddc-eyebrow">Start from</span>
        <button
          v-for="n in PRESETS" :key="n" type="button" class="ddc-chip"
          :aria-pressed="activePreset === n" @click="applyPreset(n)"
        >{{ n }} hosts</button>
      </div>
      <div class="ddc-actions">
        <button type="button" class="ddc-btn ddc-btn-quiet" @click="reset">Reset</button>
        <button type="button" class="ddc-btn" @click="copyLink">
          <span aria-live="polite">{{ copied ? 'Link copied' : 'Copy scenario link' }}</span>
        </button>
      </div>
    </div>

    <div class="ddc-main">
      <div class="ddc-card ddc-inputs">
        <h3 class="ddc-title">Your usage</h3>

        <fieldset v-for="seg in PLAN_SEGMENTS" :key="seg.key" class="ddc-segment-field">
          <legend>{{ seg.label }}</legend>
          <div class="ddc-segment">
            <label v-for="o in seg.options" :key="o.value">
              <input v-model="state[seg.key]" type="radio" :name="`ddc-${seg.key}`" :value="o.value" />
              <span>{{ o.label }}</span>
            </label>
          </div>
        </fieldset>

        <fieldset v-for="group in USAGE_GROUPS" :key="group.title" class="ddc-group">
          <legend>{{ group.title }}</legend>
          <div class="ddc-fields">
            <label v-for="f in group.fields" :key="f.key" class="ddc-field">
              <span class="ddc-label">{{ f.label }}</span>
              <span class="ddc-control">
                <input v-model.number="state[f.key]" type="number" inputmode="decimal" min="0" />
                <span v-if="f.unit" class="ddc-unit">{{ f.unit }}</span>
              </span>
            </label>
          </div>
          <p v-if="group.title === 'Hosts' && num(state.apmHosts) > calc.apmHosts" class="ddc-hint">
            APM hosts are counted as {{ count(calc.apmHosts) }}: they can't exceed infrastructure hosts.
          </p>
        </fieldset>
      </div>

      <div class="ddc-card ddc-results">
        <div class="ddc-headline">
          <h3 class="ddc-eyebrow">Estimated monthly bill</h3>
          <p class="ddc-total" aria-live="polite">{{ money(calc.total) }}</p>
          <p class="ddc-sub">{{ money(calc.annualTotal) }} per year at list price</p>
        </div>

        <ul class="ddc-rows">
          <li v-for="row in rows" :key="row.label" :class="{ 'is-zero': row.cost === 0 }">
            <span class="ddc-row-label">{{ row.label }}</span>
            <span class="ddc-row-cost">{{ money(row.cost) }}</span>
            <span class="ddc-row-detail">{{ row.detail }}</span>
            <span class="ddc-row-share">{{ share(row.cost) }}%</span>
            <span class="ddc-bar" aria-hidden="true">
              <span :style="{ width: `${calc.total > 0 ? (row.cost / calc.total) * 100 : 0}%` }" />
            </span>
          </li>
        </ul>

        <p v-if="calc.total > 0" class="ddc-insight">
          <strong>Hosts are {{ share(calc.infra + calc.apm) }}% of this bill, logs
          {{ share(calc.logsTotal) }}%.</strong>
          Migrate the line that is actually large.
        </p>
      </div>
    </div>

    <div class="ddc-section-head">
      <h3 class="ddc-title">Three ways to cut it</h3>
      <p>Monthly effect after self-hosted infrastructure and maintenance time.</p>
    </div>

    <div class="ddc-options">
      <article
        v-for="o in options" :key="o.id" class="ddc-card ddc-option"
        :class="{ 'is-best': o.id === bestOption }"
      >
        <header>
          <span class="ddc-eyebrow">Option {{ o.id }}</span>
          <span v-if="o.id === bestOption" class="ddc-badge">Largest monthly saving</span>
        </header>
        <h4>{{ o.title }}</h4>
        <p class="ddc-net" :class="o.net > 0 ? 'is-saving' : o.net < 0 ? 'is-cost' : ''">
          {{ o.net > 0 ? '+' : '' }}{{ signedMoney(o.net) }}
          <span>{{ o.net > 0 ? 'saved / month' : o.net < 0 ? 'extra cost / month' : 'no change' }}</span>
        </p>
        <dl>
          <div v-for="s in o.stats" :key="s.label">
            <dt>{{ s.label }}</dt>
            <dd>{{ s.value }}</dd>
          </div>
        </dl>
        <p class="ddc-verdict">{{ o.verdict }}</p>
      </article>
    </div>

    <div class="ddc-card ddc-assumptions">
      <div class="ddc-assumptions-head">
        <div>
          <h3 class="ddc-title">Assumptions behind the options</h3>
          <p>Planning figures, not benchmarks. Replace them with your own.</p>
        </div>
        <label class="ddc-field ddc-rate">
          <span class="ddc-label">Loaded engineer rate</span>
          <span class="ddc-control">
            <input v-model.number="state.engineerRate" type="number" inputmode="decimal" min="0" />
            <span class="ddc-unit">$ / hour</span>
          </span>
        </label>
      </div>
      <div class="ddc-assumption-groups">
        <fieldset v-for="group in ASSUMPTION_GROUPS" :key="group.title" class="ddc-group">
          <legend>{{ group.title }}</legend>
          <label v-for="f in group.fields" :key="f.key" class="ddc-field">
            <span class="ddc-label">{{ f.label }}</span>
            <span class="ddc-control">
              <input v-model.number="state[f.key]" type="number" inputmode="decimal" min="0" :max="f.max" />
              <span class="ddc-unit">{{ f.unit }}</span>
            </span>
          </label>
        </fieldset>
      </div>
    </div>

    <p class="ddc-footnote">
      US list prices checked 7 December 2026. This is a model, not a quote:
      negotiated contracts, commitments, overage rates, taxes and other
      Datadog products are not included. Verify current pricing before deciding.
    </p>
  </section>
</template>

<style scoped>
.ddc {
  container-type: inline-size;
  margin: 2rem 0 3rem;
  color: var(--vp-c-text-1);
  font-size: 14px;
  line-height: 1.5;
}

/* Reset the article typography that VitePress applies inside .vp-doc */
.ddc h3, .ddc h4, .ddc p, .ddc ul, .ddc li, .ddc dl, .ddc dd, .ddc fieldset {
  margin: 0; padding: 0; border: 0; min-width: 0;
}
.ddc ul { list-style: none; }
.ddc p { line-height: 1.55; }
.ddc h3.ddc-title { font-size: 17px; font-weight: 600; line-height: 1.4; letter-spacing: -0.01em; }
.ddc .ddc-eyebrow { font-size: 13px; font-weight: 500; line-height: 1.4; letter-spacing: 0; color: var(--vp-c-text-2); }

.ddc-card {
  border: 1px solid var(--vp-c-divider);
  border-radius: 12px;
  background: var(--vp-c-bg);
  padding: 24px;
}

/* Toolbar */
.ddc-toolbar { display: flex; flex-wrap: wrap; justify-content: space-between; gap: 12px; margin-bottom: 16px; }
.ddc-presets, .ddc-actions { display: flex; flex-wrap: wrap; align-items: center; gap: 8px; }
.ddc-presets .ddc-eyebrow { margin-right: 4px; }
.ddc-chip, .ddc-btn {
  min-height: 36px; padding: 0 14px; border-radius: 8px; cursor: pointer;
  border: 1px solid var(--vp-c-divider); background: var(--vp-c-bg);
  color: var(--vp-c-text-1); font: inherit; font-weight: 500;
  transition: border-color 0.15s, background-color 0.15s, color 0.15s;
}
.ddc-chip:hover, .ddc-btn:hover { border-color: var(--vp-c-brand-1); color: var(--vp-c-brand-1); }
.ddc-chip[aria-pressed='true'] { border-color: var(--vp-c-brand-1); background: var(--vp-c-brand-soft); color: var(--vp-c-brand-1); }
.ddc-btn-quiet { border-color: transparent; background: transparent; color: var(--vp-c-text-2); }
.ddc-btn-quiet:hover { border-color: transparent; }
.ddc button:focus-visible, .ddc-segment input:focus-visible + span {
  outline: 2px solid var(--vp-c-brand-1); outline-offset: 2px;
}

/* Inputs */
.ddc-main { display: grid; gap: 16px; align-items: start; }
.ddc-inputs { display: grid; gap: 20px; }
.ddc legend { padding: 0; margin-bottom: 8px; font-size: 14px; font-weight: 600; }
.ddc-segment {
  display: flex; padding: 3px; border-radius: 9px; background: var(--vp-c-bg-soft);
  border: 1px solid var(--vp-c-divider);
}
.ddc-segment label { flex: 1 1 0; position: relative; cursor: pointer; }
.ddc-segment input { position: absolute; inset: 0; opacity: 0; margin: 0; cursor: pointer; }
.ddc-segment span {
  display: flex; align-items: center; justify-content: center; min-height: 32px;
  padding: 0 8px; border-radius: 6px; font-weight: 500; color: var(--vp-c-text-2); text-align: center;
}
.ddc-segment input:hover + span { color: var(--vp-c-text-1); }
.ddc-segment input:checked + span {
  background: var(--vp-c-bg); color: var(--vp-c-text-1); box-shadow: 0 0 0 1px var(--vp-c-divider), var(--vp-shadow-1);
}
.dark .ddc-segment input:checked + span { background: var(--vp-c-default-3); }
.ddc .ddc-group { padding-top: 20px; border-top: 1px solid var(--vp-c-divider); }
.ddc-group legend { float: left; width: 100%; }
.ddc-group legend + * { clear: both; }
.ddc-fields { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
.ddc-field { display: grid; gap: 6px; align-content: end; }
.ddc-label { font-size: 13px; line-height: 1.35; color: var(--vp-c-text-2); }
.ddc-control {
  display: flex; align-items: center; min-width: 0; height: 40px; border-radius: 8px;
  border: 1px solid var(--vp-c-border); background: var(--vp-c-bg);
  transition: border-color 0.15s, box-shadow 0.15s;
}
.ddc-control:hover { border-color: var(--vp-c-text-3); }
.ddc-control:focus-within { border-color: var(--vp-c-brand-1); box-shadow: 0 0 0 3px var(--vp-c-brand-soft); }
.ddc-control input {
  flex: 1; width: 100%; min-width: 0; height: 100%; padding: 0 12px; border: 0; outline: 0;
  background: transparent; color: var(--vp-c-text-1); font: inherit; font-size: 15px;
  font-variant-numeric: tabular-nums; appearance: textfield; -moz-appearance: textfield;
}
.ddc-control input::-webkit-inner-spin-button, .ddc-control input::-webkit-outer-spin-button { -webkit-appearance: none; margin: 0; }
.ddc-unit { padding-right: 12px; font-size: 13px; color: var(--vp-c-text-2); white-space: nowrap; }
.ddc .ddc-hint { margin-top: 10px; font-size: 13px; color: var(--vp-c-text-2); }

/* Results */
.ddc .ddc-results { padding: 0; overflow: hidden; }
.ddc-headline { padding: 24px; background: var(--vp-c-bg-soft); border-bottom: 1px solid var(--vp-c-divider); }
.ddc .ddc-total {
  margin: 4px 0 2px; font-size: clamp(36px, 7cqi, 48px); font-weight: 650; line-height: 1.15;
  letter-spacing: -0.025em; overflow-wrap: anywhere;
}
.ddc-sub { color: var(--vp-c-text-2); }
.ddc .ddc-rows { padding: 8px 24px; }
.ddc .ddc-rows li {
  display: grid; grid-template-columns: 1fr auto; column-gap: 16px; padding: 12px 0;
}
.ddc .ddc-rows li + li { border-top: 1px solid var(--vp-c-divider); }
.ddc-row-label { font-weight: 500; }
.ddc-row-cost { font-weight: 600; text-align: right; font-variant-numeric: tabular-nums; }
.ddc-row-detail, .ddc-row-share { font-size: 13px; color: var(--vp-c-text-2); font-variant-numeric: tabular-nums; }
.ddc-row-share { text-align: right; }
.ddc-bar { grid-column: 1 / -1; height: 6px; margin-top: 8px; border-radius: 0 4px 4px 0; background: var(--vp-c-default-soft); overflow: hidden; }
.ddc-bar span { display: block; height: 100%; border-radius: 0 4px 4px 0; background: var(--vp-c-brand-3); transition: width 0.25s ease-out; }
.is-zero .ddc-row-label, .is-zero .ddc-row-cost { color: var(--vp-c-text-2); font-weight: 400; }
.is-zero .ddc-bar { display: none; }
.ddc .ddc-insight { padding: 16px 24px 20px; border-top: 1px solid var(--vp-c-divider); color: var(--vp-c-text-2); }
.ddc-insight strong { color: var(--vp-c-text-1); }

/* Options */
.ddc-section-head { margin: 40px 0 16px; }
.ddc-section-head p, .ddc-assumptions-head p { color: var(--vp-c-text-2); }
.ddc-options { display: grid; gap: 16px; }
.ddc-option { display: flex; flex-direction: column; }
.ddc-option.is-best { border-color: var(--vp-c-brand-1); }
.ddc-option header { display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 4px 8px; min-height: 24px; }
.ddc-badge { padding: 2px 8px; border-radius: 6px; font-size: 12px; font-weight: 500; background: var(--vp-c-brand-soft); color: var(--vp-c-brand-1); }
.ddc .ddc-option h4 { margin-top: 6px; font-size: 16px; font-weight: 600; line-height: 1.4; letter-spacing: 0; }
.ddc .ddc-net { margin: 14px 0 16px; font-size: 28px; font-weight: 650; line-height: 1.2; letter-spacing: -0.02em; }
.ddc-net span { display: block; margin-top: 2px; font-size: 13px; font-weight: 400; letter-spacing: 0; color: var(--vp-c-text-2); }
.ddc-net.is-saving { color: var(--vp-c-success-1); }
.ddc-net.is-cost { color: var(--vp-c-danger-1); }
.ddc-option dl div { display: flex; justify-content: space-between; gap: 12px; padding: 7px 0; border-top: 1px solid var(--vp-c-divider); }
.ddc-option dt { color: var(--vp-c-text-2); font-weight: 400; }
.ddc-option dd { font-weight: 500; text-align: right; font-variant-numeric: tabular-nums; }
.ddc .ddc-verdict { padding-top: 14px; border-top: 1px solid var(--vp-c-divider); color: var(--vp-c-text-2); }

/* Assumptions */
.ddc-assumptions { margin-top: 16px; }
.ddc-assumptions-head { display: grid; gap: 16px; margin-bottom: 20px; }
.ddc-assumption-groups { display: grid; gap: 20px; }
.ddc-assumption-groups .ddc-field { margin-bottom: 12px; }
.ddc-assumption-groups .ddc-field:last-child { margin-bottom: 0; }
.ddc .ddc-footnote { margin-top: 16px; font-size: 13px; color: var(--vp-c-text-2); }

@container (min-width: 640px) {
  .ddc-assumptions-head { grid-template-columns: 1fr 200px; align-items: end; }
  .ddc-assumption-groups { grid-template-columns: repeat(3, 1fr); gap: 24px; }
}
@container (min-width: 760px) {
  .ddc-main { grid-template-columns: minmax(0, 1fr) minmax(0, 1.1fr); }
  .ddc-options { grid-template-columns: repeat(3, minmax(0, 1fr)); }
  .ddc-results { position: sticky; top: calc(var(--vp-nav-height) + 16px); }
}
@container (max-width: 480px) {
  .ddc-presets, .ddc-actions { width: 100%; }
  .ddc-presets .ddc-eyebrow { width: 100%; }
  .ddc-chip, .ddc-actions .ddc-btn { flex: 1; padding: 0 8px; }
  .ddc-actions .ddc-btn-quiet { flex: 0 0 auto; padding: 0 16px; border-color: var(--vp-c-divider); }
}
@container (max-width: 420px) {
  .ddc-card, .ddc-headline { padding: 18px; }
  .ddc .ddc-rows { padding: 6px 18px; }
  .ddc .ddc-insight { padding: 14px 18px 18px; }
  .ddc-segment span { font-size: 13px; padding: 0 4px; }
}
/* Below 16px, iOS Safari zooms the page when an input is focused. */
@media (pointer: coarse) {
  .ddc-control input { font-size: 16px; }
  .ddc-control, .ddc-chip, .ddc-btn { min-height: 44px; }
  .ddc-segment span { min-height: 40px; }
}
@media (prefers-reduced-motion: reduce) {
  .ddc * { transition: none !important; }
}
</style>
