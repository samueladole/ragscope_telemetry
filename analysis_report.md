# RAGScope — Benchmark Analysis Report

**Source file:** `benchmark_20260813_033105.csv`  
**Total records:** 800  
**Conditions:** 2 LLMs × 2 retrieval strategies  

---

## 1. Descriptive Statistics

### Llama3+Dense  (n=200)

| Metric | Mean | Std | Median | IQR | Min | Max |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Context Relevance | 0.7500 | 0.3701 | 1.0000 | 0.5000 | 0.0000 | 1.0000 |
| Answer Faithfulness | 0.8332 | 0.2683 | 1.0000 | 0.3095 | 0.0000 | 1.0000 |
| Answer Correctness | 0.4400 | 0.2684 | 0.4423 | 0.4304 | -0.0005 | 0.9985 |
| Hallucination Risk | 0.2001 | 0.2460 | 0.1000 | 0.3200 | 0.0000 | 1.0000 |
| E2E Ms | 59827.4116 | 21391.0155 | 54635.3050 | 23922.4225 | 26221.3800 | 139678.3600 |
| Total Tokens | 1669.4750 | 354.1100 | 1656.0000 | 533.2500 | 926.0000 | 2549.0000 |
| Estimated Cost Usd | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0.0000 |

### Llama3+Hybrid  (n=200)

| Metric | Mean | Std | Median | IQR | Min | Max |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Context Relevance | 0.7639 | 0.3564 | 1.0000 | 0.5000 | 0.0000 | 1.0000 |
| Answer Faithfulness | 0.8059 | 0.2919 | 1.0000 | 0.3333 | 0.0000 | 1.0000 |
| Answer Correctness | 0.4532 | 0.2720 | 0.4617 | 0.4210 | 0.0001 | 0.9951 |
| Hallucination Risk | 0.2109 | 0.2563 | 0.1000 | 0.3900 | 0.0000 | 1.0000 |
| E2E Ms | 61007.5021 | 23388.5574 | 57250.9000 | 26748.3950 | 26470.7800 | 193635.3300 |
| Total Tokens | 1739.5900 | 366.6425 | 1722.0000 | 541.2500 | 918.0000 | 2775.0000 |
| Estimated Cost Usd | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0.0000 |

### Mistral+Dense  (n=200)

| Metric | Mean | Std | Median | IQR | Min | Max |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Context Relevance | 0.7500 | 0.3692 | 1.0000 | 0.5000 | 0.0000 | 1.0000 |
| Answer Faithfulness | 0.7661 | 0.3312 | 1.0000 | 0.5000 | 0.0000 | 1.0000 |
| Answer Correctness | 0.4481 | 0.2647 | 0.4607 | 0.4241 | 0.0043 | 1.0000 |
| Hallucination Risk | 0.2404 | 0.2912 | 0.1350 | 0.4000 | 0.0000 | 1.0000 |
| E2E Ms | 58251.1105 | 23268.3865 | 52737.1800 | 24482.4575 | 25465.3800 | 184589.9700 |
| Total Tokens | 2004.9750 | 433.0812 | 2012.0000 | 649.7500 | 1098.0000 | 3309.0000 |
| Estimated Cost Usd | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0.0000 |

### Mistral+Hybrid  (n=200)

| Metric | Mean | Std | Median | IQR | Min | Max |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Context Relevance | 0.7625 | 0.3569 | 1.0000 | 0.5000 | 0.0000 | 1.0000 |
| Answer Faithfulness | 0.7538 | 0.3551 | 1.0000 | 0.5000 | 0.0000 | 1.0000 |
| Answer Correctness | 0.4696 | 0.2772 | 0.4891 | 0.4622 | -0.0011 | 1.0000 |
| Hallucination Risk | 0.2427 | 0.3033 | 0.1000 | 0.4000 | 0.0000 | 1.0000 |
| E2E Ms | 57024.5978 | 20000.8814 | 54006.2000 | 27531.1925 | 26220.1000 | 147917.1900 |
| Total Tokens | 2086.1450 | 441.2921 | 2082.0000 | 624.5000 | 1087.0000 | 3210.0000 |
| Estimated Cost Usd | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0.0000 |

## 2. Effect Sizes (Cohen's d)

_Interpretation: |d| < 0.2 negligible · 0.2–0.5 small · 0.5–0.8 medium · > 0.8 large_

### LLM effect (Dense)

| Metric | Cohen's d | Magnitude | Mean A | Mean B |
|---|:---:|:---:|:---:|:---:|
| Context Relevance | +0.0000 | negligible | 0.7500 | 0.7500 |
| Answer Faithfulness | +0.2228 | small | 0.8332 | 0.7661 |
| Answer Correctness | -0.0306 | negligible | 0.4400 | 0.4481 |
| Hallucination Risk | -0.1494 | negligible | 0.2001 | 0.2404 |
| E2E Ms | +0.0705 | negligible | 59827.4116 | 58251.1105 |

### LLM effect (Hybrid)

| Metric | Cohen's d | Magnitude | Mean A | Mean B |
|---|:---:|:---:|:---:|:---:|
| Context Relevance | +0.0039 | negligible | 0.7639 | 0.7625 |
| Answer Faithfulness | +0.1601 | negligible | 0.8059 | 0.7538 |
| Answer Correctness | -0.0599 | negligible | 0.4532 | 0.4696 |
| Hallucination Risk | -0.1132 | negligible | 0.2109 | 0.2427 |
| E2E Ms | +0.1830 | negligible | 61007.5021 | 57024.5978 |

### Retrieval effect (Llama3)

| Metric | Cohen's d | Magnitude | Mean A | Mean B |
|---|:---:|:---:|:---:|:---:|
| Context Relevance | -0.0382 | negligible | 0.7500 | 0.7639 |
| Answer Faithfulness | +0.0974 | negligible | 0.8332 | 0.8059 |
| Answer Correctness | -0.0489 | negligible | 0.4400 | 0.4532 |
| Hallucination Risk | -0.0431 | negligible | 0.2001 | 0.2109 |
| E2E Ms | -0.0527 | negligible | 59827.4116 | 61007.5021 |

### Retrieval effect (Mistral)

| Metric | Cohen's d | Magnitude | Mean A | Mean B |
|---|:---:|:---:|:---:|:---:|
| Context Relevance | -0.0344 | negligible | 0.7500 | 0.7625 |
| Answer Faithfulness | +0.0356 | negligible | 0.7661 | 0.7538 |
| Answer Correctness | -0.0793 | negligible | 0.4481 | 0.4696 |
| Hallucination Risk | -0.0078 | negligible | 0.2404 | 0.2427 |
| E2E Ms | +0.0565 | negligible | 58251.1105 | 57024.5978 |

## 3. Pearson Correlations (Latency vs Quality)

| Metric Pair | r | Interpretation |
|---|:---:|---|
| E2E Latency vs Context Relevance | +0.3055 | moderate positive |
| E2E Latency vs Answer Faithfulness | +0.1874 | weak positive |
| E2E Latency vs Answer Correctness | -0.0895 | weak negative |
| E2E Latency vs Hallucination Risk | -0.2893 | weak negative |

## 4. Performance by Dataset

| Dataset | Condition | Context Rel. | Faithfulness | Hall. Risk |
|---|---|:---:|:---:|:---:|
| bioasq_factoid | Llama3+Dense | 0.544 | 0.845 | 0.276 |
| bioasq_factoid | Llama3+Hybrid | 0.606 | 0.709 | 0.332 |
| bioasq_factoid | Mistral+Dense | 0.544 | 0.654 | 0.390 |
| bioasq_factoid | Mistral+Hybrid | 0.606 | 0.720 | 0.326 |
| bioasq_summary | Llama3+Dense | 0.833 | 0.832 | 0.168 |
| bioasq_summary | Llama3+Hybrid | 0.841 | 0.831 | 0.165 |
| bioasq_summary | Mistral+Dense | 0.830 | 0.801 | 0.187 |
| bioasq_summary | Mistral+Hybrid | 0.835 | 0.778 | 0.199 |
| bioasq_phase_a | Llama3+Dense | 0.750 | 0.827 | 0.204 |
| bioasq_phase_a | Llama3+Hybrid | 0.742 | 0.830 | 0.205 |
| bioasq_phase_a | Mistral+Dense | 0.754 | 0.782 | 0.229 |
| bioasq_phase_a | Mistral+Hybrid | 0.746 | 0.736 | 0.260 |

---

_Generated by RAGScope analysis pipeline._