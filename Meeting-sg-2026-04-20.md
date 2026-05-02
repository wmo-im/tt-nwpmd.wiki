# TT‑NWPMD Subgroup Meeting – Meeting Notes

**Date:** 20 April 2026  
**Time:** 12:04–13:28 UTC (1h 24m)  
**Meeting type:** Virtual  
**Chair:** Sebastien Villaume  
**Secretariat:** Sohee Park

---

## 1. Participants

- Sebastien Villaume (Chair)
- Alexandre Leroux
- Francesca Eggleton
- Sebastian Borchert
- Yuki Honda
- Sohee Park

---

## 2. Purpose of the Meeting

To advance discussions within the TT‑NWPMD subgroup on:

- Controlled vocabularies and filtering mechanisms for NWP metadata
- Alignment with WCMP2, WIS2 notification messages, and CF conventions
- Preparation of a proposal to be submitted to the WMO Expert Team on Metadata (ET‑Metadata)

---

## 3. Summary of Key Discussions

### 3.1 Feedback from Discussion with ET‑Metadata (Alexandre Leroux / Tom)

- Alexandre reported back on discussions held with Tom (ET‑Metadata).
- Overall message: **the subgroup is on the right track**, but proposals should remain aligned with:
  - Existing WCMP2 guidance
  - WIS2 notification message specifications
- Strong recommendation **not to diverge or extend core standards unnecessarily**, as this would require changes impacting multiple communities.
- Reuse of existing constructs (filters, concepts) from WCMP2 is preferred.
- Main unresolved issue identified: **source of controlled parameter names**.

---

### 3.2 Controlled vs Local Names

- Agreement to distinguish clearly between:
  - **Controlled names** (used for filtering and interoperability)
  - **Local names** (provider‑specific, optional, more detailed)
- Providers using local names must publish them with a **publicly accessible URI**.
- Local names are optional; controlled names are intended to support cross‑provider filtering.

---

### 3.3 Choice of Controlled Vocabulary

- Strong convergence that **CF standard names** should be used as the **controlled vocabulary** for NWP variables (at least initially).
- Rationale:
  - CF is well‑established and broadly adopted across Earth system domains.
  - It supports extensibility via requests for new names.
- GRIB2/WMO grid codes may continue to be used **locally**, but **not as the primary controlled vocabulary** for WIS2 filtering.
- Concern noted that CF documentation is long and complex for users:
  - Proposal that WMO should publish a **clear table/list** of WIPPS core and recommended variables mapped to CF names.
  - Such a list could be hosted on **codes.wmo.int**.

---

### 3.4 Scope Limitation – Focus on Variables First

- Consensus to **focus first on weather variables (parameters)** only.
- Vertical levels, level types, statistics, percentiles, probabilities, etc., to be addressed later.
- This incremental approach reduces complexity and enables faster progress.

---

### 3.5 Statistics, Probabilities, and CF Compatibility

- Discussion highlighted that:
  - CF does **not** encode probabilities, thresholds, or percentiles directly in standard names.
  - These aspects should be represented via **separate attributes** (e.g. cell methods, thresholds).
- Ongoing CF community work (e.g. probabilities, anomalies) should be followed closely.
- Agreement that embedding combinations  
  *(parameter × statistic × threshold)* directly into controlled names would be **unscalable**.

---

### 3.6 Filters and Optionality

- Filters in WCMP2/WIS2 are optional.
- Therefore, controlled vocabularies used for filtering should also be considered **optional**, especially for early implementation.
- This lowers barriers for centres during initial adoption while still enabling advanced filtering for adopters.

---

### 3.7 Proposal Development Process

- Agreed next steps:
  1. Draft a **clear written proposal** (Google Doc) describing:
     - Controlled vocabulary choice (CF)
     - Scope (variables only)
     - Relationship between controlled and local names
     - Worked examples
  2. Circulate the draft within the subgroup for comments.
  3. Present the agreed proposal to the **full TT‑NWPMD** for awareness and consensus.
  4. Submit the proposal as a **GitHub issue** to ET‑Metadata ahead of their next meeting (18 May 2026).
  5. Update guidance documents (Guide to WIS2/WIPPS) only **after** ET‑Metadata feedback.

---

## 4. Decisions

- **CF standard names** will be used as the controlled vocabulary for NWP variables (initial scope).
- Controlled and local names will be clearly separated.
- Initial focus will be **parameters only**; levels and statistics deferred.
- No subgroup submission to ET‑Metadata without shared review and agreement.

---

## 5. Action Items

| Action                                  | Responsible                           | Deadline          |
|----------------------------------------|---------------------------------------|-------------------|
| Draft proposal text in Google Docs      | Sebastien Villaume                    | Early May 2026    |
| Review and comment on draft             | Subgroup members                      | ASAP after draft  |
| Identify next TT‑NWPMD briefing meeting | Yuki Honda                            | By early May 2026 |
| Submit proposal to ET‑Metadata          | Alexandre Leroux / Sebastien Villaume | Before 18 May 2026|

---

## 6. Next Meeting

- A poll will be circulated to schedule a **TT‑NWPMD‑wide briefing meeting**, likely during:
  - Week of **11 May 2026**
- Duration: 60–90 minutes
- Purpose: present subgroup proposal and gather consensus.
