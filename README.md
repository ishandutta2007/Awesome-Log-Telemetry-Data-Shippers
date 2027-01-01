<p align="center">
  <img src="assets/banner.svg" alt="Awesome Log and Telemetry Data Shippers Banner - Curated SaaS Platforms and Open-Source Agents" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Log & Telemetry Data Shippers

## 📡 Top Log & Telemetry Data Shippers, Agents & Observability Pipelines Ecosystem

**Curated List of SaaS Telemetry Platforms & Open-Source Log Shippers**  
*Focused on Agent-Based Collection, Pipeline Routing, OpenTelemetry (OTLP) & Self-Hosted Forwarders*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Log & Telemetry Data Shippers**. These tools run as agents or aggregators on your infrastructure—reading log files, Windows events, metrics, and network traffic, then shipping that data to Elasticsearch, Splunk, Datadog, or any other backend. They are the first mile of observability: without them, telemetry never leaves the host.

**Examples** include Elastic Beats (Filebeat, Metricbeat, Auditbeat, Heartbeat, Packetbeat, Winlogbeat), Cribl Stream, Fluentd, Vector, Logstash, Mezmo, BindPlane, Edge Delta, Graylog Collector, Sumo Logic Collector, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category is **overwhelmingly open-source at the shipper layer**. **Elastic Beats** are open-source data shippers—Filebeat for logs, Metricbeat for metrics, Auditbeat for audit data, Heartbeat for availability, Packetbeat for network traffic, and Winlogbeat for Windows events [citation:16][citation:26]. **Vector** is a high-performance Rust pipeline maintained by Datadog's open-source team, with all features publicly available [citation:29]. **Fluentd** is a CNCF-graduated log aggregator with 1,000+ plugins [citation:18]. **Logstash** is Elastic's Java-based transformation backbone with the deepest processing catalog [citation:20][citation:30]. The gap versus SaaS is **managed fleet operations and zero-maintenance scaling**—Mezmo and BindPlane provide centralized pipeline management and hosted backends [citation:21][citation:22], while self-hosted shippers require you to operate the agents, manage configuration drift, and handle upgrades yourself.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global log management and observability telemetry pipeline market is estimated at **$4.5B–$6B+ annually** and growing rapidly as enterprises seek to control surging log and metric volumes. The sector is **moderately fragmented**: open-source shippers (Beats, Fluent Bit, Vector, OpenTelemetry Collector) dominate the edge collection layer, while commercial pipeline platforms (Cribl, Mezmo, Edge Delta, BindPlane) compete on centralized routing, cost reduction, and fleet management.

## ☁️ SaaS/Hosted Platforms

| Platform | Description & Best For | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Cribl Stream](https://cribl.io/)** | **Data pipelining engine for routing and processing IT and security data**—80+ integrations, Packs, visual pipeline authoring, and hybrid/SaaS deployment. **Best for**: organizations wanting to control and route telemetry across destinations without adding agents. | $0.27–$0.32/GB (Cribl Cloud) | Up to 1 TB/day throughput, unlimited pipelines | $3.5B valuation ($300M+ ARR) |
| **[Sumo Logic Collector](https://www.sumologic.com/)** | **Installed collector for Sumo Logic with configurable internal processes**—granular tuning via `collector.properties` for Windows, Syslog, and multiline logs. **Best for**: Sumo Logic customers wanting on-premises log collection with granular pipeline configuration. | ~$0.15–$0.36/credit (consumption-based) | 20 daily credits, up to 3 users, 7-day log retention | $1.7B acquisition ($300.7M rev) |
| **[Mezmo](https://www.mezmo.com/)** | **Telemetry pipeline platform with API-first control**—programmatic control over sending/querying logs, building pipelines, and managing organizations at scale. **Best for**: teams wanting programmatic control over telemetry pipelines and log management. | ~$0.20/GB ingested + ~$0.20/GB/mo retained | Free trial (custom volume evaluation, no CC required) | ~$393M est. valuation ($110M+ raised) |
| **[Edge Delta](https://edgedelta.com/)** | **AI-assisted telemetry investigation with Agent Skills**—`SKILL.md` modules for Claude Code, Cursor, or Copilot via `edx` CLI for logs, metrics, traces, and RCA. **Best for**: teams wanting AI-agent-driven incident investigation over production telemetry. | Starts at $20/mo (Pro) | 14-day free trial (Hobby, limited AI/trial credits, no CC required) | ~$315M+ est. valuation ($8.3M–$27M ARR) |
| **[BindPlane](https://bindplane.com/)** | **Observability pipeline management with CLI-driven control**—comprehensive CLI (`bindplane get`, `apply`, `sync`) and Splunk UF config migration. **Best for**: teams wanting centralized, CLI-driven management of OpenTelemetry collectors and pipelines. | Starts at $299/mo (Growth) | Up to 10 collectors, 100 GB/day telemetry, unlimited users | ~$4.5M est. ARR ($32.4M raised) |

## 🛠️ Open-Source GitHub Projects

- **[Vector](https://github.com/vectordotdev/vector)** [![GitHub_Stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers)  
  **High-performance, end-to-end observability data pipeline**—collect, transform, and route all your logs and metrics to any vendors you want today and any other vendors you may want tomorrow. **Open source**: 100% open source—the complete source code and all features are publicly available, maintained by Datadog's Community Open Source Engineering team. **Pipeline development**: transform events with VRL (Vector Remap Language); validate with `vector validate`; test with `vector test`; inspect with `vector top` and `vector tap`. **Best for**: teams wanting a high-performance, vendor-neutral pipeline with Rust reliability and programmable transforms.

- **[Logstash](https://github.com/elastic/logstash)** [![GitHub_Stars](https://img.shields.io/github/stars/elastic/logstash?style=social&color=white)](https://github.com/elastic/logstash/stargazers)  
  **Elastic Stack's transformation backbone**—Java-based server-side pipeline with the deepest processing catalog: Grok pattern matching, conditional branching, and hundreds of input/filter/output integrations. **Requirements**: Java 21 (bundled JDK with Adoptium Eclipse Temurin 21 LTS). **HTTP input plugin**: receives plain text, JSON, or webhook requests with SSL/TLS and configurable `response_content` for OpenTelemetry Collector compatibility. **Best for**: centralized aggregation tier for complex parsing before shipping to Elasticsearch or OpenSearch.

- **[Fluentd](https://github.com/fluent/fluentd)** [![GitHub_Stars](https://img.shields.io/github/stars/fluent/fluentd?style=social&color=white)](https://github.com/fluent/fluentd/stargazers)  
  **CNCF-graduated unified logging tier**—Ruby- and C-based log aggregator with 1,000+ community plugins. **Configuration**: YAML-based config file with `source`, `match`, `filter`, and `system` directives; configurable global and per-plugin log levels (`@log_level`) and log rotation. **Best for**: legacy log pipelines needing Ruby ecosystem plugins and mature routing.

- **[Elastic Beats](https://github.com/elastic/beats)** [![GitHub_Stars](https://img.shields.io/github/stars/elastic/beats?style=social&color=white)](https://github.com/elastic/beats/stargazers)  
  **Family of open-source data shippers for Elasticsearch**—install as agents on servers to send operational data to Elasticsearch or Logstash. **Beats by data type**: **Auditbeat** (audit data), **Filebeat** (log files and journals), **Heartbeat** (availability), **Metricbeat** (metrics), **Packetbeat** (network traffic), **Winlogbeat** (Windows event logs). **Community Beats**: `libbeat` library (Go) lets you build custom Beats. **Best for**: Elastic-centric teams wanting lightweight, purpose-built shippers for specific data types.

- **[Fluent Bit](https://github.com/fluent/fluent-bit)** [![GitHub_Stars](https://img.shields.io/github/stars/fluent/fluent-bit?style=social&color=white)](https://github.com/fluent/fluent-bit/stargazers)  
  **Lightweight, CNCF-graduated log and telemetry processor**—written in C with a ~15–30 MB memory footprint and 31,300+ logs/second throughput, built for Kubernetes and edge environments. **Best for**: Kubernetes and resource-constrained environments needing ultra-fast, lightweight log collection and forwarding.

- **[OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector)** [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector/stargazers)  
  **Vendor-neutral telemetry pipeline**—receives, processes, and exports logs, traces, and metrics over OTLP with 100+ community receivers and exporters. **Best for**: teams standardizing on OpenTelemetry for unified collection across all telemetry signals.

- **[Grafana Alloy](https://github.com/grafana/alloy)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/alloy?style=social&color=white)](https://github.com/grafana/alloy/stargazers)  
  **OpenTelemetry Collector distribution with built-in Prometheus pipelines**—supports logs, metrics, traces, and continuous profiling with a declarative River configuration syntax. **Best for**: Grafana Stack users wanting a single, programmable agent for OTel and Prometheus telemetry.

- **[syslog-ng](https://github.com/syslog-ng/syslog-ng)** [![GitHub_Stars](https://img.shields.io/github/stars/syslog-ng/syslog-ng?style=social&color=white)](https://github.com/syslog-ng/syslog-ng/stargazers)  
  **High-performance, flexible log management daemon**—collects, parses, classifies, and correlates logs from syslog, files, and cloud sources with rich filtering and routing. **Best for**: enterprise Linux/Unix environments needing battle-tested syslog routing and parsing.

- **[rsyslog](https://github.com/rsyslog/rsyslog)** [![GitHub_Stars](https://img.shields.io/github/stars/rsyslog/rsyslog?style=social&color=white)](https://github.com/rsyslog/rsyslog/stargazers)  
  **Rocket-fast system for log processing**—multi-threaded syslog daemon supporting TLS, RELP, TCP, and structured JSON/CEE output to Elasticsearch, Kafka, and databases. **Best for**: high-throughput Linux system logging with minimal overhead.

- **[Graylog Collector](https://github.com/Graylog2/collector)** [![GitHub_Stars](https://img.shields.io/github/stars/Graylog2/collector?style=social&color=white)](https://github.com/Graylog2/collector/stargazers)  
  **Next-generation collector with OpAMP control and OTLP data channels**—maintains separate HTTPS control (OpAMP) and data (OTLP) channels to Graylog, organized into **fleets** with zero-restart configuration push. **Best for**: Graylog users wanting centralized fleet management with OpAMP control and OTLP data.

**Frameworks for building custom systems**: For **purpose-built shippers for specific data types**, **Elastic Beats** provide Filebeat (logs), Metricbeat (metrics), Auditbeat (audit), Heartbeat (availability), Packetbeat (network), and Winlogbeat (Windows events)—each deployed and managed separately on your infrastructure [citation:16][citation:26]. For **a high-performance, vendor-neutral pipeline with programmable transforms**, **Vector** provides VRL, `vector validate`, `vector test`, and `vector top`/`vector tap` for debugging—100% open source and maintained by Datadog's open-source team [citation:29]. For **CNCF-graduated log aggregation with 1,000+ plugins**, **Fluentd** provides YAML-based routing and configurable logging—accepting that Fluent Bit is the modern lightweight alternative [citation:18][citation:28]. For **complex parsing and transformation**, **Logstash** offers Grok patterns, conditional branching, and hundreds of plugins—accepting heavier resource footprint [citation:20][citation:30]. For **centralized fleet management with OpAMP control**, **Graylog Collector** provides fleet-based configuration push and OTLP data channels—accepting that it is separate from Sidecar [citation:24]. **No open-source project matches Cribl Stream's 80+ integrations with Packs and visual pipeline authoring**—Cribl is a commercial platform with a free tier, not a fully open-source shipper [citation:27].

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Shippers vs. pipelines vs. platforms are distinct**: **Elastic Beats** are **purpose-built shippers**—each Beat handles one data type and ships to Elasticsearch or Logstash [citation:16][citation:26]. **Vector**, **Fluentd**, and **Logstash** are **pipelines**—they collect, transform, and route logs and metrics to any destination [citation:18][citation:29][citation:30]. **Cribl Stream** is a **commercial pipeline** with routing, reduction, and 80+ integrations [citation:27]. **Mezmo** and **BindPlane** are **platforms**—Mezmo for telemetry pipeline management and log analysis [citation:21], BindPlane for CLI-driven collector and configuration management [citation:22]. These solve different problems and are often combined.
- **Elastic Beats are not hosted by Elastic**: You deploy and manage them on your own infrastructure—on-premises servers, VMs, or containers [citation:16]. For Elasticsearch Serverless, configure the Beat with the project's Elasticsearch endpoint URL and an API key; username/password authentication, `cloud.id`, and `cloud.auth` are not supported [citation:16].
- **Cribl Stream is commercial, not open source**: It is a data pipelining engine with a free tier, but the full platform—80+ integrations, Packs, visual pipeline authoring, and distributed deployment—is commercial [citation:27]. Do not assume it is fully open source.
- **Graylog Collector is separate from Graylog Sidecar**: The two features do not share configuration, enrollment, or management [citation:24]. If you already use Sidecar, you cannot manage Collector fleets through it—and vice versa.
- **Sumo Logic Collector is platform-specific**: It is the installed collector for Sumo Logic's platform—not a general-purpose shipper for any backend [citation:25]. The `collector.properties` file allows granular tuning of internal processes, but the collector only sends to Sumo Logic.
- **Fluentd's filter-after-match pitfall**: In Fluentd configuration, a `filter` element placed after a `match` element will never work—events never go through the filter because the match directive consumes them first [citation:18]. Place filters before matches.
- **Logstash requires Java 21**: Logstash 8.x uses Java 21 by default—bundled with Adoptium Eclipse Temurin 21 LTS [citation:30]. If upgrading from Logstash 7.11.x or earlier, you must update `jvm.options` (remove CMS flags) and `log4j2.properties` (replace appender filter properties) [citation:30].

---

**Made for platform engineers, SREs, and observability architects evaluating log and telemetry shipper infrastructure.**  
Let's make shipper choices more open, pipeline-aware, and honestly scoped.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Log-Telemetry-Data-Shippers&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Log-Telemetry-Data-Shippers&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Log & Telemetry Data Shippers**! If you found this curated list helpful for your observability and telemetry pipeline architecture, please consider:

- ⭐ **Starring** this repository to help others discover it
- 🍴 **Forking** and contributing new log shippers or updates
- 📢 **Sharing** it with your SRE, DevOps, and platform engineering teams

[![Buy Me A Coffee / Sponsor](https://img.shields.io/badge/Sponsor-ishandutta2007-ea4aaa?style=for-the-badge&logo=github-sponsors&logoColor=white)](https://github.com/sponsors/ishandutta2007)
