<p align="center">
  <a href="https://vaishak96.github.io"><img src="banner.svg" alt="Vaishak D A. Data engineer at USC Viterbi. Pipelines by day, open source by night." width="100%"></a>
</p>

<p align="center">
  <a href="https://vaishak96.github.io"><img src="https://img.shields.io/badge/Website-vaishak96.github.io-111?style=flat-square&logo=githubpages&logoColor=white" alt="Website"></a>
  <a href="https://www.linkedin.com/in/vaishak-d-av/"><img src="https://img.shields.io/badge/LinkedIn-vaishak--d--av-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://medium.com/@vaishakda9000"><img src="https://img.shields.io/badge/Medium-7_articles-000?style=flat-square&logo=medium&logoColor=white" alt="Medium"></a>
</p>

I build the data pipelines that feed AI systems: agentic and cache-augmented RAG on Kafka, Flink, Spark and Airflow. After hours I build small, well-tested open-source tools for **documents** and **personal agents**.

### Publications

- **Same Weights, Different Answers: Two-Objective Evaluation of Accuracy and Format Constraints in a Deployed Document Reader.** Accepted at [MultiRobust](https://robust-ai-2027.github.io/aaai27_workshop/), the AAAI-27 Workshop on Multi-Objective and Multi-Task Optimization for Robust AI (W38), Montréal, 23 February 2027.

### Projects

<table>
  <tr>
    <td colspan="2" valign="top">
      <h4><a href="https://vaishak96.github.io/barnraise/">barnraise</a></h4>
      Pools the computers on your network into <b>one OpenAI-compatible endpoint</b> for local models. The owner decides who uses it and how much; each machine chooses what it shares, and the pool suggests where to load a model that keeps people waiting.
      <br><br>
      <a href="https://vaishak96.github.io/barnraise/">Landing page</a> · <a href="https://github.com/vaishak96/barnraise">Code</a>
      <br><sub>Rust · axum · rustls · SQLite · Ollama</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://vaishak96.github.io/trine/">trine</a></h4>
      A local-first personal agent for <b>health, wealth and skills</b>. Chat on any local or hosted model; it logs, remembers, sets reminders, drafts email and calls <b>MCP</b> tools, asking before every write. Data stays in one SQLite file on your device.
      <br><br>
      <a href="https://vaishak96.github.io/trine/">Landing page</a> · <a href="https://github.com/vaishak96/trine">Code</a>
      <br><sub>Python · Ollama · MCP · local web app</sub>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://vaishak96.github.io/pagetriage/">pagetriage</a></h4>
      <b>Per-page PDF triage.</b> Says whether each page is real text, a scan, a mix or a junk text layer, and which extractor to use, before you pay for OCR.
      <br><br>
      <a href="https://vaishak96.github.io/pagetriage/">Landing page</a> · <a href="https://github.com/vaishak96/pagetriage">Code</a>
      <br><sub>Python · PDFium · no ML, CPU only</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://vaishak96.github.io/unglyph/">unglyph</a></h4>
      Turns garbage text from <b>legacy-font Indian PDFs</b> back into real Unicode: Kannada (Nudi, Baraha), Hindi (Kruti Dev 010), Tamil (Bamini).
      <br><br>
      <a href="https://vaishak96.github.io/unglyph/">Landing page</a> · <a href="https://github.com/vaishak96/unglyph">Code</a>
      <br><sub>Python · Indic scripts · Unicode</sub>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/vaishak96/nodpost">nodpost</a></h4>
      <b>You nod, it posts.</b> Drafts X and LinkedIn posts in your voice, runs guardrail checks (private names, unsupported claims, duplicates), and waits for your approval. You press Post; no growth hacks.
      <br><br>
      <a href="https://github.com/vaishak96/nodpost">Code</a>
      <br><sub>Python · human-in-the-loop · local LLM</sub>
    </td>
  </tr>
</table>

### Open-source contributions

| Project | Pull request | What it does | Status |
| --- | --- | --- | --- |
| [RapidFuzz](https://github.com/rapidfuzz/RapidFuzz) | [#533](https://github.com/rapidfuzz/RapidFuzz/pull/533) | Rejects a negative `limit` in `process.extract` | ![](https://img.shields.io/github/pulls/detail/state/rapidfuzz/RapidFuzz/533?style=flat-square&label=) |
| [sanscript.js](https://github.com/indic-transliteration/sanscript.js) | [#89](https://github.com/indic-transliteration/sanscript.js/pull/89) | Tamil: shared letters read as the first sound (க = ka, not gha) | ![](https://img.shields.io/github/pulls/detail/state/indic-transliteration/sanscript.js/89?style=flat-square&label=) |
| [sanscript.js](https://github.com/indic-transliteration/sanscript.js) | [#90](https://github.com/indic-transliteration/sanscript.js/pull/90) | Tamil superscripted: keeps the voiced or aspirate digit before the ṛ mark | ![](https://img.shields.io/github/pulls/detail/state/indic-transliteration/sanscript.js/90?style=flat-square&label=) |
| [sanscript.js](https://github.com/indic-transliteration/sanscript.js) | [#91](https://github.com/indic-transliteration/sanscript.js/pull/91) | Runs the shared test cases and fixes Gurmukhi addak | ![](https://img.shields.io/github/pulls/detail/state/indic-transliteration/sanscript.js/91?style=flat-square&label=) |
| [indic_transliteration_py](https://github.com/indic-transliteration/indic_transliteration_py) | [#95](https://github.com/indic-transliteration/indic_transliteration_py/pull/95) | Tamil source: shared letters resolve to the first sound | ![](https://img.shields.io/github/pulls/detail/state/indic-transliteration/indic_transliteration_py/95?style=flat-square&label=) |
| [Faker](https://github.com/joke2k/faker) | [#2605](https://github.com/joke2k/faker/pull/2605) | `pl_PL` VAT IDs get a valid NIP check digit | ![](https://img.shields.io/github/pulls/detail/state/joke2k/faker/2605?style=flat-square&label=) |
| [unstructured](https://github.com/Unstructured-IO/unstructured) | [#4941](https://github.com/Unstructured-IO/unstructured/pull/4941) | File-type detection falls through on a truncated or corrupt CFB file | ![](https://img.shields.io/github/pulls/detail/state/Unstructured-IO/unstructured/4941?style=flat-square&label=) |
| [pipecat](https://github.com/pipecat-ai/pipecat) | [#7375](https://github.com/pipecat-ai/pipecat/pull/7375) | Empty tool-call arguments are treated as no arguments | ![](https://img.shields.io/github/pulls/detail/state/pipecat-ai/pipecat/7375?style=flat-square&label=) |

### Daily tools

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Rust-000?style=flat-square&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/C-555?style=flat-square&logo=c&logoColor=white" alt="C">
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" alt="Kafka">
  <img src="https://img.shields.io/badge/Apache_Flink-E6526F?style=flat-square&logo=apacheflink&logoColor=white" alt="Flink">
  <img src="https://img.shields.io/badge/Apache_Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white" alt="Spark">
  <img src="https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white" alt="Airflow">
  <img src="https://img.shields.io/badge/Ollama-000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama">
</p>

### Writing

Notes on data engineering and AI on [Medium](https://medium.com/@vaishakda9000).

<sub>MS Computer Science, USC · BE, UVCE Bengaluru · Off the keyboard: cricket and a good movie 🏏🎬</sub>
