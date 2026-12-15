# Synthetic AutoMapper QC tables (teaching)

These tab-separated files mirror the **two main QC tables** in CAB AutoMapper bulk RNA-seq reports:

1. **Read counts** — `Status`, `RAW`, `TRIMMED`, `MAPPED`, `UNMAPPED`
2. **Alignment and distribution** — `RATE (%)` columns with per-sample `PASS` / `WARNING`

Use them with `../rnaseq_report_examples.md` and `../cab_automapper_qc_reference.md`.

| Tier | Read counts | Alignment distribution |
| --- | --- | --- |
| Bad | `example_bad_read_counts.tsv` | `example_bad_alignment_distribution.tsv` |
| Acceptable | `example_acceptable_read_counts.tsv` | `example_acceptable_alignment_distribution.tsv` |
| Great | `example_great_read_counts.tsv` | `example_great_alignment_distribution.tsv` |