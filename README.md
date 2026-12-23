<div align="center">

<img src="assets/hero.gif" width="180" alt="rotating icosahedron" />

# phenomenon
### Open-source investigations · Source checking · LLM evaluation

[![Data](https://img.shields.io/badge/Zenodo-10.5281%2Fzenodo.23365351-334155?style=flat-square)](https://doi.org/10.5281/zenodo.23365351)

</div>

---

I am a journalist by training and an independent researcher. I check whether the evidence really supports the claim, whether the claim comes from a news report, a crypto wallet or a language model.

In my reports I separate what is established, what is probable and what the evidence does not support. When I get something wrong, I publish the correction.

---

## 🔎 Investigations

| Case | What it shows |
|---|---|
| **[Laundering network on TRON](https://github.com/Kristina89-oss/tron-laundering-investigation)** | A $120M USDT transfer, the freeze that followed and a link to a separate network. 647 addresses assessed with FATF-based red flags. [How I worked, step by step](https://github.com/Kristina89-oss/tron-investigation-writeup) |
| **[Phishing kit and USDT resale](https://github.com/Kristina89-oss/TRON-Phishing-Kit-and-USDT-Laundering-Network-)** | From a fake refund site to a Telegram shop selling stolen USDT. Includes the evidence files and a list of my corrections |
| **["TGR Exchange" cash-out scam](https://github.com/Kristina89-oss/TGR-scam-exchange-case)** | One victim report traced through wallets, ads and hosting records. Every claim has a confidence level |

## 🌍 Country and network research

| Database | What it covers |
|---|---|
| **[China in the DRC](https://github.com/Kristina89-oss/China-DRC-Database)** | Mining, cobalt refining, corruption, energy and security, with charts and a source status for every section |
| **[Arms trafficking: Türkiye to Europe](https://github.com/Kristina89-oss/Arms-trafficking-Turkiye-Europe)** | Turkish blank-firing pistols that are smuggled into Europe and converted into live weapons |
| **[Crime networks](https://github.com/Kristina89-oss/Crime-networks-Database)** | Scandinavian and Turkish-origin groups: leadership, sanctions, incidents and sources |

## 🧪 Language model evaluation

**[Can a language model report on its own internal states?](https://github.com/Kristina89-oss/llm-introspection-experiments)** Nine controlled studies on Claude and Qwen models, 785 isolated runs.

- Written coding rules and two blind LLM judges per answer (Cohen's kappa 0.71–1.0)
- A replication series that was pre-registered before the first run
- One of my early results turned out to be an effect of answer order, and I published it as a failed replication
- Data, prompts and code are open. I set the hypotheses, conditions and coding rules; the runs were orchestrated with Claude Code

**[Question answering over FDA drug labels](https://github.com/Kristina89-oss/oncology-drug-label-rag)** answers with citations and refuses when the labels do not contain the answer. It is tested on 28 hand-written questions.

## 🛠️ Tools and automation

- **[Wallet check](https://github.com/Kristina89-oss/tracing-dashboard)**: risk scoring, sanctions and freeze lists, mixers and bridges for one crypto address on one page
- **[Bridge tracer](https://github.com/Kristina89-oss/bridgetrail)** and **[mixer heuristics](https://github.com/Kristina89-oss/mixer-tracing-tools)**: the parts behind it
- **[Finance document intake on n8n](https://github.com/Kristina89-oss/n8n-finance-intake)**: sorts e-mail attachments, removes duplicates and asks a person when it is not sure. 18 test scenarios

I build these tools with AI coding assistants. My part is the task, the rules and the testing.
