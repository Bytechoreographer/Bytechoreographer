# Rick

**Software engineer, AI platform.** I build the model and agent layer that a large engineering organization ships its AI products on

![Python](https://img.shields.io/badge/Python-1f2328?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-1f2328?style=flat-square&logo=typescript&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-1f2328?style=flat-square&logo=kubernetes&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1f2328?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-1f2328?style=flat-square&logo=redis&logoColor=white)

## Overview

My scope starts at the gateway every request passes through and ends at the agent a business user actually talks to. In between sit the services that turn a handful of vendor APIs into something an organization can build on: a model catalog with keys, quotas and pricing; the tooling teams use to build and wire up agents; the evaluation that tells them whether a change made things better; and the permissions, tracing and cost accounting that keep all of it accountable

Most of this is product and operations as much as code. A team should be able to find a model, get access, build an agent, measure it and ship it without waiting on me. The hard parts are the ones nobody demos: failover across a dozen vendor APIs, budgets and usage records that reconcile with each vendor's invoice, and latency and cost you can still explain once hundreds of applications depend on the platform

Open source is one part of it. When a project underneath the platform falls short, I fix it upstream instead of carrying a permanent patch, which is how most of the LiteLLM and Dify work below started

## What I work on

| Area | Scope |
| --- | --- |
| **Model gateway** | Self-hosted LiteLLM in front of 100+ models from Azure OpenAI, Bedrock, Anthropic, Vertex AI, Volcengine Ark, DashScope and MiniMax. Routing, fallback, session affinity, guardrails |
| **MaaS** | One governed service instead of a dozen vendor accounts: model catalog, keys and access groups, per-team quotas, price metadata, spend accounting, invoice reconciliation |
| **Agent building** | Dify and its plugin runtime, an MCP hub that aggregates tools behind a single endpoint, and the retrieval plumbing agents need |
| **Evaluation** | Comparing models, prompts and agent versions on the same task before a change reaches users, with the traces to explain the difference |
| **Enterprise foundations** | Auth and tenancy, audit trails, tracing with Langfuse, spend and latency dashboards, and the Kubernetes and GitOps release path underneath |
| **Business agents** | Designing an AI application for a real workload end to end: model choice, prompt and tool design, workflow, evaluation, rollout |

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
