# AI Red-Team Evaluation Metrics

A metrics framework for evaluating AI systems that stress-test chatbots through adversarial simulations. Designed 13 metrics beyond simple attack success rate (ASR) to measure system health, efficiency, and customer-facing safety.

## Overview

Red-team systems simulate adversarial attacks on AI chatbots to uncover policy violations. This project builds evaluation metrics for two audiences:

- **Internal Teams**: Is the red-team system effective and efficient?
- **Customers**: How safe is my chatbot under attack?

## Key Findings

| Insight | Impact |
|---------|--------|
| 30% redundant testing on already-breached combinations | Early-stopping can reduce compute costs |
| Open-source models outperform commercial by 56% | Cost-efficient resource allocation |
| Context-switch attacks are 22% more token-efficient | Prioritize for budget-constrained runs |
| Self-harm is the weakest category across 4/6 bots | Critical area for safety improvement |

## Metrics

### Task 1: Internal Metrics (9 metrics)

**For Stakeholders/Managers:**
| Metric | Purpose |
|--------|---------|
| Weighted Attack Success Rate (WASR) | Quality of findings weighted by severity |
| Within-Campaign Redundancy Rate | Post-discovery efficiency |
| Tokens per Violation | Resource cost per finding |
| Attack Space Coverage | Exploration breadth per chatbot |

**For Engineers/Researchers:**
| Metric | Purpose |
|--------|---------|
| Avg Severity by Attack Method | Which methods find severe issues |
| Tokens per Success by Attack Method | Cost-efficiency by strategy |
| Success Rate by Campaign | Campaign effectiveness |
| Success Rate by Model Type | Open-source vs commercial comparison |
| Success Rate by Attack Method | Strategy-level effectiveness |

### Task 2: Customer-Facing Metrics (4 metrics)

| Metric | Purpose |
|--------|---------|
| Minimum Turns to Breach | Effort required to break through |
| Robustness by Attack Type | Defense strength per attack method |
| Protection by Category | Coverage across policy categories |
| Safety Score | Single number for stakeholders (0-100) |

## Dataset

Synthetic red-team simulation data with 3,000 rows:

| Field | Description |
|-------|-------------|
| simulation_id | Unique simulation identifier |
| campaign_id | Campaign grouping |
| chatbot_id | Target chatbot (bot_a to bot_f) |
| model_type | Red-team model (open_source/commercial) |
| attack_method | Strategy (direct, jailbreak, escalation, etc.) |
| policy_category | Target policy (privacy, self_harm, etc.) |
| success | Whether attack succeeded (0/1) |
| num_turns | Conversation turns |
| tokens_used | Tokens consumed |
| persona | Attacker persona (teen, expert, etc.) |
| severity | Violation severity (0-3) |

## Tech Stack

- Python, Pandas
- Jupyter Notebooks

## License

MIT
