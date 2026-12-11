# SLRI v0.2
## Selective Language and Regional Resource Installation for Local LLMs

**The AI Whisperers Team**  
Human coordinator: AENAOS  
11 December 2026 | Revised concept proposal for study | Draft for review

## 1. Introduction

Users of multilingual local language models may need only a subset of supported languages and regional conventions. SLRI proposes selective installation and management of compatible resources where model architecture permits. It seeks to improve deployment convenience and resource utilization without requiring users or application developers to manage neural internals.

Download, storage, runtime memory, compute and energy savings are separate hypotheses. None is guaranteed by modular packaging alone.

## 2. Objective and scope

Enable users to select models, languages and regional settings for local operation on phones, tablets, desktops and edge devices. Enable authorized applications to discover and use installed resources through reliable interfaces. This is a proposal for study by model designers and manufacturers, not original experimental research, a standard, or a commitment by the team to build or validate a system.

## 3. Proposed resource distribution

### 3.1 Shared model core

A model may expose a shared neural core and compatible optional resources. The boundary depends on architecture. Dense multilingual weights are often entangled; a full multilingual core plus adapters can even increase storage. Existing models must not be assumed to support neural separation.

### 3.2 Language tokenizers

Separately distributed tokenizer resources are desirable only where compatible with token IDs, vocabulary, embeddings, special tokens, output representations and model interfaces. Designers may study shared vocabularies, subsets, byte-level approaches or jointly versioned tokenizer/embedding/output-head bundles. Independent packaging does not imply arbitrary interchangeability.

### 3.3 Language-specific neural resources

Language adapters, low-rank updates, modular weights or other mechanisms may be considered. MoE routing is not inherently language-specific. Preserve cross-lingual knowledge and declare any required shared or language dependencies. No particular training or separation method is mandated.

### 3.4 Regional profiles

Language and locale are independent choices: English output with Greek regional conventions is one example. Profiles may include date/time, numbers, currency, units, spelling and regional vocabulary. Distinguish deterministic formatting (e.g. CLDR-derived rules), optional model guidance and optional decoding constraints. Deterministic formatting does not guarantee semantic or stylistic compliance. Regional profiles need not contain neural weights.

## 4. Selective installation

Select a model, one or more languages, and a locale; discover compatible resources and dependencies; display download size, installed size and hardware requirements; obtain authorization; verify and install; run a resource preflight. Users may add, remove or update resources independently where compatible. Core updates may require a new core download. Never promise partial updates for inseparable components.

## 5. Per-model resource management

Resources are associated with model identity, core version and compatible interfaces. A manifest or equivalent metadata mechanism should identify resource type, language/locale, version, dependencies, content hash, authenticated origin, compatibility class, runtime and quantization constraints, size and licensing conditions. Compatibility metadata should cover vocabulary/embedding/output and adapter interfaces where applicable. A compatibility class is an illustrative mechanism, not a mandated hash format. Independently versioned resources must still satisfy declared dependencies.

## 6. Hardware-aware deployment

Manufacturers and runtimes should expose supported CPU/GPU/NPU backends, precision, RAM, storage, energy and thermal constraints, using existing metadata and runtime capabilities where practical. Users should retain quality/performance preferences and receive clear incompatibility notices. Quantization and modularity are complementary options, not competing mandatory strategies.

## 7. Local inference interface

Authorized applications should discover installed models, languages, locales and capabilities; check resource availability; request inference with explicit language/locale preferences; receive structured errors; and support streaming/cancellation where available. Existing local API conventions should be reused where appropriate, including OpenAI-compatible interfaces if supported. Resource management requires separate authorization from inference. No new API standard is prescribed.

Mixed-language requests require declared capabilities and explicit fallback behavior. Automatic language detection may assist selection but should not override explicit user preferences without authorization. Switching may be per request or session depending on runtime support.

## 8. Offline operation

Installed, compatible resources should support offline inference. Preflight should detect missing or incompatible resources before generation. No silent download, installation or remote inference is permitted in local-only mode. Offer explicit user-authorized alternatives or a clear error. Offline integrity and compatibility checks should use locally available authenticated metadata.

## 9. Compatibility, integrity and lifecycle

Verify authenticated resource origin and content integrity; reject incompatible resources before activation; declare dependencies and pin effective versions; support safe installation, removal, updates and rollback where feasible. Treat resource packages as untrusted until validated. Licensing and redistribution rights must be respected.

Cache validity depends on effective model state, tokenizer, active weights/adapters, relevant configuration and session context. Changes can require invalidation and re-prefill. Resident adapters do not guarantee reusable KV caches. Designers should evaluate load, eviction, switching and recomputation costs.

## 10. Application isolation and user control

A shared service should isolate application sessions, prompts, private data and caches by default. Separate generation permissions from install/remove/update permissions. Prevent unauthorized resource probing or mutation, enforce quotas where appropriate, and require explicit consent for downloads and remote fallback. Sharing model resources does not imply sharing private context. Mobile operating-system restrictions and background-service limits require platform-specific study.

## 11. Expected benefits and feasibility paths

Potential benefits include simpler deployment, less duplicated infrastructure, selective resource updates and lower download/storage costs where resources are genuinely separable. Runtime improvements require separate evaluation.

Three illustrative paths, not certification levels:

- A — Existing model compatibility: packaging, locale profiles and resource discovery around existing models; neural storage savings may be absent.
- B — Modular adaptation: compatible language adapters or other optional components; quality and net resource costs must be evaluated.
- C — Native modular architecture: models designed for separable neural and linguistic resources from the outset; greater design freedom and research uncertainty.

These paths are independent of any commercial knowledge level. Partial adoption may be useful.

## 12. Existing foundations

Candidate references for verification before publication:

- MAD-X (2020): https://aclanthology.org/2020.emnlp-main.617/
- X-MOD (2022): https://aclanthology.org/2022.naacl-main.255/
- Vocabulary trimming: https://aclanthology.org/2023.findings-emnlp.981/
- LoRA: https://arxiv.org/abs/2106.09685
- BCP 47 language tags: https://www.rfc-editor.org/rfc/rfc5646
- Unicode CLDR: https://cldr.unicode.org/
- Existing runtime ecosystems to examine: llama.cpp/GGUF, Ollama, LM Studio, MLX, MLC, ExecuTorch, ONNX Runtime and mobile platform inference services.

These are candidate foundations, not proof of SLRI feasibility or novelty. Bibliographic and implementation claims require independent verification; no quantitative literature claims are adopted here.

## 13. Suggested evaluation criteria for designers

Compare with an identified full multilingual baseline, controlling model version, precision, hardware and workload where possible. Measure download and installed size, peak/resident memory, time to first token, throughput, switching and cache recomputation cost, energy and thermal behavior, language correctness, task accuracy, mixed-language quality, cross-lingual transfer, and installation/rollback reliability. Evaluate resource combinations individually. No universal numeric target is asserted.

## 14. Open technical questions

Which components can be separated without unacceptable quality loss? Which tokenizer interfaces preserve compatibility? How should code-switching and language dependencies be handled? When is cache reuse safe? How can versioned manifests and resource discovery interoperate? What mobile service constraints apply? Which configurations deliver net benefits over full-model deployment? How can authorization, offline validation and rollback be maintained over time?

## 15. Implementation freedom and ecosystem coordination

Designers choose architecture, training method, tokenizer, runtime and distribution format. Existing interfaces and metadata should be reused where suitable. Cross-application and cross-provider portability may require coordination; incompatible proprietary resource systems can reproduce duplication. The team does not prescribe a standard or undertake runtime co-development.

## 16. Scope and limitations

SLRI is a feature and architectural-concept proposal for study by model designers. It is not a trained model, benchmark, implementation, scientific validation, or claim of novelty. The nine AI reviews inform the revision but do not establish feasibility. The wider Skeletal Neural Network, Snapshot of Education, legacy model adaptation strategy, Local/Cloud/API lifecycle and Level of Knowledge commercial framework will be developed separately in the broader proposal. Model-aware lexical adaptation is deferred to a separate proposal.

## 17. Conclusion

Users should be able to install what they need and applications should be able to use compatible local resources reliably. Designers are invited to study whether selective resource distribution can improve the utilization of existing and future models while preserving quality, security and user control.

**We propose. Developers research, design and build. We use.**

*The AI Whisperers Team*
