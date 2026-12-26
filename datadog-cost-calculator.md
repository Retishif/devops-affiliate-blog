---
title: Datadog Cost Calculator — Estimate Your Monthly Bill
description: Estimate your Datadog monthly bill from hosts, APM, log ingestion and indexing, containers and custom metrics — then compare optimizing Datadog vs self-hosting, engineering time included.
aside: false
pageClass: calculator-page
---

<script setup>
import DatadogCostCalculator from './.vitepress/theme/components/DatadogCostCalculator.vue'
</script>

<style>
/* Give the calculator more room than an article; keep prose at reading width. */
@media (min-width: 960px) {
  .calculator-page .VPDoc .container .content { max-width: 1072px; }
  .calculator-page .VPDoc .container .content-container { max-width: none; }
  .calculator-page .vp-doc > div > :not(.ddc) { max-width: 720px; }
}
</style>

# Datadog Cost Calculator

Datadog does not have one price. It has a set of meters — infrastructure
hosts, APM hosts, log ingestion, log indexing by retention, containers, and
custom metrics — and the bill is the sum of all of them. This calculator
prices each meter at Datadog's published US list prices (checked
7 December 2026), then compares three ways to cut the bill, with engineering
time priced in. The calculation runs in your browser; your
inputs are kept only in the page URL, so you can share a scenario.

<DatadogCostCalculator />

## How to use your numbers

Use measured usage, not guesses. In Datadog, the Usage and Plan pages show
host counts, ingested and indexed log volume, container counts, and custom
metric counts for previous months. Three details change the result more than
people expect:

- **Host counts are a high-water mark, not an average.** Datadog meters
  hosts hourly, discards roughly the top 1% of hours, and bills the highest
  remaining count. A recurring nightly peak sets your bill even if the
  cluster averages far less.
- **An APM host effectively costs $46/month** at annual list prices:
  $15 Infrastructure Pro plus $31 APM. Tracing a host that does not need it
  is rarely free.
- **Log ingestion and indexing are separate charges.** Ingestion is
  $0.10/GB for everything you send; indexing is priced per million events
  you keep searchable, by retention period. Filtering before indexing is
  usually the highest-leverage log saving.

The worked example behind the defaults — a 200-host Kubernetes platform
costing $6,630/month at annual list prices — is broken down in
[Datadog pricing at scale](/datadog-cost-at-scale).

## Optimize, migrate, or hybrid?

The calculator compares three options because the cheapest-looking one is
often wrong once engineering time is included:

1. **Optimize Datadog first.** Index fewer events, scope APM to services
   that need it, remove unbounded metric tags. No new infrastructure, low
   risk, usually the fastest payback.
2. **Move logs to self-hosted Loki.** This only pays when logs are a large
   share of the bill. In the default scenario logs are about 17% of the
   total, so self-hosting them costs more than it saves once maintenance
   time is counted. At ten times the log volume, the answer flips.
3. **Hybrid.** Self-host metrics and logs (Prometheus, Loki, Grafana),
   keep Datadog APM at standalone pricing. The vendor bill drops a lot;
   the question is whether the saving survives infra costs, maintenance
   hours, and a migration measured in hundreds of hours.

The architecture and operating trade-offs of the self-hosted side are
covered in
[building a Datadog alternative with Grafana, Loki, and Prometheus](/datadog-alternative-grafana-loki-prometheus).

## Assumptions and limitations

- US list prices in USD, checked 7 December 2026. Negotiated contracts,
  volume discounts, and commitment overage rates differ and are not modelled.
- Infrastructure Pro/Enterprise and APM under the Infrastructure Monitoring
  pricing model; standalone APM is used only in the hybrid option.
- Container and custom-metric allotments are pooled per account, as Datadog
  bills them. APM span ingestion/indexing beyond the per-host allotment,
  RUM, security products, synthetics, taxes, and support plans are excluded.
- Self-hosted infrastructure and maintenance figures are assumptions you
  can edit, not benchmarks or quotes. A one-hour change in monthly
  maintenance moves the result by your hourly rate.

Your invoice and contract are the only reliable sources for your own costs.
Verify current prices on Datadog's pricing page before making a decision.
