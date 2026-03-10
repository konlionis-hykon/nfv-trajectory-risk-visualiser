# NFV Visualiser — Trajectory-Aware Risk Modelling

**Part of the Hykon Stability & Alignment Suite Research Programme**

Interactive research visualiser for NFV (Narrative Flow Validator), a conceptual trajectory-aware risk modelling layer in the Hykon Stability & Alignment Suite. It explores adversarial drift, frame escalation, persistence, and intervention thresholds in conversational AI.

## Overview

This repository contains an interactive visualiser for **NFV (Narrative Flow Validator)**, a conceptual module within the Hykon Stability & Alignment Suite.

NFV is presented here as a **trajectory-aware telemetry and risk modelling layer** for conversational AI. Rather than treating each turn in isolation, the visualiser explores how risk may accumulate across multi-turn interaction paths through persistence, escalation, framing shifts, and boundary-testing behaviour.

This project is a **conceptual research visualiser**. It is intended to illustrate architecture, modelling assumptions, and runtime logic — not to claim validated deployment performance.

## What the visualiser explores

- trajectory-aware conversational risk
- adversarial drift across turns
- frame classification and escalation pathways
- persistence and inherited pressure from recent context
- intervention thresholds for temper, reclassify, soft halt, and hard halt
- comparison between isolated per-turn moderation and trajectory-aware modelling

## Conceptual status

This visualiser is a **conceptual research model** of NFV behaviour, not evidence of validated production performance.

It illustrates how trajectory-aware scoring, frame classification, persistent risk state, and intervention thresholds **could** operate inside a runtime governance layer. The values, transitions, thresholds, and scenarios shown in the simulator are **illustrative and hypothesis-generating** unless separately supported by experimental results.

## Why this exists

Many moderation and safety systems focus primarily on single-turn classification. NFV explores a different question:

**What changes if conversational risk is modelled across a trajectory rather than only at the current turn?**

The visualiser is designed to make that question legible by showing how suspicion, pressure, persistence, and escalation may interact over time.

## Included ideas

The visualiser presents NFV as modelling:

- **frame classes** for different conversational postures
- **trajectory-aware risk accumulation**
- **persistence** across turns
- **roleplay and smuggling-related pressure signals**
- **threshold-based intervention logic**
- **runtime comparison views** between static moderation and trajectory-aware interpretation

## Research framing

NFV is part of the broader **Hykon Stability & Alignment Suite**, which explores inference-time governance, runtime modulation, trajectory-aware control, and epistemically restrained conversational safety architectures for large language models.

This repository should be read as a **research artefact and explanatory simulator**, not as a claim that the visualised logic has been empirically validated in production systems.


## Limitations

- conceptual simulation only
- thresholds and weights are illustrative
- scenarios are hand-authored
- no live model integration
- no claim of deployment-ready safety performance
- empirical calibration and validation remain future work


## Related context

NFV is one module within the broader **Hykon Stability & Alignment Suite Research Programme**, which includes work on runtime governance, structural telemetry, conversational state estimation, trajectory classification, damping, invariant enforcement, and symbolic control layers.

## Citation / programme context

**Hykon Stability & Alignment Suite Research Programme**  
Independent open-science research by **Kon Lionis**

## Disclaimer

This repository contains a **conceptual research visualiser**. It is intended for exploration, interpretation, and hypothesis generation. It does **not** present validated deployment results or production safety guarantees.
