<p align="center">
  <img src="./assets/images/blackdagger.png" width="140" alt="BlackDagger">
</p>

<h1 align="center">BlackDagger · DevSecOps Workflows</h1>

<p align="center">
  Five verified, offline-ready engineering quality and evidence-triage templates bundled directly into <strong>BlackDagger v3</strong> (<code>3.0.0-local</code>), plus a tamper-evident audit archive of 10 legacy YAML definitions.
</p>

---

## Included Templates ([portable/index.json](portable/index.json))

| Template | Engine | What it demonstrates |
| --- | --- | --- |
| [Build durations](portable/build-durations.yaml) | Cross-edition (`jq`) | Find the shortest and longest build times in seconds. |
| [Coverage range](portable/test-coverage.yaml) | Cross-edition (`jq`) | Measure sample count plus lowest and highest test coverage percentages. |
| [Review backlog](portable/review-backlog.yaml) | Cross-edition (`jq`) | Summarize review queues, total open items, and peak queue depth. |
| [Evidence triage gate](portable/evidence-triage-gate.yaml) | Portable actions | Format a finding delta, pause for reviewer sign-off with decision notes, and record a triage artifact. |
| [Artifact audit report](portable/artifact-audit-report.yaml) | Portable actions | Normalize CI metadata, store, list, read back, and finalize an offline audit summary. |

## Try Any Template in Seconds

1. Start BlackDagger with `./bin/blackdagger start-all`.
2. Open **Library**, pick a template, and click **Use template**.
3. Validate the graph in **Editor**, click **Start**, and compare **Masked output** against the [documented expected results](../../blackdagger/docs/source/components/workflow-collections.rst).

Every copied workflow gets its own stable ID and 20-revision version history, independent of future library updates.

## Maintaining This Collection

Keep each template's ID, filename, `portable/index.json`, and SHA-256 digest in sync, then verify all 15 workspace templates from the shared parent directory:

```sh
python3 -B blackdagger/acceptance/library.py
```

Read the [workflow authoring guide](../../blackdagger/docs/source/components/blackdagger-yamls.rst) before adding or modifying templates.

## Legacy Archive ([ARCHIVE.md](ARCHIVE.md))

All **10 historical top-level YAML files** remain untouched and excluded from Portable execution. Each file is indexed with its SHA-256 digest and static compatibility check (`10/10` Classic static parse valid, `0/10` Portable valid).
