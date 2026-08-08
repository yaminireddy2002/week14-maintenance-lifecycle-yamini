# Week 14 — Maintenance and Lifecycle

**Student:** Yamini Katti  
**Project:** AI Service Maintenance and Lifecycle  
**AI Service:** Ministry RAG Summarizer

## Project Overview

This repository contains my Week 14 maintenance and lifecycle exercises.
The work demonstrates deterministic vulnerability triage, change
management, configuration-drift detection, AI asset documentation,
AIBOM development, model migration planning, governance mapping, and
controlled model retirement.

The project uses a Ministry RAG Summarizer as the common AI service
across the lifecycle exercises.

## Required Reps

- Rep 1 — Deterministic CVE triage and prediction/reflection
- Rep 2 — AI-assisted CVE triage and human comparison
- Rep 3 — Reviewable and reversible change record
- Rep 4 — Configuration drift detection with Ansible
- Rep 5 — AI behavior-producing configuration drift
- Rep 6 — Governance-grade model card
- Rep 7 — CycloneDX AIBOM and SPDX inventory view
- Rep 8 — Model deprecation migration runbook
- Rep 9 — NIST AI RMF, EU AI Act, and ISO/IEC 42001 mapping
- Rep 10 — Current regulatory-status maintenance
- Rep 11 — Model capacity and retirement
- Capstone — LIFECYCLE_PLAN.txt

## Main Artifacts

`patch_triage.py` implements deterministic CVE prioritization.

`site.yml` provides the Ansible configuration-drift exercise.

`model_card.yaml` contains the governance-grade model card.

`aibom.cdx.json` contains the CycloneDX AI Bill of Materials.

`aibom-spdx-notes.txt` provides the SPDX AI and Dataset profile view.

`model-migration-runbook.txt` documents the model migration process.

`LIFECYCLE_PLAN.txt` combines the Week 14 exercises into a single
lifecycle and governance plan.

`agent-log.txt` documents my use of AI, my interventions, tool
limitations, and areas where human accountability was retained.

`RUN_NOTES.txt` records important execution and validation notes.

## Commands Used

CVE triage:

    python3 patch_triage.py cve_feed.json

Ansible configuration dry run:

    ansible-playbook site.yml --check --diff

AIBOM JSON syntax check:

    python3 -m json.tool aibom.cdx.json

Model dependency inventory:

    grep -rn "claude-sonnet-4-20250514" .

## Validation Notes

The CVE triage script executed successfully and produced the expected
priority tiers.

The Ansible dry run detected configuration drift without an execution
failure.

The AIBOM passed JSON syntax validation. This check verifies JSON syntax
only and is not represented as full CycloneDX schema validation.

Screenshots of important execution evidence are stored in the
`Screenshots/` directory.

## AI-Honesty Statement

AI assistance was used to help organize explanations, review technical
concepts, and structure lifecycle documentation. I personally executed
the required commands, reviewed the outputs, documented tool
limitations, and retained responsibility for the submitted work.

AI did not sign risk acceptance, make the final regulatory
classification, approve model promotion, authorize production cutover,
or authorize model retirement. Those decisions remain human
responsibilities.