# Synchronous Forward Propagation of Commits in N parallel Git Branches

Companion site and reference dataset for the paper by Hariprasad Sudharshan, 2024.

This repository hosts the live visual companion and the synthetic reference dataset behind every figure in the paper. The paper itself is published on arXiv and ResearchGate.

**Live visual companion:** https://brettleehari.github.io/SyncForwardProp/

---

## The paper

- arXiv: _link to be added_
- ResearchGate: _link to be added_
- Main paper (PDF): https://brettleehari.github.io/SyncForwardProp/Synchronous_Forward_Propagation_Main.pdf
- Supplementary (PDF): https://brettleehari.github.io/SyncForwardProp/Synchronous_Forward_Propagation_Supplementary.pdf

---

## Dataset

`docs/propagation_events.csv` holds 500 synchronous propagation events generated at fixed seed 42. Download it from this repository or from the live site. Every figure and dashboard in the paper is rendered from this one file.

The 10 repository names are real Kubernetes-ecosystem OSS repositories (`kubernetes`, `client-go`, `apimachinery`, `kubectl`, `kustomize`, `minikube`, `dashboard`, `kops`, `kube-state-metrics`, `ingress-nginx`) used as a sample multi-repo product. The event data is synthetic. Release branches are labelled `release/W`, `release/X`, `release/Y`, `release/Z` to keep the framework version-agnostic.

Columns: `event_id`, `jira_id`, `commit_hash`, `dev_id`, `repo_id`, `source_branch`, `target_branch`, `risk_profile`, `created_at`, `merged_at`, `status`, `lead_time_hrs`, `conflict`, `review_rounds`, `notifications_sent`, `escalation_level`, `files_changed`, `lines_added`, `lines_removed`.

---

## Figures and dashboards

The site renders all figures from the dataset. The PNGs also live in `docs/`.

- Figure 1: manual cherry-pick versus synchronous propagation
- Figure 2: framework architecture
- Figure 3: sweet-spot multivariate graph
- Figures 4 to 7: four role-specific dashboards (overall, detailed, operational, repo)
- Branch-pair flow structure

---

## Open Source Validation Roadmap

The dataset is synthetic. The framework was validated on a two-year operational study, as cited in the paper. The next step is to test it against open source projects already running multiple parallel release branches with manual cherry-picking.

Five candidates fit the problem shape and publish enough data for an external researcher to measure the framework's claims:

| Project | Parallel branches | Public signal |
| --- | --- | --- |
| Linux kernel stable | LTS lines 5.4, 5.10, 5.15, 6.1, 6.6, 6.12 | Greg KH stable reports, Sasha Levin's AUTOSEL miss-rate data |
| Chromium | Milestone branches M120, M121, M122 | Public CL backport dashboards |
| Kubernetes | release-1.30, release-1.31, release-1.32 | `cherry_pick_pull.sh` plus labeled backport PRs |
| PostgreSQL | Five major versions in parallel | Open git history across `REL_15_STABLE` through `REL_17_STABLE` |
| OpenJDK | JDK 17, 21, current main | Skara bots track CSR backport status |

Three numbers fall out of public data on any of these projects:

- **Missed commit rate.** Diff fix-tagged commits on main against each release branch.
- **P95 synchronous propagation lead time.** Time between fix on main and the backported commit.
- **Conflict rate.** Count of conflict labels on backport PRs.

Suggested first study. Pick Linux kernel stable. Pull 90 days of fixes from master. Check appearance in two LTS branches. Build the same results table Section 6 of the paper shows. Compare.

Feel free to take this on. If anyone runs the analysis on one of these projects, send the numbers. The framework predicts specific outcomes. Real OSS data either confirms those numbers or shows where the model misses.

---

## Citing This Work

If you use the dataset or the framework, please cite:

```bibtex
@misc{sudharshan2024synchronous,
  author = {Hariprasad Sudharshan},
  title  = {Synchronous Forward Propagation of Commits in N parallel Git Branches},
  year   = {2024},
  note   = {Companion repository at https://github.com/brettleehari/SyncForwardProp}
}
```

---

## License

The paper text, figures, and dataset in this repository are released under CC BY 4.0. See `LICENSE` for details.

---

## Correspondence

Hariprasadsudharsan@gmail.com
