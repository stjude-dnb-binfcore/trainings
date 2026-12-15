# CAB AutoMapper bulk RNA-seq report — QC reference

Training reference aligned with the **CAB AutoMapper RNA-seq** deliverables and the DNB workshop (*StJude-RNA-Sequencing-and-QC-metrics*, 2026-12-09). Official pipeline documentation:

- [AutoMapper — E. RNA-sequencing (RNA-seq)](https://wiki.stjude.org/display/CAB/AutoMapper#AutoMapper-E.RNA-sequencing(RNA-seq))
- [RNA-seq differential gene expression analysis — workflow summary](https://wiki.stjude.org/spaces/CAB/pages/40119197/RNAseq+differential+gene+expression+analysis#RNAseqdifferentialgeneexpressionanalysis-1.WorkflowSummary)

Downstream QC and DE are often explored in CAB’s [R Shiny apps](http://ibex.stjude.org/) (e.g. RNAseqV2).

> **Note:** Sample tables in `examples/` are **fictional** teaching examples. They mimic AutoMapper report layout and CAB PASS/WARNING rules; they are not copied from a real project.

---

## 1. What the AutoMapper report contains (alignment / QC)

### Read processing summary

| Field | Meaning |
| --- | --- |
| **RAW** | Reads in the original FASTQs |
| **TRIMMED** | Reads after adapter trimming (`trim-galore`) |
| **MAPPED** | Uniquely + multi-mapped reads (excluding reads mapped to too many loci) |
| **UNMAPPED** | Reads unmapped (mismatches, too short, other) |
| **Status** | **PASS** or **WARNING** per sample |

**Read-count rules (AutoMapper QC matrix):**

| Status | Raw reads | Mapped reads |
| --- | --- | --- |
| **PASS** | ≥ 90,000,000 | ≥ 60,000,000 |
| **WARNING** | &lt; 90,000,000 | &lt; 60,000,000 |

Counts are **total reads** (not millions). Interpret depth together with library type (poly-A vs total RNA) and study design.

### Read alignment and distribution (`RATE (%)`)

Typical column order in the report:

**Exonic · Intron · Mapped · Unmapped · Duplication · Coding · Intergenic · Ribosomal · UTR**

**AutoMapper PASS / WARNING cutoffs:**

| Metric | WARNING if | PASS if |
| --- | --- | --- |
| Mapped | &lt; 85% | ≥ 85% |
| Unmapped | &gt; 5% | ≤ 5% |
| Duplication | &gt; 40% | ≤ 40% |
| Exonic | &lt; 60% | ≥ 60% |
| Intron | &gt; 30% | ≤ 30% |
| Intergenic | &gt; 10% | ≤ 10% |
| Ribosomal | &gt; 15% | ≤ 15% |

**Biological context (poly-A selected libraries)** — from CAB guidance:

- Majority of reads should fall in **exons**.
- **Exonic** reads: about **60–90%** (typical).
- **Intronic** reads: up to **~30%** (higher for total RNA or tissues with high nascent transcription).
- **Intergenic** reads: **&lt; 10%**; elevated intergenic signal can suggest gDNA contamination (often visible in IGV).

**In-lab RNA quality (not in the AutoMapper table, but essential):**

| RIN | Interpretation |
| --- | --- |
| ~1 | Poor (“trash”) |
| ~7 | Acceptable |
| ~10 | High |

Since **Nov 22, 2020**, RNA-seq BAMs have PCR duplicates marked with **GATK** after **STAR** alignment.

---

## 2. How this relates to downstream DGE workflow

After CAB preprocessing, investigators typically:

1. **QC samples** — read AutoMapper matrices; check sample identity, sex markers if relevant; PCA / correlation on normalized counts (e.g. in RNAseqV2).
2. **Normalize and model** — per workflow on the wiki and app documentation.
3. **Differential expression** — interpret histograms of p-values, MA/volcano plots, and pathway results in light of **library QC**, not in isolation.

If **technical variation** (depth, degradation, batch) separates samples on PC1 more than biology, treat DE results with caution until QC is resolved.

---

## 3. Files in this folder

| File | Purpose |
| --- | --- |
| `rnaseq_report_examples.md` | Narrative walkthrough: **bad** vs **acceptable** vs **great** projects |
| `examples/example_*_read_counts.tsv` | Synthetic **read processing** tables |
| `examples/example_*_alignment_distribution.tsv` | Synthetic **alignment & distribution** tables |
| `cab_automapper_qc_reference.md` | This threshold / glossary sheet |

See `examples/README.md` for how to use the TSV files in class.