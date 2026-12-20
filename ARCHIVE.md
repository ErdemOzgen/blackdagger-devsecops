# DevSecOps historical inventory

The following 10 legacy Classic files are archived unchanged under `legacy-archive/` for source history. Each file was inspected statically with both the Classic parser (`internal/dag.LoadWithoutEval`, no expansion or execution) and the Portable validator (`blackdagger validate`). No legacy workflow was executed or activated. For v3-compatible offline Go, Java, JS, Python, and SCA/SAST triage playbooks, choose one of the [maintained portable examples](README.md).

Summary: **10 of 10** parse cleanly in Classic (`command` and `subworkflow` executors); **0 of 10** validate in Portable (7 `YAML:document`, 3 `FIELD:name`). All 10 require host package managers, Docker, or external scanner binaries; offline Portable v3 quality-gate equivalents now ship under `portable/`.

| Archived file (`legacy-archive/`) | SHA-256 | Steps | Classic static | Portable static | Compatibility & security decision |
| --- | --- | ---: | --- | --- | --- |
| `devsecops-1-env-setup-arch.yaml` | `9611a3975b5e001d7af0c41128d627b93116a76c93e2e96a03d9b7ec7d6c9741` | 5 | Valid (`command`) | Rejected (`FIELD:name`) | Excluded · Classic host provisioning (`pacman`, Docker, toolchains); missing `name:` |
| `devsecops-1-environment-setup.yaml` | `6039e20af3cfeb43b683412e550518db0c8cb4e43a1c1aedbb21987268a7e8e2` | 5 | Valid (`command`) | Rejected (`FIELD:name`) | Excluded · Classic host provisioning (`apt`, `curl`, Docker); missing `name:` |
| `devsecops-2-install-devsecops-tools.yaml` | `b409742f6d6e63a601ad3cb7d5225047c8e625df9630b4592af8d3bfbdc84f28` | 23 | Valid (`command`) | Rejected (`YAML:document`) | Excluded · Classic remote tool installer (`apt`/`go`/`pip`/`npm`/`git`); requires network & host privileges |
| `devsecops-atomic-snyk.yaml` | `062ef7522223708a5f7eb8903a141f176698e7d38b4c65a645c4e581ad7ad25e` | 2 | Valid (`command`) | Rejected (`YAML:document`) | Excluded · Classic Snyk CLI wrapper; import SARIF/JSON evidence offline in Management instead |
| `devsecops-atomic-sonarqube-maven.yaml` | `034716397d30135cb6cff9371d7634c51a66a29bff47d7f47f0e5fb08f3434d9` | 1 | Valid (`command`) | Rejected (`YAML:document`) | Excluded · Classic Maven/SonarQube CLI wrapper; requires external toolchain and server |
| `devsecops-atomic-sonarqube-other.yaml` | `9985979d6e023f8fafb4d0ef2e8ef2b4631061505a331e3ba9b697b5a7160244` | 1 | Valid (`command`) | Rejected (`FIELD:name`) | Excluded · Classic Docker `sonar-scanner` wrapper; missing `name:` and requires Docker |
| `devsecops-go-playbook.yaml` | `40f1661804f2537c3d1649149bbf70870b81ed7f4f67920a4cb9d1172fd647b5` | 8 | Valid (`command`, `subworkflow`) | Rejected (`YAML:document`) | Excluded · Classic Go SAST/SCA playbook (`gosec`, `snyk`, subworkflows) |
| `devsecops-java-playbook.yaml` | `286ee14722fa56aaaaea4c5bac43a01da46059bf987edb51d63d156e5a071fa8` | 6 | Valid (`command`, `subworkflow`) | Rejected (`YAML:document`) | Excluded · Classic Java SAST/SCA playbook (`snyk`, subworkflows) |
| `devsecops-js-playbook.yaml` | `687dd2140ffa3ea34eb563be1a8216c6ca578b2f2f9b686b5521923d12f2ef0d` | 8 | Valid (`command`, `subworkflow`) | Rejected (`YAML:document`) | Excluded · Classic JS SAST/SCA playbook (`snyk`, subworkflows) |
| `devsecops-python-playbook.yaml` | `049a08913422af9628737634f89100a021d08346d90dece4de7f2f1d87177d0d` | 8 | Valid (`command`, `subworkflow`) | Rejected (`YAML:document`) | Excluded · Classic Python SAST/SCA playbook (`bandit`, `snyk`, subworkflows) |
