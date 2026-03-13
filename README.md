# HARD-RL: Human-Aware Reinforcement Learning
### Energy-Aware AI Inference System for Edge-Cloud Offloading
**Final Year Engineering Project | March 2026**

---

## What This Project Does

An intelligent decision system for IoT/edge devices that automatically decides 
whether to process an AI inference task **locally on the device (EDGE)** or 
**send it to a remote cloud server (CLOUD)**.

The decision balances three competing objectives in real time:
- Battery energy consumption
- Inference latency (delay)
- Model accuracy

---

## The Problem With Existing Approaches

| Approach | Problem |
|----------|---------|
| Fixed heuristic rules | Rigid, uses hard thresholds, cannot adapt |
| Pure Q-Learning | Wastes energy on random exploration in obvious situations |
| **HARD-RL (Ours)** | **Combines both — logic for obvious cases, RL for complex ones** |

---

## Our Three Novel Contributions

| # | Contribution | What Makes It New |
|---|-------------|-------------------|
| 1 | **Fuzzy Logic Gate** | Soft membership scores (0–1) instead of hard thresholds |
| 2 | **Adaptive Reward Weights** | Alpha and beta change dynamically with battery and network state |
| 3 | **Energy-Aware Epsilon Decay** | RL explores less when battery is critical — saves energy |

---

## Results Summary

| Metric | HARD-RL | Pure Q-Learning | Gap |
|--------|---------|----------------|-----|
| Avg Energy / Step | **0.3454** | 0.5008 | **HARD-RL saves 31%** ✅ |
| Avg Accuracy | **0.8358** | 0.7744 | **HARD-RL +7.9%** ✅ |
| Avg Reward / Step | 0.3561 | 0.4079 | Pure QL +12.7% |
| Avg Delay (ms) | 80.4 | 55.4 | Pure QL faster (intentional tradeoff) |
| Logic Gate Activation | **78.5%** | 0% | HARD-RL only |

> **Key finding:** HARD-RL reduces energy consumption by 31% and improves accuracy  
> by 7.9% compared to the Pure Q-Learning baseline across 100,000 simulated decisions.

---

## Visual Results

### Figure 1 — Training Performance: Reward, Energy, Delay, Accuracy
![Figure 1 - Training Performance](HARD_RL_Figure1_LineMetrics.png)
*HARD-RL (blue solid) vs Pure Q-Learning (red dashed) over 2,000 training episodes.*

---

### Figure 2 — Novel Components Analysis
![Figure 2 - Novel Components](HARD_RL_Figure2_NovelComponents.png)
*Fuzzy gate activation rate, epsilon decay comparison, adaptive alpha vs fixed alpha, edge/cloud decision split.*

---

### Figure 3 — Final Performance Comparison
![Figure 3 - Comparison](HARD_RL_Figure3_Comparison.png)
*Left: side-by-side bar chart of all metrics. Right: % improvement of HARD-RL over Pure Q-Learning.*

---

### Figure 4 — Fuzzy Membership Functions
![Figure 4 - Fuzzy Membership](HARD_RL_Figure4_FuzzyMembership.png)
*Blue = our fuzzy approach (gradual). Red dashed = existing hard threshold (binary). Left: Battery. Middle: Latency. Right: CPU.*

---

## How to Run

1. Install [Anaconda](https://www.anaconda.com/download) (Python 3)
2. Open **Jupyter Lab** from Anaconda Navigator
3. Open `HARD_RL_Complete_Notebook.py`
4. Run each cell one by one using `Shift + Enter`
5. All 4 figures and the results table will generate automatically

## Requirements
```
numpy
matplotlib
```
No external datasets required — the environment is fully simulated.

---

## Project Structure
```
HARD-RL-Project/
├── HARD_RL_Complete_Notebook.py        # Main simulation code (9 cells)
├── HARD_RL_Figure1_LineMetrics.png     # Training performance plots
├── HARD_RL_Figure2_NovelComponents.png # Novel component analysis plots  
├── HARD_RL_Figure3_Comparison.png      # Final comparison bar charts
├── HARD_RL_Figure4_FuzzyMembership.png # Fuzzy membership visualisation
└── HARD_RL_Report.docx                 # Project report
```