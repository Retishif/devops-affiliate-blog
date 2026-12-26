---
title: "Datadog Pricing at Scale: A 200-Host Cost Breakdown"
description: Discover what Datadog really costs for a 200-host Kubernetes environment. Explore Infrastructure, APM, log ingestion, indexing costs and self-hosted alternatives.
---

# How Much Does Datadog Really Cost at Scale?

> **Affiliate disclosure:** The DigitalOcean and Vultr links marked “affiliate” in the hosting section are referral links. If you sign up through them, we may earn a commission at no additional cost to you. Datadog links are direct, and our technical opinions remain our own.

Datadog's pricing page lists Infrastructure Monitoring Pro from $15 per host per month, billed annually ($18 on-demand). That is the starting price for one product, not for Datadog as a whole, and real bills rarely look like it, because Datadog pricing is a set of separate meters: infrastructure hosts, APM hosts, log ingestion, log indexing by retention period, containers, custom metrics, and every add-on product.

This guide builds a realistic monitoring cost for a 200-host Kubernetes platform from Datadog's published list prices. It shows the arithmetic for infrastructure and APM, explains why log ingestion and log indexing are billed separately, and compares annual with month-to-month billing. It then covers the billing rules that inflate invoices, how to cut costs without migrating, and when a self-hosted Grafana, Loki, and Prometheus stack is a reasonable alternative, and when it isn't.

::: info Pricing checked 7 December 2026
All prices are Datadog's public US list prices in USD, taken from the [Datadog price list](https://www.datadoghq.com/pricing/list/) and the [Datadog billing documentation](https://docs.datadoghq.com/account_management/billing/) on 7 December 2026. Prices change, and negotiated contracts often differ from list price. The scenario is a composite, not a specific customer. See [Sources and pricing methodology](#sources-and-pricing-methodology) for the assumptions.
:::

::: tip Estimate your own bill
The 200-host scenario below comes to **$6,630 per month** on annual billing, or $7,800 month-to-month. Enter your own usage in the [Datadog cost calculator](/datadog-cost-calculator) to see your number.
:::

## Contents

- [How Datadog pricing works](#how-datadog-pricing-works)
- [The 200-host Kubernetes scenario](#the-200-host-kubernetes-scenario)
- [Datadog monthly cost breakdown](#datadog-monthly-cost-breakdown)
- [Additional costs and billing considerations](#additional-costs-and-billing-considerations)
- [Where engineering teams typically overspend](#where-engineering-teams-typically-overspend)
- [How to reduce Datadog costs without migrating](#how-to-reduce-datadog-costs-without-migrating)
- [Grafana, Loki, and Prometheus as alternatives](#grafana-loki-and-prometheus-as-alternatives)
- [How to decide: a worked example](#how-to-decide-a-worked-example)
- [How to estimate your own monitoring savings](#how-to-estimate-your-own-monitoring-savings)
- [Where to host a self-managed observability stack](#where-to-host-a-self-managed-observability-stack)
- [Conclusion](#conclusion)
- [Sources and pricing methodology](#sources-and-pricing-methodology)

## How Datadog pricing works

Datadog bills each product on its own unit. The four that dominate most observability invoices are:

| Product | Billing unit | What drives it |
|---|---|---|
| Infrastructure Monitoring | Per host, per month | Number of hosts running the Agent (in Kubernetes, usually the nodes) |
| APM | Per APM host, per month | Hosts actively sending traces |
| Log ingestion | Per GB ingested | Uncompressed volume of every log sent to Datadog |
| Log indexing | Per million log events | Events kept searchable, priced by retention period |

Most products come in three billing modes on the price list: **billed annually** (a committed contract), **billed month-to-month**, and **billed on-demand**. The annual rate is the headline number on the pricing page.

Two details matter before doing any arithmetic:

- **APM is priced in combination with Infrastructure Monitoring.** The $31 APM host price applies when you buy APM under the Infrastructure Monitoring pricing model, and in that case every APM host must also have Pro or Enterprise Infrastructure Monitoring. Datadog's pricing FAQ lists standalone APM, without Infrastructure Monitoring, at $36 per host on annual billing.
- **Host counts are not monthly averages.** Datadog meters hosts hourly and bills on a high-water mark. The details are below in [How the high-water mark actually works](#how-the-high-water-mark-actually-works).

## The 200-host Kubernetes scenario

A SaaS company running its workloads on Kubernetes:

- **200 hosts** monitored with Infrastructure Pro (Kubernetes nodes running the Datadog Agent)
- **80 of those 200 hosts** run instrumented services that send traces (APM)
- **3 TB of logs ingested per month**, counted as 3,000 GB of uncompressed data
- **500 million log events indexed per month** with 15-day retention
- The 80 APM hosts are a subset of the 200 infrastructure hosts, so they are not counted twice

For scale, a rough event estimate can help check the assumptions: if the average uncompressed log event is around 1 KB, 3 TB is roughly 3 billion events, so indexing 500 million means about one event in six is searchable. Event sizes vary substantially, though, so use measured Datadog ingestion and indexing counts rather than this estimate. The rest is ingested, processed, and either archived or dropped.

## Datadog monthly cost breakdown

At annual-billing list prices:

| Component | Calculation | Monthly cost |
|---|---|---:|
| Infrastructure Pro | 200 hosts × $15 | $3,000 |
| APM (with Infrastructure) | 80 hosts × $31 | $2,480 |
| Log ingestion | 3,000 GB × $0.10 | $300 |
| Log indexing, 15-day retention | 500 × $1.70 per million events | $850 |
| **Total** | | **$6,630** |

That is **$79,560 per year** at list price, before containers, custom metrics, or any other product.

Two things stand out:

1. **Hosts dominate this bill.** Infrastructure and APM are $5,480, about 83% of the total. Logs are $1,150, about 17%. That matters later, because moving logs is the most common migration and it addresses the smaller part of this particular bill.
2. **An APM host effectively costs $46 per month** at annual rates: $15 for Infrastructure Pro plus $31 for APM. Enabling tracing on another host adds $31, but only if that host is already paying for infrastructure monitoring.

### Annual vs month-to-month billing

The same usage priced in all three billing modes:

| Component | Annual | Month-to-month | On-demand |
|---|---:|---:|---:|
| Infrastructure Pro (200 × $15 / $18 / $18) | $3,000 | $3,600 | $3,600 |
| APM (80 × $31 / $36 / $36) | $2,480 | $2,880 | $2,880 |
| Log ingestion (3,000 GB × $0.10) | $300 | $300 | $300 |
| Log indexing, 15-day (500 × $1.70 / $2.04 / $2.55) | $850 | $1,020 | $1,275 |
| **Monthly total** | **$6,630** | **$7,800** | **$8,055** |
| **Annualized** | **$79,560** | **$93,600** | **$96,660** |

Month-to-month billing costs about 18% more than annual billing for this workload, and on-demand about 21% more. Log ingestion is the only line that doesn't change.

The annual rate requires a commitment. What a commitment includes, and how usage above it is billed, is set product by product in your contract; the Subscription Details section of your Datadog plan settings shows the contract and on-demand price for each committed product. Datadog's [log billing documentation](https://docs.datadoghq.com/account_management/billing/log_management/) documents one specific rule: indexed log events above the monthly commitment are charged with a 50% premium. Don't assume that premium applies to hosts, APM, or other products. Commit too high and you pay for capacity you don't use; commit too low and you pay whatever overage rate your contract sets.

## Additional costs and billing considerations

### How the high-water mark actually works

A common claim is that one autoscaling spike sets your bill for the month. That is not quite right.

According to Datadog's [billing overview](https://docs.datadoghq.com/account_management/billing/) and [pricing documentation](https://docs.datadoghq.com/account_management/billing/pricing/), on the standard high-watermark plan:

1. Datadog records the number of hosts every hour.
2. At the end of the month, it discards the highest 1% of those hourly readings, roughly the top 7 to 8 hours of a 30- or 31-day month.
3. You are billed for the highest remaining hourly count.

The [APM billing page](https://docs.datadoghq.com/account_management/billing/apm_tracing_profiler/) describes the same rule concretely for APM hosts: hourly counts are sorted and you are billed on the ninth-highest measurement (the eighth-highest in February).

Verify the applicable plan and metering rules in your contract and the Subscription Details page; negotiated agreements and hybrid monthly/hourly plans can differ from the standard example below.

What that means in practice:

- **A one-off spike is usually free.** A four-hour incident that pushes the cluster from 200 to 300 nodes falls inside the discarded hours, so you are billed for 200.
- **A recurring peak is not.** If a nightly batch job scales from 150 to 200 nodes for two hours every day, that is about 60 hours at 200 in a month. Far more than 1% of hours, so you are billed for 200, even though the cluster averages closer to 150.
- **A sustained peak is not.** Any level held for more than roughly 8 hours in the month (not necessarily consecutive) becomes billable.

The billing unit for this rule is the peak level that persists, not the average. Clusters with a large difference between their daily peak and their average pay for the peak. Datadog also offers a **hybrid monthly/hourly plan**: you commit to a monthly minimum and host hours above it are billed at an hourly rate. The documentation describes it as suited to autoscaling and other ephemeral environments. Ask for both quotes if your node count swings widely.

### Containers

Infrastructure Pro includes 5 containers per host (Enterprise includes 10). The allotment is pooled across the account, and container usage is averaged hourly, per the [container billing documentation](https://docs.datadoghq.com/account_management/billing/containers/). Datadog Agent containers and Kubernetes pause containers are excluded.

200 Pro hosts give an allotment of 1,000 containers. A Kubernetes node often runs more than 5 application containers. As an illustration, if the cluster averages 15 billable containers per node:

| Cost item | Calculation | Monthly cost |
|---|---|---:|
| Billable containers above allotment | 200 × 15 = 3,000 average, minus 1,000 included = 2,000 | Not billed on its own |
| Prepaid containers (annual or month-to-month) | 2,000 × $1 per container | $2,000 |
| On-demand containers | 2,000 × 730 hours × $0.002 per container-hour | $2,920 |

The 15-per-node figure is an assumption, not a benchmark. Measure your own average container count before modeling this, because in a dense cluster this line can rival the APM bill.
Prepaid container capacity must be confirmed with Datadog Sales or Customer Success for your account; the price list shows list pricing and does not guarantee an available commitment or overage rate.

### Custom metrics

Infrastructure Pro includes 100 custom metrics per host (Enterprise includes 200), pooled across the account. Datadog identifies a custom metric by the unique combination of its metric name and tag values, including the host tag. The same metric with the same tags reported from two hosts therefore counts as two custom metrics, and every new tag value adds another. The billable count is the monthly average of the hourly count, per the [custom metrics billing documentation](https://docs.datadoghq.com/account_management/billing/custom_metrics/).

The price list shows $5 per additional 100 custom metrics at list price. This example assumes the cardinality-based billing model. Datadog also offers Metric Name pricing, and your contract may specify a different overage rate or included allowance.

200 Pro hosts give 20,000 custom metrics. One tag with unbounded values, such as a user ID or request ID, can exceed that on its own. For example, 10,000 custom metrics above the allotment would cost 100 × $5 = **$500 per month** at list price.

### APM allotments

Each APM host includes 150 GB of ingested spans and 1 million indexed spans per month, pooled across all APM hosts. For this scenario that is 12,000 GB of ingested spans and 80 million indexed spans. Above that, ingested spans cost $0.10 per GB and indexed spans $1.70 per million (15-day retention, annual). Tracing high-throughput services with no sampling is how teams exceed it.

### Every other product is a separate meter

Searches for Datadog pricing often concern products outside the core observability bill. Each has its own unit. A few from the current price list, at annual / month-to-month / on-demand rates:

| Product | Billing unit | List price |
|---|---|---|
| Cloud Cost Management Pro | Per $1,000 of cloud/SaaS spend, per month | $5 / $6 / $7.20 |
| Cloud Cost Management Enterprise | Per $1,000 of cloud/SaaS spend, per month | $10 / $12 / $15 |
| Cloud Security Management (CSM) Pro | Per host, per month | $10 / $12 / $12 |
| Database Monitoring | Per database host, per month | $70 / $84 / $84 |
| Continuous Profiler | Per profiled host, per month | $19 / $23 / $23 |

Incident Management, Case Management, and Cloudcraft are listed as products but are not modeled here. Check their current terms on the [Datadog pricing page](https://www.datadoghq.com/pricing/) if they matter to you.

## Where engineering teams typically overspend

- **Indexing logs nobody searches.** Health checks, debug output, and successful request logs indexed at full price.
- **Retention longer than the use case.** 30-day indexed retention costs $2.50 per million events against $1.70 for 15 days (annual rates).
- **Tracing every host by default.** Batch workers and internal tools rarely need full APM.
- **Unbounded tag values** that multiply custom metrics.
- **Dense nodes** that run far more containers than the per-host allotment.
- **A recurring peak** that sets the high-water mark every month.
- **Staging and test environments** monitored like production.
- **No usage alerts**, so growth is only noticed on the invoice.

## How to reduce Datadog costs without migrating

Fixing the bill inside Datadog is usually the cheapest first step. None of these require new infrastructure:

1. **Filter before indexing.** Use exclusion filters on indexes so that noisy logs are ingested and archived but not indexed. Ingestion costs $0.10 per GB; indexing is priced per event, so dropping high-volume, low-value events from the index has the most leverage.
2. **Match retention to the question you ask.** Keep 15-day or shorter retention for operational logs. For long-term compliance, Datadog's [Flex Logs](https://docs.datadoghq.com/logs/log_configuration/flex_logs/) price stored events far below standard indexing (the price list shows Flex Logs Storage at $0.05 per million events per month, annual), with separate compute charges for querying.
3. **Generate metrics from logs** for the counts and rates you chart, then stop indexing the underlying events.
4. **Scope APM to the services that need it**, and set sampling rules on high-throughput services.
5. **Review tags on custom metrics.** Remove unbounded values, and use the Metrics without Limits configuration to control which tags are indexed.
6. **Smooth or right-size recurring peaks**, or ask about the hybrid monthly/hourly plan if peaks are unavoidable.
7. **Commit at the right level.** Commit close to your steady state on an annual plan, and set usage monitors so overage is noticed before the invoice.

## Grafana, Loki, and Prometheus as alternatives

A common self-hosted replacement uses Prometheus for metrics, Loki for logs, Tempo for traces, and Grafana for dashboards and alerting. Costs move from a vendor invoice into infrastructure you run and time your team spends.

| Area | What you have to provide |
|---|---|
| **Compute** | Nodes for Prometheus, Loki ingesters and queriers, Tempo, and Grafana. Sized to peak ingestion and query load, not the average. |
| **Local storage** | Fast disks for the Prometheus TSDB, Loki write-ahead logs, and caches. |
| **Object storage** | Loki chunks and Tempo traces go to S3-compatible storage. Capacity is cheap per GB, but requests, retrieval, and network transfer have their own pricing. |
| **High availability** | Replicated ingesters, more than one Prometheus (or a long-term store such as Mimir or Thanos), and a Grafana database that survives a node loss. HA multiplies the compute line. |
| **Backup and retention** | Retention and compaction configuration, backups of Grafana dashboards and alert rules, and a tested restore. |
| **Monitoring the monitoring** | Something outside the stack has to alert you when Loki or Prometheus is down. |
| **Engineering time** | Upgrades, capacity planning, cardinality control, and on-call for the platform itself. |
| **Migration** | Rewriting dashboards, monitors, and queries in PromQL and LogQL, re-instrumenting services with OpenTelemetry, and running both systems in parallel. |

The infrastructure line is often small compared with the Datadog invoice. The engineering and operational line is the one people underestimate. You take on the pager for your observability system, and an outage there happens exactly when you need it most.

Self-hosting therefore doesn't automatically cost less. It swaps a variable vendor bill for fixed infrastructure plus engineering time. It saves money only when that total is lower and the team can operate it reliably.

For architecture, a Docker Compose reference configuration, Loki label design, and sizing guidance, see the [production-grade Datadog alternative using Grafana Loki and Prometheus](/datadog-alternative-grafana-loki-prometheus).

## When self-hosting makes sense

- **Log volume is high and growing**, and most of it is rarely searched but must be retained.
- **Long retention is required**, for compliance or audit, where object storage is much cheaper than indexed retention.
- **The team already runs stateful infrastructure** and has on-call capacity for another platform.
- **Data residency or control matters**, and you need telemetry stored in a region or account you choose.
- **The savings are measurable** after including engineering time, not just infrastructure.

## When self-hosting is a bad idea

- No one wants to own the stack, or there is no on-call capacity for it.
- The bill is small enough that engineering time costs more than the savings.
- You depend on Datadog features that are hard to replace, such as RUM, security products, or deep APM integrations.
- You are mid-contract with a large commitment.
- The plan is to migrate everything at once instead of moving one data type, measuring, and then continuing.

## How to decide: a worked example

Using the 200-host scenario at annual list prices ($6,630 per month), here are three options. **Every number below other than the Datadog list prices is an illustrative assumption.** Replace them with your own figures.

Illustrative assumptions:

- Internal engineering cost: $100 per hour, fully loaded.
- Self-hosted infrastructure for logs only (about 100 GB per day, 15-day retention, single region, basic HA): $800 per month for compute, object storage, and backups.
- Self-hosted infrastructure for logs and metrics: $1,200 per month.
- Steady-state maintenance: 10 hours per month for logs only; 20 hours per month for logs and metrics.

### Option A: Optimize the existing Datadog deployment

Index 40% fewer log events (500 million down to 300 million) and remove tracing from 20 hosts that don't need it.

- Indexing: 200 million × $1.70 per million = **$340 per month saved**
- APM: 20 × $31 = **$620 per month saved**
- Effort: about 40 hours once; no new infrastructure; low risk
- **Net: about $960 per month saved, roughly $4,000 of one-time effort**
- **Payback:** $4,000 ÷ $960 per month ≈ **4.2 months**

### Option B: Move logs to a self-hosted Loki stack

Logs cost $1,150 per month in this scenario. Moving all of them removes that line, but:

- Self-hosted infrastructure: −$800 per month
- Maintenance: 10 hours × $100 = −$1,000 per month
- **Net: about −$650 per month.** In this scenario, moving logs costs more than it saves.

This changes quickly with scale. At 10 times the log volume, the Datadog log line grows to about $11,500 per month, while self-hosted infrastructure and maintenance usually grow much more slowly. Logs-first migrations pay off when logs are the largest part of the bill. In this scenario they are not.

### Option C: Hybrid, keeping Datadog APM

Move metrics to Prometheus and logs to Loki, and keep Datadog APM for tracing. Without Datadog Infrastructure Monitoring, APM moves to standalone pricing, which Datadog's [pricing FAQ](https://www.datadoghq.com/pricing/) lists at $36 per host per month, billed annually.

This scenario assumes you no longer pay for Datadog Infrastructure, metrics, or logs. It does not include RUM, security products, CI visibility, or other Datadog products that may remain in a real deployment. Add their measured monthly cost separately when comparing the architectures.

- Datadog after migration: 80 × $36 = $2,880 per month, down from $6,630
- Vendor reduction: $3,750 per month
- Self-hosted infrastructure: −$1,200 per month
- Maintenance: 20 hours × $100 = −$2,000 per month
- **Net: about $550 per month saved**
- One-time migration (dashboards, alerts, Agent replacement, parallel running): assume 200 hours, $20,000
- **Break-even: about 36 months**, before accounting for migration downtime, contract termination terms, operational risk, and the cost of running the platform yourself

### What the example shows

| Option | Net monthly effect | One-time effort | Main risk |
|---|---:|---:|---|
| A. Optimize Datadog | about +$960 | about $4,000 | Low |
| B. Logs to Loki | about −$650 | Moderate | Logs are a small share of this bill |
| C. Hybrid with Datadog APM | about +$550 | about $20,000 | Long payback and new on-call burden |

For this particular workload, optimizing comes first. A migration becomes attractive when the line you move is large (often logs at high volume or long retention), when maintenance time is genuinely small because the team already runs similar systems, or when other reasons such as data residency matter. Re-run this with your own invoice. A one-hour change in maintenance assumptions moves Option C's monthly result by $100.

## How to estimate your own monitoring savings

1. Export the last three months of Datadog usage and cost by product from the Usage and Plan pages.
2. Rank the lines. Note which are host-based (infrastructure, APM, containers) and which are volume-based (log ingestion, indexing, custom metrics).
3. For each of the top three lines, ask whether the data can be reduced, sampled, moved to cheaper retention, or dropped.
4. Apply Option A-style optimizations first and measure the new baseline.
5. For anything you still want to move, estimate self-hosted infrastructure from measured ingestion and query load, not a guess.
6. Add engineering hours at your real internal rate, for both migration and steady state.
7. Compare total cost over 24 to 36 months, including parallel running, and be honest about the operational risk.

## Where to host a self-managed observability stack

If the numbers support self-hosting part of your telemetry, the platform underneath it matters less than its sizing, storage, and network costs. Pick the provider whose regions, storage, and operating model match your team, then benchmark with your own data.

**[DigitalOcean (affiliate)](https://www.awin1.com/cread.php?awinmid=123996&awinaffid=3152143)** suits teams that want relatively simple infrastructure:

- [Droplets (affiliate)](https://www.awin1.com/cread.php?awinmid=123996&awinaffid=3152143&ued=https%3A%2F%2Fwww.digitalocean.com%2Fproducts%2Fdroplets) for a VM-based deployment, such as a single-node or small Loki and Prometheus setup with Docker Compose.
- [DigitalOcean Kubernetes (affiliate)](https://www.awin1.com/cread.php?awinmid=123996&awinaffid=3152143&ued=https%3A%2F%2Fwww.digitalocean.com%2Fproducts%2Fkubernetes) for teams that already run Kubernetes and want to deploy Loki in its distributed mode.
- [Spaces (affiliate)](https://www.awin1.com/cread.php?awinmid=123996&awinaffid=3152143&ued=https%3A%2F%2Fwww.digitalocean.com%2Fproducts%2Fspaces) as S3-compatible object storage for Loki chunks. Check the [Spaces S3 compatibility notes](https://docs.digitalocean.com/products/spaces/reference/s3-compatibility/) against your Loki version.

**[Vultr (affiliate)](https://www.vultr.com/?ref=9935169)** is another option to benchmark:

- Cloud Compute instances for a self-managed stack on VMs.
- Vultr Kubernetes Engine (VKE) for a Kubernetes-based deployment.
- Regional coverage, which matters if you want telemetry stored close to the workloads that produce it, or in a specific jurisdiction.

Don't choose Kubernetes just because a provider offers it. For a small to medium stack, a few well-sized VMs with object storage are easier to run and debug. Kubernetes is worth it when you already operate it and need to scale Loki's read and write paths independently.

The right choice depends on workload size, availability requirements, your team's operational skills, and the total cost including network transfer. Compare current pricing on each provider's own pages before deciding. The [infrastructure sizing section of the self-hosted guide](/datadog-alternative-grafana-loki-prometheus#_5-infrastructure-sizing-storage-placement-recommendations) has starting sizes by daily log volume.

## Conclusion

**For a 200-host Kubernetes platform, the illustrative list-price bill is about $6,630 per month on annual billing and about $7,800 on month-to-month billing, before containers, custom metrics, and add-on products.** Host-based charges are most of that.

Start by trimming what you already pay for: logs nobody searches, retention you don't need, tracing on hosts that don't need it, and tags with unbounded values. Check whether a recurring peak is setting your host count. Migrate only the data where measured savings clearly exceed the engineering time to run the replacement. For many teams that is a hybrid: Datadog for APM, a self-hosted stack for high-volume logs.

## Sources and pricing methodology

**Sources** (checked 7 December 2026):

- [Datadog price list](https://www.datadoghq.com/pricing/list/): per-unit annual, month-to-month, and on-demand prices for every product used here.
- [Datadog pricing page and FAQ](https://www.datadoghq.com/pricing/): APM standalone pricing and the requirement for Infrastructure Monitoring on APM hosts.
- [Datadog billing overview](https://docs.datadoghq.com/account_management/billing/): hourly metering and the high-water mark for hosts.
- [Datadog billing pricing documentation](https://docs.datadoghq.com/account_management/billing/pricing/): high-watermark and hybrid monthly/hourly plans.
- [APM billing documentation](https://docs.datadoghq.com/account_management/billing/apm_tracing_profiler/): APM host counting and included spans.
- [Container billing documentation](https://docs.datadoghq.com/account_management/billing/containers/) and [custom metrics billing documentation](https://docs.datadoghq.com/account_management/billing/custom_metrics/): allotments and how usage is counted.
- [Log Management billing documentation](https://docs.datadoghq.com/account_management/billing/log_management/): commitments and the overage premium.

**Assumptions:**

- US list prices in USD for the US Datadog site, with no negotiated discount. Datadog advertises multi-year and volume discounts, so large customers often pay less.
- Infrastructure Pro, not Enterprise; APM purchased under the Infrastructure Monitoring pricing model.
- The 80 APM hosts are among the 200 infrastructure hosts.
- 3 TB means 3,000 GB of uncompressed log data. Indexed events use 15-day standard retention.
- Container and custom-metric usage are within allotments in the main table and modeled separately as illustrations.
- 730 hours per month for hourly-priced items.

**Limitations:** This is a list-price model of one illustrative workload, not a quote and not a measurement of any real environment. It excludes taxes, support plans, and products not listed. The self-hosted figures in the worked example are planning assumptions, not benchmarks or provider quotes. Your invoice and your contract are the only reliable sources for your own costs.

*This article is for general information. Prices and plans change, so verify against current vendor documentation before making decisions.*
