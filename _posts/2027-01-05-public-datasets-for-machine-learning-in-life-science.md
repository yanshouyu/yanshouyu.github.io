---
layout: post
title: "Public datasets for machine learning in the life sciences"
description: "A practical 2026 field guide to datasets for microbes, proteins, antibodies, interactions and graphs — with current licences and traps."
date: 2027-01-05 00:00:00 -0500
series: "Notes to my past self"
tags: [datasets, bioinformatics, machine-learning, curation]
---

In March 2021 I wrote down the public datasets I played with for machine learning in the life sciences. When I opened the list again at the end of 2026, the questions were the same. Much of the plumbing was not: databases had moved, licences had changed, and two benchmark competitions had held several more editions.

This is the updated field guide. It is not a leaderboard or a catalogue of everything available. For each resource I have tried to say what it is useful for, how to get it, and one thing I would want a colleague to know before training on it. I revisited every link in December 2026. Where a site blocked automated access or would not show a count without JavaScript, I say so instead of quietly presenting the old number as current.

## Organism metadata

Microbial metadata is the part of the list that has aged most visibly. Coverage has grown, several domains have moved, and some licences are no longer what I wrote down.

| Resource | What it gives you | December 2026 note |
| --- | --- | --- |
| [GOLD](https://gold.jgi.doe.gov/) | Genome and metagenome project metadata | Active, and now on release v10 according to its [database paper](https://doi.org/10.1093/nar/gkae1000). The site can be accessed via browser, while my automated check was blocked. |
| [BacDive](https://bacdive.net/) | Standardized phenotypes, growth conditions, isolation sources and strain metadata for bacteria and archaea | Moved from `bacdive.dsmz.de` to `bacdive.net`. The front page currently reports **104,316 strains, including 23,217 type strains**. Most importantly, the data is now **CC BY 4.0** — the non-commercial restriction I recorded in 2021 is gone. |
| [IJSEM phenotypic database](https://doi.org/10.6084/m9.figshare.4272392) | Phenotypic profiles extracted from IJSEM species descriptions | The underlying [2017 paper](https://doi.org/10.1128/mSphere.00237-17) describes it as an updatable database. The Figshare record exists, but a bot check stopped me from downloading it again. This is the version I used; I found no evidence that it tracks new IJSEM descriptions. |
| [Engqvist's growth-temperature dataset](https://zenodo.org/records/1175609) | Growth temperatures for 21,498 organisms, linked to enzyme annotations | Still available on Zenodo as v1.0.0, under **CC BY-SA 4.0**. It has not changed since 2021. The enzyme-temperature dataset used in the paper was never included. That absence is not a download mistake. |
| [MediaDB](https://mediadb.systemsbiology.net/) | Hand-curated microbial growth conditions and media | The website returned HTTP 502 during my check. I found no migration notice or working alternative host. The resource is described in a [2014 paper](https://doi.org/10.1371/journal.pone.0103548), but I would not build a pipeline on it today without first confirming it is back. |
| [KOMODO](https://komodo.modelseed.org/) | Known Media Database: DSMZ culture media, their compositions, and the strains that grow on them | Live. The site describes roughly 1,500 DSMZ media covering about 23,000 strains. The [original paper](https://doi.org/10.1038/ncomms9493) instead reports 418,000 strain–media pairings and 43,300 media variants. Those are different quantities; my old note mixed them up. |
| Culture collections: [ATCC](https://www.atcc.org/), [DSMZ](https://www.dsmz.de/), [NCTC](https://culturecollections.org.uk/), [NIES](https://mcc.nbrp.jp/), [Institut Pasteur](https://catalogue-crbip.pasteur.fr/) | Strain provenance, identifiers and biological material | Not bulk datasets, but often the only way to resolve which strain a label refers to. Most of the addresses in my old note were stale: use the links here. Access to some strains still requires a request. |

The BacDive change is the clearest lesson of this revision: **a licence note is a statement about a date, not a permanent property of a database.** Check the current licence at the source, especially before commercial use.

## Protein function, structure and benchmarks

Here I am usually looking for one of two things: labels for a prediction task, or a split that lets me compare my model with someone else's.

| Resource | What it gives you | December 2026 note |
| --- | --- | --- |
| [BRENDA](https://www.brenda-enzymes.org/) | Enzyme functional data, ligand information and curated enzyme properties | Active; the live site states **release 2026.1 (March 2026)**, and its data is licensed **CC BY 4.0** ([licence page](https://www.brenda-enzymes.org/license.php)). One warning from my original note is still true: the “optimal functional temperature” column is largely predicted rather than measured. Check `topt_note` before treating it as a label. The 2018.2 SQLite export I used is a historical snapshot, not current BRENDA. |
| [CAFA](https://www.biofunctionprediction.org/cafa/) | Critical Assessment of protein Function Annotation: blind prediction challenges and datasets | CAFA5 completed assessment of 2,760 models. The next edition, [CAFA6 on Kaggle](https://www.kaggle.com/competitions/cafa-6-protein-function-prediction), was scheduled to run from October 2025 to June 2026 and has now closed. “Biennial” is no longer a safe description of its schedule. |
| [CASP](https://predictioncenter.org/casp17/) | Critical Assessment of protein Structure Prediction: blind tests of structure prediction, including complexes and ligands | **CASP17 is complete and its results are live**, following CASP16 in 2024. The CASP17 conference took place in Rome on 1–5 December 2026. |
| [ProteinNet](https://github.com/aqlaboratory/proteinnet) | Curated train/validation/test splits for protein structure prediction, with CASP-derived test sets and sequence-identity filtering | Still useful as a fixed benchmark, but it is a piece of history rather than a mirror of current CASP. The repository has been dormant since November 2020, still calls itself a preliminary release, and covers CASP 7–12. Cite the peer-reviewed [BMC Bioinformatics paper](https://doi.org/10.1186/s12859-019-2932-0), not the bioRxiv preprint. I used it in my earlier [protein-language-model notes](/BERTology-meets-biology/). |
| [Protein heat resistance dataset](https://www.kaggle.com/datasets/igempotsdam/protein-heat-resistance-dataset) | Protein sequences linked to organism growth temperature from BacDive and UniProt | Available under **CC BY 4.0**; the Kaggle metadata confirms this. It is a static 2019 snapshot with about 7.7 million sequences. Do not assume it has inherited BacDive's later expansions. |

For structure I also keep [SWISS-MODEL](https://swissmodel.expasy.org/) in reach. It remains active, and its repository is still a convenient source of homology-based models and templates. [AlphaFold](https://alphafold.ebi.ac.uk/) has changed what structure prediction usually means: AlphaFold2 made high-confidence single-protein models routine, and [AlphaFold3](https://www.nature.com/articles/s41586-024-07487-w) extended prediction to complexes, nucleic acids and small molecules. That makes an explicit template-based model less often the first answer, but still a useful baseline and a way to inspect the template and alignment behind a prediction. The other entries in my homology-modelling notes — Modeller, OpenMM, NAMD and antibody-specific predictors — are software rather than datasets, so they sit outside this list.

## Protein interactions, antibodies and binding

This was the longest section of my note and it has split into several different jobs: binding-affinity data, mutation effects, antibody sequences and structures, epitope data, and assessment of predictions. Treat them as different resources, even when the same protein appears in all of them.

| Resource | What it gives you | December 2026 note |
| --- | --- | --- |
| [PDBbind](https://www.pdbbind.org.cn/) | Manually curated protein–ligand binding affinities (Kd, Ki, IC50) and structures | No longer one simple free download. The original PDBbind-CN still offers a free v2020R1 release, while newer releases have moved to the commercial [PDBbind+](https://www.pdbbind-plus.org.cn/) tier; PDBbind+ v2025 was released in February 2026. Check which tier a paper used before comparing numbers. |
| [PRODIGY](https://wenmr.science.uu.nl/prodigy/) | Data and models for predicting binding affinity from protein structures | The web service now redirects to a CSBPortal login, so the dataset is not as openly downloadable as it was. The offline [prodigy-prot package](https://pypi.org/project/prodigy-prot/) remains available and maintained on PyPI. |
| [AB-bind](https://github.com/sarahsirin/AB-Bind-Database) | Antibody binding mutations with experimentally measured ΔΔG values and structures | Public and still relevant: 1,101 mutants across 32 complexes, plus predictions from several scoring functions. The repository has not been updated since 2019 and has no licence file, so its reuse terms are unclear. |
| [IEDB](https://www.iedb.org/) | Immune epitope sequences, assays, structures and analysis tools | Very active; the [2024 NAR update](https://doi.org/10.1093/nar/gkae1092) describes continued growth and curation improvements. Tools are now split between the established `tools.iedb.org` site and the newer [next-generation tools](https://nextgen-tools.iedb.org/). Current record counts were not visible to my check. |
| [DIP](https://dip.doe-mbi.ucla.edu/dip/Main.cgi) | Database of Interacting Proteins: experimentally determined protein interactions | Still online, but effectively frozen: the last data release was in 2017 and the last news item in 2020. Its [statistics page](https://dip.doe-mbi.ucla.edu/dip/Stat.cgi) reports 81,923 interactions. Use it as a historical snapshot. Also, the epitope description in my old note belonged to IEDB, not DIP. |
| [SAbDab2](https://opig.stats.ox.ac.uk/webapps/sabdab-sabpred/sabdab/), Thera-SAbDab and [SAbPred](https://opig.stats.ox.ac.uk/webapps/sabdab-sabpred/sabpred/) | Antibody structures, therapeutic antibody sequences and structure-prediction tools | The OPIG antibody resources have been rebuilt as **SAbDab2**, with standardized, versioned train/test splits updated every six months for machine-learning use. Thera-SAbDab and the SAbPred toolbox are also live. |
| [SKEMPI v2.0](https://life.bsc.es/pid/skempi2/) | Experimentally measured changes in binding affinity, kinetics and thermodynamics for protein mutations | Live and unchanged, with 7,085 mutations. A useful complement to AB-bind when you need biophysical mutation effects rather than antibody-specific ones. |
| [OAS](https://opig.stats.ox.ac.uk/webapps/oas/) | Observed Antibody Space: paired and unpaired antibody sequences | Live, with over one billion sequences from more than 80 studies, under **CC BY 4.0**. The paired and unpaired subsets answer different modelling questions; the download filters matter. |
| [BindingDB](https://www.bindingdb.org/) | Protein–small-molecule binding measurements | Active, but the old `/bind/index.jsp` path is gone and the current site is JavaScript-driven. I could not verify current totals first-hand; third-party guides indicate the collection is substantially larger than my 2021 snapshot. Use the site's own exports and record their date. |
| [PyIgClassify2](https://dunbrack2.fccc.edu/pyigclassify2/) | Clusters and annotations for antibody complementarity-determining regions (CDRs) | The current version contains 6,486 PDB antibody entries with re-clustered CDR conformations; the 3,065-entry database in my old note was version 1. The v2 data were last updated in September 2022. |
| [CAMEO](https://cameo3d.org/) | Continuous, automated blind assessment of structure-prediction methods | Active and broader than I remembered: it now includes protein-complex benchmarks and “Runs N' Poses”. When I checked, the site carried a temporary security-maintenance notice that predictions could not be scored; that is an outage, not retirement. |
| [CAPRI](https://capri.ebi.ac.uk/) | Critical Assessment of PRedicted Interactions: blind tests of protein-complex prediction | Active, but organised in rounds rather than simply “annual”. The latest published assessment covers the 8th CAPRI Evaluation, rounds 47–55 (2026). The website failed a TLS check on the day I looked, so rely on the published assessment until that is fixed. |

Two old entries I would now leave out of a shortlist are **AntigenDB** and **AntiJen**. The AntigenDB hosts I tried timed out and I found no maintained successor; a 2009 archive exists, but I could not verify a current service. AntiJen returned a bot-blocking HTTP 403 and is still cited as a legacy dataset, but its useful updates appear to have stopped many years ago. They belong in a history of immunoinformatics, not in a list of resources I would recommend starting with in 2026.

AI has not made these experimental datasets obsolete; it has changed what they are for. Now that accurate single-protein structures are often easy to predict, the harder questions are about complexes, ligand binding, mutation effects and antibody–antigen interfaces. Those are exactly where measurements such as SKEMPI, AB-bind and the antibody structures matter: as training data, but even more as held-out tests of whether a prediction generalises beyond the proteins a model has already seen.

## Compounds and chemical libraries

The chemical side of the list is much shorter, but the scale is striking.

| Resource | What it gives you | December 2026 note |
| --- | --- | --- |
| [Therapeutics Data Commons](https://tdcommons.ai/) | Benchmark tasks and datasets across small molecules, proteins, diseases and clinical trials | Active, spanning ADMET, drug–target interactions, generation, docking and clinical-trial tasks. A good place to start when you want a defined benchmark rather than raw records. For approved drugs and their names, see my [notes on drug nomenclature](/how-drugs-get-their-names/). |
| [Enamine REAL](https://enamine.net/compound-collections/real-compounds/real-database) | Make-on-demand chemical library for virtual screening and generative chemistry | The 2021-era figure of roughly 1.5 billion compounds is out of date. Enamine's current REAL Database page describes a release of **over 16.1 billion molecules** that comply with its Ro5 and Veber filters. The REAL Database is a subset of the larger REAL Space, and the tiers are not interchangeable. These are vendor-reported catalogue figures; record the access date and which tier you used. |

## Interaction and graph datasets


| Resource | What it gives you | December 2026 note |
| --- | --- | --- |
| [BioGRID](https://thebiogrid.org/) | Curated protein, genetic and chemical interactions, plus post-translational modifications | Active and updated monthly. The current release is **v5.0.252 (1 December 2025)**, with 2,253,933 non-redundant interactions, 14,024 non-redundant chemical associations and 563,757 non-redundant PTM sites ([release note](https://thebiogrid.org/news/336)). PTM counting changed between versions, so do not compare those raw totals across releases without reading the methods. For the older comparison of interaction databases, see [Protein–Protein Interaction Databases](/PPI-databases/). |
| [BioSNAP](https://snap.stanford.edu/biodata/) | Biological network datasets with node tables, statistics and references | Still available, covering entities such as drugs, diseases, proteins, genes and tissues. Much of it is a fixed snapshot from the STRING v10.5 era (around 2017–18), so it is useful for reproducible graph-learning baselines but not as a current census of biological interactions. |

## Cancer genomics: one addition

My original dataset note did not include cancer genomics, even though it was central to my work. This revision is a reasonable place to correct that omission. The [NCI Genomic Data Commons](https://portal.gdc.cancer.gov/) is active and remains the main portal for TCGA, TARGET and CGCI data. It is an application rather than a downloadable table: plan for controlled-access tiers, data generators and a real download workflow. I verified that the portal is live; I did not audit its current cohort sizes.

## What I would reach for first

A list is only useful if it shortens a decision. In 2026 my starting points would be:

- **New microbial phenotypes or growth conditions:** BacDive first, with its current CC BY 4.0 terms. Use Engqvist when you specifically need the fixed growth-temperature benchmark. Check KOMODO for media.
- **Protein function labels:** BRENDA, after separating measured values from predictions. For a function-prediction benchmark, start from the latest CAFA edition rather than the CAFA4 snapshot in my old notes.
- **Protein structure or mutation effects:** ProteinNet splits are still useful for like-for-like historical comparisons, but current blind assessment is CASP17 and CAMEO. For antibodies, start with SAbDab2 for structures, OAS for sequences, and SKEMPI or AB-bind for mutation effects.
- **Binding data for drug discovery:** PDBbind if you need curated affinities and can live with its free/commercial split; BindingDB for broader protein–small-molecule measurements; TDC for ready-made benchmarks; Enamine REAL for virtual screening libraries, with vendor-reported sizes.
- **Interaction graphs:** BioGRID when currency matters. BioSNAP for a reproducible older benchmark.

The larger point is that “public dataset” is not a stable property. Availability, licence, access tier and even what a column means can change while the URL stays the same. I will keep the date on this list and update it when something moves. If you find a dead link or a licence that has changed again, tell me which entry and when you checked it; a dated correction is more useful than a silent edit.

*Originally written as “Public Datasets for ML in Life Science” in March 2021; rewritten and rechecked in December 2026.*
