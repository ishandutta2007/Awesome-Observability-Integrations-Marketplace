![Awesome Observability Integrations Marketplace Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Observability-Integrations-Marketplace/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Observability-Integrations-Marketplace?style=social" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🔭 Awesome-Observability-Integrations-Marketplace

## 🌐 Top Observability Integrations Marketplace Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Plugin Catalogs, Integration Marketplaces & Self-Hosted Extension Frameworks*  

**Last updated: March 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Observability Integrations Marketplaces**. These platforms let you discover, install, and sometimes purchase integrations—data sources, dashboards, alerts, and apps—that extend observability tools to cover your specific stack without building connectors from scratch.



**Examples** include Datadog Marketplace, New Relic Instant Observability, Grafana Marketplace, Splunkbase, Dynatrace Hub, Atlassian Marketplace, ServiceNow Store, Salesforce AppExchange, AWS Marketplace, Cloudflare Apps, and their open-source equivalents (the category leaders and notable projects).



**Open-source emphasis**: This category has a **genuine open-source presence at the integration-framework layer**, though the marketplaces themselves are commercial distribution channels. **Grafana's plugin catalog** is the most open—**300+ plugins** built by Grafana Labs, partners, and the community, with the Marketplace adding a commercial path while **community and open-source plugins remain a core part** and developers can continue publishing free plugins . **OpenTelemetry Collector's receiver catalog** provides **100+ open-source receivers** for collecting telemetry from databases, cloud services, and infrastructure—the raw material that many marketplace integrations wrap . The gap versus SaaS is **curated discovery and commercial support guarantees**—Splunkbase's 2,000+ listings and Atlassian's 8,000+ apps represent ecosystem effects built over decades , while open-source frameworks provide the building blocks without the marketplace liquidity.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saas-hosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The global observability and IT integration marketplace sector is estimated at **$25B–$35B+ annually** (within the broader $100B+ cloud monitoring and enterprise app ecosystem) and is **moderately concentrated (oligopolistic / winner-take-most)** at the platform layer. A handful of hyperscale platforms (AWS, ServiceNow, Salesforce, Datadog, Atlassian, Splunk) capture the majority of commercial marketplace liquidity and enterprise budgets, while a vibrant, fragmented long tail of specialized SaaS vendors and open-source frameworks competes on niche integrations and developer-first telemetry.

## ☁️ SaaS/Hosted Platforms

| Platform | Description & Best For | Starting Price | Free Tier / Trial Limit | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS Marketplace](https://aws.amazon.com/marketplace)** | Cloud marketplace with observability & infrastructure software billed through AWS. **Best for**: AWS customers. | 3% seller fee on public SaaS offers (0.5% on professional services; 1.5% on renewals) | 12-month AWS Free Tier (750 hrs/mo EC2 `t2.micro`/`t3.micro`, 5 GB S3) + Always Free (1M Lambda reqs/mo) | ~$2.80T–$2.86T market cap ($128.7B AWS annual revenue) |
| **[ServiceNow Store](https://store.servicenow.com/)** | Certified standalone & in-product apps with NowScan security governance. **Best for**: ServiceNow customers. | ~$60,000+/yr for small deployments (~50 fulfillers; ~$130,000/yr median contract) | Free Personal Developer Instance (PDI) for learning/testing only (hibernates after ~10 days inactivity) | ~$150B–$175B+ market cap ($13.28B FY2025 revenue) |
| **[Salesforce AppExchange](https://appexchange.salesforce.com/)** | B2B SaaS marketplace with mandatory 6–9 week security review & DAST scan. **Best for**: Salesforce ISVs & customers. | $25/user/mo (Starter Suite) + $999/attempt paid app security review | 30-day free trial (Starter Suite, no credit card required) | ~$145B–$150B market cap ($41.53B annual revenue) |
| **[Cloudflare Apps](https://www.cloudflare.com/apps/)** | Extensions for Cloudflare's edge platform. **Best for**: Cloudflare customers wanting edge integrations. | $20/mo (Pro plan billed annually; $25/mo monthly) | Free forever plan with unmetered/unlimited CDN & DNS bandwidth, DDoS protection, and SSL | ~$110B–$135B+ market cap ($2.17B FY2025 revenue) |
| **[Datadog Marketplace](https://www.datadoghq.com/)** | 700+ pre-built partner integrations with OpenTelemetry support. **Best for**: Cloud-native teams needing broad coverage. | $15/host/mo (Infrastructure, annual) or $31/host/mo (APM) | Free forever tier up to 5 hosts (1-day metric retention) + 14-day full platform trial | ~$65B–$73B market cap ($3.43B FY / $4.27B TTM revenue) |
| **[Atlassian Marketplace](https://marketplace.atlassian.com/)** | 8,000+ apps across Jira & Confluence with annual CREST pentest requirements. **Best for**: Jira & Confluence teams. | ~$5.40–$7.90/user/mo (Standard tier for Jira/Confluence) | Free forever tier for up to 10 users (2 GB storage) | ~$31B market cap ($4.5B–$6.5B annual revenue) |
| **[Splunkbase](https://splunkbase.splunk.com/)** | 2,000+ apps, add-ons, and AI/MCP tools with varying support levels. **Best for**: Splunk customers. | ~$1,800–$2,500+/GB/day (Ingest pricing) or SVC workload pricing | Free forever tier up to 500 MB/day (Splunk Free) + 14-day Cloud / 60-day Enterprise trial | $28B acquisition valuation by Cisco ($4.22B FY2024 revenue) |
| **[Dynatrace Hub](https://www.dynatrace.com/hub/)** | Native & Extensions 2.0 integrations covering SAP, mainframe, and middleware. **Best for**: Enterprises with legacy workloads. | $7/host/mo (Foundation & Discovery) or $29/host/mo (Infrastructure) | 15-day full-access free trial (no forever-free tier) | ~$13.18B market cap ($2.02B FY / $2.18B TTM revenue) |
| **[Grafana Marketplace](https://grafana.com/plugins)** | 300+ plugins (30+ commercial partner-backed) with 7-day critical vuln SLA. **Best for**: Teams extending Grafana. | $19/mo platform fee (Grafana Cloud Pro) + usage meters | Free forever tier: 10k active metric series, 50 GB logs/traces/profiles, 3 users, 14-day retention; 14-day Pro trial | ~$9B valuation ($600M+ ARR) |
| **[New Relic Instant Observability](https://newrelic.com/instant-observability)** | 799 one-click quickstarts with pre-built dashboards and alerts. **Best for**: New Relic customers wanting fast setup. | $0.40/GB data ingest (beyond free tier) + per-seat full-platform user fees | Free forever tier: 100 GB/mo data ingest, 1 full platform user, unlimited basic users | ~$6.5B acquisition valuation (~$970M annual revenue) |



## 🛠️ Open-Source GitHub Projects

- **[Grafana (open source plugin catalog)](https://github.com/grafana/grafana)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers)  
  **Open-source visualization platform** with a plugin catalog—data sources, panels, and apps. **300+ plugins** built by Grafana Labs, partners, and the community—**community and open-source plugins remain a core part** of the ecosystem. **Best for**: teams wanting to extend Grafana with free data sources, panels, or apps—with a commercial path available if needed.

- **[Prometheus](https://github.com/prometheus/prometheus)** [![GitHub_Stars](https://img.shields.io/github/stars/prometheus/prometheus?style=social&color=white)](https://github.com/prometheus/prometheus/stargazers)  
  **CNCF-graduated monitoring system & time-series database** with a massive ecosystem of **official and community exporters** for databases, hardware, messaging systems, and cloud APIs. **Best for**: cloud-native metrics collection and alerting with zero vendor lock-in.

- **[Jaeger](https://github.com/jaegertracing/jaeger)** [![GitHub_Stars](https://img.shields.io/github/stars/jaegertracing/jaeger?style=social&color=white)](https://github.com/jaegertracing/jaeger/stargazers)  
  **CNCF-graduated distributed tracing platform** supporting OpenTelemetry, Zipkin, and OpenTracing integrations for end-to-end microservices observability. **Best for**: teams needing open-source distributed tracing and root-cause latency analysis.

- **[Vector](https://github.com/vectordotdev/vector)** [![GitHub_Stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers)  
  **High-performance, Rust-based observability data pipeline** with built-in sources, transforms, and sinks for routing logs and metrics to any marketplace or storage backend. **Best for**: teams building fast, unified telemetry pipelines.

- **[Fluentd](https://github.com/fluent/fluentd)** [![GitHub_Stars](https://img.shields.io/github/stars/fluent/fluentd?style=social&color=white)](https://github.com/fluent/fluentd/stargazers)  
  **CNCF-graduated unified logging layer** with **500+ community plugins** connecting data sources and outputs across cloud and on-prem stacks. **Best for**: flexible log aggregation and routing across heterogeneous environments.

- **[Fluent Bit](https://github.com/fluent/fluent-bit)** [![GitHub_Stars](https://img.shields.io/github/stars/fluent/fluent-bit?style=social&color=white)](https://github.com/fluent/fluent-bit/stargazers)  
  **Lightweight, CNCF-graduated log and metrics processor/forwarder** with ~100 built-in plugins optimized for edge, containers, and Kubernetes. **Best for**: high-throughput, low-footprint telemetry forwarding.

- **[OpenTelemetry Collector Receivers](https://github.com/open-telemetry/opentelemetry-collector-contrib)** [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector-contrib?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector-contrib/stargazers)  
  **100+ open-source receivers** for collecting telemetry from databases, cloud services, and infrastructure—the raw material that many marketplace integrations wrap. **Maintenance caveat**: components marked ⚠️ are **unmaintained**—no active codeowners; may not receive updates or bug fixes. **Best for**: teams building custom observability pipelines wanting open-source receivers with no vendor lock-in.



**Frameworks for building custom systems**: For **extending Grafana with free or commercial plugins**, the **Grafana plugin catalog** offers 300+ options with the Marketplace adding a commercial path . For **collecting telemetry from databases and cloud services**, **OpenTelemetry Collector receivers** provide 100+ open-source options—accepting that some are alpha or unmaintained . For **Splunk-specific integrations**, **Splunkbase** offers 2,000+ apps and add-ons with varying support levels . **No open-source project matches Datadog's 700+ pre-built integrations** or **Atlassian's 8,000+ apps**—those are ecosystem effects built over decades .



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- **Marketplaces vs. catalogs vs. frameworks are distinct**: Grafana Marketplace, Datadog Marketplace, and Atlassian Marketplace are **commercial distribution channels**—they handle billing, listing review, and support guarantees . New Relic Instant Observability and Splunkbase are **curated catalogs**—they list integrations with varying support levels . OpenTelemetry Collector receivers are **open-source frameworks**—they provide collection components but not marketplace discovery . These solve different problems.

- **Datadog has the largest published integration catalog**: **700+ pre-built integrations**—particularly across cloud services and developer tooling . Dynatrace integrates through Dynatrace Hub and OneAgent extensions, with stronger coverage of **SAP, mainframe, and middleware** that Datadog covers less deeply .

- **Salesforce AppExchange has a mandatory security review gate**: **6–9 weeks**, **$999 per attempt** for paid apps, roughly **half of first-time submissions fail** . DAST scan report from OWASP ZAP, Burp Suite, or Qualys required since Chimera retired .

- **Atlassian requires CREST-accredited penetration testing annually by October**—one of the most rigorous mandatory pentest requirements outside Salesforce .

- **OpenTelemetry Collector receivers have maintenance gaps**: Components marked ⚠️ are **unmaintained**—no active codeowners; may not receive updates or bug fixes . Verify maintenance status before relying on a receiver for production telemetry.

- **Splunk does not support all Splunkbase listings**: Support options vary by app—Splunk explicitly states it does not support all apps and add-ons on Splunkbase .



## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Observability-Integrations-Marketplace&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Observability-Integrations-Marketplace&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Observability-Integrations-Marketplace&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Observability-Integrations-Marketplace&type=date&legend=top-left)

## 💖 Support

Thank you for visiting and exploring this curated ecosystem! If you find this repository helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new integrations
- 📢 **Sharing** it with your team and community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

---

**Made for platform engineers, observability architects, and developers evaluating integration marketplaces and extension catalogs.**  

Let's make integration choices more open, support-aware, and honestly scoped.
