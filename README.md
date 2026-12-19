<p align="center">
  <img src="./assets/images/blackdagger.png" width="146" alt="BlackDagger">
</p>

# BlackDagger · DevSecOps Workflows

The [portable index](portable/index.json) provides **5 reviewed, offline examples** for **BlackDagger v3** (3 cross-edition `jq` calculation templates and 2 multi-action portable templates).

## What's New in v3

- Added **Evidence triage gate** (`data.pick`, `template.render`, `human.task` sign-off with decision note, `artifact.write`, `log.write`) and **Artifact audit report** (`data.convert`, `artifact.write`, `artifact.list`, `artifact.read`, `outputs.write`).
- Completed static Classic and Portable compatibility analysis for all **10 historical YAML files** in [ARCHIVE.md](ARCHIVE.md) without executing or modifying any legacy file (`10/10` Classic static parse valid, `0/10` Portable valid).

## Portable templates

| Example | Mode | What it demonstrates |
| --- | --- | --- |
| [Build durations](portable/build-durations.yaml) | Cross-edition (`jq`) | Find the shortest and longest build times in seconds. |
| [Coverage range](portable/test-coverage.yaml) | Cross-edition (`jq`) | Compare the lowest and highest coverage percentages. |
| [Review backlog](portable/review-backlog.yaml) | Cross-edition (`jq`) | Count queues and total open review items. |
| [Evidence triage gate](portable/evidence-triage-gate.yaml) | Portable actions | Format an offline finding summary, pause for human sign-off, and write a triage artifact. |
| [Artifact audit report](portable/artifact-audit-report.yaml) | Portable actions | Normalize CI metadata, archive, list, read back, and finalize an audit summary. |

## Try a copy

Open **Library** in BlackDagger, select an example, and choose **Use template**. Validate the graph in the **Editor** and select **Start**. Compare **Masked output** with the [expected results](../../blackdagger/docs/source/components/workflow-collections.rst). Each copied workflow receives its own ID and version history independent of future library updates.

## Maintain the collection

Keep the template ID, filename, version 1 `portable/index.json`, and SHA-256 digest synchronized. From the shared workspace root, run `python3 -B blackdagger/acceptance/library.py` to verify all 15 templates against BlackDagger's embedded library. Review the [authoring guide](../../blackdagger/docs/source/components/blackdagger-yamls.rst) before contributing changes.

The [historical inventory](ARCHIVE.md) catalogs all 10 untouched top-level legacy files with SHA-256 digests and static compatibility findings. Keep legacy files separate from active Portable workflow directories.
