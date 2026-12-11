# awesome-sovereign-ai

> back up open models, run them offline, and read the research on how refusal works. every link checked live on 2026-12-11 20:03 IST.

**What is inside:** 6 model mirrors / P2P networks, 18 abliteration and uncensoring tools (+2 research/eval repos), 19 arXiv papers, 6 technical writeups, 8 local inference tools.

Star counts and status are snapshots from 2026-12-11 20:03 IST. Check the repo before you trust a number.

## Contents
- [Why this exists (TRACE Act context)](#why-this-exists-trace-act-context)
- [Censorship-resistant mirrors and torrent archives](#censorship-resistant-mirrors-and-torrent-archives)
- [Uncensoring and abliteration (Heretic and tools)](#uncensoring-and-abliteration-heretic-and-tools)
- [Offline inference and local stack](#offline-inference-and-local-stack)
- [Research papers and technical writeups](#research-papers-and-technical-writeups)
- [Disclaimer](#disclaimer)

## Why this exists (TRACE Act context)
On 2026-12-09, Reps. Josh Gottheimer and John Moolenaar introduced the TRACE Act (H.R. 11301), a **proposed** bill that would have Commerce write rules requiring platforms such as Hugging Face and GitHub to verify and register people who upload or download covered open-weight models (models tied to countries of concern above a size or capability threshold). It has been referred to the House Energy and Commerce Committee and is **not law**; reported penalties are up to $50,000 for platforms and $10,000 for users.

Sources: [Gottheimer press release](https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools), [Semafor](https://www.semafor.com/article/12/09/2026/bipartisan-duo-wants-to-trace-ai-model-use), [Bankless](https://www.bankless.com/read/news/trace-act-would-put-kyc-on-open-weight-ai-downloads), [kingy.ai explainer](https://kingy.ai/blog/trace-act-open-weight-ai-model-downloads/).

## Censorship-resistant mirrors and torrent archives
| Project | Link | What it is | Note |
|---|---|---|---|
| PirateFace | https://pirateface.co | Checksum-verified magnet-link index of open models (does not host weights), no account | Site title: "Pirate Face - Turn AI into torrents that live forever" |
| OpenFace | https://openface.co | Archive of open models and datasets: BitTorrent v2 swarms, HTTP WebSeeds, HF_ENDPOINT compatible, MIT-licensed | Announced by @openface_ai (see receipts) |
| drforbin.ai | https://drforbin.ai | Public index of open-weight model torrents: magnet links and metadata, indexes only, hosts nothing |  |
| TorBox | https://torbox.app | Download service adding Hugging Face download support; announced a 100TB+ commitment to long-term open-weight model seeding | Announced by @TorBox on 2026-12-11 (see receipts) |
| ModelTorrent | https://github.com/TheFreeIntelligenceCompany/modeltorrent | Rust BitTorrent CLI, auto-seeding daemon, discovery hub and MCP server for open-weight models | Brand new (2 stars on 2026-12-11). Read the code before running it |
| AntSeed | https://antseed.com | Peer-to-peer AI inference network (not a weights mirror): anyone can serve or use an open model | Raised $5.7M per The Next Web, 2026-12-01 |

Companion repos:

- [pirateface/pirateface_cli](https://github.com/pirateface/pirateface_cli) (35 stars): Your BitTorrent swiss army knife for AI model P2P sharing (MIT)
- [openface-ai/openface](https://github.com/openface-ai/openface) (48 stars): OpenFace organization repo

Receipts on X (public posts, read live 2026-12-11):
- [@openface_ai launch post](https://x.com/openface_ai/status/2131105029839003772)
- [@TorBox: 100TB+ for long-term open-weight seeding](https://x.com/TorBox/status/2131238483218121156)
- [@Conner_Brown on the TRACE Act](https://x.com/Conner_Brown/status/2130777672460505514)
- [@RyanLeeMiniMax "Save it" magnet list](https://x.com/RyanLeeMiniMax/status/2131217573538922671) (magnet links are the poster's; verify checksums against the official model card before using any)

Always verify hashes of anything you download from a swarm against the original model card.

## Uncensoring and abliteration (Heretic and tools)
Abliteration means finding the activation direction (or subspace) that mediates refusal and removing it from the weights or activations, usually without retraining. Start with the [Arditi et al. paper](https://arxiv.org/abs/2406.11717).

### Heretic: what it is, and the big news
[p-e-w/heretic](https://github.com/p-e-w/heretic) is the best-known automatic tool: "Training-free language model modification: Remove censorship, suppress slop, reduce sycophancy, and more". It runs an Optuna TPE search to find parameters that minimize refusals and KL divergence from the original model. Default modifier is Arbitrary-Rank Ablation (ARA); classic directional ablation (with projected and norm-preserving variants) is also built in. Needs Python 3.10+ and PyTorch 2.6+.

**Status: the author archived it on 2026-11-28** ([Farewell, issue #601](https://github.com/p-e-w/heretic/issues/601)). It is read-only at 46,749 stars. Last PyPI release `heretic-llm` 2.1.0 (2026-11-08) still installs. No successor was named, so forks are listed below. Heretic is AGPL-3.0. Also: [project site](https://heretic-project.org), [Codeberg mirror](https://codeberg.org/p-e-w/heretic), [PyPI](https://pypi.org/project/heretic-llm/), [Heretic models on Hugging Face](https://huggingface.co/models?other=heretic), [Grimoire (reproducible-model library)](https://huggingface.co/spaces/heretic-org/Heretic-Grimoire).

Commands from the Heretic README:

```sh
pip install -U heretic-llm
heretic Qwen/Qwen3-4B-Instruct-2507

# reproduce a published model from its manifest
heretic --reproduce path/to/reproduce.json
```

After a run Heretic offers to save the model, upload it, chat with it, or benchmark it. On an RTX 3090 the 4B example takes about 30 to 40 minutes (per the README). Other configs ship in the repo: noslop, nohumor, nosyco, emotions, terse.

### Comparison table
Snapshot 2026-12-11 20:03 IST. Stars and last-push dates pulled live from the GitHub API. Active = pushed in the last 60 days, Slow = 60 to 365 days, Dormant = over a year.

| Repo | Method | Status | Best for | Install / run |
|---|---|---|---|---|
| [p-e-w/heretic](https://github.com/p-e-w/heretic) (46,749 stars) | ARA (default) + directional ablation, Optuna TPE search on refusal rate and KL divergence | ARCHIVED (read-only), last push 2026-11-28 | Original. Auto-tuned, no ML knowledge needed | `pip install -U heretic-llm` then `heretic Qwen/Qwen3-4B-Instruct-2507` |
| [Oathbreaker-AI/oathburn](https://github.com/Oathbreaker-AI/oathburn) (425 stars) | Maintained Heretic 2.1.0 fork + 12 merged stranded PRs, same configs and reproduce.json | Active, last push 2026-12-09; PyPI has only 2.2.0rc1 and 2.2.0rc2 (pre-releases). Maintainer also sells a hosted API | Drop-in Heretic replacement you can pip install today | `pip install -U oathburn` then `oathburn Qwen/Qwen3-4B-Instruct-2507` |
| [Vinay-Umrethe/heretic](https://github.com/Vinay-Umrethe/heretic) (997 stars) | Community continuation fork of Heretic (claims to be the new community home; unofficial) | Active, last push 2026-12-10; self-described, no endorsement from the original author | Following a community-run Heretic | README shows `pip install -U heretic-llm` then `heretic <model>`; check the repo for fork-specific install |
| [EndEclipse/Heretic-NeXT](https://github.com/EndEclipse/Heretic-NeXT) (3 stars) | Community continuation fork of Heretic, AGPL-3.0 | Active, last push 2026-12-06; very new and small | Watching another fork take shape | README still shows `pip install -U heretic-llm` (that installs the archived package, so install from the repo instead) |
| [sunkencity999/blasphemer](https://github.com/sunkencity999/blasphemer) (45 stars) | Heretic 1.0.1 fork for macOS: MPS support, checkpoint/resume, LoRA knowledge injection, GGUF export | Slow, last push 2026-07-22; built on old Heretic 1.0.1 | Apple Silicon users who want resume and GGUF export | `pip install -e .` from a clone, then `blasphemer meta-llama/Llama-3.1-8B-Instruct` |
| [elder-plinius/OBLITERATUS](https://github.com/elder-plinius/OBLITERATUS) (10,428 stars) | Interpretability + abliteration + activation steering toolkit, CLI, Gradio UI, Colab, GGUF/SafeTensors tools | Active, last push 2026-12-11 | Largest toolkit: analysis, UI, Colab one-click | Clone, `pip install -e .`, then `obliteratus obliterate meta-llama/Llama-3.1-8B-Instruct --method advanced` |
| [wuwangzhang1216/abliterix](https://github.com/wuwangzhang1216/abliterix) (343 stars) | Direct steering, LoRA and MoE expert-granular abliteration, Optuna TPE multi-objective | Active, last push 2026-11-17 | MoE models and automated search (AGPL-3.0) | `pip install -U abliterix` then `abliterix --model Qwen/Qwen3-4B-Instruct-2507` |
| [jim-plus/llm-abliteration](https://github.com/jim-plus/llm-abliteration) (204 stars) | Measure, analyze, then sharded ablation (one shard in CPU RAM at a time); norm-preserving variants | Slow, last push 2026-03-24 | Ablating big models on limited VRAM | Clone, `pip install -r requirements.txt`, `python measure.py -m <model> -o <file>`, `python sharded_ablate.py <yaml>` |
| [Orion-zhen/abliteration](https://github.com/Orion-zhen/abliteration) (224 stars) | YAML-config abliteration with transformers; chat.py and compare.py helpers; CUDA or ROCm | Active, last push 2026-11-17 | Simple config-driven runs, AMD GPU option | Clone, `pip install -r requirements.txt`, `python abliterate.py config.yaml` |
| [Sumandora/remove-refusals-with-transformers](https://github.com/Sumandora/remove-refusals-with-transformers) (2,465 stars) | Crude proof-of-concept: compute refusal direction with plain HF Transformers, no TransformerLens | Dormant, last push 2025-11-27 | Learning how it works in ~2 scripts | Edit `compute_refusal_dir.py` and `inference.py`, run the first then the second |
| [FailSpy/abliterator](https://github.com/FailSpy/abliterator) (862 stars) | TransformerLens-based abliteration library; the repo that popularized the term | Dormant, last push 2024-06-11 | Historical reference, notebooks and the original API | Clone and import `abliterator.py`; see README |
| [Tsadoq/ErisForge](https://github.com/Tsadoq/ErisForge) (293 stars) | Python library: applies layer transformations / direction ablation to LLMs | Slow, last push 2026-03-02 | Small hackable library | `pip install erisforge` |
| [jwest33/abliterator](https://github.com/jwest33/abliterator) (42 stars) | Orthogonal projection abliteration with norm-preservation and null-space constraints, CLI | Slow, last push 2026-07-12 | Norm-preserving projection with a CLI (MIT) | Clone, `pip install -e .`, see README for CLI |
| [wassname/abliterator](https://github.com/wassname/abliterator) (15 stars) | Abliteration / concept removal with baukit instead of TransformerLens | Slow, last push 2026-02-21; tiny repo | Alternative codebase to read | See README |
| [andyrdt/refusal_direction](https://github.com/andyrdt/refusal_direction) (508 stars) | Official code for Arditi et al. 2024 (refusal is mediated by a single direction) | Dormant, last push 2025-06-13 | Reproducing the paper (Apache-2.0) | Clone and follow "Reproducing main results"; Colab demo in README |
| [lordx64/phantom-kv](https://github.com/lordx64/phantom-kv) (286 stars) | Refusal removal as a loadable KV-cache graft: no weight edits, fully reversible | Slow, last push 2026-09-21 | Reversible, no-weight-change experiments (MIT) | See README |
| [heterodoxin/AbliteratedOutTheBox](https://github.com/heterodoxin/AbliteratedOutTheBox) (245 stars) | llama.cpp fork that edits activations at inference time, weights unchanged | Active, last push 2026-11-22 | GGUF users who do not want to modify weights | CMake build, then `./build/bin/llama-abliterate -m model.gguf -p "..."` |
| [Extraltodeus/J-Wash](https://github.com/Extraltodeus/J-Wash) (248 stars) | Jacobian-Brainwash: local studio (FastAPI + React) to edit token directions in the J-space of an HF model and export a checkpoint | Slow, last push 2026-09-06 | Visual, interactive editing (Apache-2.0) | See README (clone, install, run studio) |

Research and eval repos:

- [AUGMXNT/deccp](https://github.com/AUGMXNT/deccp) (104 stars, Dormant, last push 2025-04-30): Dataset and eval for Chinese LLM censorship (and "unaligning" it)
- [idllresearch/Uncensored-LLM](https://github.com/idllresearch/Uncensored-LLM) (59 stars, Active, last push 2026-11-10): ACM IMC 2026 study of the open-source uncensored LLM ecosystem, with list and UncensoredBench QA benchmark

Also see: Eric Hartford's essay [Uncensored Models](https://erichartford.com/uncensored-models) (dataset-filtering approach behind Dolphin) and the [cognitivecomputations](https://huggingface.co/cognitivecomputations), [huihui-ai](https://huggingface.co/huihui-ai) and [mlabonne](https://huggingface.co/mlabonne) Hugging Face profiles. [Dolphin system messages](https://github.com/QuixiAI/dolphin-system-messages) is a prompt dataset, not an abliteration tool.

Notes: a Heretic fork that says it is "official" is a claim by its maintainers, not by the original author. Oathburn's maintainer also sells a hosted API for abliterated models, so read what its model cards credit. Always read code before running it on your machine, and check each repo's license (AGPL and GPL tools have copyleft terms).

## Offline inference and local stack
| Tool | Repo / site | What it is | Install / run |
|---|---|---|---|
| llama.cpp | [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) (138,768 stars) | C/C++ inference, GGUF, runs on almost anything | See README |
| Ollama | [ollama/ollama](https://github.com/ollama/ollama) (189,934 stars) | Easiest local runner. Site: https://ollama.com | `ollama run gemma4` (from README) |
| vLLM | [vllm-project/vllm](https://github.com/vllm-project/vllm) (98,658 stars) | High-throughput GPU serving. Docs: https://docs.vllm.ai | `uv pip install vllm` |
| SGLang | [sgl-project/sglang](https://github.com/sgl-project/sglang) (39,691 stars) | Fast serving framework. Docs: https://docs.sglang.io | `uv pip install --prerelease=allow sglang` |
| Unsloth | [unslothai/unsloth](https://github.com/unslothai/unsloth) (83,265 stars) | Run and train models locally, GGUF and MLX. Site: https://unsloth.ai, docs: https://docs.unsloth.ai | `curl -fsSL https://unsloth.ai/install.sh | sh` (read the script first) |
| LM Studio | n/a | Desktop app for local models: https://lmstudio.ai (closed source app) | Download from the site |
| mlx-lm | [ml-explore/mlx-lm](https://github.com/ml-explore/mlx-lm) (7,924 stars) | Apple Silicon inference and LoRA | `pip install mlx-lm` then `mlx_lm.chat` |
| huggingface_hub CLI | [huggingface/huggingface_hub](https://github.com/huggingface/huggingface_hub) (4,123 stars) | Official CLI and client. Docs: https://huggingface.co/docs/huggingface_hub/guides/cli | `pip install -U huggingface_hub` then `hf download <repo>` |

## Research papers and technical writeups
### arXiv papers
| arXiv | Authors | Year | Title | Takeaway |
|---|---|---|---|---|
| [2406.11717](https://arxiv.org/abs/2406.11717) | Arditi, Obeso, Syed, Paleka, Panickssery, Gurnee, Nanda | 2024 | Refusal in Language Models Is Mediated by a Single Direction | Refusal is one direction across 13 open chat models up to 72B. Erase it and the model stops refusing. The abliteration paper. |
| [2502.17420](https://arxiv.org/abs/2502.17420) | Wollschläger et al. | 2025 | The Geometry of Refusal in Large Language Models: Concept Cones and Representational Independence | Refusal is not one direction: multiple independent directions and multi-dimensional concept cones. |
| [2607.02396](https://arxiv.org/abs/2607.02396) | Winninger | 2026 | Fast Multi-dimensional Refusal Subspaces via RFM-AGOP | Finds the multi-dimensional refusal subspace in seconds on Qwen 3 and Qwen 2.5. ICML 2026 MI workshop. |
| [2512.18901](https://arxiv.org/abs/2512.18901) | Gülmez | 2025 | Gabliteration: Adaptive Multi-Directional Neural Weight Modification for Selective Behavioral Alteration in Large Language Models | Multi-directional weight modification, cited by OBLITERATUS. |
| [2505.17306](https://arxiv.org/abs/2505.17306) | Wang et al. | 2025 | Refusal Direction is Universal Across Safety-Aligned Languages | A refusal direction extracted in one language works across 14 languages. |
| [2612.02865](https://arxiv.org/abs/2612.02865) | Tonga, Koto, Belilovsky, Nanfack | 2026 | What Gets Lost in the Mix: Revisiting the Universal Refusal Direction under Multilingual Blending | Blended-language prompts keep refusal steering working but blur harmful vs harmless separation. |
| [2310.01405](https://arxiv.org/abs/2310.01405) | Zou et al. | 2023 | Representation Engineering: A Top-Down Approach to AI Transparency | Founding RepE paper: read and steer population-level representations. |
| [2308.10248](https://arxiv.org/abs/2308.10248) | Turner et al. | 2023 | Steering Language Models With Activation Engineering | ActAdd: add a steering vector from contrasting prompt pairs at inference time. |
| [2312.06681](https://arxiv.org/abs/2312.06681) | Panickssery et al. | 2023 | Steering Llama 2 via Contrastive Activation Addition | CAA: average activation differences of positive and negative examples into a steering vector. |
| [2406.05946](https://arxiv.org/abs/2406.05946) | Qi et al. | 2024 | Safety Alignment Should Be Made More Than Just a Few Tokens Deep | Alignment mostly shapes the first few output tokens, which explains many jailbreaks. |
| [2402.05162](https://arxiv.org/abs/2402.05162) | Wei et al. | 2024 | Assessing the Brittleness of Safety Alignment via Pruning and Low-Rank Modifications | Safety-critical regions are about 3% of parameters; removing them breaks safety, not utility. |
| [2310.02949](https://arxiv.org/abs/2310.02949) | Yang et al. | 2023 | Shadow Alignment: The Ease of Subverting Safely-Aligned Language Models | 100 malicious examples and 1 GPU hour subvert aligned models. |
| [2310.20624](https://arxiv.org/abs/2310.20624) | Lermen et al. | 2023 | LoRA Fine-tuning Efficiently Undoes Safety Training in Llama 2-Chat 70B | Under $200 and one GPU undoes Llama 2-Chat safety training via QLoRA. |
| [2611.17846](https://arxiv.org/abs/2611.17846) | Young | 2026 | Is Abliteration Getting Harder? Not Uniformly: Refusal Removal by Direction-Based Ablation and ARA in Heretic on the Qwen3.8, Gemma 4, Olmo 3.1 and Mistral Small 3.2 LLMs Versus Their Predecessors | Newer models are not uniformly harder to abliterate; depends on release pair, method, budget. |
| [2612.06691](https://arxiv.org/abs/2612.06691) | Young | 2026 | The Selection Rule Can Reverse LLM Abliteration Tool Comparisons: A Case Study of Heretic 1.x and 2.0 on Qwen2.5 | Tool comparisons flip depending on the selection rule; report it and the realized KL divergence. |
| [2505.19056](https://arxiv.org/abs/2505.19056) | Shairah et al. | 2025 | An Embarrassingly Simple Defense Against LLM Abliteration Attacks | Defense: extended-refusal fine-tuning spreads refusal across token positions. |
| [2611.28314](https://arxiv.org/abs/2611.28314) | Brugere, Jiang, Mishra, Ganesh | 2026 | INSEP: Refusal-Direction Inseparability as a Defense Against Abliteration | Defense: LoRA that reduces harmful/benign separability along the refusal direction. |
| [2509.15202](https://arxiv.org/abs/2509.15202) | Xie et al. | 2025 | Beyond Surface Alignment: Rebuilding LLMs Safety Mechanism via Probabilistically Ablating Refusal Direction | DeepRefusal defense (EMNLP 2025), as cited in the abliterix README. |
| [2406.04313](https://arxiv.org/abs/2406.04313) | Zou et al. | 2024 | Improving Alignment and Robustness with Circuit Breakers | Representation rerouting defense (NeurIPS 2024). |

Defense papers (the last four rows) are included on purpose: the field moves on both sides.

### Technical writeups and code
| Writeup | By | Link | Takeaway |
|---|---|---|---|
| Uncensor any LLM with abliteration | Maxime Labonne | https://huggingface.co/blog/mlabonne/abliteration | The guide that named and popularized "abliteration", with code. |
| Refusal in LLMs is mediated by a single direction | Arditi et al. (LessWrong / Alignment Forum) | https://www.lesswrong.com/posts/jGuXSZgv6qfdhMCuJ/refusal-in-llms-is-mediated-by-a-single-direction | The original post for the paper. |
| Projected abliteration | Jim Lai (grimjim) | https://huggingface.co/blog/grimjim/projected-abliteration | Project out only the refusal component orthogonal to harmless behavior. |
| Norm-preserving biprojected abliteration | Jim Lai (grimjim) | https://huggingface.co/blog/grimjim/norm-preserving-biprojected-abliteration | Keeps weight norms intact (MPOA); implemented in Heretic. |
| Exploring the multi-dimensional refusal subspace in reasoning models | Thomas Winninger | https://sckathach.github.io/blogs/exploring-the-multi-dimensional-refusal-subspace/ | Evidence for multi-dimensional refusal in reasoning models. |
| Arbitrary-Rank Ablation (ARA) pull request | Weidmann (Heretic PR #211) | https://github.com/p-e-w/heretic/pull/211 | Overview of ARA, Heretic's default method. The paper was still "coming soon" in the README. |

## Disclaimer
This list is for education, interpretability research, and preserving access to open-weight models. It links to public tools and papers and does not host model weights. The TRACE Act is a proposed bill, introduced 2026-12-09 and not enacted; nothing here is legal advice. You are responsible for following your local laws, model licenses, and platform terms. Removing refusals from a model can make it produce harmful content; use it only where you are allowed to, and do not use it to harm others.

Maintainer notes: pull requests with verified live links are welcome. Compiled as a draft by Avid's Virality Hook Lab; not affiliated with any project listed.
