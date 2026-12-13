# Fundamental Equity Valuation & Research Engine

[![Valuation CI](https://img.shields.io/badge/CI-passing-brightgreen.svg)](https://github.com/stefan931025-sys/discretionary-valuation-engine/actions)
[![Python 3.10](https://img.shields.io/badge/Python-3.10-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

A fundamental equity valuation and scenario-analysis framework in Python featuring dynamic DCF sensitivity matrices, WACC/growth stress testing, and structured investment research memos.

---

## Overview & Methodology

This model moves beyond static point price targets in traditional Discounted Cash Flow (DCF) valuations by generating a 2D sensitivity matrix that evaluates intrinsic value across varying discount rate (WACC) and growth (revenue CAGR) regimes.

---

## Key Features

* **Dynamic Scenario Modeling:** Python valuation engine computing Enterprise Value and implied Equity Value per share from customizable 5-year Free Cash Flow projections.
* **2D Sensitivity Matrix:** Valuation grid evaluating intrinsic value sensitivity across discount rate (WACC) and top-line growth assumptions.
* **Investment Research Memos:** Structured fundamental theses covering business drivers, catalysts, risk/reward framing, and valuation ranges (located in `pitches/`).

---

## Mathematical Specifications

### 1. Enterprise Value via Discounted Free Cash Flows

$$\text{EV} = \sum_{t=1}^{5} \frac{\text{FCFF}_t}{(1 + \text{WACC})^t} + \frac{\text{FCFF}_5(1 + g)}{(\text{WACC} - g)(1 + \text{WACC})^5}$$

### 2. Equity Value Per Share

$$\text{Value per Share} = \frac{\text{EV} - \text{Total Debt} + \text{Cash}}{\text{Diluted Shares Outstanding}}$$

---

## Repository Structure

```text
discretionary-valuation-engine/
├── .devcontainer/                    # Devcontainer configuration for Codespaces
├── .github/
│   └── workflows/
│       └── ci.yml                    # GitHub Actions automated test workflow
├── core/
│   └── dcf_engine.py                 # DCF valuation & scenario matrix engine
├── pitches/                          # Fundamental equity research memos
├── tests/
│   └── test_dcf_engine.py            # Automated pytest suite
├── .gitignore
├── README.md                         # Framework documentation
├── repo_auditor.py                   # Static AST analysis governance tool
└── requirements.txt                  # Python dependencies
