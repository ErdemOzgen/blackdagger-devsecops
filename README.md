<p align="center">
  <img src="./assets/images/blackdagger.png" width="140" alt="BlackDagger">
</p>

<h1 align="center">BlackDagger · DevSecOps Workflows</h1>

<p align="center">
  Ten verified, offline-ready engineering quality, SAST/SCA triage, and language playbook templates bundled directly into <strong>BlackDagger v3</strong> (<code>3.0.0-local</code>), plus 10 archived legacy Classic YAML definitions under <code>legacy-archive/</code>.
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
| [Go quality playbook](portable/go-quality-playbook.yaml) | Portable actions | Evaluate offline Go check counts and module metadata, pause for human sign-off, and archive the gate artifact. |
| [Java quality playbook](portable/java-quality-playbook.yaml) | Portable actions | Normalize Maven/Java metrics, render a quality brief, and verify round-trip artifact storage. |
| [JS quality playbook](portable/js-quality-playbook.yaml) | Portable actions | Count JS/Node audit checks, persist gate state, log via custom wrapper, and emit a verified result. |
| [Python quality playbook](portable/python-quality-playbook.yaml) | Portable actions | Extract Python SAST/lint counts, render a triage summary, pause for human approval, and archive the decision. |
| [SCA & SAST gate report](portable/sca-sast-gate-report.yaml) | Portable actions | Combine offline SCA and SAST finding totals, archive the consolidated report, and list stored artifacts. |

## Try Any Template in Seconds

1. Start BlackDagger with `./bin/blackdagger start-all`.
2. Open **Library → DevSecOps**, pick any template, and click **Use template**.
3. Validate the graph in **Editor**, click **Start**, and compare **Masked output** against the [documented expected results](../../blackdagger/docs/source/components/workflow-collections.rst).

Every copied workflow receives its own stable ID and 20-revision version history, independent of future library updates.

## Maintaining This Collection

Keep each template's ID, filename, `portable/index.json`, and SHA-256 digest in sync, then verify all 30 workspace templates from the shared parent directory:

```sh
python3 -B blackdagger/acceptance/library.py
```

Read the [workflow authoring guide](../../blackdagger/docs/source/components/blackdagger-yamls.rst) before adding or modifying templates.

## Legacy Archive ([ARCHIVE.md](ARCHIVE.md))

All **10 historical Classic YAML files** are archived untouched under `legacy-archive/` with SHA-256 digests and static compatibility checks (`10/10` Classic static parse valid, `0/10` Portable valid). Offline Portable v3 playbook equivalents ship in the table above.
