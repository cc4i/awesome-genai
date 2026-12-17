<div align="center">

![Awesome GenAI](./assets/banner.webp)

# Awesome GenAI [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)
[![Link Check](https://github.com/cc4i/awesome-genai/actions/workflows/check-links.yml/badge.svg)](https://github.com/cc4i/awesome-genai/actions/workflows/check-links.yml)

**A curated list of high-signal Generative AI builds, open-weight models, agent harnesses, memory engines, evals, robotics, and engineering signals.**

</div>

## Contents

- [Featured Projects](#-featured-projects)
- [Open-Weight & Frontier Models](#-open-weight--frontier-models)
- [Agent Harnesses, Frameworks & Protocols](#-agent-harnesses-frameworks--protocols)
- [Memory, RAG & Context Engineering](#-memory-rag--context-engineering)
- [Evaluation, Observability & Guardrails](#-evaluation-observability--guardrails)
- [Terminal-Native, Coding & SRE Agents](#-terminal-native-coding--sre-agents)
- [Embodied, Robotics & Physical AI](#-embodied-robotics--physical-ai)
- [Real-Time Voice, Media & Multi-Agent Worlds](#-real-time-voice-media--multi-agent-worlds)
- [Neuro-Symbolic & Solver-Backed AI](#-neuro-symbolic--solver-backed-ai)
- [Local-First, Serving & Edge Inference](#-local-first-serving--edge-inference)
- [Signals, Benchmarks & Must-Read Papers](#-signals-benchmarks--must-read-papers)
- [AI Lab (Original Experiments)](#-ai-lab-original-experiments)

---

## ⭐ Featured Projects

Flagship public and private projects built by [cc4i](https://github.com/cc4i). Private repositories include a one-click link to request access.

- [mustang-67-fastback](https://github.com/cc4i/mustang-67-fastback) `[Hardware]` `[Live Demo]` - 100% procedural Python/Blender 1:20 printable RC 1967 Mustang Fastback with an [interactive 3D studio](https://cc4i.github.io/mustang-67-fastback/) and optional Gemini Robotics ER autonomous upgrade.
- [kais](https://github.com/cc4i/kais) `[TUI]` - Model-agnostic Kubernetes terminal UI (Bubble Tea v2) and headless SRE diagnostic CLI with four zero-token cockpits and policy-gated AI triage.
- [coda](https://github.com/cc4i/coda) *(Private · [Request Access](https://github.com/cc4i/awesome-genai/issues/new?template=request-access.yml&title=Access+Request%3A+coda&repo=coda))* - GenAI communication coaching platform with Gemini Live voice simulations, multi-persona rooms, screen sharing, and analytics.
- [codahive](https://github.com/cc4i/codahive) *(Private · [Request Access](https://github.com/cc4i/awesome-genai/issues/new?template=request-access.yml&title=Access+Request%3A+codahive&repo=codahive))* - Digital People, multi-agent Roundtable, and Vanguard playbook orchestration platform supporting voice and text collaboration.

## 🧬 Open-Weight & Frontier Models

Notable open-weight families and multimodal releases selected for architectural breakthroughs or strong local/efficiency ratios.

- [Google Gemma](https://ai.google.dev/gemma) `[Local]` - Open-weight lightweight model family sharing Gemini research, quantized cleanly for laptops, mobile devices, and single GPUs.
- [Qwen](https://github.com/QwenLM/Qwen) `[Local]` - Open-weight multilingual, coding, vision-language, and audio model suite featuring dense and sparse MoE checkpoints.
- [DeepSeek](https://github.com/deepseek-ai) `[Paper + Code]` - Open-weight reasoning and MoE models (DeepSeek-R1, V3) demonstrating RL-emergent chain-of-thought and Multi-Head Latent Attention.
- [Meta Llama](https://www.llama.com/) `[Local]` - Widely deployed open-weight foundation family with broad hardware quantization and ecosystem tooling support.
- [Mistral AI](https://github.com/mistralai) `[Local]` - Compact high-efficiency open models and sparse MoE architectures tuned for low-latency coding and edge inference.
- [Black Forest Labs FLUX](https://github.com/black-forest-labs/flux) `[Local]` - Open-weight rectified-flow transformer models setting the baseline for local high-fidelity image synthesis and LoRA fine-tuning.
- [Google Veo](https://deepmind.google/models/veo/) - High-definition text-to-video and image-to-video generative model supporting physics coherence and synchronized native audio.
- [Google Imagen](https://deepmind.google/models/imagen/) - High-fidelity text-to-image generation and localized editing model family with strong prompt adherence.

<details>
<summary>Official Model Platforms & APIs (Vertex AI, Google AI Studio, Claude, OpenAI, Bedrock, OpenRouter)</summary>

- [Google Gemini API](https://ai.google.dev/) - Developer SDKs and AI Studio platform for Gemini multimodal models, Live API streaming, and structured outputs.
- [Vertex AI Generative AI](https://cloud.google.com/vertex-ai/generative-ai/docs) - Enterprise Google Cloud platform for serving Gemini, Imagen, Veo, Claude, and open-weight models with VPC/IAM governance.
- [Anthropic Claude](https://docs.anthropic.com/) - Frontier reasoning and coding model family featuring extended thinking, tool use, and prompt caching.
- [OpenAI Platform](https://platform.openai.com/docs) - API platform for GPT reasoning models, Realtime audio streaming, Responses API, and structured outputs.
- [Amazon Bedrock](https://aws.amazon.com/bedrock/) - Managed AWS service offering unified API access to models from Anthropic, Meta, Mistral, and Amazon Nova.
- [OpenRouter](https://openrouter.ai/) - Unified multi-provider inference gateway exposing hundreds of proprietary and open-weight models behind one API schema.

</details>

## 🧩 Agent Harnesses, Frameworks & Protocols

- [Google Agent Development Kit (ADK)](https://github.com/google/adk-python) - Code-first Python toolkit for composing hierarchical multi-agent workflows, tool callbacks, and evaluation pipelines.
- [Agent Starter Pack](https://github.com/GoogleCloudPlatform/agent-starter-pack) - Production templates for ADK, LangGraph, and Live API agents with Terraform, Cloud Run, and OpenTelemetry wiring.
- [LangGraph](https://github.com/langchain-ai/langgraph) - Stateful, graph-based orchestration runtime supporting cyclical execution, checkpointing, and human-in-the-loop interrupts.
- [PydanticAI](https://github.com/pydantic/pydantic-ai) - Type-safe Python agent framework pairing dependency injection with validated structured outputs across providers.
- [Strands Agents](https://github.com/strands-agents/sdk-python) - Model-driven open-source agent SDK supporting native MCP tools across Bedrock and local providers.
- [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) - Minimalist Python runtime focused on agent handoffs, input/output guardrails, and trace inspection.
- [CrewAI](https://github.com/crewAIInc/crewAI) - Role-based multi-agent orchestration framework for sequential and hierarchical task automation.
- [Microsoft AutoGen](https://github.com/microsoft/autogen) - Asynchronous event-driven framework for distributed multi-agent messaging and code-execution workflows.
- [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) - Open JSON-RPC standard decoupling LLM hosts from external tools, resources, and prompt templates.
- [Agent2Agent (A2A) Protocol](https://github.com/a2aproject/A2A) - Open interoperability protocol enabling capability discovery and asynchronous task handoffs across independent agents.
- [MCP Toolbox for Databases](https://github.com/googleapis/genai-toolbox) - Connection-pooled MCP server exposing governed SQL and vector tools for Postgres, AlloyDB, and BigQuery.
- [Health Vietnam](https://github.com/healthvietnam/healthvietnam.com) - Zero-auth 6-tool clinical and nutrition MCP server (`https://healthvietnam.com/mcp`), 5 `SKILL.md` agent skills, multilingual medical knowledge graph, and 16 core WHO Asia-Pacific calculators across 15 languages (educational, non-diagnostic, CC BY 4.0).
- [Browser Use](https://github.com/browser-use/browser-use) - Playwright-backed agent library translating DOM trees and screenshots into reliable browser actions.
- [E2B](https://github.com/e2b-dev/e2b) - Isolated microVM cloud sandboxes designed for running untrusted AI-generated code and terminal sessions safely.

## 🧠 Memory, RAG & Context Engineering

- [Mem0](https://github.com/mem0ai/mem0) - Persistent user-, session-, and agent-scoped memory layer that extracts and consolidates facts across conversations.
- [Letta](https://github.com/letta-ai/letta) - Stateful agent server implementing MemGPT-style self-editing tiered memory across context windows and external stores.
- [Graphiti](https://github.com/getzep/graphiti) - Temporally aware knowledge-graph memory engine tracking how entities and relationships evolve over time.
- [Microsoft GraphRAG](https://github.com/microsoft/graphrag) - Hierarchical community-summarization RAG pipeline built for global sensemaking over large private corpora.
- [Docling](https://github.com/docling-project/docling) `[Local]` - High-accuracy local document parser converting complex PDFs, tables, and layouts into clean Markdown and JSON.
- [Unstructured](https://github.com/Unstructured-IO/unstructured) - Modular ingestion and chunking pipeline normalizing PDFs, HTML, Office docs, and emails for retrieval.
- [Qdrant](https://github.com/qdrant/qdrant) - Rust-based vector search engine combining HNSW indexing, payload filtering, and binary quantization.
- [pgvector](https://github.com/pgvector/pgvector) - Open-source vector similarity extension allowing transactional SQL joins alongside embeddings in Postgres and AlloyDB.
- [Firecrawl](https://github.com/mendableai/firecrawl) - Web-crawling and dynamic JS rendering API outputting LLM-ready Markdown and structured extractions.

## 🧪 Evaluation, Observability & Guardrails

- [Promptfoo](https://github.com/promptfoo/promptfoo) `[Local]` - CLI and CI test runner for regression-testing prompts, comparing models side-by-side, and automated red-teaming.
- [Langfuse](https://github.com/langfuse/langfuse) - Open-source LLM engineering platform for nested trace debugging, prompt versioning, and dataset scoring.
- [Arize Phoenix](https://github.com/Arize-ai/phoenix) `[Local]` - OpenTelemetry-native trace inspector and RAG/agent evaluator running locally in a single container or notebook.
- [DeepEval](https://github.com/confident-ai/deepeval) - Pytest-compatible evaluation suite scoring faithfulness, hallucination, and tool-use accuracy in CI.
- [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai) - Extensible evaluation framework built by the UK AI Security Institute for testing agent capabilities and safety.
- [OpenTelemetry GenAI Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/) - Vendor-neutral telemetry specification standardizing spans, token counts, and tool-call attributes.
- [NVIDIA NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails) - Programmable Colang runtime enforcing topical boundaries, PII filtering, and jailbreak checks.

## 🖥️ Terminal-Native, Coding & SRE Agents

- [Gemini CLI](https://github.com/google-gemini/gemini-cli) `[TUI]` - Open-source terminal coding agent pairing Gemini with MCP servers, shell execution, and codebase grounding.
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview) `[TUI]` - Agentic CLI engineer for multi-file codebase refactoring, test execution, and git workflows.
- [OpenHands](https://github.com/All-Hands-AI/OpenHands) - Sandboxed software engineering agent platform executing bash, editor, and browser actions end-to-end.
- [Aider](https://github.com/Aider-AI/aider) `[TUI]` - Terminal pair programmer using tree-sitter repository maps and clean per-change git commits.
- [Cline](https://github.com/cline/cline) - Autonomous IDE coding agent with step-by-step approval gates, headless browser inspection, and MCP support.
- [Orkas](https://github.com/Orkas-AI/Orkas) `[Local]` - MIT-licensed desktop workspace that can run installed coding agents such as Claude Code and Codex in parallel and collect their results in one conversation.
- [SWE-agent](https://github.com/SWE-agent/SWE-agent) - Research-grade agent-computer interface (ACI) turning language models into autonomous GitHub issue solvers.
- [K8sGPT](https://github.com/k8sgpt-ai/k8sgpt) `[TUI]` - Deterministic Kubernetes cluster analyzer paired with LLM summarization for triaging pod and networking failures.

## 🦾 Embodied, Robotics & Physical AI

- [Hugging Face LeRobot](https://github.com/huggingface/lerobot) `[Hardware]` - End-to-end PyTorch robotics toolkit providing datasets, simulation environments, and imitation-learning policies for real arms.
- [Genesis](https://github.com/Genesis-Embodied-AI/Genesis) `[Paper + Code]` - Universal physics platform simulating rigid/soft bodies, fluids, and robotics tasks up to 43M FPS in Python.
- [OpenVLA](https://github.com/openvla/openvla) `[Paper + Code]` - Open-source 7B vision-language-action model pre-trained on 970k real robot manipulation trajectories.
- [NVIDIA Isaac Lab](https://github.com/isaac-sim/IsaacLab) `[Hardware]` - Modular GPU-accelerated framework for robot reinforcement learning and sim-to-real policy transfer.
- [Blender MCP](https://github.com/ahujasid/blender-mcp) `[Hardware]` - Model Context Protocol bridge letting AI agents construct, inspect, and render procedural 3D scenes directly inside Blender.

## 🗣️ Real-Time Voice, Media & Multi-Agent Worlds

- [GenAI Processors](https://github.com/google-gemini/genai-processors) - Async Python stream-composition library for building low-latency Gemini Live audio, camera, and turn-based pipelines.
- [LiveKit Agents](https://github.com/livekit/agents) - WebRTC-native framework for real-time voice, vision, and turn-detection agents with sub-second interruption handling.
- [Pipecat](https://github.com/pipecat-ai/pipecat) - Frame-based Python pipeline for chaining STT, LLMs, TTS, and video transport in real-time voice bots.
- [ComfyUI](https://github.com/comfyanonymous/ComfyUI) `[Local]` - Node-graph workflow engine powering reproducible local image, video, ControlNet, and LoRA pipelines.
- [Kokoro TTS](https://huggingface.co/hexgrad/Kokoro-82M) `[Local]` - Apache-2.0 82M-parameter text-to-speech model delivering natural multi-voice synthesis faster than real time on CPU.
- [Generative Agents](https://github.com/joonspk-research/generative_agents) `[Paper + Code]` - Foundational Stanford simulation of 25 LLM-driven agents maintaining memory streams, reflections, and emergent social schedules.

## 🧮 Neuro-Symbolic & Solver-Backed AI

- [DSPy](https://github.com/stanfordnlp/dspy) - Declarative framework that compiles and optimizes LM prompts and weights programmatically against measurable metrics instead of hand-tuning strings.
- [Google OR-Tools](https://github.com/google/or-tools) - Combinatorial constraint, routing, and linear-programming solver suite ideal for grounding LLM planners in mathematically verified schedules.
- [Z3 Theorem Prover](https://github.com/Z3Prover/z3) - High-performance SMT solver from Microsoft Research used by neuro-symbolic agents to verify code invariants and formal constraints.
- [LeanDojo](https://github.com/lean-dojo/LeanDojo) `[Paper + Code]` - Open-source toolkit enabling LLMs to interact programmatically with Lean 4 for verified mathematical theorem proving.

## ⚡ Local-First, Serving & Edge Inference

- [Apple MLX LM](https://github.com/ml-explore/mlx-lm) `[Local]` `[Hardware]` - Unified-memory array framework running quantized LLMs, LoRA fine-tuning, and speculative decoding natively on Apple Silicon.
- [llama.cpp](https://github.com/ggml-org/llama.cpp) `[Local]` - Dependency-free C/C++ inference engine running GGUF quantized models across CPUs, Apple Metal, and edge SBCs.
- [vLLM](https://github.com/vllm-project/vllm) - High-throughput LLM serving engine built around PagedAttention KV-cache management and continuous batching.
- [SGLang](https://github.com/sgl-project/sglang) - Fast inference runtime combining RadixAttention prefix caching with zero-overhead constrained JSON decoding.
- [Ollama](https://github.com/ollama/ollama) `[Local]` - Single-binary local model runner with OpenAI-compatible APIs, tool calling, and quantized model manifests.
- [LiteLLM](https://github.com/BerriAI/litellm) - Open-source LLM proxy translating OpenAI-format requests across 100+ providers with virtual keys, budgets, and fallbacks.
- [GKE Inference Gateway](https://gateway-api-inference-extension.sigs.k8s.io/) - Kubernetes Gateway API extension implementing prefix-cache-aware load balancing, priority queuing, and LoRA routing.

## 📡 Signals, Benchmarks & Must-Read Papers

- [Hugging Face Daily Papers](https://huggingface.co/papers) `[Live Demo]` - Community-curated daily feed of high-impact arXiv preprints linked directly to open code and Spaces.
- [Simon Willison's Weblog](https://simonwillison.net/) - Daily engineering notes covering practical LLM CLI tools, sandboxing traps, evals, and emerging model quirks.
- [Interconnects](https://www.interconnects.ai/) - Deep technical analysis of RLHF, post-training scaling, reasoning models, and open-weight releases by Nathan Lambert.
- [Latent Space](https://www.latent.space/) - Engineering-focused newsletter and podcast tracking agent architectures, evals, and AI infrastructure shifts.
- [SWE-bench](https://www.swebench.com/) - Standard benchmark evaluating autonomous coding agents against real-world GitHub issues and unit test suites.
- [LMArena](https://lmarena.ai/) `[Live Demo]` - Crowdsourced blind pairwise evaluation leaderboard measuring real-world model preference across coding, vision, and chat.
- [Attention Is All You Need](https://arxiv.org/abs/1706.03762) `[Paper + Code]` - Original 2017 Transformer architecture paper underlying modern foundation models.
- [ReAct: Synergizing Reasoning and Acting](https://arxiv.org/abs/2210.03629) `[Paper + Code]` - Foundational agent loop interleaving verbal reasoning traces with external tool calls.
- [Reflexion](https://arxiv.org/abs/2303.11366) `[Paper + Code]` - Reinforcement via verbal self-reflection stored in episodic memory across iterative agent trials.

## 🧪 AI Lab (Original Experiments)

Experimental Generative AI prototypes and domain agents built by [cc4i](https://github.com/cc4i).

- [story-gen](https://github.com/cc4i/story-gen) - End-to-end AI video storytelling platform turning ideas into characters, storyboards, scenes, audio, and merged videos with Google ADK, Gemini, Imagen, and Veo.
- [deep-search-adk](https://github.com/cc4i/deep-search-adk) - Multi-agent Deep Research assistant built on Google Agent Development Kit (ADK) with a FastAPI backend and evaluation suite.
- [rrd-console-adk](https://github.com/cc4i/rrd-console-adk) - Real-time Reputation Defender multi-agent console built with Google ADK and AlloyDB for social sentiment analysis and metadata operations.
- [nexshift-agent](https://github.com/cc4i/nexshift-agent) *(Private · [Request Access](https://github.com/cc4i/awesome-genai/issues/new?template=request-access.yml&title=Access+Request%3A+nexshift-agent&repo=nexshift-agent))* - AI-powered hospital nurse rostering multi-agent system combining Google ADK with OR-Tools constraint optimization.

---

## Contributing

Contributions are welcome! Please read the [contribution guidelines](CONTRIBUTING.md) before opening a pull request.
