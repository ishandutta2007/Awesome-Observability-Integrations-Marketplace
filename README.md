# Awesome-Observability-Integrations-Marketplace

# Top Observability Integrations Marketplace Ecosystem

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

## SaaS/Hosted Platforms

- **[Grafana Marketplace](https://grafana.com/plugins)**  
  **GA October 2026**—extends the existing plugin catalog with a commercial path for partners to sell and distribute plugins . **Catalog**: **300+ plugins** built by Grafana Labs, partners, and the community . **Marketplace**: **30+ partner-backed plugins** for high-demand data sources and apps—cloud cost optimization, security (Rubrik, Cisco), networking (Cisco Meraki, Zscaler), collaboration (SharePoint, Citrix, Teams) . **Guarantees**: every listing reviewed by Grafana Labs; plugins must be cryptographically signed and encrypt sensitive data; partners contractually obligated to remediate critical vulnerabilities within **7 days** and high-severity within **30 days** . **Trial**: **14-day free trial** for any Grafana Cloud user . **Community plugins remain free**—the Marketplace adds a path for developers who want to sell, not a replacement . **Support**: comes directly from the partner; Grafana Labs handles billing . **Best for**: teams wanting to extend Grafana with free or commercial data sources and apps backed by ongoing support.

- **[Datadog Marketplace](https://www.datadoghq.com/)**  
  **700+ pre-built integrations**—the largest published catalog among observability platforms, particularly across cloud services and developer tooling . **Marketplace model**: third-party integrations built and maintained by partners (e.g., LogicInsight and RapDev for Nutanix AHV monitoring) . **Strength**: breadth and speed of new feature releases; accessible for developer self-service . **Pricing caveat**: each module independently priced—cost can scale aggressively with high-cardinality data . **Best for**: cloud-native engineering teams wanting the broadest integration coverage with OpenTelemetry support.

- **[New Relic Instant Observability](https://newrelic.com/instant-observability)**  
  **799 quickstarts** across categories—AWS (103), Application monitoring (115), Azure (107), Infrastructure & OS (270), Kubernetes (27), Logging (26), Open source monitoring (12), Prometheus (20), Security (16), Generative AI/LLM (13) . **Guided Install**: single command to install an agent and start monitoring logs and infrastructure in real time . **Quickstarts** include dashboards, alerts, and configuration—examples: Akamai DataStream 2, Amazon CloudFront web logs, Cloudflare Network Logs, Fastly CDN, Fluent Bit/Fluentd plugins, Kong Gateway Logs . **Integrations**: Atlassian Jira, Email/Slack/ServiceNow/Webhook notifications, GitHub Deployment Protection Rules . **Best for**: New Relic customers wanting one-click observability setups with pre-built dashboards and alerts.

- **[Dynatrace Hub](https://www.dynatrace.com/hub/)**  
  **Extensions via Dynatrace Hub**—strong coverage of enterprise workloads including **SAP, mainframe, and middleware** that Datadog covers less deeply . **Extensions 2.0** define how Dynatrace collects metrics, events, and logs from external technologies—network devices, databases, Prometheus endpoints . **Native vs. third-party**: Dynatrace has native extensions developed by the vendor (e.g., Nutanix AHV), while Datadog and New Relic depend on third-party integrations from their marketplaces . **Best for**: enterprises with SAP, mainframe, and legacy workloads needing deep native extensions.

- **[Splunkbase](https://splunkbase.splunk.com/)**  
  **2,000+ apps, add-ons, and tools** from Splunk, partners, and the community . **App vs. add-on**: apps analyze and display knowledge around a data source (dashboards, searches, auth management); add-ons provide data gathering, normalization, and enrichment (inputs, parsing, lookups) . **Examples**: Splunk App for Microsoft Exchange, Splunk App for AWS, Splunk DB Connect, Splunk Add-on for Checkpoint OPSEC LEA, Splunk Add-on for Box . **Support**: Splunk does **not** support all apps—support options vary by listing . **Splunk Add-on for AWS** has crossed **one million downloads** . **AI-era**: newer listings include Splunk MCP Server and Splunk AI Toolkit . **Best for**: Splunk customers wanting pre-built integrations, dashboards, and AI-ready tools—accepting varying support levels.

- **[Atlassian Marketplace](https://marketplace.atlassian.com/)**  
  **8,000+ apps** built by **137 tiered marketplace partners** (Platinum 23, Gold 40, Silver 74) . **Marketplace revenue**: **~19% CAGR since 2021**, averaging roughly **6% of total Atlassian revenue** . **Multi-app compatibility GA (April 2026)**: a single app can be used across **both Jira and Confluence**—install once, use everywhere . **Distribution, billing, and pricing authority** in one supplier—the sharpest supplier dependency for app vendors . **Security**: Atlassian requires **CREST-accredited penetration testing annually by October** for cloud apps—one of the most rigorous mandatory pentest requirements outside Salesforce . **Best for**: teams wanting extensions that bridge Jira and Confluence with a mature commercial ecosystem.

- **[ServiceNow Store](https://store.servicenow.com/)**  
  **Certified apps** to enhance the ServiceNow platform . **App types**: standalone (purchased/installed independently) and in-product (included in product bundle) . **Tags**: Free (green, usable in production/non-production), Paid (blue, requires contract), Product (yellow), In Product (black) . **Terms**: accept standard terms once—then instantly install all free apps and in-contract paid apps . **Security**: ServiceNow requires partners to submit **NowScan automated scan output**; external penetration test evidence accelerates approval for sensitive enterprise data . **Best for**: ServiceNow customers wanting certified extensions with clear licensing and installation governance.

- **[Salesforce AppExchange](https://appexchange.salesforce.com/)**  
  **Mandatory security review** for every managed package—**6–9 weeks**, **$999 per attempt** for paid apps, roughly **half of first-time submissions fail** . **DAST required**: since Salesforce retired Chimera in June 2025, partners must run their own DAST scan using **OWASP ZAP, Burp Suite, or Qualys** and submit the report . **Periodic re-reviews**: triggered by new vulnerability patterns or significant updates introducing new objects, callouts, or data access patterns . **Best for**: ISVs distributing B2B SaaS on Salesforce—accepting the security review gate and per-attempt fees.

- **[AWS Marketplace](https://aws.amazon.com/marketplace)**  
  Cloud marketplace with observability and infrastructure software listings. **Take rate**: roughly **3% falling to 0.5%** on professional-services listings . **Best for**: AWS customers wanting software billed through their AWS account.

- **[Cloudflare Apps](https://www.cloudflare.com/apps/)**  
  Extensions for Cloudflare's edge platform. **Best for**: Cloudflare customers wanting edge integrations.

## Open-Source GitHub Projects

- **[Grafana (open source plugin catalog)](https://github.com/grafana/grafana)**  
  **Open-source visualization platform** with a plugin catalog—data sources, panels, and apps . **300+ plugins** built by Grafana Labs, partners, and the community—**community and open-source plugins remain a core part** of the ecosystem . **Plugin catalog** allows browsing and managing plugins from within Grafana; admins can install/uninstall/update depending on role . **Marketplace addition**: commercial plugins now available alongside free ones—developers who prefer to publish at no cost are unaffected . **Best for**: teams wanting to extend Grafana with free data sources, panels, or apps—with a commercial path available if needed.

- **[OpenTelemetry Collector Receivers](https://github.com/open-telemetry/opentelemetry-collector-contrib)**  
  **100+ open-source receivers** for collecting telemetry from databases, cloud services, and infrastructure—the raw material that many marketplace integrations wrap . **Databases**: Oracle DB (alpha), Microsoft SQL Server (beta), PostgreSQL (beta), MongoDB (beta), Redis (beta), Memcached (beta), CouchDB (beta), Elasticsearch (beta) . **Cloud**: AWS (Container Insights, ECS, Kinesis, Lambda, S3), Azure (Event Hub, Monitor, Blob), Google (Pub/Sub, Cloud Spanner) . **Infrastructure**: Apache Web Server, HAProxy, Kafka, RabbitMQ, NTP, SSH Check, Windows Performance Counters . **Maintenance caveat**: components marked ⚠️ are **unmaintained**—no active codeowners; may not receive updates or bug fixes . **Best for**: teams building custom observability pipelines wanting open-source receivers with no vendor lock-in.

### Additional Strong Open-Source Options

- **OpenTelemetry Collector Contrib** — The contrib distribution containing all community-maintained receivers, processors, and exporters—the foundation for many commercial integrations.
- **Fluent Bit / Fluentd** — Open-source log processors and forwarders with plugin ecosystems; Fluent Bit is CNCF-graduated with ~100 plugins.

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

---

**Made for platform engineers, observability architects, and developers evaluating integration marketplaces and extension catalogs.**  
Let's make integration choices more open, support-aware, and honestly scoped.
