# One Repository, Two Manifests --- data release

Data supporting *One Repository, Two Manifests: A Repository-Scale Measurement of Automatically Detected Coverage Asymmetry*.

This archive contains **data only**. The analysis programs are available from the corresponding author on reasonable request. They are not needed to check the paper's central claim: `grammar/rules.csv` is the frozen grammar every estimate is conditional on, and `audit/detections.csv.gz` records every detection with the rule that produced it and the line it was read from, so any rate can be recomputed and any detection checked against its source line without running anything.

## Start here

| If you want to | Open |
| --- | --- |
| see what the extractor can detect at all | `grammar/rules.csv` (4 KB, uncompressed on purpose) |
| check a detection against its source line | `audit/detections.csv.gz` |
| recompute a headline rate | `analysis/pair_profiles.json.gz` |
| see how the corpus was reduced | `frame/attrition.csv` |

## Files

### grammar --- the frozen extraction rules

- **`grammar/rules.csv`** (4 KB) --- The extraction grammar. Every rule the extractor can fire, with its pattern, plus the normalization table two commands are compared under. Every estimate in the paper is conditional on this file.

### audit --- every detection, traceable

- **`audit/detections.csv.gz`** (2.2 MB) --- One row per detected claim: repository, commit, file, slot, normalized value, the rule that fired, the line number, and the source line. This is the audit trail; Table 7 of the paper is a random sample of it.
- **`audit/faithfulness.json`** (380 bytes) --- How much of the trail is checkable: the share of detections carrying a source span, and the share whose value appears in the line cited.

### frame --- sampling and attrition

- **`frame/manifest_index.csv.gz`** (667 KB) --- Every repository found to carry a manifest, with the commit and blob identifiers of each document.
- **`frame/attrition.csv`** (371 bytes) --- The exclusion record: how many repositories each filter removed. Figure 1 is drawn from this.
- **`frame/provenance.json`** (2 KB) --- Scan parameters: window, seed, stopping rule, request counts.
- **`frame/sample_provenance.json`** (3 KB) --- Coordination-strategy counts under both denominators (RQ1).

### corpus --- the analyzed documents

- **`corpus/classified.jsonl.gz`** (42 KB) --- Coordination strategy assigned to each co-resident pair (RQ1).
- **`corpus/analysed_cohort.txt`** (17 KB) --- The repositories the earlier analyses had seen, frozen before the scan extension. Everything absent from it is the never-analyzed cohort.

### analysis --- per-pair results

- **`analysis/pair_profiles.json.gz`** (82 KB) --- Per-pair coverage profile: slots each document answers, one-sided slots, asymmetry index, tier gaps. The RQ2 rates are counts over this.
- **`analysis/ground_truth.jsonl.gz`** (183 KB) --- Repository evidence collected for each pair: lockfiles, package scripts, Make targets, Python configuration, CI steps (RQ3).
- **`analysis/slot_table.csv`** (1022 bytes) --- Per-slot coverage over the closed space (Table 2).
- **`analysis/asymmetry_pairs.csv`** (43 KB) --- Per-pair asymmetry index and slot counts.
- **`analysis/missingness.csv`** (598 bytes) --- Why each unanswered slot is unanswered, per slot (Table 3).
- **`analysis/missingness_cells.csv.gz`** (80 KB) --- The same coding at the level of individual (pair, slot) cells.
- **`analysis/impact.csv`** (2 KB) --- Repository corroboration of one-sided command slots (Figure 3).
- **`analysis/impact.json`** (9 KB) --- The same, with the recovery-source breakdown.

### validation --- replication, robustness, sensitivity

- **`validation/confirm.json`** (3 KB) --- Every headline rate on the previously-seen and never-analyzed cohorts, and the directional hypothesis by cohort (Figure 4).
- **`validation/robustness.csv`** (6 KB) --- The specification sweep: every headline quantity under every alternative specification (Table 6).
- **`validation/robustness.json`** (12 KB) --- The same, with axis metadata.
- **`validation/heterogeneity.csv`** (8 KB) --- Nine pre-specified moderators, with shrunk and adjusted estimates.
- **`validation/heterogeneity.json`** (26 KB) --- The same, with between-group variance estimates.
- **`validation/inclusion.json`** (8 KB) --- Stability of the estimates against the stopping point (Table 5), and the shortfall bound.
- **`validation/nonresponse.json`** (2 KB) --- Who the frame missed, and how far they would have to differ.
- **`validation/models.json`** (4 KB) --- Length-adjusted, owner-clustered model fits.
- **`validation/temporal.json`** (3 KB) --- Commit-history analysis: introduction order, co-maintenance, and the asymmetry stratified by synchronization state (Table 8).
- **`validation/temporal_pairs.csv`** (25 KB) --- Per-pair commit-history summary behind that analysis.

## Not included

This is the core release. It carries everything needed to check a detection, recompute a reported rate, or audit the grammar. It omits the raw document text and the frame listings, which are twenty times the size and are needed only to re-run the extraction itself. Every omitted document is identified exactly by repository, commit, and blob identifier in `frame/manifest_index.csv.gz`, so it can be re-fetched from the repository it came from. The full release is available from the corresponding author on reasonable request.

- `frame/candidates.txt` --- The sampling frame: every repository with public activity in the 168-hour window, in the fixed permuted scan order.
- `frame/scanned.txt` --- The prefix of the frame actually scanned before the stopping rule.
- `corpus/manifests.jsonl` --- The retrieved manifest documents.
- `corpus/study_sample.jsonl` --- The analyzed corpus: one record per independent pair, with repository metadata, normalized document text, and cohort labels.
- `corpus/harmonized.jsonl` --- Per-pair harmonization records used by the follow-up design.

## Deliberately not published

- `main4501_backup/, pilot_backup/` --- artifacts of earlier, superseded scans; publishing them would put numbers that are not the paper's beside numbers that are
- `working sheets for a human-coding path` --- the study deliberately does not take it, and says so in its construct-validity section; the sheets are kept for possible follow-up work and are not part of any result reported here
- `*.log` --- pipeline logs, which record run mechanics rather than results

## Compression

Files over a few megabytes are gzipped. Every one can be read in place: `gzip -dc audit/detections.csv.gz | head`, or in Python `gzip.open(path, 'rt', encoding='utf-8')`. `grammar/rules.csv` is left uncompressed so it can be read without downloading anything.

## Integrity

`SHA256SUMS.txt` lists a checksum for every file. Verify with `sha256sum -c SHA256SUMS.txt`.

## Provenance and reuse

The documents were retrieved from public GitHub repositories. Each record carries its repository, commit, and blob identifier, so any item can be traced to its source. Content remains under the license of the repository it came from; the compiled dataset, the derived analysis files, and this description are released under CC BY 4.0.

## Citation

```
[citation to be inserted on acceptance]
```
