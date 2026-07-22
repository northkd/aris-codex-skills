---
name: "material-research-pipeline"
description: "Material Research Pipeline for auto-research-for-material. Use when the user wants materials science research automation, quest setup, literature indexing, dry-run/sandbox compute planning, claim audits, report drafting, or an end-to-end material research workflow."
---

# Material Research Pipeline

Automated materials science research workflow orchestration skill.

## Purpose

Orchestrate the full materials science research pipeline from a research question or paper to results, claims, and paper drafts. This is the **main entry point** skill for `auto-research-for-material`.

## Supported Agent Environments

| Environment | Skill Installation Path |
|-------------|------------------------|
| Claude Code | `.claude/skills/material-research-pipeline/` |
| Codex | `~/.codex/skills/material-research-pipeline/` |
| OpenCode | `~/.config/opencode/skills/material-research-pipeline/` |

Install with: `bash scripts/install_skills.sh [--target claude|codex|opencode]`

## Trigger Keywords

Use when the user says any of:
- "材料科研", "material research", "auto research"
- "固态电池", "solid electrolyte", "solid-state battery"
- "第一性原理", "DFT", "first-principles"
- "材料机器学习", "MLIP", "materials ML"
- "开始研究", "start research", "quest"

## Workflow Stages

The pipeline follows ARIS-style staged research:

### Stage 0: Quest Initialization
Run `armaterial init <quest-dir>` to create the quest workspace with template files.

### Stage 1: Literature Review
- Search literature sources (arXiv, Crossref, Semantic Scholar, OpenAlex)
- Parse papers with MinerU (when available)
- Generate non-OA request queue for paywalled papers
- Write findings to `literature/` directory

### Stage 2: Idea Discovery
- Analyze literature gaps
- Generate candidate research hypotheses
- Rank by novelty, feasibility, and impact
- Write ideas to `findings.md`

### Stage 3: Experiment Planning
- Design computational experiments
- Specify DFT/VASP/QE input parameters (when applicable)
- Define ML training protocols (when applicable)
- Write plan to `plan.md`

### Stage 4: Experiment Execution
- Generate input files and run scripts
- Execute in dry-run mode first
- User confirms before expensive compute
- Log all outputs to `experiments/` and `logs/`

### Stage 5: Result Analysis
- Parse simulation outputs
- Generate figures and tables
- Compare against baselines
- Write results to `results/`

### Stage 6: Claim Verification
- Map results to claims
- Check unit consistency, convergence, fitting ranges
- Flag unsupported claims
- Write to `reviews/`

### Stage 7: Paper Writing
- Generate paper outline
- Draft sections
- Compile references
- Write to `paper/`

## Quest Directory Structure

```
quests/<quest-id>/
├── brief.md           # Research brief (what, why, how)
├── plan.md            # Detailed research plan
├── status.md          # Current phase and blockers
├── findings.md        # Key findings and observations
├── progress.md        # Session log
├── literature/        # Papers, metadata, non-OA queue
├── experiments/       # Input files, scripts, outputs
├── results/           # Parsed results, figures, tables
├── reviews/           # Self-review and claim verification
├── paper/             # Paper drafts
└── logs/              # Execution logs
```

## Configuration

Copy example configs before use:
```bash
cp config/models.example.yaml config/models.yaml
cp config/literature.example.yaml config/literature.yaml
cp config/compute.example.yaml config/compute.yaml
cp config/safety.example.yaml config/safety.yaml
```

## Safety Rules

- **Always** dry-run expensive computations first
- **Never** submit HPC/VASP/GPU jobs without user confirmation
- **Always** log all commands and outputs
- **Never** delete or overwrite experiment results

## Version

V1.0 — Stable: installable, 7 CLI groups, 3 beta cases, all dry-run/sandbox by default.

### Capabilities

- CLI: init, quest, literature, compute, audit, write, beta
- Quest: state management, cross-agent handoff
- Literature: paper index, search, export, BibTeX
- Compute: dry-run (VASP/QE/LAMMPS), backends (Slurm/VASP remote/MLIP)
- Audit: result-to-claim, experiment audit, citation audit
- Write: report, paper draft, BibTeX, figures
- Beta: 3 end-to-end cases (solid electrolyte, DFT, MLIP)
