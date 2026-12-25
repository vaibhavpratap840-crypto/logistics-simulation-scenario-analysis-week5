# Week 5: Simulation and Scenario Analysis for Logistics Operations

A Python-based **Monte Carlo discrete-time simulation** modeling inventory replenishment `(s, Q)`, warehouse dispatch scheduling, and last-mile fleet capacity (owned vans + dynamic 3PL overflow) for a regional e-commerce fulfillment hub (~420 daily orders).

## Simulation Overview
- **Horizon & Replications:** 90-day operating quarter × 200 Monte Carlo replications per scenario (**90,000 simulated operating days** across 5 scenarios).
- **Stochastic Drivers:** Gamma-Poisson daily demand with +20% weekend seasonality, discrete Gamma supplier lead times, and random traffic/weather capacity shocks.
- **Decision Levers Evaluated:** Reorder point (`s`), order quantity (`Q`), owned last-mile fleet size (`N` vans), and pay-per-parcel 3PL overflow (`₹95/order`).

## Scenario Benchmark Summary (200-Run Mean)
| Scenario | Mean 90-Day Cost | P95 Tail Risk | Cost / Order | Fill Rate | 24h On-Time SLA |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **S1: Baseline (Current Ops)** | ₹54.88L | ₹59.08L | ₹145.11 | 98.06% | 79.22% |
| **S2: Festive Surge (+30% Peak)** | ₹164.50L | ₹246.47L | ₹334.79 | 91.40% | 9.12% |
| **S3: Supplier Delay (+60% Lead Time)** | ₹60.39L | ₹65.10L | ₹159.88 | 81.30% | 70.23% |
| **S4: Optimized Normal (Buffer + 3PL)** | **₹52.36L** | **₹53.44L** | **₹138.97** | **99.73%** | **98.52%** |
| **S5: Resilient Peak (Hybrid + 3PL)** | **₹65.80L** | **₹67.74L** | **₹134.57** | **99.71%** | **97.87%** |

## Key Operational Takeaways
- **Normal Ops (S4 vs. S1):** Raising the reorder point from `2,000` to `2,650` units and enabling dynamic 3PL overflow saves **₹2.52 Lakhs/quarter** (₹10.08L annualized), cuts stockouts by **86%**, and lifts 24h On-Time SLA from **79.2% to 98.5%**.
- **Festive Peak (S5 vs. S2):** Pre-activating the Resilient Hybrid playbook (`s=3,450`, 12 vans + 3PL overflow) prevents runaway dispatch queues, saves **₹98.70 Lakhs** in a single peak quarter, and recovers On-Time SLA from **9.1% to 97.9%**.

## Repository Contents
- `Week5_Logistics_Simulation_Scenario_Analysis_Vaibhav_Pratap_Singh.docx` — Complete Week 5 report including simulation methodology, statistical tables, embedded visualizations (cost breakdown, inventory/backlog trajectories, and Monte Carlo P95 risk boxplots), actionable logistics recommendations, and annotated Python code.

## Tech Stack
- Python, NumPy, Pandas, Matplotlib, Seaborn
