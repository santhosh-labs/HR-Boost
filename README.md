

# 📊 HR Boost - Enterprise HR Management Dashboard
### Full-Stack Workforce Intelligence System

**A premium, interactive 3-page corporate analytics platform delivering macro-level visibility into human capital capacity, execution performance, and financial overhead.**

---

![Status](https://img.shields.io/badge/status-active-success)
![Pages](https://img.shields.io/badge/dashboard-3%20pages-blue)
![Headcount](https://img.shields.io/badge/headcount-891-informational)
![Payroll](https://img.shields.io/badge/payroll-%2447M-green)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

---
## 🧭 Overview

**HR Boost** bridges raw HRIS data with executive decision-making through deep statistical metrics and dynamic department-wise filtering. The platform is organized into three core analytical vectors — **Capacity**, **Performance**, and **Financial Equity** — giving leadership a single source of truth for organizational design and strategy.

---

## 📋 Table of Contents
 
- [Executive Architecture & Dashboard Breakdown](#-executive-architecture--dashboard-breakdown)
  - [Page 1 — Capacity & Structure](#1-page-1-capacity--structure-workforce-overview)
  - [Page 2 — Performance & Output Diagnostics](#2-page-2-performance--output-diagnostics)
  - [Page 3 — Financial & Pay Equity Engineering](#3-page-3-financial--pay-equity-engineering)
- [Data Modeling & Relational Architecture](#-data-modeling--relational-architecture)
- [Core Schema Fields](#core-schema-fields)
---


## 📊 Executive Architecture & Dashboard Breakdown

The platform is meticulously organized into three core analytical vectors to streamline organizational design and strategy.

### 1️⃣ Page 1: Capacity & Structure (Workforce Overview)

| Metric | Description |
|---|---|
| **Active Headcount** | Tracks absolute talent volume across the global corporate footprint (**891** total active personnel) |
| **Direct Support Ratio** | Quantifies the foundational execution tier (% of Associates and Analysts) vs. management overhead |
| **Workforce Demographics** | Maps cross-sectional continuous age distributions and contract model splits (Full-Time vs. Fractional) |
| **Organizational Hierarchy** | Visualizes staffing allocations grouped by seniority tiers and structural roles |

### 2️⃣ Page 2: Performance & Output Diagnostics

| Metric | Description |
|---|---|
| **Average Performance Baseline** | Calculates real-time departmental quality scores across all operational cohorts |
| **Elite Talent Density** | Isolates top-tier outperformers (Performance Rating: 5) to optimize high-impact talent retention |
| **Operational Risk Index** | Monitors critical underperformance metrics (Performance Rating: 1) to trigger proactive pipeline support |
| **Educational Pedigree Funnel** | Connects academic credentials (Bachelors, Masters, PhD) directly to downstream execution quality |

### 3️⃣ Page 3: Financial & Pay Equity Engineering

| Metric | Description |
|---|---|
| **Absolute Corporate Payroll** | Monitors the total localized annual run-rate spend (**$47M** global payroll allocation) |
| **Compensation Milestones** | Evaluates financial disparities using Mean Salary benchmarks and Median Salary milestones |
| **Pay Equity Distribution** | Audits total financial investment distributions against gender and contract variations to enforce corporate equity rules |
| **Pay-for-Performance Correlation** | Cross-references dynamic compensation bands against output quality scores to evaluate fiscal talent ROI |

---

## 🛠️ Data Modeling & Relational Architecture

The system is powered by a highly responsive, optimized analytical model processing structured enterprise HR data fields.

### Core Schema Fields

| Field | Type | Description |
|---|---|---|
| `jobtitle` / `joblevel` | Categorical | Dynamic seniority and domain labeling (Consultant, Analyst, Manager, Director, etc.) |
| `department` | Categorical | Contextual division fields allowing seamless vertical cascading filters |
| `salary` | Numeric | Localized compensation values structured as absolute currencies |
| `gender` | Categorical | Categorical parameters supporting comprehensive diversity and wage-gap audits |
| `age` | Numeric (Continuous) | Continuous numeric distribution tracks mapping demographic wave trajectories |
| `tenure` | Categorical / Ordinal | Relational seniority groupings mapped chronologically into distinct service blocks |
| `performance` | Discrete Scale | Multi-tier discrete scale indicators mapping individual operational output |
| `contract` | Categorical (Flag) | Operational allocation flags separating standard staff from fractional resources |
| `education` | Categorical (Ordinal) | Highest academic credentials utilized for talent qualification diagnostics |

---


