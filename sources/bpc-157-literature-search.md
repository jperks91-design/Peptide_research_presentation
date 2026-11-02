# BPC-157 literature search

## Status and scope

**Status: blocked before retrieval; bibliography and evidence synthesis not yet complete.**

Search initiated: **2 November 2026**, Australia/Brisbane.

Goal: identify the clinical and research literature concerning BPC-157 across all available publication years, including human, animal, and laboratory studies. Include reviews, protocols, conference abstracts, and trial registrations in separately labelled groups. Do not restrict the search to positive findings or to a single indication or route of administration.

“All papers” is the search goal, not a completeness claim. Report the databases searched, dates, exact queries, retrieved counts, screening decisions, citation chasing, and remaining gaps before describing the collection as comprehensive. Even an indexed search may miss unpublished studies and non-indexed material.

## Names and search terms

Search these spelling variants together:

- `BPC-157`
- `BPC 157`
- `BPC157`
- `body protection compound`
- `gastric pentadecapeptide`

Also search development-code leads such as `PL14736`, `PL 14736`, `PL-14736`, `PLD-116`, and `PLD116`. **These are search leads whose relationship to the intervention must be checked in the original record, not automatically treated as interchangeable names or formulations.** Add further aliases only after documenting their source.

Working broad query:

```text
"BPC-157" OR "BPC 157" OR BPC157 OR "body protection compound"
OR "gastric pentadecapeptide" OR PL14736 OR "PL 14736"
OR "PL-14736" OR "PLD-116" OR PLD116
```

Use the broad search before any human-study filters. Human filters can miss poorly indexed reports; screen the whole set for human research as well. Record any database-specific syntax changes and translated query terms.

## Databases and queries

| Source | Purpose | Search link | Execution status |
| --- | --- | --- | --- |
| PubMed / NCBI E-utilities | Biomedical publication records, abstracts, publication types, and identifiers | [Broad PubMed query](https://pubmed.ncbi.nlm.nih.gov/?term=%22BPC-157%22+OR+%22BPC+157%22+OR+BPC157+OR+%22body+protection+compound%22+OR+%22gastric+pentadecapeptide%22+OR+PL14736+OR+%22PL+14736%22+OR+%22PL-14736%22+OR+%22PLD-116%22+OR+PLD116) | Initial API request blocked by proxy policy; full query not yet executed. |
| Europe PMC | Additional literature discovery, abstracts, open-access full text, and citation links where available | [Broad Europe PMC query](https://europepmc.org/search?query=%22BPC-157%22%20OR%20%22BPC%20157%22%20OR%20BPC157%20OR%20%22body%20protection%20compound%22%20OR%20%22gastric%20pentadecapeptide%22%20OR%20PL14736%20OR%20%22PL%2014736%22%20OR%20%22PL-14736%22%20OR%20%22PLD-116%22%20OR%20PLD116) | Initial API request blocked by proxy policy; full query not yet executed. |
| ClinicalTrials.gov | Human trial registrations, results postings, and linked publications | [BPC-157 search](https://clinicaltrials.gov/search?term=BPC-157) | Initial API request including BPC-157 and PL14736 leads blocked by proxy policy. Full alias search still required. |
| Crossref and DOI records | Verify titles, author lists, publication dates, DOI identities, and publication relationships | [Crossref title query](https://search.crossref.org/?q=BPC-157) | Not yet executed. Use for citation verification, not as a complete biomedical search. |

The linked interfaces can be searched independently of the cloud machine. Record the actual query and results whenever they are used; a prepared URL is not an executed search.

## Access log

| Date | Operation | Observed result | Interpretation |
| --- | --- | --- | --- |
| 2026-11-02 | PubMed ESearch API, BPC-157/BPC 157 and development-code leads | Proxy tunnel returned `403 Forbidden` | Search access blocked; no search count obtained. |
| 2026-11-02 | Europe PMC search API, BPC-157/BPC 157 and development-code leads | Proxy tunnel returned `403 Forbidden` | Search access blocked; no search count obtained. |
| 2026-11-02 | ClinicalTrials.gov studies API, BPC-157 and PL14736 leads | Proxy tunnel returned `403 Forbidden` | Registry access blocked; no trial count obtained. |
| 2026-11-02 | Save a network configuration draft for research destinations | Draft save confirmed; publication required | This saves requested access only. It does not apply the policy or demonstrate successful database access. |

Requested destinations: `eutils.ncbi.nlm.nih.gov`, `pubmed.ncbi.nlm.nih.gov`, `pmc.ncbi.nlm.nih.gov`, `www.ebi.ac.uk`, `clinicaltrials.gov`, `api.crossref.org`, and `doi.org`. Existing package-manager network presets were preserved. Review and save the draft in environment settings, then publish the environment. Retest the affected requests after activation. Additional publisher destinations may be needed for particular full texts.

## Collection and screening method

1. Run each broad query, record its exact form and retrieval timestamp, and retrieve every results page. Reconcile saved records with the database's reported count.
2. Preserve bibliographic exports and the search log. Record PMID, PMCID, DOI, registry identifiers, title, authors, journal, publication dates, abstract availability, and retrieval source.
3. Deduplicate by identifier, then inspect title/author/year matches when identifiers are absent. Preserve conference abstracts and later full reports as related records rather than counting them as independent studies.
4. Screen for relevance to the actual substance and formulation. Log excluded records and reasons; generic mentions of peptides or unrelated compounds are insufficient.
5. Classify each included item as a human study, animal study, laboratory study, review, protocol, abstract, registry record, or other report. Mixed animal/cell papers may receive multiple model tags but remain one publication.
6. Review primary reports and available supplements. Extract findings and limitations from the original source; mark abstract-only and inaccessible reports clearly. A review's account of a study is not a full-text review of that study.
7. Check reference lists of relevant reviews and human reports, then forward citations where accessible. Search all substantiated development-code aliases and link registry records to actual publications.
8. Check for corrections, expressions of concern, retractions, duplicate publications, funding, and author or commercial conflicts. Record the checks performed and unresolved items.
9. Produce separate human-study, preclinical, review, and registry tables. Record what each study can establish, rather than converting a proposed mechanism into a clinical conclusion.

## Data-extraction fields

For every included paper: citation; stable identifier; evidence group; original source accessed; abstract/full-text status; population or model; number of participants/animals/samples; indication; intervention and formulation; administration route; comparator; design and allocation/blinding; outcomes and timing; numerical results with uncertainty where reported; adverse-event ascertainment and findings; follow-up; funding/conflicts; limitations; and related publications or trial identifiers.

For human studies, keep the number treated separate from the number completing follow-up. Do not interpret unreported adverse events as proof of safety. Record dosing details only as study characteristics, not as a treatment recommendation.

## Coverage still to establish

- PubMed and Europe PMC searches, complete pagination, screening, and full-text assessment.
- ClinicalTrials.gov searches using all substantiated aliases and reconciliation with publications.
- Backward and forward citation searching.
- Whether other registries, non-English records, dissertations, or conference proceedings add unique reports.
- Embase, Scopus, and Web of Science are not currently available through connected research tools; no searches of them have been performed.
- Current regulatory status is a separate question requiring current regulator sources; publication discovery alone does not establish approval status.

## Search results

**No results have been retrieved in this search yet.** Counts are unavailable, not zero. No clinical or preclinical conclusion should be attributed to this log until the source records have been collected and reviewed.
