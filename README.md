# RiskCascade 

### Systemic Financial Risk, Network Contagion and Financial Digital Twin Intelligence

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Scikit--learn-orange)
![Graph Analytics](https://img.shields.io/badge/Graph%20Analytics-NetworkX-green)
![Research](https://img.shields.io/badge/Domain-Quantitative%20Finance-purple)
![DSA](https://img.shields.io/badge/LeetCode-1192-red)
![Challenge](https://img.shields.io/badge/Daily%20Challenge-Day%2035-black)

## Abstract

RiskCascade AI is an advanced computational research framework designed to investigate systemic financial risk within interconnected financial ecosystems.

The framework integrates graph theory, machine learning, stochastic simulation, mathematical financial clearing and dynamic balance-sheet modelling to analyse how institutional failures propagate across financial networks.

Unlike conventional financial risk models that evaluate institutions independently, RiskCascade AI examines the collective behaviour of interconnected institutions under adverse economic conditions.

The project incorporates a financial digital twin capable of simulating liquidity crises, asset fire sales, capital depletion, institutional defaults and emergency financial interventions.

## Problem Statement

Modern financial systems operate through complex networks of lending, borrowing and institutional exposures. Financial distress originating within a single institution can propagate across these networks, potentially resulting in widespread economic instability.

Traditional institution-level risk assessment may underestimate the consequences of financial interconnectedness.

RiskCascade AI addresses this research problem by investigating:

- Institutional vulnerability and systemic importance.
- Financial contagion and cascading defaults.
- Macroeconomic crisis thresholds.
- Network resilience under institutional failures.
- Equilibrium financial clearing and repayment capacity.
- Liquidity deterioration and asset fire-sale dynamics.
- Emergency capital and liquidity intervention effectiveness.

## Research Objectives

1. Construct a reproducible synthetic financial ecosystem.
2. Model interconnected institutional credit exposures.
3. Quantify systemic financial contagion.
4. Estimate institutional default probabilities using machine learning.
5. Investigate financial network resilience.
6. Evaluate hypothetical financial intervention strategies.
7. Develop a dynamic financial digital twin.
8. Integrate an advanced graph algorithm into financial network analysis.

## System Architecture

```text
Synthetic Financial Ecosystem
             |
             v
Financial Exposure Network
             |
             v
Graph Intelligence and Centrality
             |
             v
Financial Contagion Engine
             |
     +-------+--------+
     |                |
     v                v
Machine Learning   Monte Carlo
     |                |
     +-------+--------+
             |
             v
Eisenberg-Noe Clearing
             |
             v
DebtRank Distress Propagation
             |
             v
Reverse Stress Testing
             |
             v
Financial Digital Twin
             |
             v
Policy Evaluation and Risk Intelligence
             |
             v
Research Reports and Visualizations
```

## Core Research Modules

### Phase 1 — Systemic Financial Risk Intelligence

The foundational research phase constructs a directed, weighted financial exposure network and evaluates institutional vulnerability.

Implemented capabilities:

- Synthetic financial institution generation.
- Directed financial exposure modelling.
- PageRank and betweenness centrality.
- Iterative financial contagion simulation.
- Single-institution failure analysis.
- Macroeconomic stress testing.
- Monte Carlo systemic risk estimation.
- Machine learning default classification.
- Capital intervention analysis.
- Sector and regional risk assessment.
- Graph-based critical connection detection.

### Phase 2 — Advanced Quantitative Financial Research

The second phase introduces mathematical financial clearing and multidimensional systemic risk analysis.

Implemented capabilities:

- Eisenberg–Noe equilibrium financial clearing.
- DebtRank-style distress propagation.
- Reverse stress testing using binary search.
- Random and targeted institutional failure experiments.
- Hypothetical capital adequacy analysis.
- Capital cost versus financial stability evaluation.
- Individual vulnerability and systemic impact decomposition.
- Institutional risk quadrant classification.

### Phase 3 — Financial Digital Twin

The final phase introduces a dynamic simulation environment in which financial conditions evolve over time.

Implemented capabilities:

- Dynamic institutional balance sheets.
- Stochastic daily market returns.
- Funding withdrawal pressure.
- Liquidity shortfall detection.
- Endogenous asset fire-sale modelling.
- Mark-to-market capital deterioration.
- Dynamic institutional defaults.
- Financial network credit contagion.
- Emergency liquidity lending.
- Equity capital injections.
- Intervention timing analysis.
- Crisis early warning indicators.
- Monte Carlo uncertainty quantification.

## Experimental Configuration

| Research Component | Configured Scale |
|---|---:|
| Synthetic financial institutions | 150 |
| Financial sectors | 6 |
| Geographical regions | 5 |
| Static Monte Carlo simulations | 1,000 |
| Dynamic Monte Carlo simulations | 50 |
| Machine learning observations | 150,000 |
| Static macroeconomic scenarios | 4 |
| Financial clearing scenarios | 41 |
| DebtRank evaluations | 150 |
| Network resilience experiments | 660 |
| Reverse stress experiments | 20 |
| Capital adequacy experiments | 60 |
| Crisis sensitivity experiments | 225 |
| Digital twin simulation horizon | 60 days |
| Research visualizations | 33 |
| DSA test cases | 5 |

These values represent the configured experimental design. Actual model performance and simulation outcomes are recorded in the generated research reports.

## Dataset Architecture

The project uses a reproducible synthetic dataset representing financial institutions across multiple sectors and geographical regions.

### Institutional Attributes

| Feature | Description |
|---|---|
| Institution ID | Unique institutional identifier |
| Sector | Financial industry classification |
| Region | Geographical classification |
| Assets | Total institutional assets |
| Liabilities | Total financial obligations |
| Capital | Institutional equity |
| Capital Ratio | Equity relative to total assets |
| Liquidity Ratio | Synthetic liquidity indicator |
| Credit Quality | Borrower creditworthiness indicator |
| Market Volatility | Exposure to market uncertainty |
| Leverage | Assets relative to equity |
| PageRank | Network centrality measurement |
| Betweenness | Structural network importance |
| Lending Exposure | Total outstanding lending claims |
| Borrowing Exposure | Total interbank borrowing obligations |
| Default Probability | Simulated institutional failure frequency |

All monetary values are expressed in millions of generic currency units.

## Mathematical Framework

### Balance-Sheet Identity

```text
Capital = Assets - Liabilities
```

### Capital Adequacy

```text
Capital Ratio = Capital / Total Assets
```

### Financial Leverage

```text
Leverage = Total Assets / Capital
```

### Credit Loss Propagation

```text
Credit Loss = Exposure × (1 - Recovery Rate)
```

An institution becomes insolvent when its remaining equity reaches zero or becomes negative.

### Eisenberg–Noe Financial Clearing

```text
p = min(p_bar, e + Pi_transpose × p)
```

Where:

- `p` represents equilibrium financial payments.
- `p_bar` represents total contractual obligations.
- `e` represents external assets.
- `Pi` represents the relative liability matrix.

The clearing algorithm iteratively estimates feasible institutional repayments under limited liability and proportional repayment assumptions.

### DebtRank Distress Propagation

```text
Impact(i, j) = min(1, Exposure(i, j) / Capital(i))
```

DebtRank-style analysis measures the additional asset-weighted distress generated by an initial institutional shock, including distress that occurs before outright insolvency.

### Fire-Sale Market Impact

```text
New Price = Previous Price × exp(-lambda × Sale Pressure)
```

This exponential market impact function represents the relationship between forced asset liquidation and endogenous price deterioration.

### Monte Carlo Default Probability

```text
Default Probability = Default Simulations / Total Simulations
```

### Tail Risk Estimation

The framework calculates:

- 95% Value at Risk.
- 99% Value at Risk.
- 95% Expected Shortfall.
- Simulated credit loss distributions.
- Institutional default distributions.
- Dynamic crisis percentile bands.

## Machine Learning Framework

The project evaluates supervised learning models for institutional default classification.

| Model | Purpose |
|---|---|
| Dummy Classifier | Statistical baseline |
| Random Forest | Nonlinear default classification |
| Gradient Boosting | Sequential ensemble risk prediction |

### Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion matrix
- Feature importance

Training and testing observations are separated by simulation identifier to reduce leakage between observations originating from the same simulated crisis.

The evaluation measures generalization to unseen crisis simulations within the same synthetic financial network. It does not establish generalization to real financial institutions or entirely unseen network structures.

Actual evaluation metrics are available in:

```text
reports/model_performance.csv
reports/feature_importance.csv
reports/executive_summary.json
```

## DSA Integration

### LeetCode 1192 — Critical Connections in a Network

**Difficulty:** Hard

**Algorithm:** Tarjan's Bridge-Finding Algorithm

**Problem:** Identify all edges in an undirected graph whose removal increases the number of connected components.

### Financial Application

Financial institutions are represented as vertices, while financial relationships are represented as edges.

Tarjan's algorithm identifies structurally critical connections within the undirected projection of the financial exposure network.

A critical connection may indicate structural dependence between financial clusters.

Structural connectivity risk and financial insolvency risk are evaluated separately.

### Algorithmic Principle

An edge `(u, v)` is a bridge when:

```text
low[v] > discovery[u]
```

### Complexity Analysis

| Complexity | Value |
|---|---|
| Time Complexity | O(V + E) |
| Graph Storage | O(V + E) |
| DFS Auxiliary Space | O(V) |
| Total Space Complexity | O(V + E) |

The standalone project implementation includes five deterministic test cases and a NetworkX reference comparison.

The solution above omits output sorting to preserve linear-time complexity. The project implementation sorts its output for deterministic comparison, which adds sorting overhead.

**Problem Link:** https://leetcode.com/problems/critical-connections-in-a-network/

## Financial Policy Intelligence

RiskCascade AI evaluates hypothetical financial intervention strategies under simulated crisis conditions.

| Strategy | Research Purpose |
|---|---|
| No Intervention | Establish crisis baseline |
| Uniform Capital Allocation | Evaluate equal resource distribution |
| Systemic Importance Allocation | Prioritize structurally important institutions |
| Default Probability Allocation | Prioritize vulnerable institutions |
| Greedy Capital Allocation | Evaluate marginal intervention benefits |
| Emergency Liquidity Support | Reduce funding pressure |
| Equity Capital Injection | Improve institutional solvency |
| Hybrid Intervention | Combine liquidity and capital support |

The framework compares institutional defaults, credit losses, funding requirements and intervention timing.

These experiments represent scenario-specific research comparisons rather than globally optimal or empirically validated financial policies.

## Research Visualizations

The complete framework is configured to generate 33 research visualizations, including:

- Financial network risk maps.
- Interbank exposure heatmaps.
- Macroeconomic stress comparisons.
- Financial contagion evolution.
- Monte Carlo loss distributions.
- Institutional risk rankings.
- ROC curves and confusion matrices.
- Machine learning feature importance.
- Capital intervention comparisons.
- Crisis sensitivity surfaces.
- Financial clearing stress curves.
- DebtRank rankings.
- Reverse stress threshold heatmaps.
- Network resilience curves.
- Capital adequacy trade-offs.
- Institutional risk quadrants.
- Dynamic default trajectories.
- Liquidity depletion curves.
- Early warning indicators.
- Intervention timing analysis.
- Monte Carlo uncertainty fan charts.
- Institutional failure timelines.
- Financial digital twin network maps.

## Repository Structure

```text
RiskCascade-AI/
│
├── data/
│   ├── financial_institutions.csv
│   ├── financial_exposures.csv
│   └── simulation_training_data.csv.gz
│
├── algorithms/
│   └── tarjan_bridges.py
│
├── models/
│   ├── best_model.joblib
│   └── feature_schema.json
│
├── reports/
│   ├── executive_summary.json
│   ├── research_report.txt
│   ├── model_performance.csv
│   ├── stress_testing.csv
│   ├── monte_carlo_results.csv
│   ├── intervention_analysis.csv
│   └── sensitivity_analysis.csv
│
├── visualizations/
│
├── advanced_research/
│   ├── eisenberg_noe_results.csv
│   ├── debtrank_rankings.csv
│   ├── reverse_stress_testing.csv
│   ├── network_resilience.csv
│   ├── capital_adequacy_policy.csv
│   ├── multidimensional_risk.csv
│   ├── advanced_summary.json
│   └── METHODOLOGY.md
│
├── financial_digital_twin/
│   ├── dynamic_crisis_summary.csv
│   ├── dynamic_policy_comparison.csv
│   ├── intervention_timing.csv
│   ├── dynamic_monte_carlo.csv
│   ├── institution_failure_timeline.csv
│   ├── institution_daily_states.csv.gz
│   ├── digital_twin_summary.json
│   └── DIGITAL_TWIN_METHODOLOGY.md
│
├── riskcascade_main.py
├── riskcascade_advanced.py
├── riskcascade_digital_twin.py
├── requirements.txt
└── README.md
```

This represents the complete project structure. Large reproducible artifacts may be excluded from the GitHub distribution to maintain the repository package size limit.

## Technology Stack

| Technology | Application |
|---|---|
| Python | Core computational framework |
| NumPy | Numerical computation |
| Pandas | Financial data processing |
| NetworkX | Graph construction and network analytics |
| Scikit-learn | Machine learning |
| Matplotlib | Scientific visualization |
| Seaborn | Statistical visualization |
| Joblib | Model serialization |
| Google Colab | Research execution environment |

## Installation and Execution

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/RiskCascade-AI.git

cd RiskCascade-AI
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

### Google Colab Execution

The project is designed primarily for Google Colab.

Execute the following source files or their corresponding notebook cells sequentially within the same runtime:

```text
1. riskcascade_main.py
2. riskcascade_advanced.py
3. riskcascade_digital_twin.py
```

The advanced research and digital twin modules reuse variables initialized during the foundational research phase.

No external dataset downloads or API credentials are required.

## Research Validation

The framework incorporates numerical and algorithmic validation checks covering:

- Initial balance-sheet accounting identities.
- Financial exposure constraints.
- Clearing payment bounds.
- Financial clearing convergence.
- DebtRank numerical bounds.
- Crisis stress monotonicity.
- Capital adequacy monotonicity.
- Nonnegative liquidity balances.
- Bounded early warning indicators.
- Cumulative default consistency.
- Simulation reproducibility.
- Tarjan algorithm reference verification.

Validation assertions are executed during the research workflow.

## Potential Industrial Applications

RiskCascade AI demonstrates computational techniques relevant to:

- Banking risk analytics.
- Financial stability research.
- Quantitative finance.
- Institutional stress testing.
- Financial network analysis.
- Regulatory technology research.
- Enterprise risk management.
- Financial digital twin development.
- Economic scenario simulation.
- Liquidity risk intelligence.

## Limitations

- Financial institutions and exposures are synthetic.
- Models are not calibrated against real banking data.
- Financial recovery and distress propagation assumptions are simplified.
- DebtRank uses a simplified single-activation propagation mechanism.
- Market impact functions and warning thresholds are heuristic.
- Network topology remains fixed during dynamic simulations.
- Full bankruptcy resolution is not modelled.
- Capital intervention strategies are scenario-dependent.
- Machine learning results reflect simulated rather than observed financial outcomes.

The framework is intended for educational and computational research purposes. It is not a production financial risk management system.

## Future Research Directions

- Empirical financial network calibration.
- Multilayer institutional exposure networks.
- Dynamic interbank lending relationships.
- Graph neural networks for systemic risk prediction.
- Agent-based macroeconomic modelling.
- Bayesian financial risk estimation.
- Reinforcement learning for intervention policy research.
- Real-time financial monitoring architectures.
- Multi-asset fire-sale contagion modelling.

## Foundational References

1. Eisenberg, L., and Noe, T. H. (2001). *Systemic Risk in Financial Systems*. Management Science, 47(2), 236–249.

2. Battiston, S., et al. (2012). *DebtRank: Too Central to Fail? Financial Networks, the FED and Systemic Risk*. Scientific Reports, 2, 541.

3. Tarjan, R. (1972). *Depth-First Search and Linear Graph Algorithms*. SIAM Journal on Computing, 1(2), 146–160.

4. LeetCode. *1192 — Critical Connections in a Network*.

## Author

**Aditya Dhage**

B.Sc. Data Science | Aspiring Data Scientist

Research Interests: Machine Learning, Graph Intelligence, Quantitative Analytics, Artificial Intelligence and Computational Research.

**Day 35 — Daily Data Science and DSA Challenge**

---

*Understanding individual financial risk is important. Understanding how that risk propagates across an interconnected system is essential to systemic intelligence.*
