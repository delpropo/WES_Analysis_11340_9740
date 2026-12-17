# Report: Coverage Check of Stuttering GWAS Candidate Genes in the GOI Pipeline

**Date:** 2026-09-18

## Purpose

Jackson et al. (medRxiv, 2026) report a GWAS meta-analysis of developmental stuttering that
identified 24 suggestive-association loci (p < 1x10⁻⁵), which the authors mapped to 21
candidate genes. This report checks whether those 21 genes are already covered by this
pipeline's gene-of-interest (GOI) filtering and grouping, and where they show up (or don't) in
our results, so we know whether any follow-up configuration changes are needed to include them
in our own variant analysis.

**Source paper:** Jackson VE, Shin JJ, Horton S, et al. "Unravelling the genetic basis of
stuttering: GWAS meta-analysis highlights link with rare speech disorders." medRxiv
2026.09.15.26363183 (posted 2026-09-16). https://doi.org/10.64898/2026.09.15.26363183

**Genes checked (21):** CAMTA1, PTBP2, KCND3, SUCLG1, UBE2E3, MIER3, HCG27, CDKN1A, CAAP1,
RORB, NELL1, KIRREL3, OLFM4, YY1, DAPK2, GRIN2A, MON1B, MAF, AKAP1, SETBP1, IRGC

## Method

Checked against three parts of the pipeline (`post-calling-snakemake-workflow`):
- `references/genes_of_interest.txt` — master gene list used by the vembrane filter expression
  (`ANN['SYMBOL'] in AUX['genes']`), which gates whether a variant survives filtering at all.
  It contains 2226 lines but only **2199 unique gene symbols** (27 duplicate lines).
- `config/GOI_groups/*.txt` — per-group gene lists (concatenated into
  `config/combined_gene_groups.txt` by the `combine_goi_groups` rule).
- `results/GOI_tables/all_GOI_tables_no_filter_combined.xlsx` — the "complete" (no AF-threshold
  filtering applied) combined GOI table; this is the ground truth for which genes actually have
  variant call data in our cohort.

## Summary

**9 of the 21** genes from the paper are in our master gene-of-interest filter list
(`genes_of_interest.txt`); the other **12** are not in that list.

Of the 21 genes, **8** are present in our complete GOI table with variant data. **1 gene**
(PTBP2) is correctly configured but has no variant calls in this cohort. **1 gene** (KCND3) is
excluded upstream because it's missing from the master filter list. The remaining **11 genes**
are entirely absent from our GOI configuration (not in the master list or any group file), so
they were never considered by the pipeline.

## Results

| Gene | In master filter list (`genes_of_interest.txt`) | In a GOI group | In complete (no_filter) table |
|---|---|---|---|
| CAMTA1 | yes | HARGenes_Wei, ID, stuttering_papers | yes |
| SUCLG1 | yes | ID | yes |
| RORB | yes | GeneticEpilepsy, HARGenes_Wei, SFARI | yes |
| KIRREL3 | yes | HARGenes_Wei, SFARI, SpeechCandidates | yes |
| YY1 | yes | ID | yes |
| GRIN2A | yes | GeneticEpilepsy, HARGenes_Wei, ID, SFARI, SpeechCandidates, 3 KEGG groups | yes |
| MAF | yes | GeneticEpilepsy, ID | yes |
| SETBP1 | yes | CASCohortGenes, GeneticEpilepsy, ID, SFARI, SpeechCandidates | yes |
| PTBP2 | yes | SpeechCandidates, stuttering_papers | no — passes filtering, but zero variants found in the cohort |
| KCND3 | no | hsa05017 (Spinocerebellar ataxia, KEGG) | no — excluded at the vembrane BCF-filter step (not in `genes_of_interest.txt`) |
| UBE2E3 | no | none | no |
| MIER3 | no | none | no |
| HCG27 | no | none | no |
| CDKN1A | no | none | no |
| CAAP1 | no | none | no |
| NELL1 | no | none | no |
| OLFM4 | no | none | no |
| DAPK2 | no | none | no |
| MON1B | no | none | no |
| AKAP1 | no | none | no |
| IRGC | no | none | no |

## Conclusions / Notes

- **8 genes** are already in the complete table with variant counts: CAMTA1, SUCLG1, RORB,
  KIRREL3, YY1, GRIN2A, MAF, SETBP1.
- **PTBP2** is included in the filtering and gene groups, but the pipeline found no qualifying
  variants for it in this cohort, so it shows no column with data.
- **KCND3** is filtered out at the earliest step because it's missing from
  `references/genes_of_interest.txt` (the actual list used by the vembrane filter expression),
  even though it's listed in the raw KEGG `hsa05017` group file.
- The remaining **11 genes** (UBE2E3, MIER3, HCG27, CDKN1A, CAAP1, NELL1, OLFM4, DAPK2, MON1B,
  AKAP1, IRGC) aren't in `genes_of_interest.txt` or any `config/GOI_groups/*.txt` file — never
  part of this pipeline's gene set. They'd need to be added to a group file (and to
  `genes_of_interest.txt`), then `combine_goi_groups` re-run, before they could ever appear.

### Biological functions of the 11 genes not yet in the pipeline

| Gene | Full name | Biological function |
|---|---|---|
| UBE2E3 | Ubiquitin Conjugating Enzyme E2 E3 | Ubiquitin-conjugating enzyme in the ubiquitin-proteasome pathway, which targets proteins for degradation, regulation, or localized cellular transport. |
| MIER3 | MIER Family Member 3 | Transcriptional corepressor that interacts with histone deacetylases (HDACs) to regulate chromatin structure and silence gene expression. |
| HCG27 | HLA Complex Group 27 | Long non-coding RNA (lncRNA) located in the human leukocyte antigen region, implicated in regulating neuroinflammation, oxidative stress, and cellular injury pathways. |
| CDKN1A | Cyclin Dependent Kinase Inhibitor 1A / p21 | Critical cell cycle inhibitor regulated by p53 that induces $G_1/S$ and $G_2/M$ cell cycle arrest, DNA repair, or cellular senescence in response to DNA damage. |
| CAAP1 | Caspase Activity and Apoptosis Inhibitor 1 | Anti-apoptotic factor that regulates the intrinsic caspase activation pathway to prevent cell death. |
| NELL1 | NEL-Like Protein 1 | Secreted protein that promotes osteoblast differentiation, bone formation, and extracellular matrix remodeling. |
| OLFM4 | Olfactomedin 4 | Extracellular matrix glycoprotein expressed in intestinal stem cells and neutrophils; regulates cell adhesion, innate immune responses, and cell proliferation. |
| DAPK2 | Death Associated Protein Kinase 2 | Calcium/calmodulin-dependent serine/threonine kinase involved in regulating autophagy, cell death/apoptosis, and inflammatory responses. |
| MON1B | MON1 Homolog B, Secretory Trafficking Factor | Forms a complex involved in endosome-to-lysosome trafficking, autophagosome maturation, and endocytic pathway recycling. |
| AKAP1 | A-Kinase Anchoring Protein 1 | Anchors Protein Kinase A (PKA) to the outer mitochondrial membrane, maintaining mitochondrial integrity, dynamics, and cellular respiration. |
| IRGC | Immunity Related GTPase Retrotransposon Like | Testis-enriched GTPase required for proper fibrous sheath formation and mitochondrial organization in sperm, essential for sperm motility. |

### What is the `hsa05017` group file?

`config/GOI_groups/hsa05017_Spinocerebellar_ataxia_genes.txt` is one of the KEGG-pathway-derived
group files. `hsa05017` is the KEGG pathway ID for "Spinocerebellar ataxia"
(https://www.kegg.jp/pathway/hsa05017). It's a direct copy of
`references/GOI/KEGG/KEGG_gene_lists/hsa05017_Spinocerebellar_ataxia_genes.txt`, the raw KEGG
download for that pathway. Rather than a clean list of official gene symbols, it's 767 lines
because each pathway node's full name string (all synonyms/aliases, e.g. `KCND3`, `KCND3L`,
`KCND3S`, `BRGDA9`, `KSHIVB`, `KV4.3`, `SCA19`, `SCA22`) was split into separate lines, mixing
real approved HGNC symbols with historic aliases and disease names. Only the subset that matches
an actual `ANN['SYMBOL']` in the VEP annotation (and that also passes the vembrane filter via
`genes_of_interest.txt`) ever produces a column in the `hsa05017_Spinocerebellar_ataxia` sheet of
the GOI tables — which is why the final output only shows ~28 real gene symbols instead of all
767 alias entries.

