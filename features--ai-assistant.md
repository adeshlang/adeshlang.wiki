# AI assistant

AdeshLang ships its own code model: `adesh-coder-0.5b`, a fine-tune of Qwen2.5-Coder-0.5B-Instruct that knows AdeshLang v0.3.0 and nothing else. It generates, completes, explains, and repairs `.adesh` programs through the `adesh ai` command, and it deliberately excludes general-world knowledge so it stays small enough to run on consumer hardware. The pipeline that builds it is compiler-verified end to end: every snippet that enters a dataset, and every snippet the model emits, is checked against the real `adesh` binary before anyone trusts it.

## What the model is for

`ai/README.md` lists the model's whole job description. It is built to:

- understand AdeshLang syntax and semantics
- generate correct AdeshLang code
- complete code snippets
- explain AdeshLang programs
- convert pseudocode and requirements into AdeshLang
- debug and auto-fix compiler errors
- answer standard library and CLI documentation questions
- assist with compiler and runtime architecture work

Skipping world knowledge is a design decision, not a limitation of budget. The model trades breadth for AdeshLang-specific accuracy, and the gap is covered by validation: since the compiler can reject anything the model gets wrong, the model does not need to be right about the world, only about AdeshLang.

## Where the code lives

The model project is Python under `ai/`; the terminal command that drives it is Rust under `src/`.

```text
ai/
├── configs/          YAML: base, pretraining, finetuning, evaluation
├── data/             Generated data (validated synthetic snippets)
├── dataset/          Entry modules: python3 -m ai.dataset.<stage>
├── datasets/         Curated JSONL splits: train/, validation/, evaluation/
├── deploy/           Ollama Modelfile and OpenRouter config
├── evaluation/       Entry module for the AdeshBench run
├── inference/        Entry package for python3 -m ai.inference
├── knowledge/        Extracted repository knowledge: authoritative/, derived/, versioned/
├── llama_cpp_repo/   Vendored llama.cpp sources
├── models/           GGUF weights, manifest.json, adapter-latest/, merged-latest/
├── notebooks/        Jupyter scratch space
├── scripts/          One-off pipeline scripts (collect_knowledge.py, train.py, ...)
├── src/              Implementation: dataset/, training/, evaluation/, inference/,
│                     mcp/, tools/, quantization/, utils/
├── tests/            pytest suite: accuracy/, dataset/, inference/, training/
└── training/         Entry modules: python3 -m ai.training.<stage>
```

Two directory pairs are easy to confuse. `ai/src/dataset/`, `ai/src/training/`, `ai/src/evaluation/`, and `ai/src/inference/` hold the implementation (`collector.py`, `trainer.py`, and so on), while the same-named top-level directories (`ai/dataset/`, `ai/training/`, ...) hold thin entry modules so that `python3 -m ai.dataset.collect` works as documented. `ai/knowledge/` is the extracted knowledge base and `ai/datasets/` is the curated training data; `ai/data/` holds intermediate synthetic output.

## The pipeline end to end

Each stage is a runnable module, so the pipeline can be run one stage at a time or end to end with `adesh ai setup`.

```mermaid
flowchart LR
    repo["Repository sources<br/>docs, examples, stdlib, compiler specs"] --> collect["KnowledgeCollector<br/>ai/src/dataset/collector.py"]
    collect --> kb["Knowledge base<br/>ai/knowledge/"]
    kb --> syn["SyntheticGenerator<br/>ai/src/dataset/synthetic.py"]
    kb --> cur["DatasetCurator<br/>ai/src/dataset/curator.py"]
    syn --> cur
    syn --> val["DatasetValidator<br/>ai/src/dataset/validator.py"]
    cur --> splits["JSONL splits<br/>ai/datasets/"]
    val --> splits
    adesh["adesh compiler binary"] -->|"adesh check / adesh run"| syn
    adesh --> val
    splits --> train["Trainer + LoRA finetuner<br/>ai/src/training/"]
    train --> ckpt["Checkpoints, adapter, merged model<br/>ai/models/"]
    ckpt --> gguf["GGUF export + quantization<br/>ai/src/quantization/"]
    gguf --> bench["AdeshBench evaluator<br/>ai/src/evaluation/"]
    adesh --> bench
    gguf --> deploy["Ollama / OpenRouter<br/>ai/deploy/"]
    gguf --> cli["adesh ai CLI<br/>src/cli/commands.rs + ai/src/inference/cli.py"]
    deploy --> cli
    cli --> user["User"]
```

1. **Knowledge collection.** `python3 -m ai.dataset.collect` runs `KnowledgeCollector` (`ai/src/dataset/collector.py`), which walks the repository and extracts syntax, standard library, compiler, CLI, example, troubleshooting, and docs-website knowledge into `ai/knowledge/`, tagging every item with provenance (source type, source path, language version, timestamp).
2. **Curation and validation.** `python3 -m ai.dataset.curate` (`ai/src/dataset/curator.py`) curates, filters, normalizes, and splits the knowledge into `train.jsonl`, `val.jsonl`, and `eval.jsonl` under `ai/datasets/`. `python3 -m ai.dataset.validate` (`ai/src/dataset/validator.py`) runs `adesh check` on every code snippet and stamps it `verified_pass`, `verified_fail`, or `validation_unavailable`. `python3 -m ai.dataset.deduplicate` removes duplicates.
3. **Synthetic generation.** `python3 -m ai.dataset.synthetic` (`ai/src/dataset/synthetic.py`) generates exercises, standard library tasks, OOP tasks, ARC tasks, concurrency tasks, pseudocode translations, and debugging examples. Every generated snippet goes through the compiler, and only snippets that compile are saved to `ai/data/synthetic/validated_synthetic.json`.
4. **Training.** `python3 -m ai.training.train` (`ai/src/training/trainer.py`) trains a causal language model on ChatML-formatted samples, and `python3 -m ai.training.finetune` (`ai/src/training/finetuner.py` with `ai/src/training/lora.py`) applies LoRA or QLoRA to the Qwen base model. Hyperparameters live in `ai/configs/base.yaml`, `ai/configs/pretraining.yaml`, and `ai/configs/finetuning.yaml`; outputs land in `ai/models/` as the checkpoint, `ai/models/adapter-latest/` (LoRA adapter), and `ai/models/merged-latest/` (merged model).
5. **Evaluation.** `python3 -m ai.evaluation.evaluate` (`ai/src/evaluation/evaluator.py`) scores the model on AdeshBench (`ai/src/evaluation/benchmarks.py`), a task suite with canonical solutions across easy, medium, hard, compiler-level, stdlib, debugging, and real-world categories. It reports syntax accuracy, compilation success rate, runtime execution rate, output correctness, and latency, with the compiler doing the grading.
6. **Export and deployment.** `ai/src/quantization/convert_hf_to_gguf.py` and `ai/src/quantization/exporter.py` convert the merged model to GGUF F16 and quantize it down to Q8_0 and Q4_0. `ai/deploy/ollama/Modelfile` packages the Q4_0 file for Ollama with a ChatML template and a system prompt encoding AdeshLang's Zero-GC and ARC rules; `ai/deploy/openrouter/config.json` carries the OpenRouter listing metadata plus ready-made vLLM, llama.cpp, and Ollama serve commands.
7. **Inference.** `AdeshInferenceEngine` (`ai/src/inference/engine.py`) loads the merged model, or the base model plus LoRA adapter, on CUDA (fp16) or CPU, and exposes generate, complete, explain, and fix, validating its own output through the compiler before reporting it. `ai/src/inference/cli.py` is the Python CLI behind `python3 -m ai.inference`, and `ai/src/inference/editor.py` feeds completions to editors such as `adesh editor`, VS Code, Helix, and Neovim over stdin/JSON.

## The compiler-validation loop

`ai/README.md` compresses the project's core guarantee into one flow:

```text
Knowledge Base -> Dataset -> Model Output -> AdeshLang Compiler -> Verified Knowledge
```

The enforcement point is `AdeshCompiler` (`ai/src/utils/compiler.py`). It locates the `adesh` binary (from `PATH`, then `target/release`, then `target/debug`) and wraps two operations: `check_code` runs `adesh check` on a temporary file, and `run_code` runs `adesh run` with a timeout. Everything else builds on that wrapper:

- `DatasetValidator` stamps every dataset snippet with a validation status instead of assuming snippets are correct.
- `SyntheticGenerator` drops synthetic items whose code fails `adesh check`, so the saved `ai/data/synthetic/validated_synthetic.json` only contains compiling programs.
- The evaluator grades AdeshBench answers by compiling and running them, so "compilation success rate" and "runtime correctness" are measured, not self-reported.
- The inference engine reports a `Compiler Validation` verdict (`VERIFIED_PASS` and friends) alongside every generation, and `adesh ai generate` prints it.

The same loop justifies the native fallback described below: when no model weights are available at all, `adesh ai generate` falls back to deterministic template synthesis in Rust, and that output is likewise presented as compiler-verified rather than as a guess.

## Model artifacts and bundling

`ai/models/manifest.json` pins the shipped artifacts. The base model is `Qwen/Qwen2.5-Coder-0.5B-Instruct` (architecture `qwen2`, 32,768-token context window), exported as three GGUF files:

| Artifact | Quantization | Size | Role |
| -------- | ------------ | ---- | ---- |
| `adesh-coder-0.5b-q4_0.gguf` | Q4_0 | 274.98 MB | Default; ultra-fast CPU execution |
| `adesh-coder-0.5b-q8_0.gguf` | Q8_0 | 510.51 MB | Higher precision; servers and workstations |
| `adesh-coder-0.5b-f16.gguf` | F16 | 948.1 MB | Reference FP16 |

Each entry carries a SHA-256 checksum and a Hugging Face download URL, so any copy of a weights file can be verified against the manifest. The bundling story lives in `src/cli/native_engine.rs`:

- Installers ship the default Q4_0 model under `<ADESH_HOME>/ai/models/` (Windows: `{app}\ai\models`, Linux packages: `/usr/lib/adeshlang/ai/models`, macOS: the app-support root). Portable archives place it next to `bin/`.
- The native engine probes `ADESH_HOME` first, then the executable's directory and its ancestors, then the working directory (development checkouts keep weights in `ai/models/`), and finally the per-user cache `~/.adesh/models`.
- Within a root, candidates are tried in the order q4_0, q8_0, f16 (`GGUF_CANDIDATES` in `src/cli/native_engine.rs`). Q8_0 and F16 are opt-in downloads; only the Q4_0 file ships with installers.
- `adesh ai update` (`src/update/mod.rs`) downloads the default Q4_0 file into `<install home>/ai/models/` and verifies it against the SHA-256 in the release manifest, refusing the file on checksum mismatch.
- When no local GGUF file is found, the native status report in `src/cli/native_engine.rs` prints a hint to run `adesh ai setup`.

## The adesh ai command

`src/main.rs` maps the `ai` command to `execute_ai_command` in `src/cli/commands.rs`. Routing is a mix of native Rust and Python delegation:

| Command | Handled by | What happens |
| ------- | ---------- | ------------ |
| `adesh ai status` | Rust, `src/cli/native_engine.rs` | Prints the engine status report: native GGUF tier, GPU PyTorch/CUDA tier, Ollama/local-server tier, and the deterministic offline fallback tier. No Python needed. |
| `adesh ai update` | Rust, `src/update/mod.rs` | Downloads the default Q4_0 GGUF into `<install home>/ai/models/` and verifies its SHA-256. |
| `adesh ai train` | Python, `ai/src/training/trainer.py` | Spawns `python -m ai.training.train`. |
| `adesh ai evaluate` | Python, `ai/src/evaluation/evaluator.py` | Spawns `python -m ai.evaluation.evaluate`. |
| `adesh ai setup` | Python, `ai/src/inference/cli.py` | Collects knowledge, generates validated synthetic data, and curates the dataset splits. |
| `adesh ai generate "prompt"` | Python, `ai/src/inference/engine.py` | Generates code and validates it with the compiler. `--online` first searches the official docs and feeds them in as context. |
| `adesh ai explain file.adesh` | Python, `ai/src/inference/engine.py` | Explains a program with compiler diagnostics. |
| `adesh ai fix file.adesh` | Python, `ai/src/inference/engine.py` | Repairs broken code; `-w` writes the fix back to the file. |
| `adesh ai chat` | Python, `ai/src/inference/cli.py` | Interactive prompt loop. |

The Python-side CLI (`ai/src/inference/cli.py`) also accepts `complete`, `search` (with `--online`), and `mcp`, which starts a model-facing MCP server defined in `ai/src/mcp/server.py` (a different server from the toolchain one described in [MCP integration](features--mcp-integration)).

Two resilience details are worth knowing. First, `resolve_python_binary` in `src/cli/commands.rs` looks for a usable interpreter in local virtual environments, `ADESH_HOME` virtual environments, the Windows `py` launcher, and finally `python3`/`python` on `PATH`. Second, if Python is missing or fails, `adesh ai generate` degrades to the native engine's deterministic offline synthesis (`synthesize_offline_code` in `src/cli/native_engine.rs`) instead of erroring, while `adesh ai train` and `adesh ai evaluate` abort with install hints since training genuinely needs Python.

## Key source files

| File | Purpose |
| ---- | ------- |
| `ai/src/dataset/collector.py` | Extracts syntax, stdlib, compiler, CLI, and docs knowledge into `ai/knowledge/` with provenance |
| `ai/src/dataset/synthetic.py` | Generates synthetic training items, keeping only snippets that pass `adesh check` |
| `ai/src/dataset/validator.py` | Stamps dataset snippets `verified_pass` / `verified_fail` via the compiler |
| `ai/src/dataset/curator.py` | Curates, filters, and splits knowledge into `ai/datasets/` JSONL files |
| `ai/src/training/trainer.py` | Causal LM training loop over ChatML-formatted samples |
| `ai/src/training/finetuner.py` | LoRA / QLoRA fine-tuning on the Qwen base model |
| `ai/src/evaluation/benchmarks.py` | AdeshBench task suite with canonical solutions and expected outputs |
| `ai/src/evaluation/evaluator.py` | Runs AdeshBench and reports compiler-graded metrics |
| `ai/src/inference/engine.py` | Generation, completion, explanation, and repair with compiler validation |
| `ai/src/inference/cli.py` | Python CLI behind `python3 -m ai.inference` and most `adesh ai` subcommands |
| `ai/src/utils/compiler.py` | `AdeshCompiler` wrapper that runs `adesh check` and `adesh run` |
| `ai/src/quantization/exporter.py` | GGUF export and F16 to Q8_0/Q4_0 quantization |
| `ai/models/manifest.json` | Pins GGUF artifacts with sizes, SHA-256 checksums, and download URLs |
| `ai/deploy/ollama/Modelfile` | Ollama packaging of the Q4_0 model with ChatML template |
| `ai/deploy/openrouter/config.json` | OpenRouter metadata plus vLLM, llama.cpp, and Ollama serve commands |
| `src/main.rs` | Dispatches the `ai` command |
| `src/cli/commands.rs` | `execute_ai_command`: subcommand routing, Python resolution, native fallback |
| `src/cli/native_engine.rs` | GGUF discovery, status report, and offline code synthesis |
| `src/update/mod.rs` | `adesh ai update`: model download with SHA-256 verification |

## Entry points for modification

- **Adding training data.** Extend the generators in `ai/src/dataset/synthetic.py` or drop curated samples into the pipeline, then rerun `python3 -m ai.dataset.curate`, `python3 -m ai.dataset.validate`, and `python3 -m ai.dataset.deduplicate`. The training configs in `ai/configs/*.yaml` point at `ai/datasets/train/train.jsonl` and `ai/datasets/validation/val.jsonl`, so new data flows into training with no further wiring.
- **Extending the evaluation.** Add tasks to the `TASKS` list in `ai/src/evaluation/benchmarks.py`. Each task is a dict with an id, category, prompt, canonical solution, and expected output; the evaluator compiles and runs them automatically, so a new task immediately shows up in the report metrics.
- **Wiring a new `adesh ai` subcommand.** Add an argparse subparser and a handler in `ai/src/inference/cli.py`. The Rust side forwards unrecognized subcommand arguments verbatim to `python -m ai.inference`, so no `src/` change is needed. Only commands that must run without Python (like `status` and `update`) need a native branch in `src/cli/commands.rs` or `src/cli/native_engine.rs`.
- **Shipping a new quantization.** Export it with `ai/src/quantization/exporter.py`, add the artifact entry (size, SHA-256, URL) to `ai/models/manifest.json`, and extend `GGUF_CANDIDATES` in `src/cli/native_engine.rs` if it should be discovered automatically.

## Further reading

- [Adesh CLI](apps--adesh-cli) for where `adesh ai` sits in the command surface
- [MCP integration](features--mcp-integration) for the toolchain MCP server and the model-facing server in `ai/src/mcp/server.py`
- [Standard library](features--standard-library) for the APIs the model is trained to use
- [Deployment](deployment--installers) for how the Q4_0 weights get bundled into installers
- [Security](security) for the offline execution model: weights run locally, and the `--online` doc search on `generate` is opt-in
