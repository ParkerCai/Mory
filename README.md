# Mory

## Problem

The built-in memory systems in Claude and ChatGPT are cringe af and often create more problems than they solve. Most memories are redundant, inaccurate, or never accessed, leading models to generate slop instead of useful context.

- **Forced Contextual Bias** — Old memories can trap a model in a specific, incorrect, or unhealthy view of the user. When the model keeps pulling in the same old context, it can make answers less objective and less open to new information.
- **Redundancy and Maintenance** — The same information is often copied into memory files and project documentation such as *agent.md*. This creates a split-brain problem: code changes may not update the memory, leaving stale or misleading context behind.
- **Inefficiency** — These systems often save far more information than they ever retrieve or use. The agent spends effort writing memories that do not meaningfully improve future answers.

---

Mory is built to solve these problems:

**A transparent, privacy-first, self-hosted memory layer for AI agents.**
Runs entirely on your own hardware with local models. Remembers text *and* images. Nothing leaves your machine.

> **Status:** Early design locked, implementation just starting (Phase 0). Not runnable yet.
> See [`PLAN.md`](PLAN.md) for the full design and [`docs/api.md`](docs/api.md) for the API contract.

---

## What it is

Mory is a memory service + Python SDK that lets any LLM app store what happens in conversations,
events, and images — then recall the *relevant* bits later, so your agent "remembers" across
sessions. The agent stays stateless; Mory holds the state.

```
ingest → extract → consolidate → store → retrieve → assemble into context
```

## Why Mory

The agent-memory space is crowded but mostly cloud-oriented. Mory wins on three underserved angles:

- **Private & self-hosted** — all inference and storage are local. Zero outbound network by
  default, *enforced* by an egress guard (not just promised). Your data and photos never leave the box.
- **Visual memory** — first-class image memory via *describe-then-store*: a local vision model
  captions each image, the text is embedded, and the original is kept on local disk. Find images by
  a text query.
- **Transparent** — every memory is inspectable, editable, and carries a **"why" trace**: what
  input and what reasoning produced it.

## How it works

One multimodal model handles every modality, so the pipeline is uniform:

```
text  ──┐
image ──┼─►  one local multimodal model  ─►  candidate facts
audio ──┘    (Gemma 4 E4B / Qwen3.6)            │
                              consolidate (ADD / UPDATE / DELETE / NOOP) → store → recall
```

"Moved to Berlin" *updates* "lives in NYC" rather than piling up next to it — that reconciliation
(consolidation) is the core of Mory, and every decision is logged with its reason.

## Quickstart *(planned — not yet implemented)*

```sh
mory serve                       # start the local service (Postgres + local models)
mory add "I prefer dark roast"
mory search "what coffee do I like?"
mory add --image whiteboard.png  # remembers the image + extracted facts
```

## Use it from your agent

Mory plugs into agent frameworks as a memory backend. **hermes-agent** is the first target — a
native Python provider lives in [`integrations/hermes/mory/`](integrations/hermes/mory/), installable
without modifying hermes:

```sh
cp -r integrations/hermes/mory ~/.hermes/plugins/mory
hermes memory setup mory
```

(An openclaw plugin and a Python SDK come later.)

## Stack

Python · FastAPI · Postgres + pgvector · local models via Ollama / MLX / vLLM
(`lite`: Gemma 4 E4B + EmbeddingGemma · `quality`: Qwen3.6-35B-A3B + Qwen3-Embedding) · Apache-2.0.

## Project layout

```
PLAN.md                  # full design & roadmap
docs/api.md              # canonical /v1 API contract
integrations/hermes/     # hermes-agent memory provider
src/mory/                # the service (coming in Phase 0/1)
```

## License

Apache-2.0.
