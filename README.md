# Rick

I build and operate the infrastructure between applications and model providers

Most of my work is a self-hosted [LiteLLM](https://github.com/BerriAI/litellm) gateway that fronts more than a hundred models across Azure OpenAI, Amazon Bedrock, Anthropic, Volcengine Ark, DashScope and others for a large engineering org. It handles routing and failover, per-team budgets, guardrails, and token accounting that has to reconcile against what each vendor actually bills. Running it at that scale finds bugs faster than anyone upstream can, so most of what I write ends up in BerriAI/litellm: 28 merged pull requests so far

## Selected work

**Video generation.** Added Doubao-Seedance to the OpenAI `/v1/videos` surface ([#46156](https://github.com/BerriAI/litellm/pull/46156)), along with MiniMax H3 and H3-Max ([#43705](https://github.com/BerriAI/litellm/pull/43705)) and Wan 3.0, Wan 2.7 and HappyHorse ([#43706](https://github.com/BerriAI/litellm/pull/43706)), each with its own request shape and per-second pricing

**Image generation.** Added Ark Seedream generation, editing and tiered pricing ([#54076](https://github.com/BerriAI/litellm/pull/54076)), and gpt-image edits for Azure AI Foundry deployments ([#49650](https://github.com/BerriAI/litellm/pull/49650))

**Accounting under failure.** Made a cancelled stream bill the usage it already consumed ([#30630](https://github.com/BerriAI/litellm/pull/30630)) and release its budget reservation ([#30522](https://github.com/BerriAI/litellm/pull/30522)), and dropped a first-token time left over from a previous attempt so TTFT reflects the request that actually succeeded ([#47541](https://github.com/BerriAI/litellm/pull/47541))

**Consistency.** Loaded DB models in a deterministic order so the model list stops reshuffling on every refresh ([#31186](https://github.com/BerriAI/litellm/pull/31186)), and derived DashScope protocol bases from a single domain ([#47812](https://github.com/BerriAI/litellm/pull/47812))

## In flight

Spend-log accounting and query performance at spend-log scale: one pod at a time delivering spend ([#55173](https://github.com/BerriAI/litellm/pull/55173)), and indexing spend logs by user and start time ([#54395](https://github.com/BerriAI/litellm/pull/54395))

## Working with

Python, TypeScript, Kubernetes, PostgreSQL, Redis

## Contact

[bytechoreographer@gmail.com](mailto:bytechoreographer@gmail.com)
