---
title: "BSO Screening Catchments: Why They Span Multiple Local Authorities"
tags: [nhs, bso, geography, explained, kent]
date: 2026-04-16
---

# BSO Screening Catchments: Why They Span Multiple Local Authorities

> **The question this explainer answers:**
> A Breast Screening Service (BSO) catchment area can seem odd on a map, it jumps over roads, skips districts, includes parts of counties you've never heard of. Why? This piece walks through exactly how catchments are built, using Kent as our worked example. The answer lives in how GP registrations flow, not in any natural geography.

---

## The Short Answer

BSO catchments are built **up from GP registrations**, not **down from county lines**. Because every woman in England is registered with a GP, and GPs are the entry point to the screening pathway, the geography of screening follow where people are registered, not where the nearest A-road happens to run.

---

## The Geographic Hierarchy: 5 Steps

### Step 1, GP Practice Locations

**What it is:**
Every woman aged 50–70 in England is registered with a GP. That GP holds her health records, knows her eligibility, and initiates her screening invitation. The GP practice is the starting point for everything.

**Why it matters:**
GP = the anchor. Everything downstream, postcodes, census areas, local authorities, connects back to the practice a woman is registered with. If we know which GP a woman uses, we know which BSO should serve her.

> **Kent in numbers:** 252 GP practices, spread across 13 Local Authority Districts. Medway has the most (53 GPs). Sevenoaks has the fewest (12). These differences in practice density matter enormously for site placement.

![Kent GP practice locations, 252 practices across 13 LADs](assets/geo-hierarchy/step1_gp_map.png)

---

### Step 2, Output Areas (OAs)

**What it is:**
Output Areas are the smallest official census unit in England, designed to be socially homogeneous, roughly 300 people per OA. OAs are the building blocks for all official population statistics, including the number of women aged 50–70 in any given area.

**Why it matters:**
OAs give us **exact population counts**. Because OAs are designed to be consistent social units, we can accurately estimate how many women in the screening age range live near any GP practice. The GP → OA linkage is what lets us count the population a BSO needs to serve, precisely.

> **Kent in numbers:** 70,826 Output Areas across the 13 LADs in the Kent catchment. That's a lot of tiny areas, but each one carries reliable population data.

---

### Step 3, The Postcode Bridge

**What it is:**
Postcodes are the thread that connects a woman's home address to all of the statistical geography above. Every address has a postcode; every postcode maps to an Output Area and a Local Authority District.

**Why it matters:**
The chain is one-directional and unbroken:

```
Address → Postcode → Output Area → Local Authority District → BSO
```

This means: **for any woman, we can trace her exact path from her front door to her screening service.** We don't guess. We don't interpolate. We follow the data chain.

![Postcode bridge, how addresses connect to screening catchments](assets/geo-hierarchy/step3_postcode_bridge.png)

---

### Step 4, Local Authority Districts (LADs)

**What it is:**
Local Authority Districts are the officially defined boundaries used by ONS for all government statistics. Kent's Greater Coastal Team (GCT) spans **13 LADs**. These boundaries are stable, publicly defined, and used for publishing deprivation scores, rural-urban classifications, and health data.

**Why it matters:**
LADs are the right geographic unit for three reasons:
- **Stable**, boundaries change rarely and are formally maintained by ONS
- **Data-rich**, almost every government dataset is published at LAD level
- **Official**, used for funding formulas, health needs assessments, and commissioning decisions

This is also where the map starts to look interesting. Kent's 13 LADs don't form a neat block, they're a patchwork reflecting historic NHS commissioning boundaries, not physical geography.

![Kent's 13 Local Authority Districts, official ONS boundaries](assets/geo-hierarchy/step4_lad_map.png)

---

### Step 5, BSO Catchment: Multiple LADs Combined

**What it is:**
A BSO catchment is not a single LAD. It is the **union of all LADs whose GP practices are registered with that BSO**. This is the key insight: the BSO boundary is defined by where GPs send their patients, not by map lines drawn from the outside.

**Why it matters:**
This means:
- A single BSO can legitimately span multiple LADs
- A LAD can be split across multiple BSOs (different GPs → different services)
- The BSO boundary reflects **commissioning history**, not natural geography

> **Kent GCT by the numbers:**
> - **253,300 women** aged 50–70 in the catchment
> - **9 screening sites**, 1 static, 8 mobile
> - **28,144 women per site** on average
>
> Site placement isn't arbitrary: it's driven by where the female population aged 50–70 is concentrated within those 13 LADs.

![BSO catchment as LAD bubbles, sized by women-per-GP ratio](assets/geo-hierarchy/step5_bso_catchment.png)

📍 **Interactive map:** [kent_bso_clusters_map.html](assets/geo-hierarchy/kent_bso_clusters_map.html), open in a browser to explore BSO clusters and GP coverage across Kent's LADs.

---

## Why Not Use Natural Geographic Boundaries?

It's a reasonable question, why not draw BSO boundaries along rivers, major roads, or county lines?

The answer: **GP registrations don't follow those lines.**

NHS GP registration is based on historic NHS commissioning decisions, patient choice, and practice lists, not on physical geography. A woman might live 3 miles from a GP practice in the next county because that practice has been her family's GP for 30 years.

LADs are the right unit because:
1. They are officially defined and stable
2. They are the level at which all government data is published
3. They align with where GP registrations actually fall

Using rivers or county lines would be *geographically intuitive* but *statistically wrong*.

---

## Summary: The Five-Level Geography

| Level | What | Why Used |
|---|---|---|
| **GP Practice** | Woman's registration point | Starting point, health records live here |
| **Output Area (OA)** | ~300 person census unit | Population data (women 50–70) available |
| **Postcode** | Address → statistical area bridge | Administrative connector, traces the chain |
| **Local Authority District** | Official ONS boundary | Stable, official, data-rich |
| **BSO Catchment** | Union of LADs with GPs in same BSO | Screening commissioning unit |

---

## Key Takeaway

> **BSO catchments span multiple Local Authority Districts because that's where the GP registrations are.** The catchment is built from the ground up, from GP practice lists, through postcodes and census units, to the official LAD boundaries that define it. This isn't a quirk of the system. It's the correct approach: patient-facing, data-driven, and geographically precise in service of equitable screening coverage.

---

*Analysis by Screening Pathway - Breast Team | This explainer uses Kent Greater Coastal Team (GCT) as the worked example. The same five-step logic applies to every BSO in England.*
