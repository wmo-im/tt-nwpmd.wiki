# TT‑NWPMD Subgroup Meeting

**Date:** 22 January 2026  
**Time:** 15:00–17:00 UTC  
**Duration:** 2h  
**Meeting Type:** Virtual (Teams)

---

## Participants

| Name | Organization / Role |
|---|---|
| **Sebastien Villaume** | ECMWF – Chair |
| **Sebastian Borchert** | DWD  |
| **Alexandre Leroux** | ECCC  |
| **Francesca Eggleton** | Met Office (UK)  |
| **Yuki Honda** | WMO |
| **Sohee Park** | WMO |
| **Hassan Haddouch** | WMO |

---

## Objectives

- Discuss treatment of **AI‑based vs physics‑based prediction products** in WIS 2.0 topic hierarchy and metadata  
- Share **status updates** on WIS 2.0 / WCMP‑2 implementation  
- Review and discuss a **UK Met Office counter‑proposal** on additional metadata and client‑side filtering  
- Agree on **next steps** aligned with INF‑COM‑4 timelines

---

## Agenda and Discussion Summary

### 1. Identification of AI‑Based NWP Products in WIS 2.0

**Context**
- Concerns raised (ECMWF) about publishing AI‑based outputs (AIFS) alongside physics‑based models (IFS) under identical channels.

**Key Points**
- Broad agreement **not** to introduce new topic‑hierarchy branches for AI.
- Preference for **metadata‑level identification** (e.g., keywords or flags in WCMP‑2).
- Differentiation options discussed: `AI`, `physics‑based`, `hybrid`.

**Outcome**
- Topic hierarchy unchanged.
- Metadata approach favored; issue to be raised formally in metadata forums.

---

### 2. Status Updates on WIS 2.0 / WCMP‑2 Implementation

#### ECMWF
- WCMP‑2 records published for IFS and AIFS (deterministic, ensemble, trajectories).
- Notification messages compliant.
- Ongoing work: improving linkage between subset notifications and global datasets.

#### ECCC (Canada)
- Global Discovery Catalogue operational.
- ~40 WCMP‑2 records published.
- National WIS 2.0 node fully operational with high data volumes.

#### UK Met Office
- WCMP‑2 records published for:
  - Global deterministic NWP
  - Global ensembles
  - Global wave models
- Metadata gaps identified; updates underway.

---

### 3. UK Met Office Counter‑Proposal: Additional Metadata and Filtering

**Problem Statement**
- Users need improved client‑side filtering by:
  - Parameter
  - Vertical level
  - Accumulation period
  - Probability thresholds

**Proposal Highlights**
- Use existing WCMP‑2 structure (no new schema).
- Enhance `themes / concepts` with:
  - Vertical level type/value
  - Accumulation time
  - Thresholds or percentiles
- Use `additionalExtents` for non‑spatial dimensions.
- Notifications reference model run, step, and local parameter IDs.

**Discussion**
- Strengths: reuses existing standards; richer metadata.
- Concerns: notification size limits, complexity, controlled vocabularies.

**Outcome**
- Proposal supported for further technical review.
- No endorsement at this stage.

---

### 4. Technical Guidance for NWP Metadata and Notifications

**Status**
- Draft technical guidance under development.

**Feedback**
- Good initial structure.
- Should:
  - Avoid duplicating WCMP‑2 and WNM specs.
  - Focus on NWP‑specific best practices.
  - Include worked examples and annexes.

**Agreed Enhancements**
- Clear scope and purpose.
- Distinguish required vs optional content.
- Consistent tabular structure.
- Annotated example WCMP‑2 and notification messages.

---

## Decisions

- AI vs physics‑based products distinguished **via metadata only**.
- Technical guidance to proceed as a **best‑practice document**.
- UK Met Office proposal to remain under review.

---

## Actions

| Action | Owner |
|---|---|
| Raise AI metadata flagging topic in metadata forum | Hassan |
| Review Met Office metadata proposal | All |
| Improve and consolidate technical guidance draft | All |
| Communicate progress to TT‑NWPMD | Yuki Honda |

---

## Next Meeting

- **Date:** 12 February 2026  
- **Time:** 14:00–16:00 UTC  
- **Focus:** Review Met Office proposal; consolidate technical guidance draft

---