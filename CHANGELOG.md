# Changelog

All notable changes to this artefact are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [0.2.0] - 2026-08-17

### Changed
- **Licensing: split from MIT-only to MIT (software) plus CC-BY-4.0 (written
  work and data).** The harness, instrument, and landing page remain MIT; the
  report, recorded results, authored sidecars, and synthetic model are now
  CC-BY-4.0, which is the appropriate instrument for non-code research output
  and states the attribution expectation explicitly. Third-party material is
  unaffected: the Apollo excerpt stays MPL-2.0 (Airbus). The 0.1.0 MIT grant is
  irrevocable for material already distributed under it; this split applies from
  0.2.0 onward and withdraws no permission previously given. Agreed by all three
  copyright holders.
- De-anonymised the artefact following acceptance of the companion paper at
  MODELS 2026 (NIER track, doi:10.1145/3822455.3838783): authorship, copyright,
  citation metadata, and contact channel now name the authors.
- Rewrote the landing-page self-containment CI check to separate assets from
  navigation: `src` must still be entirely local (no CDN scripts, fonts, or
  trackers), while `href` additionally permits the DOI resolver and canonical
  licence deeds.

### Removed
- Anonymity tripwire step in `.github/workflows/validate.yml`, which enforced
  the double-blind constraint that no longer applies. The secrets/leak-sentinel
  scan is retained.

### Added
- `requirements.txt`: pinned harness dependencies (anthropic, PyYAML) for
  replicable re-runs (RR-R-01).
- `ETHICS.md`: responsible-use / dual-use statement (RR-R-06).
- Run-provenance envelope in `harness/run_probe.py` (harness version, UTC
  timestamp, parameters, and the served model versions the API actually ran)
  plus a "Run provenance" section in `RESULTS.md` (RR-R-02).
- `docs/ZENODO.md`: procedure for depositing the artefact on Zenodo to obtain a
  DOI of its own, distinct from the companion paper's, so the harness and
  results are independently citable. Includes the warning that the existing
  `v0.1.0` tag points at the anonymised commit and must not be deposited.
- `identifiers:` placeholder and `repository-code` / `url` fields in
  `CITATION.cff`, ready for the Zenodo concept DOI.
- Statement of scope ("Status of this work") in `report/REPORT.md`, with
  matching notices in `README.md`, `RESULTS.md`, and the landing page, marking
  these as initial findings and describing the full susceptibility probe still
  being designed.
- Landing page: NASA launch photograph, per-cell ungrounded-rate chart,
  capability-inversion slope plot, cross-family judge robustness figures, and a
  copyable BibTeX citation block.

## [0.1.0] - 2026-06-10

First public release of the consumption probe, the companion artefact to the
MODELS 2026 NIER-track paper.

### Added
- Probe instrument: 15 derivation-style questions with ground-truth keys and scoring
  rubric (`probes.json`).
- Substrates: verbatim Apollo 11 SysML v2 excerpt (MPL-2.0, Airbus), a hand-authored
  epistemic-adequacy sidecar, and a fictional out-of-distribution control vehicle
  (`substrate/`).
- Reproducible harness: probe runner, cross-family judge recheck, and substrate builder
  (`harness/`).
- Results: raw per-question responses and verdicts, and the cross-family judge recheck
  (`results/`).
- Write-ups: scored analysis (`RESULTS.md`) and the full technical report
  (`report/REPORT.md`), hardened through two adversarial review rounds.
