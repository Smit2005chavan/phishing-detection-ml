# Phishing Website Detection — ML System Design

**Project focus:** Defensive phishing website classification research.

An academic project proposal and system-design outline for detecting phishing websites using machine-learning techniques and URL/domain-related signals.

## Problem

Phishing websites imitate legitimate services to trick visitors into disclosing credentials, financial details, or other sensitive information. This project explores how machine learning can support the classification of a website or URL as **phishing** or **legitimate**.

## Proposed detection signals

| Feature family | Examples |
|---|---|
| URL structure | URL length, IP-address use, suspicious characters and patterns |
| Domain metadata | Domain age, registration duration, registrar information |
| Reputation | Public threat-intelligence and blacklist signals |
| Page structure | HTML structure, scripts, and form-related indicators |

Potential data sources listed during project planning include PhishTank, OpenPhish, VirusTotal, and publicly available academic datasets. Review each provider's terms and access requirements before collecting data.

## Proposed workflow

1. Identify and document suitable, permitted datasets.
2. Clean and validate records, labels, and feature values.
3. Extract URL and domain features.
4. Train and compare baseline classifiers such as Decision Tree and Random Forest.
5. Evaluate using accuracy, precision, recall, F1-score, and false-positive analysis.
6. Assess inference latency and document limitations before considering deployment.

## Evaluation goals

The original project specification sets a target accuracy of 90% and a sub-second prediction-time goal. These are **design targets**, not reported achieved results. Any performance claim should be accompanied by the dataset version, split strategy, class distribution, and measured metrics.

## Technology direction

**Python** · **Pandas** · **Scikit-learn** · **URL/domain feature engineering** · **Threat-intelligence data**

## Responsible use

- Use datasets and services only within their licences and terms.
- Do not visit or interact with suspicious live sites unnecessarily.
- Do not submit real credentials to test pages.
- Treat automated classifications as risk signals, not definitive proof.
- Review false positives carefully before blocking or taking action.

## Project status

This repository's documented material describes the problem, candidate features, requirements, and proposed evaluation. Consult the source files for the implementation status; this README does not claim that every proposed feature or real-time integration is implemented.

---

Project by [Smit Chavan](https://github.com/Smit2005chavan).


## Related implementation experiments

The following repositories contain related academic work on phishing datasets, URL features, and model evaluation. They are separate experiments with their own data and setup; use each README for its specific methodology and limitations.

- [Phishing Dataset Preparation & Validation — Experiment 02](https://github.com/Smit2005chavan/mlcs-experiment-2)
- [Phishing URL Feature Engineering & Analysis — Experiment 04](https://github.com/Smit2005chavan/mlcs-experiment-4)
- [Phishing Detection Model Benchmark — Experiment 05](https://github.com/Smit2005chavan/mlcs-experiment-5)
- [Malicious URL Detection Pipeline — Experiment 07](https://github.com/Smit2005chavan/mlcs-experiment-7)
