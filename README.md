<h1 align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=28&duration=3000&pause=1000&center=true&vCenter=true&multiline=true&width=700&height=80&lines=%3E_+Aditya+Malkar;Software+Development+Engineer" alt="Typing SVG" />
</h1>

<p align="center">
  <em>Distributed backend services &amp; open-source AI tooling — FastAPI · PostgreSQL · Kafka · Redis · LLMs</em>
</p>

<p align="center">
  <a href="https://www.adityamalkar.com"><img src="https://img.shields.io/badge/Portfolio-1F6FEB?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"/></a>&nbsp;
  <a href="https://www.linkedin.com/in/aditya-malkar-694490253/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>&nbsp;
  <a href="mailto:amalkar@stevens.edu"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

<br>

## About Me

I'm Aditya — a **Software Development Engineer** building distributed services with **FastAPI, PostgreSQL, Apache Kafka, and Redis**. I hold an **M.S. in Data Science (ML & AI) from Stevens Institute of Technology** and I'm an **AWS Certified AI Practitioner and ML Engineer – Associate**.

I'm currently a **Software Developer Intern at KeelWorks Foundation (AI Labs)**, building a retrieval-grounded knowledge assistant. I like diagnosing failures in production and mature codebases through metrics, regression tests, and CI — which is how I've landed **40+ merged upstream PRs** in projects like SQLFluff, Arize Phoenix, Great Expectations, PyRIT, and kornia. On my own time I build open-source tools that make LLMs cheaper to run, agent actions verifiable, and RAG answers traceable.

Open to software engineering roles and relocation.

<br>

## Highlights

Three open-source projects I actively build and maintain. **If you like them or find them useful, please give them a ⭐** — it helps more people discover them.

### 💸 [QuantServe](https://github.com/adimalkar/quantserve) — cut your LLM bill 60–90% without breaking your app
<a href="https://github.com/adimalkar/quantserve"><img src="https://img.shields.io/github/stars/adimalkar/quantserve?style=social" alt="Star QuantServe"/></a> <a href="https://pypi.org/project/quantserve/"><img src="https://img.shields.io/pypi/v/quantserve?style=flat-square&color=3776AB&logo=pypi&logoColor=white" alt="PyPI"/></a> <img src="https://img.shields.io/badge/license-MIT-22C55E?style=flat-square" alt="MIT"/>

Drop-in shadow proxy for the OpenAI & Anthropic APIs. Point your base URL at it and it mirrors real traffic to cheaper or self-hosted models (DeepSeek, Groq, GPT-4o-mini, Ollama, vLLM) with **zero added latency**, then shows exactly where they would break your JSON schemas or tool calls — and how much you would save. Ships with a diff Studio UI, a one-line Python SDK, and an MCP server.

```bash
uvx quantserve --demo   # 30-second demo, no API keys needed
```

### 🔐 [ReproGate](https://github.com/adimalkar/mcp-repro-gate) — approvals for AI agent actions that can't be replayed
<a href="https://github.com/adimalkar/mcp-repro-gate"><img src="https://img.shields.io/github/stars/adimalkar/mcp-repro-gate?style=social" alt="Star ReproGate"/></a> <img src="https://img.shields.io/badge/TypeScript-MCP-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript MCP"/> <img src="https://img.shields.io/badge/license-Apache--2.0-blue?style=flat-square" alt="Apache-2.0"/>

An action-contract layer for MCP tool execution. Every approval is bound to the exact tool, schema, arguments, and workspace state with **one-use capability tokens** — change a single argument and the old approval is void. Each execution leaves a **signed, hash-chained receipt** you can audit later.

```bash
git clone https://github.com/adimalkar/mcp-repro-gate && cd mcp-repro-gate
npm install && npm run demo
```

### 📑 [Termnova](https://github.com/adimalkar/termnova) — contract Q&A where every answer cites its source clause
<a href="https://github.com/adimalkar/termnova"><img src="https://img.shields.io/github/stars/adimalkar/termnova?style=social" alt="Star Termnova"/></a> <a href="https://termnova.onrender.com"><img src="https://img.shields.io/badge/live%20demo-termnova.onrender.com-00C7B7?style=flat-square&logo=render&logoColor=white" alt="Live demo"/></a> <img src="https://img.shields.io/badge/license-MIT-22C55E?style=flat-square" alt="MIT"/>

AI contract-intelligence platform with **hybrid retrieval** (pgvector + PostgreSQL full-text fused with RRF, cross-encoder re-ranking), a **LangGraph** agent workflow with self-correcting query rewrites, Celery ingestion, and OpenTelemetry tracing. Answers link back to the document, page, and clause they came from.

<p align="center"><b>⭐ Like what you see? Please star <a href="https://github.com/adimalkar/quantserve">QuantServe</a>, <a href="https://github.com/adimalkar/mcp-repro-gate">ReproGate</a>, and <a href="https://github.com/adimalkar/termnova">Termnova</a> — and issues, ideas, and PRs are always welcome.</b></p>

<details>
<summary><b>More highlights</b> — Databricks hackathon win, real-time speech translation, distributed medical vision</summary>
<br>

**🏆 Multimodal Fraud Detector (FraudSight AI) — 1st place, Databricks Hackathon.** A Vision-Critic multi-model jury for insurance-claim fraud: OpenCV forensic analysis kept separate from LLM reasoning, with weighted risk scoring across video, images, and transaction metadata.

**⚡ Real-Time Speech-to-Speech Translation.** Producer-consumer pipeline across Whisper (ASR), MarianMT (translation), and Meta MMS (TTS); `<3ms` voice-activity detection with Silero VAD and sub-3s end-to-end latency.

**🔬 Distributed Medical Vision (Diabetic Retinopathy).** PySpark / Spark ML preprocessing of fundus images on GCP, with PyTorch models and CLAHE contrast enhancement to grade retinopathy severity.

</details>

<br>

## Currently Building

| Project | Description |
|:--------|:------------|
| **[QuantServe](https://github.com/adimalkar/quantserve)** | Shadow-test cheaper or self-hosted LLMs on your real traffic before you switch — drop-in OpenAI & Anthropic proxy, canary routing, diff Studio UI, SDK, and MCP server. |
| **[ReproGate](https://github.com/adimalkar/mcp-repro-gate)** | Action-contract layer for MCP tool execution — one-use approvals bound to the exact tool, schema, arguments, and workspace state, plus signed execution receipts. |
| **[Termnova](https://github.com/adimalkar/termnova)** · [*live demo*](https://termnova.onrender.com) | AI contract intelligence with hybrid RAG (pgvector + full-text via RRF, re-ranking), LangGraph agents, OpenTelemetry tracing, Celery queues, and source-linked answers. |
| **[Cadence](https://github.com/adimalkar/cadence-ci)** | Open-source CI intelligence for GitHub Actions — analyzes build history over the plain GitHub API, quantifies wasted runtime and dollar costs, and automatically opens the PR that fixes it with zero configuration. |
| **[Multimodal Fraud Detector](https://github.com/adimalkar/multimodal-fraud-detector)** · [*live demo*](https://frontend-adimalkars-projects.vercel.app) | Multi-agent AI pipeline detecting generative-AI fraud in insurance claims across images, PDFs, and video. Employs a "Jury System" of Qwen-VL forensic vision analysis paired with DeepSeek-R1 / Qwen / GLM critic agents with majority voting. |
| **[Supplier Intelligence Platform](https://github.com/adimalkar/supplier-intelligence-platform)** | Real-time supplier intelligence & quality monitoring engine — agentic AI root-cause analysis, edge computer vision defect detection (YOLOv8), and distributed Kafka/Airflow data streaming pipelines. |

<br>

## Open Source Contributions

<!-- START_SECTION:contributions -->
**50 merged** and **26 open** pull requests across 32 projects in 27 organizations — fixes and features in ML infrastructure, compilers, agent frameworks, and evaluation tooling.

<table>
<tr>
<td colspan="2" align="center"><a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+user%3Amicrosoft"><img src="orgs/microsoft.svg" height="32" alt="@microsoft"/></a> <a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+user%3Akornia"><img src="orgs/kornia.svg" height="32" alt="@kornia"/></a> <a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+user%3Aopenchamber"><img src="orgs/openchamber.svg" height="32" alt="@openchamber"/></a> <a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+user%3ANVIDIA"><img src="orgs/nvidia.svg" height="32" alt="@NVIDIA"/></a><br><a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+user%3Afivetran"><img src="orgs/fivetran.svg" height="32" alt="@fivetran"/></a> <a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+user%3Asqlfluff"><img src="orgs/sqlfluff.svg" height="32" alt="@sqlfluff"/></a> <a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+user%3Amlc-ai"><img src="orgs/mlc-ai.svg" height="32" alt="@mlc-ai"/></a> <a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+user%3Arohitg00"><img src="orgs/rohitg00.svg" height="32" alt="@rohitg00"/></a><br><a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+user%3Aml-explore"><img src="orgs/ml-explore.svg" height="32" alt="@ml-explore"/></a> <a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+user%3Ahuggingface"><img src="orgs/huggingface.svg" height="32" alt="@huggingface"/></a> <a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+user%3AArize-ai"><img src="orgs/arize-ai.svg" height="32" alt="@Arize-ai"/></a> <a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+user%3Acupy"><img src="orgs/cupy.svg" height="32" alt="@cupy"/></a><br><a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+user%3ATensorBlock"><img src="orgs/tensorblock.svg" height="32" alt="@TensorBlock"/></a> <a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+user%3ANousResearch"><img src="orgs/nousresearch.svg" height="32" alt="@NousResearch"/></a> <a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+user%3Avllm-project"><img src="orgs/vllm-project.svg" height="32" alt="@vllm-project"/></a> <a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+user%3Apunkpeye"><img src="orgs/punkpeye.svg" height="32" alt="@punkpeye"/></a><br><a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+user%3Adocling-project"><img src="orgs/docling-project.svg" height="32" alt="@docling-project"/></a> <a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+user%3Aray-project"><img src="orgs/ray-project.svg" height="32" alt="@ray-project"/></a> <a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+user%3Adatalab-to"><img src="orgs/datalab-to.svg" height="32" alt="@datalab-to"/></a> <a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+user%3Astanfordnlp"><img src="orgs/stanfordnlp.svg" height="32" alt="@stanfordnlp"/></a><br><a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+user%3Agoogle"><img src="orgs/google.svg" height="32" alt="@google"/></a> <a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+user%3Acockpit-project"><img src="orgs/cockpit-project.svg" height="32" alt="@cockpit-project"/></a> <a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+user%3Aapache"><img src="orgs/apache.svg" height="32" alt="@apache"/></a> <a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+user%3AJguer"><img src="orgs/jguer.svg" height="32" alt="@Jguer"/></a><br><a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+user%3Aogx-ai"><img src="orgs/ogx-ai.svg" height="32" alt="@ogx-ai"/></a> <a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+user%3Atensorchord"><img src="orgs/tensorchord.svg" height="32" alt="@tensorchord"/></a> <a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+user%3Autil-linux"><img src="orgs/util-linux.svg" height="32" alt="@util-linux"/></a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/microsoft/PyRIT/pull/5566"><img align="right" src="https://img.shields.io/badge/%235566-open-238636?style=flat-square" alt="#5566 open"/></a><a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+is%3Amerged+repo%3Amicrosoft%2FPyRIT"><img align="right" src="https://img.shields.io/badge/15%20PRs-merged-8957e5?style=flat-square" alt="15 PRs merged"/></a><b><a href="https://github.com/microsoft/PyRIT">microsoft/PyRIT</a></b><br>★ 5.5k · Let the PUZZLED keyword masker select words with non-ASCII letters</td>
<td width="50%" valign="top"><a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+is%3Amerged+repo%3Akornia%2Fkornia"><img align="right" src="https://img.shields.io/badge/12%20PRs-merged-8957e5?style=flat-square" alt="12 PRs merged"/></a><b><a href="https://github.com/kornia/kornia">kornia/kornia</a></b><br>★ 12.6k · Fixed PatchMix, RandomResizedCrop and rank errors; revived LoFTR CPU tests</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+is%3Amerged+repo%3Aopenchamber%2Fopenchamber"><img align="right" src="https://img.shields.io/badge/4%20PRs-merged-8957e5?style=flat-square" alt="4 PRs merged"/></a><b><a href="https://github.com/openchamber/openchamber">openchamber/openchamber</a></b><br>★ 14.1k · Let an approved extension open links in declared app URL schemes</td>
<td width="50%" valign="top"><a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+is%3Aopen+repo%3ANVIDIA%2Fnumba-cuda-mlir"><img align="right" src="https://img.shields.io/badge/3%20PRs-open-238636?style=flat-square" alt="3 PRs open"/></a><a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+is%3Amerged+repo%3ANVIDIA%2Fnumba-cuda-mlir"><img align="right" src="https://img.shields.io/badge/4%20PRs-merged-8957e5?style=flat-square" alt="4 PRs merged"/></a><b><a href="https://github.com/NVIDIA/numba-cuda-mlir">NVIDIA/numba-cuda-mlir</a></b><br>★ 82 · Float-to-bool conversion compares against zero instead of truncating</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+is%3Amerged+repo%3Afivetran%2Fgreat_expectations"><img align="right" src="https://img.shields.io/badge/3%20PRs-merged-8957e5?style=flat-square" alt="3 PRs merged"/></a><b><a href="https://github.com/fivetran/great_expectations">fivetran/great_expectations</a></b><br>★ 12k · Serialized infinite Decimals instead of raising; type-checked 8 excluded test modules</td>
<td width="50%" valign="top"><a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+is%3Amerged+repo%3Asqlfluff%2Fsqlfluff"><img align="right" src="https://img.shields.io/badge/2%20PRs-merged-8957e5?style=flat-square" alt="2 PRs merged"/></a><b><a href="https://github.com/sqlfluff/sqlfluff">sqlfluff/sqlfluff</a></b><br>★ 10.1k · Snowflake ALERT DDL grammar; reflow alignment for leading-comma T-SQL</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/mlc-ai/xgrammar/pull/1008"><img align="right" src="https://img.shields.io/badge/%231008-open-238636?style=flat-square" alt="#1008 open"/></a><a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+is%3Amerged+repo%3Amlc-ai%2Fxgrammar"><img align="right" src="https://img.shields.io/badge/2%20PRs-merged-8957e5?style=flat-square" alt="2 PRs merged"/></a><b><a href="https://github.com/mlc-ai/xgrammar">mlc-ai/xgrammar</a></b><br>★ 2.1k · Resolved JSON Schema references through array indices for structured generation</td>
<td width="50%" valign="top"><a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+is%3Amerged+repo%3Akornia%2Fkornia-rs"><img align="right" src="https://img.shields.io/badge/2%20PRs-merged-8957e5?style=flat-square" alt="2 PRs merged"/></a><b><a href="https://github.com/kornia/kornia-rs">kornia/kornia-rs</a></b><br>★ 786 · Lay VideoWriter frames out at GStreamer&#x27;s row stride</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/rohitg00/agentmemory/pull/1987"><img align="right" src="https://img.shields.io/badge/%231987-merged-8957e5?style=flat-square" alt="#1987 merged"/></a><b><a href="https://github.com/rohitg00/agentmemory">rohitg00/agentmemory</a></b><br>★ 31.2k · Reject identifier and control-token entity names</td>
<td width="50%" valign="top"><a href="https://github.com/ml-explore/mlx/pull/4907"><img align="right" src="https://img.shields.io/badge/%234907-merged-8957e5?style=flat-square" alt="#4907 merged"/></a><b><a href="https://github.com/ml-explore/mlx">ml-explore/mlx</a></b><br>★ 29.7k · Fix checkpoint backward scheduling for chunked recurrences</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/huggingface/sentence-transformers/pull/4519"><img align="right" src="https://img.shields.io/badge/%234519-merged-8957e5?style=flat-square" alt="#4519 merged"/></a><b><a href="https://github.com/huggingface/sentence-transformers">huggingface/sentence-transformers</a></b><br>★ 19.4k · Keep every token when token embeddings come without an attention mask</td>
<td width="50%" valign="top"><a href="https://github.com/Arize-ai/phoenix/pull/15683"><img align="right" src="https://img.shields.io/badge/%2315683-merged-8957e5?style=flat-square" alt="#15683 merged"/></a><b><a href="https://github.com/Arize-ai/phoenix">Arize-ai/phoenix</a></b><br>★ 12.9k · Kept Anthropic and Bedrock tool choice and strict settings in the playground and evals</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+is%3Aopen+repo%3Acupy%2Fcupy"><img align="right" src="https://img.shields.io/badge/2%20PRs-open-238636?style=flat-square" alt="2 PRs open"/></a><a href="https://github.com/cupy/cupy/pull/10469"><img align="right" src="https://img.shields.io/badge/%2310469-merged-8957e5?style=flat-square" alt="#10469 merged"/></a><b><a href="https://github.com/cupy/cupy">cupy/cupy</a></b><br>★ 12.5k · Add choice, shuffle and permutation to Generator</td>
<td width="50%" valign="top"><a href="https://github.com/TensorBlock/awesome-mcp-servers/pull/8843"><img align="right" src="https://img.shields.io/badge/%238843-merged-8957e5?style=flat-square" alt="#8843 merged"/></a><b><a href="https://github.com/TensorBlock/awesome-mcp-servers">TensorBlock/awesome-mcp-servers</a></b><br>★ 1.6k · Add QuantServe MCP server (LLM shadow testing &amp; diff parity)</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/NousResearch/hermes-agent/pull/132669"><img align="right" src="https://img.shields.io/badge/%23132669-open-238636?style=flat-square" alt="#132669 open"/></a><b><a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></b><br>★ 277k · Show saved working directories in CLI session lists</td>
<td width="50%" valign="top"><a href="https://github.com/vllm-project/vllm/pull/58879"><img align="right" src="https://img.shields.io/badge/%2358879-open-238636?style=flat-square" alt="#58879 open"/></a><b><a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></b><br>★ 99.8k · Use the original context length for the mRoPE YaRN correction range</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/punkpeye/awesome-mcp-servers/pull/22436"><img align="right" src="https://img.shields.io/badge/%2322436-open-238636?style=flat-square" alt="#22436 open"/></a><b><a href="https://github.com/punkpeye/awesome-mcp-servers">punkpeye/awesome-mcp-servers</a></b><br>★ 99.7k · Add adimalkar/quantserve MCP server under Monitoring</td>
<td width="50%" valign="top"><a href="https://github.com/docling-project/docling/pull/5465"><img align="right" src="https://img.shields.io/badge/%235465-open-238636?style=flat-square" alt="#5465 open"/></a><b><a href="https://github.com/docling-project/docling">docling-project/docling</a></b><br>★ 72.6k · Read the HTML body of .msg files from the RTF body and add prefer_html</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/ray-project/ray/pull/69098"><img align="right" src="https://img.shields.io/badge/%2369098-open-238636?style=flat-square" alt="#69098 open"/></a><b><a href="https://github.com/ray-project/ray">ray-project/ray</a></b><br>★ 44.7k · Add runtime context ID queries to the C++ API</td>
<td width="50%" valign="top"><a href="https://github.com/datalab-to/marker/pull/1192"><img align="right" src="https://img.shields.io/badge/%231192-open-238636?style=flat-square" alt="#1192 open"/></a><b><a href="https://github.com/datalab-to/marker">datalab-to/marker</a></b><br>★ 41.4k · Keep figures on text-layer pages in fast and balanced modes</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/stanfordnlp/dspy/pull/10275"><img align="right" src="https://img.shields.io/badge/%2310275-open-238636?style=flat-square" alt="#10275 open"/></a><b><a href="https://github.com/stanfordnlp/dspy">stanfordnlp/dspy</a></b><br>★ 39.7k · Reject the reserved trajectory output name in ReAct at construction time</td>
<td width="50%" valign="top"><a href="https://github.com/google/adk-python/pull/8119"><img align="right" src="https://img.shields.io/badge/%238119-open-238636?style=flat-square" alt="#8119 open"/></a><b><a href="https://github.com/google/adk-python">google/adk-python</a></b><br>★ 22.9k · Do not re-persist fast-forwarded outputs on resume</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/cockpit-project/cockpit/pull/23917"><img align="right" src="https://img.shields.io/badge/%2323917-open-238636?style=flat-square" alt="#23917 open"/></a><b><a href="https://github.com/cockpit-project/cockpit">cockpit-project/cockpit</a></b><br>★ 15.6k · Bridge: Close all subprocess pipes when closing the transport</td>
<td width="50%" valign="top"><a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+is%3Aopen+repo%3Aapache%2Ftvm"><img align="right" src="https://img.shields.io/badge/2%20PRs-open-238636?style=flat-square" alt="2 PRs open"/></a><b><a href="https://github.com/apache/tvm">apache/tvm</a></b><br>★ 14k · Test bfloat16 Clip with NaN bounds</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/Jguer/yay/pull/3020"><img align="right" src="https://img.shields.io/badge/%233020-open-238636?style=flat-square" alt="#3020 open"/></a><b><a href="https://github.com/Jguer/yay">Jguer/yay</a></b><br>★ 13.9k · Pass --ignorearch only for bases the user accepted</td>
<td width="50%" valign="top"><a href="https://github.com/ogx-ai/ogx/pull/7174"><img align="right" src="https://img.shields.io/badge/%237174-open-238636?style=flat-square" alt="#7174 open"/></a><b><a href="https://github.com/ogx-ai/ogx">ogx-ai/ogx</a></b><br>★ 8.5k · Open each MCP session in a task that owns its cancel scopes</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/tensorchord/Awesome-LLMOps/pull/1409"><img align="right" src="https://img.shields.io/badge/%231409-open-238636?style=flat-square" alt="#1409 open"/></a><b><a href="https://github.com/tensorchord/Awesome-LLMOps">tensorchord/Awesome-LLMOps</a></b><br>★ 6k · Add QuantServe to Observability</td>
<td width="50%" valign="top"><a href="https://github.com/NVIDIA/Model-Optimizer/pull/3557"><img align="right" src="https://img.shields.io/badge/%233557-open-238636?style=flat-square" alt="#3557 open"/></a><b><a href="https://github.com/NVIDIA/Model-Optimizer">NVIDIA/Model-Optimizer</a></b><br>★ 5.9k · Reject tvd_ce weights that zero or blow up the loss</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/NVIDIA/cuml/pull/9022"><img align="right" src="https://img.shields.io/badge/%239022-open-238636?style=flat-square" alt="#9022 open"/></a><b><a href="https://github.com/NVIDIA/cuml">NVIDIA/cuml</a></b><br>★ 5.3k · Keep HDBSCAN nn_descent data on device when knn_n_clusters is 1</td>
<td width="50%" valign="top"><a href="https://github.com/util-linux/util-linux/pull/4866"><img align="right" src="https://img.shields.io/badge/%234866-open-238636?style=flat-square" alt="#4866 open"/></a><b><a href="https://github.com/util-linux/util-linux">util-linux/util-linux</a></b><br>★ 3.3k · Lib/logindefs: read login.defs from /run and /usr/lib without libeconf</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/microsoft/onnxruntime/pull/32703"><img align="right" src="https://img.shields.io/badge/%2332703-open-238636?style=flat-square" alt="#32703 open"/></a><b><a href="https://github.com/microsoft/onnxruntime">microsoft/onnxruntime</a></b><br>★ 355 · Reconnect the producer edge when DivMulFusion substitutes the Mul&#x27;s input</td>
<td width="50%" valign="top"><a href="https://github.com/apache/tvm-tirx/pull/293"><img align="right" src="https://img.shields.io/badge/%23293-open-238636?style=flat-square" alt="#293 open"/></a><b><a href="https://github.com/apache/tvm-tirx">apache/tvm-tirx</a></b><br>★ 138 · Support bfloat16 in isinf and isfinite</td>
</tr>
<tr>
<td colspan="2" align="center"><a href="https://github.com/pulls?q=is%3Apr+author%3Aadimalkar+-user%3Aadimalkar+-user%3Ahiringfleet+is%3Amerged"><img src="https://img.shields.io/badge/GitHub-All_50_merged_open_source_PRs-238636?style=for-the-badge&logo=github&logoColor=white" alt="All merged open source PRs" /></a></td>
</tr>
</table>
<!-- END_SECTION:contributions -->

<br>

## Tech Stack

<table>
  <tr>
    <td><b>Languages</b></td>
    <td>
      <img src="https://img.shields.io/badge/Python-3670A0?style=flat-square&logo=python&logoColor=ffdd54" alt="Python"/>
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"/>
      <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++"/>
      <img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" alt="Bash"/>
      <img src="https://img.shields.io/badge/JavaScript-323330?style=flat-square&logo=javascript&logoColor=F7DF1E" alt="JavaScript"/>
      <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white" alt="SQL"/>
      <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5"/>
      <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3"/>
      <img src="https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white" alt="R"/>
    </td>
  </tr>
  <tr>
    <td><b>ML & AI</b></td>
    <td>
      <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch"/>
      <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow"/>
      <img src="https://img.shields.io/badge/LangChain-121212?style=flat-square&logo=chainlink&logoColor=white" alt="LangChain"/>
      <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white" alt="LangGraph"/>
      <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face"/>
      <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white" alt="Scikit-Learn"/>
      <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV"/>
      <img src="https://img.shields.io/badge/Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white" alt="Spark"/>
    </td>
  </tr>
  <tr>
    <td><b>Frameworks</b></td>
    <td>
      <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React"/>
      <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js"/>
      <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js"/>
      <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"/>
      <img src="https://img.shields.io/badge/gRPC-244C5A?style=flat-square&logo=grpc&logoColor=white" alt="gRPC"/>
    </td>
  </tr>
  <tr>
    <td><b>Data</b></td>
    <td>
      <img src="https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
      <img src="https://img.shields.io/badge/TimescaleDB-FDB515?style=flat-square&logo=timescale&logoColor=black" alt="TimescaleDB"/>
      <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL"/>
      <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis"/>
      <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB"/>
      <img src="https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white" alt="Celery"/>
      <img src="https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" alt="Apache Kafka"/>
      <img src="https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white" alt="Airflow"/>
    </td>
  </tr>
  <tr>
    <td><b>Infrastructure</b></td>
    <td>
      <img src="https://img.shields.io/badge/AWS-FF9900?style=flat-square&logo=amazon-aws&logoColor=white" alt="AWS"/>
      <img src="https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="GCP"/>
      <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"/>
      <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes"/>
      <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions"/>
      <img src="https://img.shields.io/badge/OpenTelemetry-F54C00?style=flat-square&logo=opentelemetry&logoColor=white" alt="OpenTelemetry"/>
      <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white" alt="Prometheus"/>
      <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest"/>
      <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux"/>
    </td>
  </tr>
</table>

<br>

## Certifications

<p align="center">
  <a href="https://www.credly.com/badges/4918c215-64ad-4064-9876-4b8a22908df0/public_url"><img src="https://images.credly.com/size/340x340/images/4d4693bb-530e-4bca-9327-de07f3aa2348/image.png" alt="AWS Certified AI Practitioner" width="150"/></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://www.credly.com/badges/2fa341b2-fd74-44e7-a3e6-779b30db9992/public_url"><img src="https://images.credly.com/size/340x340/images/1a634b4e-3d6b-4a74-b118-c0dcb429e8d2/image.png" alt="AWS Certified ML Engineer – Associate" width="150"/></a>
</p>

<br>

## GitHub Analytics

<p align="center">
  <a href="https://github.com/ryo-ma/github-profile-trophy">
    <img src="https://github-trophies.devomb.com/?username=adimalkar&theme=darkhub&no-frame=true&no-bg=true&column=-1&margin-w=15&margin-h=15&rank=-?" alt="trophy" />
  </a>
</p>

<p align="center">
  <img src="top-langs.svg" height="195" alt="Most Used Languages" />&nbsp;&nbsp;
  <img src="https://github-readme-streak-stats-eight.vercel.app/?user=adimalkar&theme=tokyonight&hide_border=true" height="195" alt="Contribution Streak" />
</p>

<p align="center">
  <img src="https://gh-readme-activity-graph.vercel.app/graph?username=adimalkar&theme=react-dark&hide_border=true&area=true&days=60&custom_title=Contributions%20in%20the%20Last%2060%20Days" width="100%" alt="Aditya's GitHub Activity Graph" />
</p>

<br>

<div align="center">
  <i>"In God we trust, all others must bring data." — W. Edwards Deming</i>
  <br><br>
  <a href="https://www.adityamalkar.com"><b>adityamalkar.com</b></a>
  <!-- Profile view counter, hidden for now. To show it: change style=pixel to style=flat-square and add <br><br> before it. -->
  <img src="https://komarev.com/ghpvc/?username=adimalkar&label=Profile+views&color=1F6FEB&style=pixel" alt=""/>
</div>