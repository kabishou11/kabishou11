<!--
Widgets (OSS, MIT where noted):
- anuraghazra/github-readme-stats — MIT
- stats-organization/github-stats-extended — MIT; live stats host
- denvercoder1/github-readme-streak-stats — MIT
- komarev/ghpvc — MIT
Snorlax mark: sticker artwork in this repo (snorlax.png).
Place snorlax.png in the profile repo root next to this README.
-->

<div align="center">

<img src="./snorlax.png" alt="Snorlax" width="160" />

# Peter Zhu

**朱磊 · kabishou11**

Engineer in Suzhou · ECARX (Geely Holding)

Open-source contributions · inference &amp; retrieval systems

<br/>

[GitHub](https://github.com/kabishou11)
·
[www.kabishou.com](https://www.kabishou.com)
·
[Vamo](https://app.vamotalent.ai/u/kabishou11)
·
[X @Zlxhappy0_0](https://x.com/Zlxhappy0_0)
·
[Xiaohongshu / 小红书](https://xhslink.cn/o/1bGkastHIJd)
·
[woicyou@gmail.com](mailto:woicyou@gmail.com)

![Profile views](https://komarev.com/ghpvc/?username=kabishou11&style=flat-square&color=3d4f63&label=views)

</div>

---

### About

I work on systems that have to hold up in production — efficient inference on modern GPUs, and hybrid retrieval when lexical and vector scores need a careful fusion. I contribute upstream and keep a few focused repos of my own.

Based in Suzhou. Day job at ECARX.

---

### Selected projects

| Repo | What it is |
|------|------------|
| [guildhouse](https://github.com/kabishou11/guildhouse) | Governed, self-hosted runtime for long-lived AI agent teams — bounded delegation in fresh contexts, hard budgets, human approvals, hash-chained receipts |
| [xhsctl](https://github.com/kabishou11/xhsctl) | AI-native control plane for Xiaohongshu operations — one Rust binary that is both a CLI and an MCP server (stdio / HTTP) with 45 read-only tools |
| [deepinfer-hopper](https://github.com/kabishou11/deepinfer-hopper) | Inference adapted for NVIDIA H200 / Hopper (SM90) — real throughput, not a generic CUDA port |
| [os-hybrid-kit](https://github.com/kabishou11/os-hybrid-kit) | Portable OpenSearch hybrid search (BM25 + kNN, RRF / weighted fusion) |
| [zvec-grep](https://github.com/kabishou11/zvec-grep) | Local-first workspace search — text, BM25, and vectors in one CLI (fork of zvec-ai/zvec-grep) |

---

### Selected upstream PRs

68 merged upstream PRs (as of 2026-12-29). A sample:

| Project | PR | What |
|---------|-----|------|
| [vLLM](https://github.com/vllm-project/vllm) | [#77459](https://github.com/vllm-project/vllm/pull/77459) | Validate prompt token IDs in BaseRenderer._process_tokens |
| [Haystack](https://github.com/deepset-ai/haystack) | [#14013](https://github.com/deepset-ai/haystack/pull/14013) | Count mixed-type metadata values as distinct |
| [Pillow](https://github.com/python-pillow/Pillow) | [#10676](https://github.com/python-pillow/Pillow/pull/10676) | Preserve canvas transparency when decoding WebP |
| [dify](https://github.com/langgenius/dify) | [#41871](https://github.com/langgenius/dify/pull/41871) | Persist Chatflow Agent V2 memory by conversation_id |
| [ag2](https://github.com/ag2ai/ag2) | [#3441](https://github.com/ag2ai/ag2/pull/3441) | Reject cross-provider files in Chat Completions messages |
| [FlashRAG](https://github.com/RUC-NLPIR/FlashRAG) | [#254](https://github.com/RUC-NLPIR/FlashRAG/pull/254) | Resolve BART and T5 refiner models in get_refiner |
| [FlashRAG](https://github.com/RUC-NLPIR/FlashRAG) | [#285](https://github.com/RUC-NLPIR/FlashRAG/pull/285) | Preserve completion prompts that already fit the token limit |
| [LightRAG](https://github.com/HKUDS/LightRAG) | [#4643](https://github.com/HKUDS/LightRAG/pull/4643) | Isolate default hosts for cross-provider LLM roles |
| [ragflow](https://github.com/infiniflow/ragflow) | [#19698](https://github.com/infiniflow/ragflow/pull/19698) | Require explicit edges for DataOperations query refs |
| [qwen-code](https://github.com/QwenLM/qwen-code) | [#11925](https://github.com/QwenLM/qwen-code/pull/11925) | Drop oversized ACP notifications instead of tearing down the channel |
| [qwen-code](https://github.com/QwenLM/qwen-code) | [#14383](https://github.com/QwenLM/qwen-code/pull/14383) | Treat grep -n as a flag so its file reads are still checked |
| [SAG](https://github.com/Zleap-AI/SAG) | [#209](https://github.com/Zleap-AI/SAG/pull/209) | Support self-hosted MinerU 4.x via the V1 API |
| [agentscope](https://github.com/agentscope-ai/agentscope) | [#3345](https://github.com/agentscope-ai/agentscope/pull/3345) | Keep frontmatter when the closing fence ends the text |
| [promptfoo](https://github.com/promptfoo/promptfoo) | [#11366](https://github.com/promptfoo/promptfoo/pull/11366) | Insert nested var values literally when they contain $ patterns |
| [promptfoo](https://github.com/promptfoo/promptfoo) | [#11812](https://github.com/promptfoo/promptfoo/pull/11812) | Return no output instead of throwing when a Nova message has no content |
| [MNN](https://github.com/alibaba/MNN) | [#4834](https://github.com/alibaba/MNN/pull/4834) | Fail fast on out-of-range TFLite tensor/buffer indices |
| [qdrant-client](https://github.com/qdrant/qdrant-client) | [#1599](https://github.com/qdrant/qdrant-client/pull/1599) | Ignore extra fields on formula geo points in local mode |
| [ms-swift](https://github.com/modelscope/ms-swift) | [#10048](https://github.com/modelscope/ms-swift/pull/10048) | Preserve 2D predictions in predict_with_generate DDP eval |
| [qingjian](https://github.com/qingjian-team/qingjian) | [#348](https://github.com/qingjian-team/qingjian/pull/348) | Skip unreadable swash fonts; fix blank CJK candidates on macOS 27 |
| [1CatRT](https://github.com/1CatAI/1CatRT) | [#1874](https://github.com/1CatAI/1CatRT/pull/1874) | Return 400 JSON when an API request body fails to parse |
| [1CatRT](https://github.com/1CatAI/1CatRT) | [#1892](https://github.com/1CatAI/1CatRT/pull/1892) | Reject or report --kv-codec and --hicache-gb that a model family ignores |
| [1CatRT](https://github.com/1CatAI/1CatRT) | [#1901](https://github.com/1CatAI/1CatRT/pull/1901) | Expose speculative decode counters for external monitors |
| [INFTY](https://github.com/THUDM/INFTY) | [#16](https://github.com/THUDM/INFTY/pull/16) | Fix ZeroFlow sparse RNG to follow parameter device |
| [INFTY](https://github.com/THUDM/INFTY) | [#17](https://github.com/THUDM/INFTY/pull/17) | Relax Hessian dataloader batch unpacking for common formats |
| [INFTY](https://github.com/THUDM/INFTY) | [#19](https://github.com/THUDM/INFTY/pull/19) | Fix LookSAM gv state key mismatch and float alpha handling |

[All merged upstream PRs](https://github.com/search?q=author%3Akabishou11+is%3Apr+is%3Amerged+-user%3Akabishou11+-org%3Asuperaidc&type=issues)

---

<div align="center">

### GitHub

<img src="https://github-stats-extended.vercel.app/api?username=kabishou11&show_icons=true&theme=graywhite&hide_border=true&count_private=true" height="155" alt="GitHub stats" />
<img src="https://github-stats-extended.vercel.app/api/top-langs/?username=kabishou11&layout=compact&theme=graywhite&hide_border=true" height="155" alt="Top languages" />

<br/>

[![GitHub Streak](https://streak-stats.demolab.com?user=kabishou11&theme=graywhite&hide_border=true)](https://git.io/streak-stats)

</div>

---

<div align="center">

**Peter Zhu / 朱磊** · kabishou11 · ECARX · Suzhou

[GitHub](https://github.com/kabishou11) · [Site](https://www.kabishou.com) · [X](https://x.com/Zlxhappy0_0) · [Xiaohongshu / 小红书](https://xhslink.cn/o/1bGkastHIJd) · [Email](mailto:woicyou@gmail.com)

</div>
