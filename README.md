# Rick

**Software engineer building AI infrastructure.** I work on the platform that lets a large engineering organization use LLMs in production

![Python](https://img.shields.io/badge/Python-1f2328?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-1f2328?style=flat-square&logo=typescript&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-1f2328?style=flat-square&logo=kubernetes&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1f2328?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-1f2328?style=flat-square&logo=redis&logoColor=white)

## Overview

My work sits between applications and model providers. The model call itself is the easy part. Routing and failover across a dozen vendor APIs, per-team budgets, token accounting that reconciles with what each vendor actually bills, and keeping latency and cost visible once hundreds of applications depend on the platform, that is where the effort goes

I work across that platform end to end, from the gateway and the data model behind it up to the web UI where people find a model, get a key and read their spend. When an open source project underneath falls short, I fix it upstream instead of carrying a permanent patch

## What I work on

| Area | Scope |
| --- | --- |
| **Model gateway** | Self-hosted LiteLLM in front of 100+ models from Azure OpenAI, Bedrock, Anthropic, Vertex AI, Volcengine Ark, DashScope and MiniMax. Routing, fallback, session affinity, budgets, guardrails, spend logs |
| **Workflow platform** | Dify and its plugin runtime, for teams building RAG pipelines and agents without writing backend services |
| **Tooling** | An MCP hub that aggregates servers behind a single endpoint |
| **Observability** | Tracing with Langfuse, spend and latency dashboards, monthly reconciliation against vendor invoices |
| **Multimodal** | Image and video generation on OpenAI-compatible surfaces |
| **Delivery** | Kubernetes, ArgoCD GitOps, and release engineering for a fork that ships regularly |

## Open source

23 merged pull requests in [BerriAI/litellm](https://github.com/BerriAI/litellm), 2 in its docs, and 2 in [langgenius/dify-plugin-sdks](https://github.com/langgenius/dify-plugin-sdks). Production traffic finds the gaps before upstream does, so a good part of the platform work ends up here

- **Video generation** on `/v1/videos`: Doubao-Seedance ([#46156](https://github.com/BerriAI/litellm/pull/46156)), MiniMax H3 and H3-Max ([#43705](https://github.com/BerriAI/litellm/pull/43705)), Wan 3.0 and HappyHorse ([#43706](https://github.com/BerriAI/litellm/pull/43706)), each provider with its own request shape and per-second pricing
- **Image generation**: Ark Seedream generation, editing and tiered pricing ([#54076](https://github.com/BerriAI/litellm/pull/54076)), and gpt-image edits for Azure AI Foundry ([#49650](https://github.com/BerriAI/litellm/pull/49650))
- **Accounting under failure**: bill the usage a cancelled stream already consumed ([#30630](https://github.com/BerriAI/litellm/pull/30630)), release its budget reservation ([#30522](https://github.com/BerriAI/litellm/pull/30522)), and drop a first-token time left over from a previous attempt so TTFT describes the request that actually succeeded ([#47541](https://github.com/BerriAI/litellm/pull/47541))
- **Consistency**: deterministic ordering for DB-loaded models ([#31186](https://github.com/BerriAI/litellm/pull/31186)), and DashScope protocol bases derived from one domain ([#47812](https://github.com/BerriAI/litellm/pull/47812))
- **Dify plugin runtime**: configurable ping max tokens and invocation timeouts ([#235](https://github.com/langgenius/dify-plugin-sdks/pull/235), [#208](https://github.com/langgenius/dify-plugin-sdks/pull/208))

## Currently

Spend-log accounting and query performance at gateway scale, so month-end numbers reconcile without anyone checking the invoice by hand

## Contact

[bytechoreographer@gmail.com](mailto:bytechoreographer@gmail.com)
