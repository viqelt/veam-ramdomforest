<div align="center">

<img src="logo-veam.png" alt="VEAM logo" width="110" />

# VEAM · Random Forest vs LLM

**Appliance recognition from electrical signatures: a supervised model against a zero-shot language model.**

[![Live demo](https://img.shields.io/badge/Live%20demo-Vercel-000000?logo=vercel&logoColor=white)](https://veam-rf.vercel.app/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Academic%20research-7c3aed)](#-academic-context)
[![Model](https://img.shields.io/badge/ML-Random%20Forest-22c55e)](#-method)
[![LLM](https://img.shields.io/badge/LLM-gpt--oss--120b%20via%20Groq-f59e0b)](#-method)
[![Stack](https://img.shields.io/badge/Stack-Vanilla%20JS%20%2B%20Vercel%20Edge-0ea5e9)](#-architecture)

[**Open the demo**](https://veam-rf.vercel.app/) · [Method](#-method) · [Results](#-results) · [Limitations](#-limitations) · [Run locally](#-run-locally)

</div>

---

## ✨ Overview

This repository is the **evaluation companion of VEAM** (*Voltage Energy Analysis & Monitoring*), a smart energy-monitoring platform for Algerian households.

It answers one research question:

> *Can a general-purpose LLM recognize household appliances from raw electrical readings as well as a classical machine-learning model trained for the task?*

The page runs both approaches **on the same test readings** and compares them side by side:

| | 🌲 Random Forest | 🤖 Groq LLM |
|---|---|---|
| **Paradigm** | Supervised learning | Zero-shot prompting |
| **Training data** | 19,084 labelled readings | None |
| **Where it runs** | In the browser (offline) | Remote API |
| **Reproducibility** | Deterministic (fixed seeds) | Stochastic (temperature 0.7) |
| **Explainability** | Trees, feature importance | Free-text reasoning |

> This project is **academic first**. Its goal is a transparent, reproducible comparison, not a production appliance detector.

---

## 🧪 Dataset

**DSUAL**, University of Almería (Spain). Individually metered appliances, 5 classes, 23,855 readings in total.

| Class | Train | Test |
|---|---:|---:|
| Fryer | 4,791 | 1,245 |
| Laptop | 4,836 | 1,196 |
| LED Lamp | 4,312 | 1,051 |
| Fan | 2,604 | 671 |
| Incandescent Lamp | 2,541 | 608 |
| **Total** | **19,084 (80 %)** | **4,771 (20 %)** |

Each reading has five input features: `voltage`, `current`, `power`, `frequency`, `pf` (power factor). The stratified 80/20 split (seed 42) is pre-exported to `data.js`, and the raw CSV files are in `Data-csv/`.

---

## 🔬 Method

### 1. Random Forest (in the browser)

A from-scratch JavaScript implementation, so the whole pipeline works offline:

- 100 trees, bootstrap sampling, per-tree seeds
- Maximum depth 8, minimum 5 samples per node
- √(number of features) candidate features at each split
- Majority vote across trees
- The trained model is cached in `localStorage`, so it is not retrained on every visit

### 2. Groq LLM (zero-shot)

- Model: `openai/gpt-oss-120b`, called through a Vercel Edge Function (`api/gemini.ts`) so the API key never reaches the browser
- **Stratified sample of 120 readings** (24 per appliance, fixed seed `20260711`), sent in a **single request**. This is the size that fits Groq's on-demand token-per-minute limit.
- The prompt asks the model to classify each reading individually, which is the same per-instance task the Random Forest performs, and to answer in strict JSON.
- The prompt includes nominal power and power-factor values per appliance (domain hints). It is therefore *zero-shot with prior knowledge*, not zero-shot in the strictest sense.
- **Confidence calibration:** the LLM's self-reported confidence is not trusted blindly. A deterministic, distance-based check against reference appliance profiles can downgrade or confirm it (`High` / `Medium` / `Low`).

### 3. Fair comparison

Both methods are scored against the same ground truth. The Random Forest is evaluated on the full test set (4,771) **and** on the exact 120-reading sample given to the LLM, so the two numbers are directly comparable.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    A[DSUAL CSV files] --> B[data.js<br/>train / test split]
    B --> C[Random Forest<br/>in-browser, 100 trees]
    B --> D[Stratified sample<br/>120 readings]
    D -->|POST /api/gemini| E[Vercel Edge Function]
    E -->|GROQ_API_KEY| F[Groq · gpt-oss-120b]
    C --> G[Side-by-side comparison]
    F --> H[Confidence calibration] --> G
```

---

## 📊 Results

Headline numbers (the Groq run is a single run on 2026-12-19, see the note below the tables):

| Metric | Random Forest | Groq LLM |
|---|---:|---:|
| Accuracy, full test set (n = 4,771) | **88.51 %** | not run (cost / rate limit) |
| Macro-F1, full test set | **90.73 %** | not run |
| Accuracy, shared 120-reading sample | **89.17 %** | **63.33 %** |
| Macro-F1, shared 120-reading sample | **89.03 %** | **60.65 %** |
| Agreement between the two methods (shared sample) | 78 / 120 readings (**65 %**) | |

### Random Forest, full test set (n = 4,771)

Confusion matrix (rows = true class, columns = predicted class):

| True \ Predicted | Incandescent | LED | Fan | Laptop | Fryer |
|---|---:|---:|---:|---:|---:|
| **Incandescent** | **605** | 0 | 2 | 1 | 0 |
| **LED** | 0 | **979** | 0 | 59 | 13 |
| **Fan** | 0 | 1 | **665** | 5 | 0 |
| **Laptop** | 0 | 0 | 0 | **1190** | 6 |
| **Fryer** | 0 | 11 | 0 | 450 | **784** |

| Class | Precision | Recall | F1 | Support |
|---|---:|---:|---:|---:|
| Incandescent | 100.0 % | 99.5 % | 99.8 % | 608 |
| LED | 98.8 % | 93.1 % | 95.9 % | 1,051 |
| Fan | 99.7 % | 99.1 % | 99.4 % | 671 |
| Laptop | 69.8 % | 99.5 % | 82.0 % | 1,196 |
| Fryer | 97.6 % | 63.0 % | 76.6 % | 1,245 |
| **Macro avg** | 93.2 % | 90.8 % | **90.7 %** | 4,771 |
| **Weighted avg** | 91.5 % | 88.5 % | 88.4 % | 4,771 |

### Shared 120-reading sample (24 per appliance, seed `20260711`)

**Random Forest** on the sample: accuracy 89.17 %, macro-F1 89.03 %.

| True \ Predicted | Incandescent | LED | Fan | Laptop | Fryer |
|---|---:|---:|---:|---:|---:|
| **Incandescent** | **24** | 0 | 0 | 0 | 0 |
| **LED** | 0 | **22** | 0 | 2 | 0 |
| **Fan** | 0 | 0 | **23** | 1 | 0 |
| **Laptop** | 0 | 0 | 0 | **24** | 0 |
| **Fryer** | 0 | 1 | 0 | 9 | **14** |

**Groq LLM** on the same sample: accuracy 63.33 %, macro-F1 60.65 %.

| True \ Predicted | Incandescent | LED | Fan | Laptop | Fryer |
|---|---:|---:|---:|---:|---:|
| **Incandescent** | **24** | 0 | 0 | 0 | 0 |
| **LED** | 0 | **17** | 1 | 0 | 6 |
| **Fan** | 0 | 1 | **23** | 0 | 0 |
| **Laptop** | 0 | 7 | 2 | **9** | 6 |
| **Fryer** | 0 | 12 | 6 | 3 | **3** |

| Class | RF precision | RF recall | RF F1 | Groq precision | Groq recall | Groq F1 |
|---|---:|---:|---:|---:|---:|---:|
| Incandescent | 100.0 % | 100.0 % | 100.0 % | 100.0 % | 100.0 % | 100.0 % |
| LED | 95.7 % | 91.7 % | 93.6 % | 45.9 % | 70.8 % | 55.7 % |
| Fan | 100.0 % | 95.8 % | 97.9 % | 71.9 % | 95.8 % | 82.1 % |
| Laptop | 66.7 % | 100.0 % | 80.0 % | 75.0 % | 37.5 % | 50.0 % |
| Fryer | 100.0 % | 58.3 % | 73.7 % | 20.0 % | 12.5 % | 15.4 % |
| **Macro avg** | 92.5 % | 89.2 % | **89.0 %** | 62.6 % | 63.3 % | **60.7 %** |

> The Groq model is stochastic (temperature 0.7), so its figures change slightly from run to run. The numbers above come from one run. Figures are computed by the app itself from the predictions (`computeMetrics` in `index.html`), not typed by hand.

### Reading the results

- **The supervised model clearly outperforms the zero-shot LLM** on the same 120 readings (89.2 % vs 63.3 % accuracy, 89.0 % vs 60.7 % macro-F1). This is expected: the Random Forest learned from about 19k labelled examples, while LLMs are known to be weak on raw numeric tabular data.
- **The main Random Forest error is Fryer → Laptop.** 450 of the 1,245 Fryer readings (36.1 %) are predicted as Laptop. This is why Laptop has low precision (69.8 %) despite near-perfect recall (99.5 %), and why Fryer has high precision (97.6 %) but low recall (63.0 %). A plausible explanation is that low-power operating states of the Fryer overlap with the Laptop in power and power factor; this has not been verified on the raw data.
- **Accuracy hides this.** Macro-F1 (90.7 %) is higher than accuracy (88.5 %) because the strong classes are small. Per-class precision and recall are needed to see where the model fails.
- **The LLM errors are spread across classes.** Groq separates the Incandescent lamp perfectly (distinct power factor close to 1.0) and the Fan well, but confuses Fryer with LED and Fan, and Laptop with LED. Its Fryer recall is only 12.5 %.
- **Uncertainty.** With n = 120, the 95 % confidence interval of the LLM accuracy is roughly **±9 points** (about 54 % to 72 %), so the per-class figures on the sample are indicative only.

---

## ⚠️ Limitations

Being explicit about these is part of the academic value of the project:

1. **Random split of consecutive readings.** Neighbouring readings of the same appliance are very similar, so a random split can leak information from train to test and make accuracy optimistic. A time-based split is the stricter protocol.
2. **Small LLM sample (n = 120)**, limited by Groq's rate limits. Results can also vary between runs (temperature 0.7).
3. **Single-appliance recordings.** The task is classification of an isolated appliance, which is easier than true NILM (disaggregating a whole-house signal).
4. **No cross-validation.** Accuracy, macro-F1 and the confusion matrix are reported, but on a single train / test split.
5. **No significance test** between the two methods yet.

---

## 🚀 Run locally

**Random Forest only (no API key needed)**

```bash
git clone https://github.com/viqelt/veam-ramdomforest.git
cd veam-ramdomforest
python -m http.server 8000      # then open http://localhost:8000
```

**Full version with the Groq comparison**

```bash
npm install
echo "GROQ_API_KEY=your_key_here" > .env
npx vercel dev                  # serves the page and /api/gemini
```

**Deploy on Vercel**

1. Import the repository into Vercel (no build step: it is a static site plus one edge function).
2. Add the environment variable `GROQ_API_KEY`.
3. Deploy. Never commit your key.

> The Groq step needs the serverless function, so it works on Vercel but **not** on plain static hosting such as GitHub Pages.

---

## 📁 Repository structure

```text
.
├── index.html        # UI, Random Forest, evaluation and comparison logic
├── data.js           # Pre-exported train / test readings (DSUAL)
├── Data-csv/         # Original per-appliance CSV files
├── api/gemini.ts     # Vercel Edge Function that proxies Groq
├── vercel.json       # Function configuration
├── package.json
└── logo-veam.png
```

---

## 🗺️ Roadmap

- [ ] Time-based train / test split and k-fold cross-validation
- [x] Confusion matrix and macro-F1 for both methods
- [ ] Larger LLM evaluation (batched requests, temperature 0, cached results)
- [ ] Paired significance test (McNemar) between Random Forest and LLM
- [ ] Temporal features (ΔP, rolling statistics) to better separate the Fryer
- [ ] NILM on the aggregate site meter instead of isolated appliances
- [ ] Lighter data format and Web Worker training

---

## 🎓 Academic context

Developed as part of the **PFE (Master 2 graduation project)** in **Industrial Electrotechnics**, University of Souk Ahras, Algeria, academic year 2026–2027.

Related work: the main **VEAM** platform (ESP32 + PZEM-004T sensing, React dashboard, Sonelgaz bill estimation, NILM-inspired appliance detection with LLM reasoning).

### Data credit

Dataset: **DSUAL**, University of Almería. Please cite the original dataset authors when reusing the data.

### Authors

- **Oussama Benzaara**, Master 2 student, Industrial Electrotechnics, University of Souk Ahras. GitHub: [@viqelt](https://github.com/viqelt)
- **Amina Touati**, co-developer of the VEAM project.

---

## 📄 License

Released under the [MIT License](LICENSE). The DSUAL dataset remains the property of its original authors and is subject to their terms.

---

<div align="center">
<sub>Built for research and education. Results depend on the dataset, split and prompt described above.</sub>
</div>
