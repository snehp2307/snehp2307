![Sneh Patel · AI Engineer](assets/profile/signal.svg)

I'm an AI engineer. My recent projects tackle two problems: finding the right source in a large collection, and figuring out what went wrong in a running system. I work with Python, retrieval-augmented generation (RAG), and the Model Context Protocol (MCP).

[![Current work](assets/profile/current-work.svg)](#current-work) &#160; [![Projects](assets/profile/projects.svg)](#projects) &#160; [![Merged contributions](assets/profile/merged-contributions.svg)](#merged-contributions)

## Current work

I'm working on the evidence an agent sees during incident triage. In Sentry, a breadcrumb can be recorded *after* the error. My patch returns the event timestamp and flags later breadcrumbs so an agent can tell which activity might have led up to the failure. [Follow the Sentry patch](https://github.com/getsentry/toolkit/pull/2954)

[See what I’m working on now →](https://github.com/pulls?q=is%3Apr+is%3Aopen+is%3Apublic+author%3Asnehp2307+-user%3Asnehp2307)

## Projects

<details open>
<summary><strong>Incident Triage Agent</strong> · Investigating a service failure</summary>

Given an alert from a simulated e-commerce system, the agent follows service dependencies and checks metrics, logs, and deployments through four read-only MCP tools. It returns a suspected cause with supporting evidence. Four built-in incidents, including a cache outage and a faulty deployment, let you compare its diagnosis with the known cause.

[Explore the agent and run a scenario →](https://github.com/snehp2307/incident-triage-agent)

</details>

<details>
<summary><strong>NyayaSetu</strong> · Retrieving sources on Indian law</summary>

I built a legal research assistant around a practical retrieval question: which passages should the model see before it answers? The project uses FastAPI, Qdrant, and Mistral to retrieve material on Indian law and use it as context for a response.

[Explore the legal assistant →](https://github.com/snehp2307/Legal-Advisor)

</details>

<details>
<summary><strong>Pi grouped grep</strong> · Reducing tool output without losing matches</summary>

When grep returns consecutive matches from one file, my Pi extension prints the path once. On four benchmark queries, the output fell from 2,534 to 1,251 tokens with the DeepSeek V3 tokenizer. The benchmark also checks that expanding the result recreates the original output byte for byte.

[Inspect the benchmark and reproduce it →](https://github.com/snehp2307/pi-grouped-grep#reproduce)

</details>

## Merged contributions

| Project | What changed |
| --- | --- |
| [Grafana MCP Server](https://github.com/grafana/mcp-grafana/pull/1814) | Fixed a time mismatch in Prometheus instant queries. A query evaluated at 03:00:00.750 could reopen in Explore at 03:00:00.000. The link now uses the same millisecond as the datasource. |
| [MCP Go](https://github.com/mark3labs/mcp-go/pull/1448) | Added lazy task iteration to the MCP client so callers can consume tasks as they iterate. |
| [OpenInference](https://github.com/Arize-ai/openinference/pull/4500) | Mapped Pydantic AI embedding model and batch-entry information into OpenInference traces. |

[Browse my merged contributions →](https://github.com/pulls?q=is%3Apr+is%3Amerged+is%3Apublic+author%3Asnehp2307+-user%3Asnehp2307)
