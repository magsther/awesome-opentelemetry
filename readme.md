# Awesome OpenTelemetry [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of OpenTelemetry resources.

---

## What is OpenTelemetry?
OpenTelemetry is a collection of tools, APIs, and SDKs. Use it to instrument, generate, collect, and export telemetry data (metrics, logs, and traces) to help you analyze your software’s performance and behavior

---

## Contribute

Contributions welcome! Read the [contribution guidelines](contributing.md) first.

## Contents

- [Education & Training](#education--training)
- [Books](#books)
- [Videos](#videos)
- [Blogs](#blogs)
- [Distributed Tracing Solutions](#distributed-tracing-solutions)
  * [Open Source](#open-source)
  * [Vendors](#vendors)
- [Terminology](#terminology)
- [Quickstart](#quickstart)
- [OpenTelemetry Instrumentation](#opentelemetry-instrumentation)
  * [Native - Supported Languages](#native---supported-languages)
  * [Vendors Distro](#vendors-distro)
- [Components](#components)
  * [Client](#client)
  * [Agent](#agent)
  * [OTLP](#otlp)
  * [Collector](#collector)
    + [Receivers](#receivers)
    + [Processors](#processors)
    + [Exporters](#exporters)
  * [Storage](#storage)
  * [Ingester](#ingester)
  * [UI](#ui)
- [Tools](#tools)
- [Newsletters](#newsletters)
- [Podcasts](#podcasts)
- [Events](#events)
- [Twitter](#twitter)
- [Case Studies](#case-studies)
- [Community](#community)

## Education & Training

> Educational resources for learning OpenTelemetry.

- [30 Days of OpenTelemetry](https://github.com/juliafmorgado/30DaysOtel/tree/main)
- [Getting Started with OpenTelemetry (LFS148)](https://training.linuxfoundation.org/training/getting-started-with-opentelemetry-lfs148/) - Official introductory course by The Linux Foundation. (Free).
  
- [OpenTelemetry Koans](https://otel.mreider.com) - Interactive exercises that teach OpenTelemetry concepts through discovery.


## Books

> Books about OpenTelemetry and Distributed Tracing

- [The Future of Observability with OpenTelemetry](https://www.oreilly.com/library/view/the-future-of/9781098118433/)
- [Distributed Tracing in Practice](https://www.oreilly.com/library/view/distributed-tracing-in/9781492056621/)
- [Mastering Distributed Tracing](https://www.oreilly.com/library/view/mastering-distributed-tracing/9781788628464/)
- [Distributed Systems Observability](https://www.oreilly.com/library/view/distributed-systems-observability/9781492033431/)
- [Distributed Tracing with Jaeger, Kubernetes, and Istio](https://www.manning.com/liveprojectseries/distributed-tracing-ser)
- [Cloud-Native Observability with OpenTelemetry](https://www.packtpub.com/product/cloud-native-observability-with-opentelemetry/9781801077705)
- [Practical OpenTelemetry](https://link.springer.com/book/10.1007/978-1-4842-9075-0)
- [OpenTelemetry for Dummies: Dash0 Special Edition (Free)](https://www.dash0.com/lp/opentelemetry-for-dummies)

## Videos

> Videos about OpenTelemetry and Distributed Tracing

- [KubeConEU-2023 Ingesting 6.5 Tb of Telemetry Data Daily Through Open Telemetry Protocol and Collectors](https://www.youtube.com/watch?v=aDysORX1zIs)
- [OpenTelemetry meetup with Yuri Shkuro on Distributed Tracing, Jaeger and OpenTelemetry](https://www.youtube.com/watch?v=OebhomcdJ4g)
- [SREcon21 - Take Me Down to the Paradise City Where the Metric Is Green and Traces Are Pretty](https://www.youtube.com/watch?v=AKys5tuTvV0)
- [The OpenTelemetry Bootcamp](https://www.aspecto.io/opentelemetry-bootcamp/)
- [OpenTelemetry Twitch](https://www.twitch.tv/opentelemetry)
- [Honeycomb & OpenTelemetry: Instrumentation Should Be Boring](https://www.youtube.com/watch?v=bsVyry8U47Q)
- [OpenTelemetry Course - Understand Software Performance](https://www.youtube.com/watch?v=r8UvWSX3KA8&t=2969s)
- [How OpenTelemetry is Eating the World](https://www.youtube.com/watch?v=DbaO0Xxv34c)
- [OpenTelemetry Agent and Collector: Telemetry Built-in Into All Software](https://www.youtube.com/watch?v=cHiFSprUqa0)
- [Introduction to Tracing : OpenTelemetry & Opentracing](https://www.youtube.com/watch?v=idDu_jXqf4E)
- [OpenTelemetry and observability at Shopify, Splunk, and Google](https://www.youtube.com/watch?v=S_L0ohIJuF0)
- [Live Panel: OpenTelemetry Metrics Deep Dive](https://www.youtube.com/watch?v=L-Ss8PtWlRA)
- [Monitoring Go Applications with OpenTelemetry](https://www.youtube.com/watch?v=R3A3BjpMi6k)
- [Getting Started with OpenTelemetry, Grafana, and More](https://www.youtube.com/watch?v=ifwfyMNcMiM)
- [Monitoring Elixir With OpenTelemetry](https://www.youtube.com/watch?v=4OBtc_eIKIE)
- [Honeycomb - OpenTelemetry Collector](https://www.youtube.com/watch?v=7T2SdvYW-eI)
- [OpenTelemetry Architecture Overview](https://www.youtube.com/watch?v=O-9gV3xuqwg)
- [Jaeger Intro - Yuri Shkuro, Uber](https://www.youtube.com/watch?v=UNqilb9_zwY)
- [Prometheus, OpenMetrics, and the CNCF observability ecosystem](https://www.youtube.com/watch?v=j3nFFHSosnI)
- [OpenTelemetry and observability at Shopify, Splunk, and Google](https://www.youtube.com/watch?v=S_L0ohIJuF0)
- [Understanding Microservices with Distributed Tracing](https://www.youtube.com/watch?v=URCLeycMrhU)
- [OpenTelemetry Deep Dive](https://www.youtube.com/playlist?list=PLv9DlQuUaXQc7PWxyGuJJnHE856zJYpse)
- [OpenTelemetry Java Auto-Instrumentation](https://www.youtube.com/watch?v=88ZjCbT6LPc)
- [Distributed Tracing Made Easy with .NET Core and OpenTelemetry](https://www.youtube.com/watch?v=s9UNr1oEMl4)
- [Getting Started with OpenTelemetry in Python](https://www.youtube.com/watch?v=WS-iDN2BOMs)
- [Standardising APM with OpenTelemetry and Elastic Observability](https://www.youtube.com/watch?v=Y6kQEhCvThU)
- [Distributed tracing with OpenTelemetry and Cloud Trace](https://www.youtube.com/watch?v=NQeK8Kbu6UM)
- [The what and why of distributed tracing](https://www.cncf.io/online-programs/the-whats-and-whys-of-distributed-tracing/)
- [Introduction to Tracing](https://www.youtube.com/watch?v=idDu_jXqf4E)
- [Understanding Microservices with Distributed Tracing](https://www.youtube.com/watch?v=URCLeycMrhU)
- [Why You Should Use Distributed Tracing Tools](https://www.youtube.com/watch?v=-NgcStx_w7A)
- [Getting Started with Jaeger - Joe Elliott, Grafana Labs](https://www.youtube.com/watch?v=aMZoUIG-mgY)
- [Distributed Tracing Made Easy with .NET Core and OpenTelemetry](https://www.youtube.com/watch?v=s9UNr1oEMl4)
- [Adding OpenTelemetry to Production Apps](https://www.youtube.com/watch?v=ODQPERg82yQ)
- [Otel Instrumentation with SigNoz](https://www.youtube.com/playlist?list=PL0N8FjJpzGl_VLU-PedUdnWXUybA90pcP)
- [Effortlessly Monitor Your Node.JS App with OpenTelemetry: A Quick Tutorial](https://www.youtube.com/watch?v=Q03R_9_xAlA)
- [The OpenTelemetry Collector Explained: A Practical Guide](https://www.youtube.com/watch?v=KFesgjzK3gk)

## Blogs

> Blogs about OpenTelemetry and Distributed Tracing

- [Beginner’s Guide to OpenTelemetry](https://logz.io/learn/opentelemetry-guide/) - Guide to OpenTelemetry.
- [Unpacking Observability: The Path to OpenTelemetry](https://storiesfromtheherd.com/unpacking-observability-the-path-to-opentelemetry-399f40fd8c4) - Blog post how to roll out OpenTelemetry to your organization. 
- [Sampling and rate-limiting](https://opentelemetry.uptrace.dev/guide/sampling.html) - Good write up about Sampling from Uptrace.
- [OpenTelemetry and Python](https://www.timescale.com/blog/opentelemetry-and-python-a-complete-instrumentation-guide/) - A Complete Instrumentation Guide from Timescale
- [OpenTelemetry Masterclass](https://developer.newrelic.com/opentelemetry-masterclass/) - OpenTelemetry Masterclass from New Relic
- [Honeycomb](https://www.honeycomb.io/blog/) - Blog posts about observability, monitoring, OpenTelemetry, and more.
- [Aspecto](https://www.aspecto.io/blog/) - Guides on how to use OpenTelemetry.
- [Jaeger](https://medium.com/jaegertracing/latest) - Blog posts from Jaeger.
- [Medium](https://medium.com/opentelemetry) - Medium posts about OpenTelemetry.
- [Dev.to](https://dev.to/search?q=OpenTelemetry) - Dev.to posts about OpenTelemetry.
- [Lightstep](https://lightstep.com/blog) - Blog posts and latest updates of OpenTelemetry.
- [From Distributed Tracing to APM](https://horovits.medium.com/from-distributed-tracing-to-apm-taking-opentelemetry-and-jaeger-up-a-level-12dfe85022da) - Taking OpenTelemetry and Jaeger Up a Level.
- [Evolving Distributed Tracing at Uber Engineering](https://eng.uber.com/distributed-tracing/) - A Distributed Tracing story at Uber.
- [What is OpenTelemetry?](https://codeboten.medium.com/what-is-opentelemetry-6a7e5c6901c5) - Blog post about OpenTelemetry and Observability.
- [Everything You Need to Get Started with OTel](https://last9.io/guides/opentelemetry/)
- [Middleware](https://middleware.io/blog/) - Get the latest Observability, openTelemetry, monitoring insights
- [Last9](https://last9.io/blog/) - Blogs on observability, monitoring, best practices, and OpenTelemetry.
- [Middleware](https://middleware.io/blog/) - Blog posts on Observability, OpenTelemetry, Industry news and more. 
- [Oodle AI](https://blog.oodle.ai) - Blog posts on AI-native observability, OpenTelemetry, Engineering and more.
- [SigNoz](https://signoz.io/opentelemetry/) - Blogs and guides to learn all things opentelemetry in one place.
- [Taking Distributed Tracing Beyond Monitoring](https://logz.io/blog/finops-distributed-tracing/) - Observability into Your FinOps.
- [Authenticate your OpenTelemetry Collector using Azure ADAL](https://medium.com/@wtcampos/authenticate-your-opentelemetry-collector-using-azure-45e9419d06e9) - Authentication using Azure ADAL.
- [Deep Dive into OpenTelemetry for .NET](https://rehansaeed.com/deep-dive-into-open-telemetry-for-net/) - A four part guide how to use how to use OpenTelemetry with .NET.
- [Why is OpenTelemetry the future of instrumentation?](https://www.cncf.io/blog/2021/08/06/what-is-opentelemetry-and-why-is-it-the-future-of-instrumentation/) - A two part serie about Understanding OpenTelemetry.
- [OpenTelemetry Concepts](https://newrelic.com/blog/best-practices/opentelemetry-concepts) A two part serie about Understanding OpenTelemetry. (part 2)
- [Distributed Tracing with OpenTelemetry and Jaeger](https://iqfarhad.medium.com/distributed-tracing-with-opentelemetry-and-jaeger-e21e53b5c24e) - Tracing using OTEL agent and collector beside Jaeger.
- [Understanding OpenTelemetry and distributed tracing](https://medium.com/swlh/distributed-tracing-with-opentelemetry-part-1-6719df95a364) - Understanding OpenTelemetry and distributed tracing.
- [Distributed tracing and observability](https://www.dynatrace.com/news/blog/open-observability-part-1-distributed-tracing-and-observability/) - Blog post from Dynatrace about Open Observability.
- [An Introduction to Distributed Tracing](https://www.honeycomb.io/blog/an-introduction-to-distributed-tracing/) - Introduction to Distributed Tracing and the benefits of it.
- [What is Distributed Tracing?](https://www.splunk.com/en_us/data-insider/what-is-distributed-tracing.html) - Blog post from Spunk that explains what Distributed Tracing is.
- [OpenTelemetry: beyond getting started](https://medium.com/opentelemetry/opentelemetry-beyond-getting-started-5ac43cd0fe26) Explores scenarios for telemetry collection using OpenTelemetry.
- [Deploying Jaeger on Kubernetes](https://medium.com/jaegertracing/a-guide-to-deploying-jaeger-on-kubernetes-in-production-69afb9a7c8e5) - A Guide to Deploying Jaeger on Kubernetes in Production.
- [From Distributed Tracing to APM](https://horovits.medium.com/from-distributed-tracing-to-apm-taking-opentelemetry-and-jaeger-up-a-level-12dfe85022da) - Taking OpenTelemetry and Jaeger Up a Level
- [Take Jaeger for a HotROD ride](https://medium.com/opentracing/take-opentracing-for-a-hotrod-ride-f6e3141f7941) -  Blog post of OpenTracing using a demo application HotROD from Jaeger.
- [A beginner’s guide to OpenTelemetry](https://medium.com/@magstherdev/opentelemetry-d71d369c83d7)
- [Trace-Based Testing: The Next Step in Observability](https://thenewstack.io/trace-based-testing-the-next-step-in-observability/)
- [A Guide to OpenTelemetry](https://www.apmdigest.com/opentelemetry-1)
- [A Look at eBay’s Implementation of OpenTelemetry](https://telemetryhub.com/a-look-at-ebays-implementation-of-opentelemetry/) - Looking into one of the largest sites in the world and how they use OpenTelemetry.
- [APM vs. Application Performance Observability: What’s the Difference?](https://telemetryhub.com/apm-vs-apo-whats-the-difference/) - Understanding the difference between Observability/Opentelemetry and Application Performance Monitoring.
- [APM, Observability, or Both?](https://telemetryhub.com/apm-observability-or-both/)
- [Node.JS – Observability Tools: A Comprehensive Guide](https://telemetryhub.com/node-js-observability-tools/)
- [Running the OpenTelemetry Demo](https://telemetryhub.com/running-the-opentelemetry-demo/) - How to run the opentelemetry-demo project and why you should do it.
- [OpenTelemetry Visualizations](https://telemetryhub.com/opentelemetry-visualizations/) - How to use OTEL visualization data.
- [OpenTelemetry: An Open Source Community Driven Project](https://telemetryhub.com/opentelemetry-open-source-project/)
- [The Future of Observability](https://telemetryhub.com/observability-and-opentelemetry/)
- [What are OpenTelemetry Components?](https://telemetryhub.com/opentelemetry-components/)
- [How to Analyze OpenTelemetry Data: A Guide for Businesses](https://telemetryhub.com/solid-software-principles/)
- [OpenTelemetry vs OpenTracing and OpenCensus](https://telemetryhub.com/opentelemetry-vs-opentracing-and-opencensus/)
- [OpenTelemetry vs. OpenMetrics for Observability](https://telemetryhub.com/opentelemetry-vs-openmetrics-for-observability/)
- [Pros and Cons of Installing the OpenTelemetry Collector](https://telemetryhub.com/installing-the-opentelemetry-collector/)
- [The Ultimate OpenTelemetry Guide for Developers](https://telemetryhub.com/the-ultimate-opentelemetry-guide-for-developers/)
- [Distributed System Debugging with OpenTelemetry and Teletrace](https://medium.com/gitconnected/distributed-system-debugging-with-opentelemetry-and-teletrace-real-world-examples-15e6e0a9c49b)
- [Observability strategies to not overload engineering teams — OpenTelemetry Strategy](https://itnext.io/observability-strategies-to-not-overload-engineering-teams-opentelemetry-strategy-d064b806435c)
- [OpenTelemetry in Action](https://medium.com/@magstherdev/opentelemetry-in-action-fc61263c852) - Hands-On guide to get started with OpenTelemetry using the OpenTelemetry demo application.
- [What is OpenTelemetry](https://www.dash0.com/knowledge/what-is-opentelemetry) - Introduction into the history of OpenTelemetry by Dash0
- [OpenTelemetry Collector: Beginner's Guide to Telemetry Pipelines](https://www.dash0.com/guides/opentelemetry-collector)
- [Distributed Tracing in Microservices: How It Actually Works](https://www.dash0.com/knowledge/what-is-distributed-tracing)
- [OpenTelemetry 101: Complete Guide](https://tracekit.dev/opentelemetry-101-complete-guide-for-2025/) - Comprehensive introduction to OpenTelemetry concepts, architecture, and getting started.
- [Distributed Tracing for Root Cause Analysis](https://tracekit.dev/distributed-tracing-root-cause-analysis/) - How distributed tracing speeds up root cause analysis in production systems.
- [Understanding OpenTelemetry Metrics: Type, Models and Best Practices](https://middleware.io/blog/opentelemetry-metrics/)
- [OpenTelemetry Logs: A Complete Guide](https://middleware.io/blog/opentelemetry-logs/)
- [OpenTelemetry Explained: Traces, Metrics, Logs and the Collector](https://www.alekseialeinikov.com/en/blog/topics/devops/opentelemetry-explained-collector-otlp-tracing) - How the API, SDK, OTLP and Collector move data, agent vs gateway deployments, sampling and common production mistakes.
## Distributed Tracing Solutions

### Open Source

- [Jaeger](https://www.jaegertracing.io)
- [OpenTelemetry](https://opentelemetry.io)
- [Zipkin](https://zipkin.io)
- [Teletrace](https://github.com/teletrace/teletrace) - **Deprecated**
- [Tracetest](https://github.com/kubeshop/tracetest)
- [SigNoz](https://signoz.io/)
- [Sematext](https://sematext.com/)
- [OpenTracing](https://opentracing.io) - **Deprecated**
- [OpenCensus](https://opencensus.io) - **Deprecated**
- [Agent-SRE](https://github.com/imran-siddique/agent-sre) - AI-native SRE framework with OTel-compatible SLI/SLO metrics, chaos test spans, and canary deployment traces for AI agent observability
- [Agent-Hypervisor](https://github.com/imran-siddique/agent-hypervisor) - Runtime supervisor for multi-agent systems with a structured event bus (40+ event types) that exports ring transitions, saga steps, and liability events as distributed traces
- [Manifest](https://manifest.build) ([GitHub](https://github.com/mnfst/manifest)) - Open-source real-time cost observability for AI agents. OTLP-native, accepts standard OpenTelemetry signals via HTTP (JSON and Protobuf). Tracks tokens, costs, messages, and model usage. Self-hostable and privacy-focused.
- [traceAI](https://github.com/future-agi/traceAI) - Open-source OpenTelemetry-native instrumentation framework for AI applications that auto-instruments 20+ LLM providers and agent frameworks, capturing prompts, tokens, latency, and errors with zero code changes.
- [MB3R Stack](https://github.com/MB3R-Lab/mb3r-stack) - Open-source model-based resilience toolchain that uses OpenTelemetry trace evidence for topology discovery, virtual failure simulation, continuous resilience assessment, and pre-release risk analysis.
- [playwright-opentelemetry](https://github.com/endformdev/playwright-opentelemetry) - OpenTelemetry traces from Playwright tests - with context propagation, OTLP export, and a viewer that pairs browser screenshots with backend spans.
- [Flare](https://github.com/aminparsa18/Flare.Net) - Self-hosted, OTLP-native observability platform for .NET. Logs, traces and metrics correlated in one UI, stored in ClickHouse, with alerting and a .NET Aspire hosting integration.
- [Monoscope](https://monoscopehq.com) ([GitHub](https://github.com/monoscope-tech/monoscope)) - Open-source (AGPL), OTLP-native observability platform. Logs, traces, metrics and full API request/response payloads in one place, stored in your own S3 bucket as Delta Lake/Parquet, with an AI SRE that investigates errors.
### Vendors

- [Aspecto](https://www.aspecto.io)
- [AWS X-Ray](https://aws.amazon.com/xray/)
- [Bronto](https://bronto.io)
- [Coralogix](https://coralogix.com/)
- [Dash0](https://www.dash0.com)
- [Datadog](https://docs.datadoghq.com/getting_started/tracing/)
- [Dynatrace](https://www.dynatrace.com)
- [Embrace](https://www.embrace.io)
- [Grafana Labs](https://grafana.com/)
- [groundcover](https://www.groundcover.com/)
- [Honeycomb](https://www.honeycomb.io)
- [Instana](https://www.instana.com)
- [Last9](https://last9.io/)
- [Lightstep](https://lightstep.com)
- [LogicMonitor](https://www.logicmonitor.com)
- [Logz.io](https://logz.io)
- [Lumigo](https://lumigo.io)
- [Metoro](https://metoro.io)
- [Middleware](https://middleware.io/)
- [New Relic](https://newrelic.com)
- [Oodle AI](https://oodle.ai)
- [Opik](https://www.comet.com/site/products/opik/)
- [Sematext](https://sematext.com/)
- [Pydantic Logfire](https://pydantic.dev/logfire)
- [SigNoz](https://signoz.io/)
- [Splunk](https://www.splunk.com)
- [TelemetryHub](https://telemetryhub.com/)
- [TraceKit](https://tracekit.dev)
- [Yorker](https://yorkermonitoring.com)
- [Taleseal](https://taleseal.com)
- [Maple](https://maple.dev)
- [LogBrew](https://logbrew.co)

## Terminology
- [Components](https://www.jaegertracing.io/docs/1.30/architecture/#terminology)
- [Glossary](https://opentelemetry.io/docs/concepts/glossary/)


## Quickstart
- [OpenTelemetry](https://opentelemetry.io/docs/concepts/)
- [Aspecto](https://docs.aspecto.io/v1/getting-started/quick-start) **Vendor**
- [AWS X-Ray](https://aws.amazon.com/xray/getting-started/) **Vendor**
- [Last9](https://last9.io/) **Vendor**
- [Datadog](https://docs.datadoghq.com/getting_started/tracing/) **Vendor**
- [Dynatrace](https://www.dynatrace.com/support/help/extend-dynatrace/opentelemetry/opentelemetry-ingest) **Vendor**
- [Elastic](https://www.elastic.co/guide/en/apm/get-started/current/distributed-tracing.html) **Vendor**
- [Grafana Cloud](https://grafana.com/docs/opentelemetry/grafana-cloud/) **Vendor**
- [Honeycomb](https://docs.honeycomb.io/getting-started/quickstart/) **Vendor**
- [Lightstep](https://opentelemetry.lightstep.com/) **Vendor**
- [LogicMonitor](https://www.logicmonitor.com/support/tracing/getting-started-with-tracing) **Vendor**
- [Logz.io](https://docs.logz.io/shipping/tracing-sources/opentelemetry.html) **Vendor**
- [Metoro](https://metoro.io/docs/getting-started/introduction) **Vendor**
- [New Relic](https://docs.newrelic.com/docs/distributed-tracing/concepts/quick-start/) **Vendor**
- [Oodle AI](https://docs.oodle.ai/quick-start/guide) **Vendor**
- [SigNoz](https://signoz.io/docs/introduction/) **Vendor**
- [Splunk](https://www.splunk.com/en_us/blog/devops/getting-started-with-the-splunk-distribution-of-opentelemetry-python.html) **Vendor**
- [Teletrace](https://docs.teletrace.io/user-guide/quick_start/) **OpenSource**
- [GreptimeDB](https://docs.greptime.com/user-guide/ingest-data/for-observability/opentelemetry/) **Vendor**
- [Lightstep](https://opentelemetry.lightstep.com/) **Vendor**
- [TelemetryHub](https://app.telemetryhub.com/docs#quickStart) **Vendor**
- [Coralogix](https://coralogix.com/docs/opentelemetry/) **Vendor**
- [Sematext](https://sematext.com/docs/tracing/) **Vendor**
- [Dash0](https://www.dash0.com/docs/dash0/telemetry/tracing) **Vendor**
- [Middleware](https://docs.middleware.io/open-telemetry/otel-getting-started) **Vendor**
- [TraceKit](https://app.tracekit.dev/docs) **Vendor**

## OpenTelemetry Instrumentation

### Native - Supported Languages
- [C++](https://opentelemetry.io/docs/instrumentation/cpp/) - A language-specific implementation of OpenTelemetry in C++.
- [.NET](https://opentelemetry.io/docs/instrumentation/net/automatic/) - **supports Automatic Instrumentation**
- [Erlang/Elixir](https://opentelemetry.io/docs/instrumentation/erlang/) - A language-specific implementation of OpenTelemetry in Erlang/Elixir.
- [Go](https://opentelemetry.io/docs/instrumentation/go/getting-started/) -A language-specific implementation of OpenTelemetry in Go.
- [Java](https://opentelemetry.io/docs/instrumentation/java/automatic/) - **supports Automatic Instrumentation**
- [JavaScript](https://opentelemetry.io/docs/instrumentation/js/instrumentation/) - JS logo A language-specific implementation of OpenTelemetry in JavaScript (for Node.JS & the browser).
- [PHP](https://opentelemetry.io/docs/instrumentation/php/getting_started/) - A language-specific implementation of OpenTelemetry in PHP.
- [Python](https://opentelemetry.io/docs/instrumentation/python/getting-started/) - A language-specific implementation of OpenTelemetry in Python.
- [Ruby](https://opentelemetry.io/docs/instrumentation/ruby/automatic/) - **supports Automatic Instrumentation**
- [Rust](https://opentelemetry.io/docs/instrumentation/rust/) - A language-specific implementation of OpenTelemetry in Rust.
- [Swift](https://opentelemetry.io/docs/instrumentation/swift/) - A language-specific implementation of OpenTelemetry in Swift.

### GenAI / LLM Instrumentation
- [TWZRD Agent Intel](https://intel.twzrd.xyz) - On-chain trust scoring and behavioral tracing for AI agent wallets on Solana. MCP server (, ) — use in agentic OTel pipelines to enrich agent spans with on-chain identity and trust score attributes before x402 micropayment-gated resource access. [MCP](https://intel.twzrd.xyz/mcp)
- [TraceVerde (genai-otel-instrument)](https://github.com/Mandark-droid/genai_otel_instrument) - Comprehensive OpenTelemetry auto-instrumentation for LLM/GenAI applications. Zero-code setup for 19+ LLM providers, 8 multi-agent frameworks, 20+ MCP tools with automatic cost tracking for 1,050+ models and GPU metrics.
- [Future AGI](https://github.com/future-agi/future-agi) - Open-source end-to-end LLM/agent platform with OpenTelemetry-native tracing (via traceAI), evals, simulations, gateway, and guardrails. Auto-instruments 20+ AI frameworks and LLM providers.
- [heimdall-mcp](https://github.com/enmanuelmag/heimdall-mcp) - Transparent proxy for any MCP server that intercepts JSON-RPC messages, measures latency, and exports OpenTelemetry-native spans to any OTLP-compatible backend (Jaeger, Tempo, Grafana) without modifying the original server.
- [Tuning Engines](https://www.tuningengines.com/) - AI control and evidence plane that accepts governed model, MCP, skill, workflow, policy, approval, state-reference, and outcome traces while external runtimes keep execution ownership.
- [Traccia](https://traccia.ai) - OpenTelemetry-native observability, governance, and compliance for AI agents and LLM applications. Integrates with OpenAI Agents SDK, CrewAI, Langchain, Claude Code, and more.
- [Pydantic Logfire SDK](https://github.com/pydantic/logfire) - OpenTelemetry-native observability platform and SDK from the Pydantic team. Auto-instruments Pydantic AI, OpenAI, Anthropic, LangChain and other AI frameworks, emitting standard OTel spans consumable by any OTLP-compatible backend.
- [Voight](https://github.com/Voightxyz/voight-vercel-ai) - OpenTelemetry SpanExporter for the Vercel AI SDK mapping `gen_ai.*` semconv spans to a hosted dashboard. Direct OpenAI / Anthropic wrappers ship the same spans via `otel: true` with built-in dedup.
- [DProvenanceKit](https://github.com/Therealdk8890/DProvenanceKit) - Swift library for reasoning observability and regression testing of AI agents. Its zero-dependency DProvenanceOTel bridge maps trace runs to OTLP/JSON and promotes Apple FoundationModels calls to `gen_ai.*` semconv spans, exporting to Langfuse or any OTLP/HTTP collector (Apache 2.0).
- [@open-multi-agent/otel](https://github.com/open-multi-agent/open-multi-agent/tree/main/packages/otel) - Optional TypeScript adapter that maps OMA TraceRecord v2 batches to OpenTelemetry spans, events, and links through an application-owned tracer or provider; the core package keeps no OpenTelemetry runtime dependency.
- [ClawMetry](https://github.com/vivekchand/clawmetry) - Self-hosted observability for coding agents, with a built-in OTLP receiver on `/v1/traces`, `/v1/metrics` and `/v1/logs`. Point any OpenTelemetry SDK or collector at it and those spans land in the same dashboard as the agent sessions it reads from disk. [Website](https://clawmetry.com)
- [Atomic Agents](https://github.com/eigenwise/atomic-agents) - Python agent framework with built-in OpenTelemetry instrumentation. Emits GenAI semantic-convention spans (invoke_agent, execute_tool, chat) with only opentelemetry-api installed, so traces go to any OTLP backend.
- [hashspan](https://github.com/selimaytac/hashspan) - OpenTelemetry instrumentation for AI agents that send on-chain transactions (viem, Coinbase CDP, x402). Records send and confirm spans keyed by the transaction hash, with fees, revert reasons and agent identity, inside the agent's own trace.
- [telemetry.dev](https://telemetry.dev/) - OpenTelemetry-native observability for LLM and agent apps; accepts OTLP/HTTP from any language and attaches tokens, cost, latency, and errors to every span.
- [Cognipeer Agent SDK](https://github.com/Cognipeer/agent-sdk) - TypeScript agent runtime that can export a run's trace to any OTLP/HTTP collector as OpenTelemetry GenAI spans (`invoke_agent`, `chat`, `execute_tool`), with no runtime dependency on the OpenTelemetry packages.

### Coding Agent Skills
- [OllyGarden Agent Skills for OpenTelemetry](https://github.com/ollygarden/opentelemetry-agent-skills) - Vendor-neutral [Agent Skills](https://agentskills.io) that give coding agents such as Claude Code, Cursor, and Codex current OpenTelemetry knowledge: SDK setup across languages, Collector configuration and OTTL, semantic conventions, and upgrades. Points agents at upstream sources of truth instead of copying docs.
- [Monoscope Agent Skills](https://github.com/monoscope-tech/skills) - [Agent Skills](https://agentskills.io) for Claude Code, Codex, Gemini CLI and Cursor that instrument apps with OpenTelemetry (Node.js, Python, Go, Java, PHP, .NET, Ruby, Rust and more) and query the resulting traces and logs with the monoscope CLI.

### ROS2 / Robotics
- [ros-opentelemetry](https://github.com/szobov/ros-opentelemetry) - End‑to‑End Telemetry for Robotics ([ROS2](https://www.ros.org)) based on opentelemetry's Python and C++ client libraries.
- [ros2_pulse](https://github.com/TanayK07/ros2_pulse) - LD_PRELOAD library that counts per-topic publish and callback rates in ROS 2 processes without code changes, with an exporter that pushes them as OTLP metrics or serves them to Prometheus.

### Infrastructure Monitoring

> Infrastructure monitoring solutions and infrastructure components that natively generate or export OpenTelemetry signals.

- [Apache Flink](https://nightlies.apache.org/flink/flink-docs-stable/docs/deployment/metric_reporters/) - Distributed data processing engine with built-in OpenTelemetry reporters for metrics and traces.
- [Apache Solr](https://solr.apache.org/guide/solr/latest/deployment-guide/metrics-reporting.html) - Search infrastructure with OpenTelemetry-based metrics and native OTLP export; also supports OTLP distributed tracing.
- [Envoy](https://www.envoyproxy.io/docs/envoy/latest/configuration/observability/stat_sinks/open_telemetry_stat_sink) - Network and service proxy that can emit statistics as OpenTelemetry metrics through its native OpenTelemetry stats sink.
- [Kubernetes](https://kubernetes.io/docs/concepts/cluster-administration/system-traces/) - Control plane and node components can emit system traces directly using OTLP/gRPC.
- [MariaDB Enterprise Manager](https://mariadb.com/docs/tools/mariadb-enterprise-manager/usage/monitoring/metrics/export-metrics) - Database infrastructure monitoring whose agent collects MariaDB and MaxScale metrics using OpenTelemetry and exports them over OTLP.
- [MetricsHub](https://www.metricshub.com/) - OpenTelemetry-native infrastructure monitoring for servers, storage systems, network devices, databases, and data center equipment; exports metrics over OTLP.
- [MinIO AIStor](https://docs.min.io/aistor/operations/monitoring/telemetry/) - Object storage platform with native OpenTelemetry distributed tracing and OTLP/HTTP export.
- [MongoDB Atlas](https://www.mongodb.com/docs/atlas/tutorial/otel-integration/) - Exports metrics to OpenTelemetry endpoints and database and audit logs over OTLP.
- [MySQL](https://dev.mysql.com/doc/refman/8.4/en/telemetry-metrics.html) - Database and server telemetry with native OpenTelemetry metrics export over OTLP.
- [NGINX](https://nginx.org/en/docs/ngx_otel_module.html) - Web server and reverse proxy with native OpenTelemetry distributed tracing and OTLP/gRPC export.
- [Traefik Proxy](https://doc.traefik.io/traefik/reference/install-configuration/observability/metrics/) - Reverse proxy and load balancer with native OpenTelemetry metrics and tracing over OTLP.

### Vendors Distro
Distributions and vendors who natively support OpenTelemetry in their commercial products.

- [Aspecto](https://www.aspecto.io/)
- [AWS](https://aws-otel.github.io/)
- [Azure](https://docs.microsoft.com/azure/azure-monitor/app/opentelemetry-overview)
- [BetterDB Monitor](https://docs.betterdb.com/opentelemetry)
- [Last9]([https://last9.io/](https://last9.io/docs/integrations-opentelemetry/)) 
- [Bronto](https://bronto.io)
- [Dash0](https://www.dash0.com)
- [Datadog](https://docs.datadoghq.com/tracing/setup_overview/open_standards)
- [Dynatrace](https://www.dynatrace.com/support/help/how-to-use-dynatrace/transactions-and-services/service-monitoring-settings/opentelemetry/)
- [Elastic](https://www.elastic.co/guide/en/apm/get-started/current/open-telemetry-elastic.html)
- Embrace ([Android](https://github.com/embrace-io/embrace-android-sdk) | [iOS](https://github.com/embrace-io/embrace-apple-sdk))
- [F5](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/exporter/f5cloudexporter)
- [Grafana Labs](https://grafana.com/oss/opentelemetry/)
- [Honeycomb](https://docs.honeycomb.io/getting-data-in/)
- [Lightstep](https://github.com/lightstep?q=launcher)
- [Logz.io](https://logz.io/)
- [Metoro](https://metoro.io)
- [New Relic](https://newrelic.com/solutions/opentelemetry)
- [Oodle AI](https://oodle.ai)
- [Pydantic Logfire](https://logfire.pydantic.dev/docs/)
- [Sematext](https://sematext.com/)
- [Sentry Software](https://www.sentrysoftware.com/products/hardware-sentry-opentelemetry-collector.html)
- [Splunk](https://www.splunk.com/en_us/blog/conf-splunklive/announcing-native-opentelemetry-support-in-splunk-apm.html)
- [SigNoz](https://signoz.io/)
- [Sumo Logic](https://help.sumologic.com/Traces/Getting_Started_with_Transaction_Tracing)
- [TelemetryHub](https://telemetryhub.com/)
- [Uptrace](https://uptrace.dev/)
- [Middleware](https://middleware.io/)
- [TraceKit](https://tracekit.dev)
- [Monitorable](https://monitorable.io/)
- [Maple](https://maple.dev/docs/sdks/overview/)


[Full list of vendors that supports OpenTelemetry](https://opentelemetry.io/vendors/)

## OpenTelemetry Registry
> The [OpenTelemetry Registry](https://opentelemetry.io/registry/) allows you to search for instrumentation libraries, tracer implementations, utilities, and other useful projects in the OpenTelemetry ecosystem.


## Components

**Reference Architecture**

![Otel](./docs/images/otel-ref.png)


### Client
Client libraries used to instrument applications for distributed tracing.

- [OpenTelemetry](https://opentelemetry.io/docs/concepts/instrumenting-library/)

**Other Libraries**
- [Jaeger](https://www.jaegertracing.io/docs/1.31/client-libraries/)
- [Zipkin](https://zipkin.io/pages/tracers_instrumentation)

---

![OpenTelemetry Client Architecture](./docs/images/otel-specification.png)

Refer from [OpenTelemetry Official Document](https://github.com/open-telemetry/opentelemetry-specification/blob/main/specification/overview.md)

---

### Agent
An agent listens for spans, which it batches and sends to the Collector. The agent is meant to be placed on the same host as the instrumented application. This is typically accomplished by having a sidecar in container environments such as Kubernetes or running it as a DaemonSet (on each node).

- [Ingero](https://github.com/ingero-io/ingero) - eBPF-based GPU causal observability agent with OTLP export. Traces CUDA APIs and host kernel events via uprobes, exports to any OpenTelemetry-compatible backend.
- [OpenTelemetry](https://opentelemetry.io/docs/collector/getting-started/)

### OTLP
OTLP is the default OpenTelemetry protocol for transmitting telemetry data.
Other formats can be **Zipkin** or **Jaeger**.

- [What Is OTLP and Why It's the Future of Observability](https://www.dash0.com/knowledge/opentelemetry-protocol-otlp)

### Collector
Similar to the Agent, the Collector is able to receive spans and place them in an internal queue for processing.

The OpenTelemetry [collector](https://opentelemetry.io/docs/collector/) is a **vendor-agnostic** way to receive, process and export telemetry data.

![Otel](./docs/images/otel-collector.png)
 
The Collector consists of three components that access telemetry data:
 - [Receivers](https://opentelemetry.io/docs/collector/configuration/#receivers) - How data gets into the Collector
 - [Processors](https://opentelemetry.io/docs/collector/configuration/#processors) - Processors are run on data between being received and being exported.
 - [Exporters](https://opentelemetry.io/docs/collector/configuration/#exporters) - How you send data to one or more backends/destinations
 
For vendor specific receivers/exporters, see [OpenTelemetry Collector Contrib](https://github.com/open-telemetry/opentelemetry-collector-contrib)


[Telflo](https://telflo.com) - AI powered OTel Collector configuration manager with a visual drag and drop pipeline editor and OpAMP based remote management.
[OTelBin - Online Collector Configuration Tool](https://www.otelbin.io) - OTelBin is a visual editor for the collector configuration.
[OpenTelemetry Collector Recipes](https://github.com/Fractal-Techware/opentelemetry-collector-recipes) - Collector configurations validated in CI against a pinned otelcol-contrib version: hardened OTLP agent, file logs to Loki via OTLP and basic PII redaction with OTTL.

#### Receivers
> A receiver is how data gets into the OpenTelemetry Collector. Generally, a receiver accepts data in a specified format, translates it into the internal format and passes it to processors and exporters defined in the applicable pipelines. 
[source](https://github.com/open-telemetry/opentelemetry-collector/blob/main/receiver/README.md)

[List of supported receivers](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/receiver)

#### Processors
> Processors are run on data between being received and being exported. Processors are optional though [some are recommended](https://github.com/open-telemetry/opentelemetry-collector/tree/main/processor#recommended-processors).
[source](https://opentelemetry.io/docs/collector/configuration/#processors)

[List of supported processors](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor)

- [TraceShrink](https://github.com/TimurRakhmatullin86/traceshrink) - Cost-aware OpenTelemetry Collector processor. Keep expensive traces, drop cheap ones. Save up to 98% storage.

#### Exporters
> An exporter is how you send data to one or more backends/destinations. Exporters may support one or more data sources.

[List of supported exporters](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/exporter)

---

![OpenTelemetry Architecture](./docs/images/otel-data-arch.png)

[source](https://www.avioconsulting.com/hs-fs/hubfs/OpenTelemetry%20-%20EDAN.png?width=1248&name=OpenTelemetry%20-%20EDAN.png)

---

### Storage
The OpenTelemetry collectors require a persistent storage backend.

- [Cassandra](https://cassandra.apache.org/_/index.html) - open source NoSQL distributed database 
- [Elastic](https://www.elastic.co) - open search and analytics solution
- [Jaeger](https://github.com/jaegertracing/jaeger) - distributed tracing platform created by Uber Technologies
- [Oodle AI](https://oodle.ai) - AI-native observability platform for infrastructure, applications and AI agents. Compatible with OpenTelemetry, drop-in replacement for Prometheus, Grafana, Elasticsearch.
- [Promscale](https://www.timescale.com/promscale) - an open source observability backend for traces and metrics ** deprecated **
- [SigNoz](https://signoz.io/) - Open Source Metrics, Traces and Logs in a single pane
- [SkyWalking](https://github.com/apache/skywalking) - open source APM system
- [Splunk](https://www.splunk.com/)
- [Teletrace](https://github.com/teletrace/teletrace) - Open source distributed tracing tool.
- [GreptimeDB](https://github.com/GreptimeTeam/greptimedb) - open source unified observability database for metrics, logs, and traces
- [Tempo](https://grafana.com/oss/tempo/) - Grafana Tempo is an open source, easy-to-use, and high-scale distributed tracing backend.
- [Thanos](https://thanos.io/)
- [Bilis](https://github.com/bilisapp/bilis) - self-hostable log storage and search: OTLP/HTTP log ingest into ClickHouse with a built-in search and live-tail UI
- [Fanout](https://github.com/labstack/fanout) - open source, single-binary OpenTelemetry backend that stores traces, logs and metrics as Parquet and queries them with embedded DuckDB


### Ingester
You can optional use an **Ingester**, which is a service that reads data from Kafka and writes to the storage backend.

- [Kafka](https://kafka.apache.org) - open-source distributed event streaming platform

### UI
Visualizing the distributed tracing data.

- [Jaeger](https://github.com/jaegertracing/jaeger-ui)
- [KubeStellar Console](https://github.com/kubestellar/console) - Open source AI-powered multi-cluster Kubernetes dashboard with OpenTelemetry support for real-time observability across hybrid edge and cloud. CNCF Sandbox project.
- [Oodle AI](https://oodle.ai) - AI-native observability platform for infrastructure, applications and AI agents. Compatible with OpenTelemetry, drop-in replacement for Prometheus, Grafana, Elasticsearch.
- [TelemetryHub](https://telemetryhub.com/)
- [Zipkin](https://zipkin.io)
- [Teletrace](https://github.com/teletrace/teletrace)
- [AspireDashboard](https://aspiredashboard.com/)

---

## Tools

- [otel-budget-check](https://github.com/northstarappstudio-ops/otel-budget-check) - GitHub Action that fails PRs when OpenTelemetry telemetry exceeds your budget; catches observability cost and cardinality regressions before merge.

---

## Newsletters
- [o11y news!](https://o11y.news) -  Newsletter about Observability
- [Observability news](https://buttondown.email/o11y.news) - Updates around observability (o11y) with a special focus on open source
- [The new stack](https://thenewstack.io/category/monitoring/) - A newsletter digest of the week’s most important stories & analyses.
- [Code RED Newsletter](https://www.dash0.com/newsletter) - The Code RED Newsletter brings you adoption stories, deep technical explorations, hands-on tips, and community highlights.
- [Observability 360](https://observability-360.com/) - A fortnightly briefing read by professionals at the world's best observability companies. News, products, how-to's and more

## Podcasts
- [Changelog](https://changelog.com/topic/observability)
- [OpenTelemetry in use](https://inuse.o11y.engineering/episodes)
- [SE Radio 556: Alex Boten on Open Telemetry](https://www.se-radio.net/2023/03/se-radio-556-alex-boten-on-open-telemetry/)
- [Code RED Podcast](https://www.dash0.com/podcast) - Stay updated with expert discussions, trends, and innovations in tech.

## Events
- [CNCF](https://www.cncf.io/events/) - CNCF Events
- [SREcon](https://www.usenix.org/conference/srecon22americas)

## Twitter
- [Opentelemetry](https://twitter.com/opentelemetry)
- [Opentracing](https://twitter.com/opentracing)
- [Opencensusio](https://twitter.com/opencensusio)
- [Kubernetesio](https://twitter.com/kubernetesio)
- [JaegerTracing](https://twitter.com/JaegerTracing)
- [CNCF](https://twitter.com/CloudNativeFdn)
- [SREcon](https://twitter.com/srecon)
- [LightstepHQ](https://twitter.com/LightstepHQ)
- [Yuri Shkuro](https://twitter.com/YuriShkuro) - Creator of Jaeger
- [Ted Young](https://twitter.com/tedsuo) - Co-founded the OpenTelemetry project
- [Liz Fong-Jones](https://twitter.com/lizthegrey) - Advocate at Honeycomb.io
- [Ben Sigelman](https://twitter.com/el_bhs) - Co-created OpenTelemetry & OpenTracing
- [Juraci Paixão Kröhling](https://twitter.com/jpkrohling) -  Opentelemetry maintainer.
- [Charity Majors](https://twitter.com/mipsytipsy) - cofounder/CTO Honeycomb.io
- [Awesome Opentelemetry](https://github.com/magsther/awesome-opentelemetry) - A curated list of OpenTelemetry resources.


## Case Studies
- [CNCF](https://www.cncf.io/case-studies/)

## Community
- [Join the OpenTelemetry community](https://opentelemetry.io/community/)
- [Mailing Lists](https://github.com/open-telemetry/community#mailing-lists)
- [OpenTelemetry community content](https://github.com/open-telemetry/community)
- [OpenTelemetry Public Calendar](https://calendar.google.com/calendar/embed?src=google.com_b79e3e90j7bbsa2n2p5an5lf60%40group.calendar.google.com)
- [Chat with other project developers on Slack](https://cloud-native.slack.com/archives/CJFCJHG4Q)
- [Stack Overflow](https://stackoverflow.com/questions/tagged/open-telemetry)
- [OpenTelemetry at Reddit](https://www.reddit.com/r/OpenTelemetry/)
- [OpenTelemetry - Current Status](https://opentelemetry.io/status/)
- [Teletrace](https://join.slack.com/t/teletrace/shared_invite/zt-1qv0kogcn-KlbBB2yS~gUCGszZoSpJfQ)

