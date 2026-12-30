# Rick

**Software engineer, AI platform.** I own an AI application platform end to end, from the model gateway up to the agents that ship on it

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

## Overview

I own the AI application platform that an engineering organization builds its AI products on, so my work follows the whole path a team walks: get model access, build an agent, give it tools, prove it works, ship it, and keep it healthy and affordable in production

That cuts across the stack rather than one layer of it. A model gateway that every request passes through, carrying the keys, quotas and billing underneath it. A skill layer and an MCP platform, so a capability is built once and callable from any agent. An agent building platform to compose and run those agents. An evaluation platform that decides whether a change is allowed to ship. Tracing, monitoring and alerting that answer what happened to a request, which team is spending what, and what broke first

The job is as much product and operations as code. The parts nobody demos carry most of the weight: failover across a dozen vendor APIs, usage records that reconcile with each vendor's invoice, and permissions and audit on every key

Open source is one part of it. When a project underneath the platform falls short, I fix it upstream instead of carrying a permanent patch, which is where the LiteLLM and Dify work below comes from

## What I work on

| Area | Scope |
| --- | --- |
| **Model gateway and MaaS** | Self-hosted LiteLLM in front of 100+ models from Azure OpenAI, Bedrock, Anthropic, Vertex AI, Volcengine Ark, DashScope and MiniMax. Routing, fallback, session affinity, guardrails, model catalog, keys and access groups, per-team quotas, pricing, spend accounting, invoice reconciliation |
| **Skills** | Capabilities defined once and shared across teams, so agents call a common contract instead of each rewriting the same integration |
| **MCP platform** | An MCP hub that aggregates tool servers behind a single endpoint, with per-team access and lifecycle management |
| **Agent building** | Dify and its plugin runtime: workflows, RAG pipelines and agents, plus the plugin and sandbox path that runs them |
| **Evaluation** | Comparing models, prompts and agent versions on the same task before a change reaches users, with the traces to explain the difference |
| **Tracing** | Per-request traces with Langfuse across the gateway, the agent loop and every tool call |
| **Monitoring and alerting** | Prometheus and Grafana over gateway and provider health, spend and latency, with alerts on the failure modes that actually page someone |
| **Business agents** | Designing an AI application for a real workload end to end: model choice, prompt and skill design, workflow, evaluation, rollout |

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
