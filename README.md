<div align="center">

<a href="https://reevanzaa.github.io">
  <img src="./assets/hero.svg" width="100%" alt="Reevanza Abel Desta Arifin — AI Engineer" />
</a>

<br>

**[Interactive Portfolio ↗](https://reevanzaa.github.io)** &nbsp;·&nbsp; **[Email](mailto:reevanzaa@gmail.com?subject=Hi%20Reevanza%20—%20AI%20Engineering%20Inquiry)** &nbsp;·&nbsp; **[LinkedIn](https://www.linkedin.com/in/reevanzaa)** &nbsp;·&nbsp; **[Repositories](https://github.com/reevanzaa?tab=repositories)**

<br>

<img src="./assets/metrics.svg" width="100%" alt="Verified Research & Model Benchmarks" />

</div>

---

### About

Final-year Informatics student at **Telkom University, Bandung** (`GPA 3.74 / 4.00`, expected 2027), seeking **AI Engineer &amp; AI Trainer** roles — building grounded LLM workflows, Indonesian NLP models, medical computer vision pipelines, and deployable applications from dataset curation to tested APIs. **1st-author ICoAILO 2026 manuscript** (completed, pending upload).

<details>
<summary><b>▸ Experience &amp; Leadership Timeline</b> <sub>(click to expand)</sub></summary>

<br>

| Period | Role | Organization | Highlights |
| :--- | :--- | :--- | :--- |
| **Oct 2026 – Dec 2026** | **Data Scientist Leader (Intern)** | HUMIC, Telkom University | Leading a 5-person team on mental-health speech data (41+ counseling recordings); building voice-to-amplitude & transcription preprocessing. |
| **Jul 2026 – Aug 2026** | **Optimization Intern (SPKLU)** | Telkom University | Evaluated 1,550 P-Median MILP configs (PuLP + HiGHS/CBC) on Bandung OSMnx road graph; recommended 21 sites (1.708 km avg., &lt;5% &gt;3 km). |
| **Feb 2026 – Jun 2026** | **Teaching Assistant — OOP** | Telkom University | Led 3 Java OOP lab classes, mentored students on architecture & assignments, managed schedules & semester reports. |
| **Dec 2025 – Feb 2026** | **Research Intern — LLMs** | Telkom University | Built a vLLM problem generator producing 1,000+ questions/month at ~90% accuracy with iterative prompt & parameter tuning. |
| **Jun 2025 – Jan 2026** | **Vice Head, Data Science & IS** | HIMA Informatika | Coordinated 9 members in planning, task assignment, and evaluation of division programs. |

</details>

---

### Selected Work & Research

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/reevanzaa/UMKM-AI">UMKM AI — Database-Grounded RAG &amp; MCP Assistant ↗</a></h4>
      <p>Natural-language bookkeeping &amp; financial Q&amp;A assistant extracting transactions into validated <b>Pydantic</b> schemas + <b>SQLite</b>, combining knowledge-base RAG with exact SQL summaries via <b>FastAPI</b> &amp; <b>4 MCP</b> tools, verified with <b>Pytest</b>.</p>
      <p><code>Python</code> · <code>FastAPI</code> · <code>Pydantic</code> · <code>RAG</code> · <code>MCP</code> · <code>SQLite</code> · <code>Pytest</code></p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Mental-Health-Classifier/Frontend-Mobile">MindCare — Explainable Mental Health App ↗</a></h4>
      <p>Android app classifying Indonesian text &amp; voice (<b>Whisper Small</b>) with <b>IndoBERT</b> (<b>0.788 macro F1</b>, <b>86.95% acc.</b>, best of 3 families / 45+ configs) + word-level <b>LIME</b> XAI &amp; <b>19/19 UAT</b>. Registered <b>HKI No. 001392775</b>.</p>
      <p><code>Kotlin</code> · <code>Jetpack Compose</code> · <code>FastAPI</code> · <code>PyTorch</code> · <code>IndoBERT</code> · <code>LIME</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://colab.research.google.com/drive/159MpuW_jYrbfWefuY0QPIm-BUrVQBkAH?usp=sharing">Indonesian POS Tagger (LFF-POS) ↗</a></h4>
      <p>From-scratch PyTorch reimplementation of Linguistic Feature Fusion (<b>BiLSTM + Self-Attention</b>) on <b>10,030 sentences / 24 tags</b>: <b>94.92% weighted F1</b> &amp; <b>81.80% OOV F1</b>, with an 8-feature ablation study &amp; interactive <b>Gradio</b> demo.</p>
      <p><code>PyTorch</code> · <code>BiLSTM</code> · <code>Self-Attention</code> · <code>Gradio</code></p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://drive.google.com/file/d/1Nn2h_FtOVUqtWSm1mZdljaG0ChvGj7Ok/view?usp=drive_link">Lung Cytology Pix2Pix cGAN (ICoAILO 2026) ↗</a></h4>
      <p>1st-author manuscript (completed, pending upload): synthesized lung adenocarcinoma cytology from masks using <b>leakage-free patient-grouped splits</b> (<b>3,808</b> paired 512×512 H&amp;E/PAP crops across <b>87 patients</b>; 3-seed H&amp;E 0.4491 / PAP 0.5484 SSIM).</p>
      <p><code>Python</code> · <code>Pix2Pix</code> · <code>U-Net</code> · <code>PatchGAN</code> · <code>torch-fidelity</code> · <code>LPIPS</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/reevanzaa/Magang-SPKLU">SPKLU EV Station Siting (Bandung) ↗</a></h4>
      <p>Evaluated <b>1,550</b> configs (31 combos × p=1..50) with a <b>P-Median MILP</b> model (<b>PuLP + HiGHS/CBC</b>) on the Bandung <b>OSMnx</b> road graph. Recommended <b>p = 21</b> sites (<b>1.708 km</b> weighted avg., <b>&lt;5% EV &gt;3 km</b>) mapped in <b>Folium</b>.</p>
      <p><code>Python</code> · <code>PuLP</code> · <code>HiGHS</code> · <code>CBC</code> · <code>OSMnx</code> · <code>Folium</code></p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/reevanzaa/bigdata-ecommerce-demand-forecasting">E-Commerce Demand Forecasting ↗</a></h4>
      <p>Forecasted product-level daily demand over <b>109.95M events</b> (~13.67 GiB CSV) via <b>PySpark + Snappy Parquet</b> ETL and <b>LightGBM v2</b> (log1p + momentum): <b>1.5568 MAE</b> &amp; <b>8.4334 RMSE</b> on normal days across 7,552 active products.</p>
      <p><code>Python</code> · <code>PySpark</code> · <code>Parquet</code> · <code>Pandas</code> · <code>PyArrow</code> · <code>LightGBM</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/kanzennn/GajadiCair-Face-Recognition">GajadiCair — Face &amp; Gesture Attendance ↗</a></h4>
      <p>Dockerized <b>FastAPI</b> AI microservice combining <b>Haar Cascade + KNN (k=5)</b> face recognition with <b>9 MediaPipe hand gestures</b> &amp; 3-tier anti-spoofing (Basic/Pro/Ultra) across 8 endpoints synced to HRIS attendance &amp; payroll.</p>
      <p><code>Python</code> · <code>OpenCV</code> · <code>MediaPipe</code> · <code>FastAPI</code> · <code>Docker</code> · <code>Pytest</code></p>
    </td>
    <td width="50%" valign="top">
      <h4>vLLM Automated Question Generator <sub>(Internal Lab)</sub></h4>
      <p>Telkom University research internship pipeline built on <b>vLLM</b> generating <b>1,000+ practice questions in one month</b> at <b>~90% accuracy</b>, refined iteratively with a faculty supervisor for output consistency.</p>
      <p><code>vLLM</code> · <code>LLMs</code> · <code>Python</code> · <code>Prompt Engineering</code></p>
    </td>
  </tr>
</table>

<details>
<summary><b>▸ Interactive Architecture — UMKM AI (RAG + MCP + SQLite)</b> <sub>(click to view &amp; zoom diagram)</sub></summary>

```mermaid
flowchart LR
    U["Natural Language Input\n(Chat / API / Claude MCP)"] --> E["LLM Extractor\nNormalization + Date Resolver"]
    E --> P["Pydantic Schema\nValidation & Completeness"]
    P --> DB[("SQLite Ledger\nTransactions + KB Chunks")]
    U --> Q["Financial Q&A Query"]
    DB --> SQL["Exact SQL Aggregation\n(Zero Hallucination)"]
    DB --> KB["Knowledge-Base Retrieval\n(RAG Context)"]
    SQL --> G["Grounded Financial Answer"]
    KB --> G
    G --> API["FastAPI Endpoints &\nMCP Tools · Pytest Verified"]
```

</details>

<details>
<summary><b>▸ Interactive Architecture — Lung Cytology Pix2Pix cGAN (ICoAILO 2026)</b> <sub>(click to view &amp; zoom diagram)</sub></summary>

```mermaid
flowchart LR
    R["87 Patient Groups\n(H&E & PAP Cytology)"] --> S["Patient-Grouped Split\n(Zero Leakage)"]
    S --> M["3,808 Paired 512×512\nNucleus Masks + Targets"]
    M --> G["U-Net Generator\n(Pix2Pix cGAN)"]
    G --> D["PatchGAN Discriminator\n(3 Random Seeds)"]
    D --> EV["Quantitative Eval\nFID · SSIM · PSNR · LPIPS"]
```

</details>

---

### Stack

<div align="center">
  <img src="https://skillicons.dev/icons?i=python,pytorch,tensorflow,fastapi,sqlite,kotlin,java,cpp,go,opencv,sklearn,git,github,vscode&theme=dark&perline=14" alt="Tech Stack" />
</div>

<br>

<details>
<summary><b>▸ Full Technical Stack Matrix</b> <sub>(click to expand)</sub></summary>

<br>

| Domain | Technologies |
| :--- | :--- |
| **LLM & Backend** | `RAG` · `LLM APIs` · `vLLM` · `MCP` · `FastAPI` · `Pydantic` · `SQLite` · `Pytest` |
| **ML & Data** | `PyTorch` · `TensorFlow` · `Hugging Face Transformers` · `scikit-learn` · `LightGBM` · `PySpark` · `pandas` · `NumPy` · `OpenCV` · `SHAP` · `LIME` |
| **Languages** | `Python` · `SQL` · `Kotlin` · `Java` · `C++` · `Go` |
| **Tools & Optimization** | `Git` · `Jupyter` · `Gradio` · `PuLP` · `SciPy` · `NetworkX` · `Folium` · `Matplotlib` · `Seaborn` · `Ktor Client` · `Docker` |

</details>

---

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/reevanzaa/reevanzaa/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/reevanzaa/reevanzaa/output/github-contribution-grid-snake.svg" />
  <img alt="Contribution Snake" src="https://raw.githubusercontent.com/reevanzaa/reevanzaa/output/github-contribution-grid-snake-dark.svg" />
</picture>

<br>

<sub>AI Engineer · Bandung, Indonesia</sub>

</div>
