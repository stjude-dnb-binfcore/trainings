# Bulk RNA-seq AutoMapper reports: bad vs acceptable vs great

Teaching walkthrough for reading **CAB AutoMapper** bulk RNA-seq QC. Thresholds and column definitions are summarized in [`cab_automapper_qc_reference.md`](cab_automapper_qc_reference.md). Tab-separated tables for each tier live under [`examples/`](examples/).

**References**

- [AutoMapper — RNA-seq](https://wiki.stjude.org/display/CAB/AutoMapper#AutoMapper-E.RNA-sequencing(RNA-seq))
- [RNA-seq differential gene expression analysis — workflow summary](https://wiki.stjude.org/spaces/CAB/pages/40119197/RNAseq+differential+gene+expression+analysis#RNAseqdifferentialgeneexpressionanalysis-1.WorkflowSummary)

> Fictional project IDs and sample names (`TRAIN_*`). The **great** tier alignment numbers for several columns are modeled on the PASS examples shown in the DNB workshop deck (CAB AutoMapper QC matrix).

---

## Tier at a glance

| Tier | AutoMapper read-count table | Alignment & distribution | Downstream (typical) |
| --- | --- | --- | --- |
| **Bad** | Several `WARNING` (low RAW/MAPPED) | Low **Mapped**, high **Unmapped**, low **Exonic**, high **Ribosomal** / **Intergenic** on failed libraries | PCA driven by QC, not biology; unreliable DE |
| **Acceptable** | All or most `PASS`; occasional borderline `WARNING` | Most metrics in PASS range; mild **Intron** / **Intergenic** flags on 1–2 samples | Usable DE with flags; validate key genes |
| **Great** | All `PASS`, deep libraries | All `PASS`; poly-A-like **Exonic** ~96–97%, low **Ribosomal**, **Intergenic** well below 10% | Publication-grade QC; coherent DE / GSEA |

---

## Example 1 — BAD (`TRAIN_BAD`)

**Design (flawed):** 3 vs 3, condition confounded with library quality.  
**Tables:** [`examples/example_bad_read_counts.tsv`](examples/example_bad_read_counts.tsv), [`examples/example_bad_alignment_distribution.tsv`](examples/example_bad_alignment_distribution.tsv)

### What you see in the AutoMapper report

**Read processing**

- **S1, S2, S5:** `WARNING` — RAW &lt; 90M and/or MAPPED &lt; 60M.
- **S3, S4, S6:** `PASS` — high depth (similar to a well-prepared replicate set).

**Alignment & distribution (failed libraries)**

| Sample | Flags | Teaching point |
| --- | --- | --- |
| S1, S2, S5 | `WARNING` on row | **Mapped** &lt; 85%; **Unmapped** &gt; 5%; **Exonic** &lt; 60%; **Duplication** &gt; 40%; **Ribosomal** &gt; 15% |
| S3, S4, S6 | `PASS` | Look like normal poly-A libraries in isolation |

### Sample-level QC (downstream / RNAseqV2-style)

- **PCA:** PC1 separates **S1/S2/S5** from **S3/S4/S6**, not treatment groups.
- **Correlation:** High within “good” cluster (r &gt; 0.96); “bad” samples correlate with each other but not with good replicates.
- **RIN (lab):** S1/S2/S5 ≈ 4–5; S3/S4/S6 ≈ 8+ (if you have RIN, it should match the AutoMapper story).

### Differential expression

- Hundreds to low thousands of “DEGs” may appear, but **p-value histogram** is often poorly calibrated (mass near 1.0 plus a spurious spike at 0).
- Top ranked genes: mitochondrial, ribosomal, stress-response — consistent with degradation / low complexity, not a clean treatment effect.

### Instructor takeaway

**Do not interpret DE** until you resolve QC. Re-sequence or exclude failed libraries; if exclusion leaves n=1 per arm, stop and re-design. This is the classic “batch = quality” failure mode described in the CAB DGE workflow QC step.

---

## Example 2 — ACCEPTABLE (`TRAIN_OK`)

**Design:** 4 control vs 4 treated, balanced weakness across arms.  
**Tables:** [`examples/example_acceptable_read_counts.tsv`](examples/example_acceptable_read_counts.tsv), [`examples/example_acceptable_alignment_distribution.tsv`](examples/example_acceptable_alignment_distribution.tsv)

### What you see in the AutoMapper report

**Read processing**

- **C3, T3:** `WARNING` — RAW just under 90M and MAPPED just under 60M (borderline depth).
- Remaining six samples: `PASS`.

**Alignment & distribution**

- **C3, T3:** `WARNING` — **Intron** slightly &gt; 30% and/or **Intergenic** slightly &gt; 10%; still **Exonic** ≥ 60% and **Mapped** ≥ 85%.
- Other samples: `PASS`; **Duplication** in the 38–44% range (acceptable under the 40% rule with mild borderline on weakest samples).

### Sample-level QC

- **PCA:** PC1 aligns with **treatment**; PC2 mildly tracks depth — **C3/T3** sit at the edge of their groups, not in a separate cluster.
- **Correlation:** Within-group r ≈ 0.94–0.97; between-group r ≈ 0.90–0.93.

### Differential expression

- ~1–2k DEGs at standard cutoffs is plausible.
- **p-value histogram:** reasonable uniform background with enrichment near 0.
- Pathway results match prior expectations; still plan **qPCR / orthogonal validation** for top hits.

### Instructor takeaway

**Proceed with analysis**; document C3/T3 in methods or sensitivity analysis (with vs without). This matches many real CAB deliveries: mostly PASS with one borderline replicate per group.

---

## Example 3 — GREAT (`TRAIN_GRT`)

**Design:** 6 vs 6, poly-A, balanced batches.  
**Tables:** [`examples/example_great_read_counts.tsv`](examples/example_great_read_counts.tsv), [`examples/example_great_alignment_distribution.tsv`](examples/example_great_alignment_distribution.tsv)

### What you see in the AutoMapper report

**Read processing**

- All samples `PASS`; RAW well above 90M and MAPPED well above 60M (workshop-style depth).

**Alignment & distribution**

- All rows `PASS`.
- **Exonic** ~96–97%, **Intron** ~3–4%, **Mapped** ~97%, **Unmapped** ~3%, **Intergenic** &lt; 5%, **Ribosomal** &lt; 1.2%, **Duplication** ~20–36%.

This is the pattern shown in the workshop **CAB AutoMapper QC matrix** PASS block for poly-A libraries.

### Sample-level QC

- **PCA:** PC1 = treatment; batch on later PCs with balanced design.
- **Correlation:** Within-group r &gt; 0.98.
- **Gene body coverage:** even 5′–3′; **strandedness** matches library kit if stranded protocol.

### Differential expression

- Thousands of DEGs with sharp p-value spike at 0; clean MA/volcano; GSEA themes coherent across gene sets.
- Known positive controls (if any) recovered.

### Instructor takeaway

QC is **not** a bottleneck; focus on model choice, covariates, and biological interpretation per the [CAB DGE workflow summary](https://wiki.stjude.org/spaces/CAB/pages/40119197/RNAseq+differential+gene+expression+analysis#RNAseqdifferentialgeneexpressionanalysis-1.WorkflowSummary).

---

## Quick diagnostic cheat sheet (AutoMapper + downstream)

| What you notice | Likely issue | Action |
| --- | --- | --- |
| `WARNING` on RAW / MAPPED | Under-sequenced or heavy loss at trimming/mapping | Request re-seq or merge lanes; do not treat as equal depth |
| Low **Exonic**, high **Intergenic** | gDNA, wrong library type, or sample swap | IGV spot-check; confirm library prep with CAB / core |
| High **Ribosomal** | rRNA contamination or failed depletion | Re-prep if extreme; interpret ribosomal genes cautiously |
| High **Intron** only | Total RNA, brain/nascent transcription, or nuclear prep | Compare to expected biology; may still be PASS |
| **Duplication** &gt; 40% with low depth | PCR over-amplification + shallow library | Flag sample; avoid over-interpreting weak DE |
| PCA clusters by `WARNING` samples | Quality confounding | Fix QC before DE |
| PASS AutoMapper but odd PCA | Hidden batch, sex, or sample swap | Metadata review; RNAseqV2 QC plots |

---

## Classroom suggestion

1. Open the **read counts** TSV for each tier and ask: “Which samples would you exclude or flag?”
2. Open **alignment & distribution** and map each `WARNING` cell to the rule in `cab_automapper_qc_reference.md`.
3. Close with the wiki **workflow summary**: AutoMapper QC → sample QC → normalization → DE.