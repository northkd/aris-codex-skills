# ARIS Codex Skills Collection

This repository collects the Codex-native ARIS skill package together with a
materials-research extension used in the local skill environment.

## Contents

- `skills-codex/`: the 79-skill Codex adaptation layer from
  [ARIS](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep),
  including its shared references and upstream documentation.
- `extensions/material-research-pipeline/`: an additional materials-science
  research workflow. It follows the staged ARIS workflow but is kept outside
  the upstream core package.

## Installation

Install an individual skill with the Skills CLI:

```bash
npx skills add northkd/aris-codex-skills --skill <skill-name>
```

For the upstream project's managed Codex installation and update workflow, see
[`skills-codex/README.md`](skills-codex/README.md).

## Provenance

The ARIS Codex package was collected from a local ARIS installation on
2026-07-22. The upstream project and its MIT license remain authoritative.
See [`NOTICE.md`](NOTICE.md) for attribution and scope details.
