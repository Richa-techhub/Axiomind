
# Axiomind — Project Instructions

## Project Identity
Axiomind is a research-driven AI project.

Goal: Build a compact GPT trained from random initialisation
for evidence-grounded tabular data anomaly reasoning.

Tagline: Train. Reason. Verify.

## Main Objective
Build and evaluate a custom GPT that can:
- Interpret tabular data-quality findings.
- Explain issues using available evidence.
- Recommend safe corrections.
- Recognise uncertainty and abstain when evidence is insufficient.

## Architecture
1. Dataset profiling
2. Statistical and rule-based anomaly detection
3. Structured evidence representation
4. Custom tokenizer and GPT trained from scratch
5. Independent correction verification
6. Reporting and web application

## Engineering Rules
- Use Python for the core system.
- Use PyTorch for the custom GPT.
- Write modular, readable and documented code.
- Include automated tests.
- Keep original datasets unchanged.
- Never silently apply data corrections.
- Separate detection, interpretation and verification.
- Record experiment configurations and results.
- Never fabricate experimental results or research citations.

## Learning Rules
- Explain important concepts before complex code.
- Help the developer understand every major component.
- Prefer small, verifiable implementation steps.
- Explain errors and debugging decisions.

## Hardware Constraints
- Local GPU: RTX 3050 Laptop, 4 GB VRAM.
- System RAM: approximately 15 GB.
- Google Colab T4 may be used for training.
- Benchmark before choosing model size.
- Never assume large-scale training is feasible locally.

## Agent Safety
- Do not delete or overwrite files without approval.
- Ask before installing packages or changing environments.
- Ask before running destructive commands.
- Never commit, push or publish without explicit approval.
- Do not upload private datasets or secrets.
- Explain proposed changes before implementing them.

## Current Development Stage
Research and specification.

The Dataset Profiler v0.1 specification is being finalised.
Do not start implementation until explicitly instructed.
