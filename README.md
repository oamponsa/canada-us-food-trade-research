# Canada–U.S. Food Trade Shocks, Tariff Pass-Through, and Buyer Responses (2025)

**Research Overview & Work in Progress**  
**Obed Amponsah** & **Michael von Massow**  
Department of Food, Agricultural and Resource Economics, University of Guelph  

> **[Download the 2-Page Research Brief (PDF)](./Research_Overview.pdf)**  
> *Note: This public repository provides a concise two-page overview of our active research program, data architecture, and headline empirical findings. Full manuscripts and replication packages will be released upon publication.*

---

## Research Program Overview

In March 2025, Canada imposed a 25% counter-tariff on a targeted schedule of U.S. food and consumer imports—removed on September 1, 2025—at the same time provincial liquor boards delisted U.S. alcohol and Canadian consumers and firms shifted sharply away from American food products. This unusual setting combines a sharply dated, reversible bilateral tariff with a broad, nationwide non-tariff avoidance response affecting the same trade corridor.

Our research program uses high-frequency, eight-digit Canadian customs microdata linked to retail prices, domestic production balances, and international trade benchmarks to answer two core empirical questions in two companion papers:

1. ***Tariffs and the Effect of Import-Source Concentration on Import Prices: Evidence from Canadian Food Imports***
2. ***Tariff or Boycott? Separating Government and Consumer Responses in Canada's 2025 Trade War***

---

## Data Infrastructure Built

Both papers draw on a unified, programmatically assembled and validated panel database constructed in Python from official Canadian and international statistical sources:

| Data Layer | Source | Granularity & Coverage | Analytical Role |
|---|---|---|---|
| **Customs Trade Microdata** | Statistics Canada CIMT (Cat. 71-607-X) | 8-digit HS line × origin × month (Jan 2014–Jun 2026); **4.86M rows**, **3,590 HS8 lines** (1,795 food + 1,795 non-food), **223 origins** | Monthly import values, physical quantities, pre-duty unit values, and supplier concentration |
| **Tariff & Remission Schedules** | Dept. of Finance Canada; Canada Gazette (SOR/2025-122) | Exact HS8 effective, removal, and remission dates (2025 25% wave; 2018–19 10% wave) | Statutory duty treatment, provincial alcohol flags (HS 2203–2208), and policy event windows |
| **Retail Food Prices** | Statistics Canada Table 18-10-0245-01 | Monthly national & provincial retail prices (Jan 2017–Jun 2026); **80 HS6-matched retail products** | Border-to-shelf pass-through comparison |
| **Domestic Supply & Penetration** | FAO Supply Utilization Accounts & Food Balance Sheets | Annual product-level production & imports matched via HS–CPC–FAO concordances (**1,533 of 1,666 food lines**) | Domestic import penetration and U.S. market exposure |
| **End-Use & External Controls** | UN BEC Rev. 5; Bank of Canada FX; UN Comtrade | Consumer-facing vs. intermediate goods; CAD/USD rates; U.S. third-market exports | Demand-channel splits, exchange-rate controls, and third-market placebos |

Key engineering details include zero-padded HS8/HS6 concordance across the 2022 HS revision, removal of Canada-as-origin re-imports, automated schema/row-count verification, and sparse high-dimensional fixed-effects estimation (OLS-FE and LSMR-based PPML) on multi-million-row panels.

---

## Summary of the Two Papers

### Paper 1: *Tariffs and the Effect of Import-Source Concentration on Import Prices: Evidence from Canadian Food Imports*

- **Research Question:** Who bore Canada's 25% counter-tariff at the border—Canadian importers or U.S. exporters—and did pass-through depend on whether Canada sourced the product from many countries or relied primarily on one?
- **Empirical Design:** Monthly log-change regressions on **969,519 food-import observations** (1,530 priced food HS8 lines across 201 origins; 1,443 line clusters, Jan 2015–Jun 2026) with line × origin × calendar-month seasonality fixed effects and year-month fixed effects, weighted by pre-tariff import value and clustered by tariff line. Concentration is defined by whether a line's prior-year effective number of suppliers, $\exp(-\sum_o s_o \ln s_o)$, sits below the food-sector median (~2 suppliers). Validated via event studies, Borusyak–Jaravel–Spiess (2024) imputation DiD, Dube–Girardi–Jordà–Taylor (2023) local-projection DiD, origin × year-month FE, HHI specifications, and 102-date randomization inference ($p = 0.020$).
- **Key Findings:**
  - **Border pass-through gap:** In the months the 25% tariff changed, duty-inclusive import prices moved by **+13.1%** for diversified foods versus **+26.3%** (near-full pass-through) for concentrated foods (interaction $c = 0.110$, $p < 0.001$).
  - **Pre-duty price mechanism:** For diversified products, U.S. exporters moved pre-duty prices against the tariff by **−9.5%** on average across imposition and removal (−4.9% at imposition, +16.3% at removal). For concentrated products, pre-duty prices did not move (+1.0%, n.s.), leaving Canadian importers to bear the entire tariff.
  - **Trade volumes & scope:** During the six tariff months, U.S. import volumes of diversified listed foods fell **52%** (and stayed **40%** below baseline ten months after removal), whereas concentrated products saw smaller, statistically weaker volume declines. Seller absorption was sharpest in the tariff-change months; over the full six-month window, average price levels rose comparably across groups and returned to baseline after removal. The concentration gap appears in food but not in non-food goods on the same list ($p = 0.56$), holds when controlling jointly for U.S. import share and non-U.S. supplier count ($p = 0.006$), and shows minimal immediate movement in aggregate monthly retail prices.
- **Status:** Complete working paper draft (October 2026); undergoing final co-author review for journal submission.

---

### Paper 2: *Tariff or Boycott? Separating Government and Consumer Responses in Canada's 2025 Trade War*

- **Research Question:** How much of the sharp 2025 decline in Canadian imports of U.S. food came from federal counter-tariffs, provincial liquor-board delistings, and private non-tariff avoidance ("Buy Canadian")—and did trade revert after tariffs were lifted?
- **Empirical Design:** High-dimensional fixed-effects PPML on the HS8 × origin × month panel (**700,324 food observations**, 1,635 line clusters; Jan 2022–Jun 2026) with line × origin × calendar-month seasonal controls and line × year-month fixed effects across three phases: *Anticipation* (Nov 2024–Feb 2025), *During Tariff* (Mar–Aug 2025), and *After Removal* (Sep 2025–Jun 2026). A triple-difference specification isolates the tariff net of common U.S.-origin shocks; a difference-in-differences on never-tariffed lines isolates the non-tariff decline; and a unified single-regression decomposition measures both channels on the same benchmark.
- **Key Findings:**
  - **Federal tariff & provincial delisting:** Listed U.S. food imports fell **28%** while the tariff was in force ($p < 0.01$) and remained **24%** lower after removal—largely driven by provincial liquor-board delistings of U.S. alcohol. Excluding alcohol, the federal tariff's own effect is **−12%** during the tariff ($p < 0.05$) and statistically indistinguishable from zero after removal.
  - **Private non-tariff decline ("boycott"):** Never-tariffed U.S. food imports fell **21%** during the tariff months ($p < 0.01$; 2nd-largest decline among 30 major origins, randomization $p = 0.03$) and remained **20%** lower ten months after removal ($p < 0.01$). Never-tariffed U.S. *non-food* showed no decline, and Canada's 2018–19 tariff episode (10%, no nationwide boycott) shows a tariff effect (−15%) with no significant non-tariff fall.
  - **Unified decomposition & mechanism:** Together, listed U.S. food imports dropped **43%** during the tariff (**29%** excluding alcohol), with private avoidance explaining the majority of the non-alcohol decline. For never-tariffed U.S. food, border unit prices were flat (−1.6%, n.s.) while physical quantities fell **23%** during and **21%** after—consistent with a buyer demand shift rather than a U.S. supply shock—operating on the intensive margin (smaller orders from continuing suppliers).
- **Status:** Active manuscript revision following October 2026 seasonal-FE estimation updates.

---

## What We Are Working On Right Now

- **Finalizing Paper 1 for submission:** Completing co-author edits and preparing the replication archive for *Tariffs and the Effect of Import-Source Concentration on Import Prices*.
- **Completing Paper 2's top-journal revision package:** Expanding U.S. third-market export controls (UN Comtrade) across the full universe of never-tariffed food lines, building a three-channel decomposition separating federal tariffs from provincial delistings and private avoidance, quantifying dollar trade-flow impacts, and finalizing synthetic-control and Mexico-placebo diagnostics.
- **Next-stage extensions:** Evaluating how border sourcing structure interacts with non-tariff origin shocks (exchange rates, agricultural production, and weather shocks) in retail grocery price transmission, and investigating realized versus statutory tariff incidence under Canada's end-use remission orders.

---

*Contact: Obed Amponsah — Department of Food, Agricultural and Resource Economics, University of Guelph*
