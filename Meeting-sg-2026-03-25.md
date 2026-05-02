# TT-NWPMD Subgroup Meeting Notes

## Meeting Information
- **Date**: 25 March 2026  
- **Time**: 12:00–14:00 (Geneva time)  
- **Duration**: 2 hours  
- **Format**: Virtual

## Participants
- **Sebastien Villaume (Chair)**
- **Alexandre Leroux**
- **Francesca Eggleton**
- **Sebastian Borchert**
- **Sohee Park**
- **Hassan Haddouch**

---

## 1. Purpose of the Meeting
The meeting focused on two main topics:
1. **Topical hierarchy updates** to accommodate *human-interpreted / value‑added forecast products*.
2. **Client-side filtering and controlled vocabularies** for WIS 2.0 discovery and notification messages, particularly for NWP-related data.

---

## 2. Human‑Interpreted / Value‑Added Forecast Products

### Background
- A request (originating from East Asia) proposed adding a new category for forecasts that are **not purely model‑generated**, but **human‑interpreted** after reviewing observations and model output.
- These products appear to be **textual or guidance-style outputs**, not gridded NWP models.

### Key Discussion Points
- The term **“human‑generated forecast”** was widely viewed as misleading.
- Most NMHS already blend model guidance with expert interpretation; the distinction is about **product type**, not authorship.
- The product resembles **forecast guidance / interpretation**, not an NWP model.

### Consensus
- ✅ Such products **belong under Weather**, but **not under NWP prediction models**.
- ✅ A **new category** is likely needed at the *same level as Prediction and Advisory/Warnings*.
- ❌ “Human‑generated” is **not the right term**.

### Alternative Terms Proposed
- *Guidance*
- *Interpretation*
- *Value‑added forecast product*

### Action
- **Action**: Respond on the GitHub issue indicating:
  - “Human‑generated” is not appropriate.
  - Propose a **new Weather sub‑category** for forecast guidance / interpreted products.
  - Flag that responsibility for this level may fall across Task Teams.

---

## 3. Controlled Vocabularies & Client-Side Filtering (WIS 2.0)

### Problem Statement
Users need meaningful filters for discovery (e.g. variable, level), but:
- GRIB2 codes are **too coarse**
- CF standard names are **format‑dependent**
- Local vocabularies are **not comparable across centres**

### Key Challenges
- Probabilities, percentiles, averages, thresholds are **not captured well** in GRIB2 or CF alone.
- Allowing *multiple vocabularies* shifts the burden to users to understand mappings.
- Creating a new vocabulary risks a **long-term maintenance burden**.

---

## 4. Main Proposals Discussed

### 4.1 Alexandre / Tom Proposal (Minimal Change)
- Use **existing WCMP2 and WIS structures** (no schema changes).
- Add:
  - **Local parameter names**
  - **Controlled vocabulary names**
- Mapping handled via **WIS notification message + WCMP2 concepts**.

**Pros**
- No changes to standards
- Works with current tooling

**Concerns**
- Centres may need to publish local vocabularies externally
- Mapping clarity still imperfect

---

### 4.2 Sebastian Proposal (WMO‑Owned Vocabulary)
- Define a **WMO-controlled, format‑agnostic vocabulary**
- Limit scope to:
  - ✅ **Core + Recommended WIS parameters only**
- Map local/GRIB/CF names *to* this WMO list

**Pros**
- Neutral, format‑agnostic
- Reduces cross‑centre ambiguity
- User-friendly filtering

**Cons**
- Requires WMO maintenance
- Risk of future scope creep

**Emerging Consensus**
- ✅ If limited strictly to **core & recommended parameters**, this is manageable and preferable.

---

## 5. Granularity Decisions (Emerging Agreement)

- **Filtering granularity should be limited**, at least initially:
  - Primary filter on **parameter**
  - **Levels** handled as a separate axis
- Avoid enumerating:
  - All probabilities
  - All thresholds
  - All ensemble statistics
- Filtering
  - doesn't need to be perfect
  - its purpose is to reduce noise, not fully describe the data.

---

## 6. Implementation Constraints
- Strong preference to:
  - ❌ Avoid changes to WCMP2 schema
  - ✅ Use existing `links.filters` and `properties.concepts`
- Filtering hints should be:
  - **Optional**, not mandatory
  - Allow local-only values where no controlled term exists

---

## 7. Decisions & Agreements
- ✅ “Human‑generated forecasts” - New Weather sub‑category likely needed (outside NWP models)
    - propose **Guidance / Interpretation** category
- ✅ Filtering controlled vocabulary should be limited to:
  - **Core + Recommended WIPPS parameters**
