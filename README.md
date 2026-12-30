### Hi, I'm Pragya

Product manager who ships AI and fintech products from discovery to live. I prototype before I write specs: a clickable thing in front of users in week one beats a 20 page PRD nobody reads.

**Portfolio and case studies:** [pragya-panda.pages.dev](https://pragya-panda.pages.dev/) · [LinkedIn](https://www.linkedin.com/in/pragya-panda)

### Case studies

| Story | Domain |
|---|---|
| [Earning autonomy for AI agents](https://pragya-panda.pages.dev/work/agent-autonomy/) | AI agents, property management |
| [From discovery to live in 7 months](https://pragya-panda.pages.dev/work/credit-risk-platform/) | B2B credit risk, fintech |
| [Cutting engineer onboarding time by 55%](https://pragya-panda.pages.dev/work/code-journey/) | Developer experience |
| [Launching a payment app and gateway in the US](https://pragya-panda.pages.dev/work/us-payments/) | Transit payments |
| [Building MoodFill on my own](https://pragya-panda.pages.dev/work/moodfill/) | Side project, live at moodfill.com |

### Prototypes you can click

Concept prototypes with invented data. Most are rebuilt from products I led (the originals are private); the pizza checkout and the ordering agent are new concepts.

| Prototype | What to try | Live |
|---|---|---|
| [agent-autonomy-prototype](https://github.com/pragyapanda/agent-autonomy-prototype) | AI agents earn autonomy per workflow on their track record. Approve a draft, promote a workflow, report a mistake and watch it drop a level | [demo](https://pragyapanda.github.io/agent-autonomy-prototype/) |
| [credit-decision-prototype](https://github.com/pragyapanda/credit-decision-prototype) | Explainable credit limits: every rule shows its effect, big limits need a second approver | [demo](https://pragyapanda.github.io/credit-decision-prototype/) |
| [onboarding-journey-prototype](https://github.com/pragyapanda/onboarding-journey-prototype) | Guided codebase onboarding for new engineers, and where they get stuck for the team lead | [demo](https://pragyapanda.github.io/onboarding-journey-prototype/) |
| [order-agent-prototype](https://github.com/pragyapanda/order-agent-prototype) | An "order my usual" agent that asks before paying, keeps to a spending limit and flags price rises, with an eval suite that blocks a looser v1 from shipping | [demo](https://pragyapanda.github.io/order-agent-prototype/) |
| [pizza-checkout-prototype](https://github.com/pragyapanda/pizza-checkout-prototype) | Two pizza checkouts and a simulated A/B test: conversion, basket drop out, AOV and payment success, with guardrails and a sample size fixed up front | [demo](https://pragyapanda.github.io/pizza-checkout-prototype/) |
| [transit-pay-prototype](https://github.com/pragyapanda/transit-pay-prototype) | Rider app with fare capping and payment recovery, plus the agency's gateway console | [demo](https://pragyapanda.github.io/transit-pay-prototype/) |

### Open source tools

| Repo | What it is |
|---|---|
| [client-ops](https://github.com/pragyapanda/client-ops) | Claude Code plugin: meeting transcripts to tickets, weekly client updates, UAT reports where every PASS needs evidence |
| [prototype-first-kit](https://github.com/pragyapanda/prototype-first-kit) | Template repo: problem statement to clickable prototype and user test script in one afternoon |
| [llm-feature-evals](https://github.com/pragyapanda/llm-feature-evals) | Eval suite that gates an LLM feature in CI on quality, cost and latency |
| [lakehouse-credit-risk](https://github.com/pragyapanda/lakehouse-credit-risk) | Databricks lakehouse for B2B credit: exposure, aging and a late payment model with MLflow, Unity Catalog, SQL and Genie (synthetic data) |

### Contributing upstream

Product feedback I've filed on open source tools I use, mostly about human approval and evals for AI agents.

| Project | Contribution |
|---|---|
| [Langfuse docs](https://github.com/langfuse/langfuse-docs/pull/4681) | Pull request: approval decisions on agent actions as scores in the human in the loop guide |
| [Langfuse](https://github.com/orgs/langfuse/discussions/21114) | Idea: a docs pattern for recording human approval decisions on agent traces |
| [OpenTelemetry GenAI](https://github.com/open-telemetry/semantic-conventions-genai/issues/95#issuecomment-7246053305) | Added the "approved after edit" case to the tool approval conventions discussion |
| [OpenAI Agents SDK](https://github.com/openai/openai-agents-python/issues/6248) | Docs request: a testing recipe for tools that need approval, with working tests |
| [MLflow](https://github.com/mlflow/mlflow/issues/28239) | Docs fix: the regression testing quickstart fails on a missing fixture |
| [Blnk](https://github.com/blnkfinance/blnk/issues/451) | Feature request: return unmatched records from the reconciliation API |
| [Arize Phoenix](https://github.com/Arize-ai/phoenix/issues/18298) | Enhancement: document how to record approve, edit or reject on agent tool calls |
| [Hyperswitch](https://github.com/juspay/hyperswitch/discussions/15446) | Idea: fix contradicting decline code docs (some declines listed as both retryable and not) |
| [promptfoo](https://github.com/promptfoo/promptfoo/issues/12710) | Feature request: document the Human Eval export for human labelling workflows |
| [Backstage](https://github.com/backstage/backstage/issues/37206) | Docs: a getting started page on finding who owns something and how to reach them |
| [Backstage](https://github.com/backstage/backstage/issues/37207) | Docs: broken "request a feature" link in five docs pages |

### How I work

Prototype first, evidence over opinion, and every PASS must be observed. I build with [Claude Code](https://claude.com/claude-code).
