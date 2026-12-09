<h1 align="center">Nishchay Mahor</h1>
<p align="center">
  MS in Data Science at UC San Diego · graduating December 2026<br/>
  Previously Machine Learning Engineering Intern at <a href="https://www.infoblox.com/">Infoblox</a> (Summer 2026)
</p>
<p align="center">
  <a href="https://linkedin.com/in/nishchaymahor">LinkedIn</a> ·
  <a href="https://medium.com/@emailfornishchay">Medium</a> ·
  <a href="https://contextjetai.com/nishchay">contextjetai.com/nishchay</a> ·
  <a href="mailto:emailfornishchay@gmail.com">emailfornishchay@gmail.com</a>
</p>

<p align="center"><b>ML engineer who finds and fixes the quiet failures in AI tooling.</b><br/>Fixes merged into Apple MLX, Meta Prophet, NVIDIA garak and Comet Opik. Open to ML / AI engineering roles from January 2027.</p>

---

### Open source

I read the source of the AI tools I depend on. When one quietly does the wrong thing, I trace it, write a failing test, and send a fix scoped to that one problem. I pick what to fix by who it hurts and whether they would ever notice on their own.

- <img src="https://github.com/comet-ml.png?size=40" width="18" height="18" align="top" alt="" /> **[Comet Opik](https://github.com/comet-ml/opik)** <img src="https://img.shields.io/github/stars/comet-ml/opik?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" align="top" alt="stars" />: my longest-running project. Teams building on [Groq](https://github.com/comet-ml/opik/pull/7341), [Cerebras](https://github.com/comet-ml/opik/pull/7342), [Ollama](https://github.com/comet-ml/opik/pull/8368), [Together AI](https://github.com/comet-ml/opik/pull/8428) or [Cohere](https://github.com/comet-ml/opik/pull/8429) now get traces with no glue code. Along the way I fixed a [logging bug](https://github.com/comet-ml/opik/pull/8238) that hid every streaming diagnostic and a [CI gap](https://github.com/comet-ml/opik/pull/8990) that kept a failing suite out of the nightly report.

- <img src="https://github.com/facebook.png?size=40" width="18" height="18" align="top" alt="" /> **[Meta Prophet](https://github.com/meta/prophet)** <img src="https://img.shields.io/github/stars/meta/prophet?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" align="top" alt="stars" />: forecasters were getting wrong results with no warning. A `NaN` holiday window quietly erased that holiday ([#2761](https://github.com/meta/prophet/pull/2761)), a zero `cross_validation` period hung forever ([#2770](https://github.com/meta/prophet/pull/2770)), and auto yearly seasonality fit more terms than the data could support ([#2774](https://github.com/meta/prophet/pull/2774)). All three now fail loudly or pick a safe default.

- <img src="https://github.com/ml-explore.png?size=40" width="18" height="18" align="top" alt="" /> **[Apple MLX](https://github.com/ml-explore/mlx-lm/pull/1912)** <img src="https://img.shields.io/github/stars/ml-explore/mlx-lm?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" align="top" alt="stars" />: on-device inference with a very small `top_p` sampled noise instead of the most likely token, worst at bfloat16, the precision Macs actually run. It now returns the right token. [Write-up](https://medium.com/@emailfornishchay/mlx-top-p-bfloat16-noise-bug-f7c8c60ee743).

- <img src="https://github.com/dottxt-ai.png?size=40" width="18" height="18" align="top" alt="" /> **[dottxt outlines](https://github.com/dottxt-ai/outlines)** <img src="https://img.shields.io/github/stars/dottxt-ai/outlines?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" align="top" alt="stars" />: structured output for IP addresses accepted strings Python itself rejects ([#1904](https://github.com/dottxt-ai/outlines/pull/1904), [#1936](https://github.com/dottxt-ai/outlines/pull/1936)). I found both by fuzzing the hand-written regexes against the standard library.

- <img src="https://github.com/NVIDIA.png?size=40" width="18" height="18" align="top" alt="" /> **[NVIDIA garak](https://github.com/NVIDIA/garak/pull/1809)** <img src="https://img.shields.io/github/stars/NVIDIA/garak?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" align="top" alt="stars" />: security teams can now point the LLM vulnerability scanner straight at Claude models.

Also merged into <img src="https://github.com/stanfordnlp.png?size=40" width="16" height="16" align="top" alt="" /> [DSPy](https://github.com/stanfordnlp/dspy/pull/9977) ([write-up](https://medium.com/@emailfornishchay/dspy-pdf-document-source-type-bug-18233856cd1f)), <img src="https://github.com/a2aproject.png?size=40" width="16" height="16" align="top" alt="" /> [Google A2A](https://github.com/a2aproject/a2a-python/pull/1153), <img src="https://github.com/promptfoo.png?size=40" width="16" height="16" align="top" alt="" /> [promptfoo](https://github.com/promptfoo/promptfoo), <img src="https://github.com/Arize-ai.png?size=40" width="16" height="16" align="top" alt="" /> [openinference](https://github.com/Arize-ai/openinference), <img src="https://github.com/SQLMesh.png?size=40" width="16" height="16" align="top" alt="" /> [SQLMesh](https://github.com/SQLMesh/sqlmesh/pull/5878), <img src="https://github.com/langgenius.png?size=40" width="16" height="16" align="top" alt="" /> [dify](https://github.com/langgenius/dify/pull/36755), <img src="https://github.com/mistralai.png?size=40" width="16" height="16" align="top" alt="" /> [Mistral](https://github.com/mistralai/mistral-common/pull/231), <img src="https://github.com/aws.png?size=40" width="16" height="16" align="top" alt="" /> [AWS](https://github.com/aws/agentcore-cli/pull/1424), <img src="https://github.com/weaviate.png?size=40" width="16" height="16" align="top" alt="" /> [Weaviate](https://github.com/weaviate/weaviate-python-client), <img src="https://github.com/deepgram.png?size=40" width="16" height="16" align="top" alt="" /> [Deepgram](https://github.com/deepgram/deepgram-python-sdk), <img src="https://github.com/voyage-ai.png?size=40" width="16" height="16" align="top" alt="" /> [Voyage AI](https://github.com/voyage-ai/voyageai-python), <img src="https://github.com/cartesia-ai.png?size=40" width="16" height="16" align="top" alt="" /> [Cartesia](https://github.com/cartesia-ai/cartesia-python), <img src="https://github.com/braintrustdata.png?size=40" width="16" height="16" align="top" alt="" /> [Braintrust](https://github.com/braintrustdata/braintrust-sdk-python), <img src="https://github.com/basetenlabs.png?size=40" width="16" height="16" align="top" alt="" /> [Baseten Truss](https://github.com/basetenlabs/truss), <img src="https://github.com/Mirascope.png?size=40" width="16" height="16" align="top" alt="" /> [Mirascope](https://github.com/Mirascope/mirascope) and ogx. ([full list](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3ANishchayMahor+-user%3ANishchayMahor+-org%3AContextJet-ai+-user%3Akmutzet))

### Try one of my tools in 30 seconds

| Tool | What you get | Run it | Live |
|---|---|---|---|
| **[mcpvitals](https://github.com/ContextJet-ai/mcpvitals)** | Health score, token cost and tool-confusion check for any MCP server | `uvx mcpvitals check <server>` | <img src="https://img.shields.io/pypi/dw/mcpvitals?style=flat-square&label=downloads&labelColor=161b22&color=1f6feb" alt="downloads" /> <img src="https://img.shields.io/pepy/dt/mcpvitals?style=flat-square&label=total&labelColor=161b22&color=1f6feb" alt="total downloads" /> |
| **[skillvitals](https://github.com/ContextJet-ai/skillvitals)** | Does your agent skill trigger when it should, and does it actually help? Works offline or on a cheap model | `uv tool install git+https://github.com/ContextJet-ai/skillvitals` | <img src="https://img.shields.io/github/stars/ContextJet-ai/skillvitals?style=flat-square&label=stars&labelColor=161b22&color=1f6feb" alt="stars" /> |
| **[awesome-llm-observability](https://github.com/ContextJet-ai/awesome-llm-observability)** | 100+ curated tracing/eval tools with an OTel-native comparison table, plus 26 installable agent skills | star it, then browse | <img src="https://img.shields.io/github/stars/ContextJet-ai/awesome-llm-observability?style=flat-square&label=stars&labelColor=161b22&color=1f6feb" alt="stars" /> |

If one of these saved you time, a ⭐ on the repo or a follow here is how I know to keep building them.

I build production AI systems and the unglamorous infra that keeps them upright. I get nerd-sniped by anything at the intersection of evals, agent orchestration, and inference cost.

### Stack I reach for

**Languages** Python, SQL, TypeScript, C++, Bash
**ML & modeling** PyTorch, TensorFlow, scikit-learn, XGBoost, CatBoost, Prophet, MLflow
**LLM tooling** LangChain, LangGraph, LlamaIndex, DSPy, MCP, Hugging Face, OpenAI, Anthropic
**Vector & graph** Pinecone, Milvus, Weaviate, FAISS, Neo4j
**Infra & delivery** Docker, Kubernetes, FastAPI, GitHub Actions, Azure, AWS, GCP, Databricks, Supabase
**Frontend & data viz** React, Next.js, Streamlit, Plotly, D3.js, Dash

### Now

- Fixing the AI tools I use every day when they get something wrong, mostly bugs that hand back a bad answer without raising an error. Highlights are at the top of this page.
- Building and maintaining my own tools under **[ContextJet-ai](https://github.com/ContextJet-ai)**: <img src="https://github.com/ContextJet-ai.png?size=40" width="16" height="16" align="top" alt="" /> **[awesome-llm-observability](https://github.com/ContextJet-ai/awesome-llm-observability)** <img src="https://img.shields.io/github/stars/ContextJet-ai/awesome-llm-observability?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" align="top" alt="stars" /> — 100+ curated observability tools plus 26 installable agent skills — **[mcpvitals](https://github.com/ContextJet-ai/mcpvitals)**, a one-command health check for MCP servers ([on PyPI](https://pypi.org/project/mcpvitals/)): health score, token cost, tool-confusion and migration readiness, and **[skillvitals](https://github.com/ContextJet-ai/skillvitals)**, which measures whether an agent skill triggers when it should and actually helps.
- Building something new, quietly: for people who run open-weight models on their own hardware. Small, verifiable changes, with the receipts to show what moved and what didn't. Work underway, going public soon.
- Back at **UC San Diego** for the last stretch of the MS in Data Science, graduating December 2026 and looking for ML / AI engineering roles.
- Just wrapped a summer at **[Infoblox](https://www.infoblox.com/)** as an ML engineering intern — a probability-to-renew model for a flagship product line (0.89 AUC) feeding renewal-risk prioritisation for sales, customer health scoring across every active account, and research into the agentic AI roadmap for their DNS security product.
- Reading the LangGraph internals, whatever new agent paper is going viral that week, mostly if i am not getting lazy.

### Selected work

| Project | What it does | Impact |
|---|---|---|
| **Knowledge GraphRAG Platform** | Entity-linked graph over docs for import/export compliance. LangGraph, vector DB, Salesforce. | +87% answer precision, −45% research time. Auditable citations. |
| **Multimodal Synthetic Market Surveys** (C5i.ai) | Real-time respondent synthesis for CPG and marketing studies. LangChain, Azure OpenAI, multi-agent, Apify. | ~90% accuracy vs live benchmarks. $300K+ in attributable revenue. |
| **AI Sales Development Representative** (Wall Street client) | Prospecting, enrichment, personalization, outreach, reply handling for a PE / hedge-fund / family-office target list. LangChain agents, Pydantic workflows, React. | +35% qualified meetings, −60% manual prospecting, 200–300 leads/week. |
| **LLM Virtual Try-On Assistant** (apparel client) | Diffusion-based try-on (StableVITON) + OpenAI image + LangGraph + MediaPipe + Pinecone RAG over catalog. | Time-on-page +25%, CTR +18%. |
| **Predictive Maintenance + RAG** (Industry 4.0) | Vibration/temperature anomaly detection + RAG + forecasting for conveyor planners. scikit-learn, Prophet, LangGraph, Databricks. | Unplanned maintenance −15%, planning cycle −30%. |

### Things I have opinions about

- Evals are the only thing that scales engineering judgment. Most teams write the eval *after* deciding the model is good, which is backwards.
- Agent frameworks are mostly thin glue. Read the source before you adopt one.
- The best LangChain users I know also use less of LangChain over time.
- The cheapest performance win is almost always a smaller, better prompt. The second cheapest is caching. Quantization is rarely the answer people think it is.
- REAL MADRID and CR7. 

### Hackathon builds

When I get a weekend and a problem statement, I build things like **StepWise** (AWS Breaking Barriers 2024, digital inclusion copilot), **DocuGuard AI** (HackAI Dell/NVIDIA 2024, enterprise document risk), and **NeuroForecast AI** (UCSD SMASH NSF HDR 2026, OOD-robust neural forecasting). Constraints make for sharper systems.

### Writing & talks

- *Revolutionizing Market Surveys through Generative AI for Efficient Data Synthesis*, keynote at the [Machine Learning Developers Summit 2024](https://mlds.analyticsindiamag.com/), published in Lattice Journal (AoDS), Vol. 5 Issue 1.
- Occasional notes on [Medium](https://medium.com/@emailfornishchay).
