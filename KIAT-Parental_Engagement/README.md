
# KIAT Guru: DID Documentation for Learning Gains and Parental Mechanisms

**by: Atha Bintang Wahyu M. (23/511656/EK/24267)**

## 1. Background and purpose

This repository documents a difference-in-differences (DID) evaluation of the KIAT Guru interventions, focusing on whether changes in parental engagement and parental expectations are associated with students’ learning gains between baseline and endline. KIAT Guru randomly assigned schools into one of four arms (Control, SAM, SAM+Score, SAM+Camera). The empirical goal is twofold: (i) estimate intent-to-treat (ITT) effects of each arm on student learning gains, and (ii) examine reduced-form evidence on mechanisms by assessing whether the learning ITT effects shrink when parental mediators are incorporated.

The analysis follows a **pure DID / first-differences strategy**, intentionally avoiding ANCOVA specifications (i.e., the baseline outcome is not included as a regressor). Identification therefore relies on randomized assignment, stratification design, and within-unit differencing across waves.

## 2. Data overview (what is being used)

The analysis combines baseline and endline data and aligns them at the individual and school levels:

* **Waves:** baseline (2016) and endline (2018), using a **balanced panel** of children (and corresponding parent/household respondents where applicable).
* **Treatment assignment:** school-level treatment arm indicator from process monitoring sources, merged to survey data using school identifiers.
* **Main outcomes:** grade-adjusted standardized test scores in Indonesian and mathematics, constructed consistently across waves to enable gain calculations.
* **Parental mechanisms (mediators):** parental engagement and parental expectations measures constructed as indices (and optionally components) from parent/household survey modules. These capture behaviors and beliefs such as time supporting study, education-related spending, expectations for schooling attainment, and perceived school responsiveness/parent agency.

## 3. Core DID logic and identification

### Why DID here

With two survey waves, DID is implemented as **first differences** (change scores). For each student $i$ in school $s$, learning gain is:
$$
\Delta Y_{is} = Y_{is,\text{endline}} - Y_{is,\text{baseline}}.
$$
For each household/parent $h$ associated with school $s$, mediator change is:
$$
\Delta M_{hs} = M_{hs,\text{endline}} - M_{hs,\text{baseline}}.
$$

Because treatment assignment is randomized at the school level, differencing primarily serves to:

1. align the estimand with “learning gains,” and
2. remove time-invariant individual/household heterogeneity.

### Key inference choices

* **Stratification fixed effects:** included because assignment is stratified; they are treated as design controls.
* **Standard errors:** clustered at the **school level** (the randomization unit).
* **Sample discipline:** main estimates use the balanced panel; attrition diagnostics are documented separately.

## 4. Variables and construction principles

* **Test scores:** standardized within grade (and wave where needed) to ensure comparability across cohorts and test forms. Main outcomes are $\Delta$ standardized scores for Indonesian and mathematics, and optionally a combined index.
* **Mediator indices:** constructed using standardized components (z-scores) so the index reflects relative changes across households rather than scale differences across questions. Component-level analysis is treated as secondary and requires multiple-testing control.
* **Controls:** baseline child and household characteristics (e.g., sex, age, parental education) can be used for balance checks, attrition checks, and precision in robustness runs. They are not required for identification under random assignment + DID.

## 5. Interpretation boundaries (important)

This setup provides clean ITT estimates for learning gains and for parental mechanisms. However, the “mediation” interpretation is deliberately framed as **reduced-form evidence**: adding mediators and observing treatment-coefficient shrinkage indicates consistency with a parental channel, but it does not automatically establish fully causal mediation because mediator–outcome relationships can still be confounded by time-varying shocks or unobserved changes correlated with mediator changes.

---

Below is the **model run list** for the **pure DID / first-difference setup (no ANCOVA)**, aligned with your slide logic (ITT on mediators → ITT on learning → learning with mediators), using the **balanced panel baseline–endline** sample. 

**Core definitions (used throughout):**

* $\Delta Y_{is} = Y_{is1} - Y_{is0}$, where $Y$ is the **grade-adjusted standardized test score** (Indonesian, math, or combined). 
* $\Delta M_{hs} = M_{hs1} - M_{hs0}$, where $M$ is a parental mechanism (engagement/expectations index or components). 
* Treatment is school-level, randomized **within strata** into Control, SAM, SAM+Score, SAM+Cam. 
* Always cluster SEs at the **school** level (randomization unit) and include **strata FE** $\alpha_k$. 

---

### Table: models to run (DID / first-differences, no ANCOVA)

| Model ID (run order) | Purpose / what it establishes | DV | Key RHS | Specification (DID / FD) | Outputs / must-do tasks |
| --- | --- | --- | --- | --- | --- |
| **T0: Baseline balance check** | Verify randomization worked: baseline outcomes/mediators balanced across arms. | Baseline $Y_{is0}$ and baseline $M_{hs0}$ | $SAM_s$, $SAMScore_s$, $SAMCam_s$, strata FE | $Y_{0} = \alpha_k + \tau_1 SAM + \tau_2 SAMScore + \tau_3 SAMCam + e$ (same for $M_0$). Randomization is within strata. | (1) Balance table with joint F-test across arms. (2) If imbalance appears, document and keep as robustness (do not “fix” with ANCOVA since you refuse it). |
| **T1: Panel/attrition diagnostic** | Confirm your “balanced panel” restriction is not treatment-correlated. | $Panel_{i}=1$ (observed both waves) | Treatment dummies + strata FE + baseline covariates | LPM/logit: $Panel_i = \alpha_k + \pi_1 SAM + \pi_2 SAMScore + \pi_3 SAMCam + \rho X_{0} + u$. Your main analysis is balanced panel. | (1) Attrition-by-arm test. (2) If differential, add IPW robustness (still DID on weighted sample). |
| **M1: “Positiveness” MLR (descriptive, not causal)** | Show the sign: improvements in parental engagement/expectations correlate with learning gains. | $\Delta Y_{is}$ | $\Delta M^{\text{eng}}_{hs}$, $\Delta M^{\text{exp}}_{hs}$ (or a few components), optionally treatment dummies | **FD association:** $\Delta Y_{is} = \alpha_k + \theta_1 \Delta M^{\text{eng}}_{hs} + \theta_2 \Delta M^{\text{exp}}_{hs} + r$. Optional add treatment dummies to show partial correlation. Mechanisms list is defined in your design. | (1) Table with $\theta_1,\theta_2$ sign/significance. (2) State explicitly: this is correlational (mediator–outcome confounding risk). |
| **M2: ITT on learning (main DID / reduced form)** | Causal effect of each arm on learning gains (baseline benchmark). | $\Delta Y_{is}$ | $SAM_s$, $SAMScore_s$, $SAMCam_s$, strata FE | **FD ITT:** $\Delta Y_{is} = \alpha_k + \tau_1 SAM + \tau_2 SAMScore + \tau_3 SAMCam + r_{is}$. Uses baseline & endline test scores. | (1) Main ITT table by arm. (2) This becomes the reference $\tau_k$ for “shrinkage” later. |
| **M3: ITT on mediators (treatment → parents)** | Causal effect of each arm on parental mechanisms (first leg). | $\Delta M_{hs}$ (index first) | Treatment dummies + strata FE | **FD ITT:** $\Delta M_{hs} = \alpha_k + \beta_1 SAM + \beta_2 SAMScore + \beta_3 SAMCam + e_{hs}$. Parental mechanisms come from HH surveys both waves. | (1) Mediator ITT table: engagement index and expectations index first. (2) Pre-commit: index-first then components. |
| **M4: Mechanism model (DID shrink test, single mediator)** | Show treatment coefficients shrink when adding mediator changes (reduced-form mediation evidence). | $\Delta Y_{is}$ | Treatment dummies + $\Delta M_{hs}$ + strata FE | **FD augmented:** $\Delta Y_{is} = \alpha_k + \tau'_1 SAM + \tau'_2 SAMScore + \tau'_3 SAMCam + \theta\, \Delta M_{hs} + \omega$. This matches your “augment learning equation with mediators” logic. | (1) Side-by-side: M2 vs M4 (report $\tau_k$ and $\tau'_k$). (2) Compute rough share mediated: $(\tau_k - \tau'_k)/\tau_k$. |
| **M5: Two-mediator mechanism model (engagement + expectations)** | Separate channels: which one absorbs more of the treatment effect. | $\Delta Y_{is}$ | Treatment dummies + $\Delta M^{\text{eng}}_{hs}$ + $\Delta M^{\text{exp}}_{hs}$ | $\Delta Y_{is} = \alpha_k + \tau'_1 SAM + \tau'_2 SAMScore + \tau'_3 SAMCam + \theta_1 \Delta M^{\text{eng}}_{hs} + \theta_2 \Delta M^{\text{exp}}_{hs} + \omega$. Engagement/expectations indices are explicitly defined as your main mediators. | (1) Compare shrinkage vs M4. (2) Note collinearity risk; interpret mainly via shrinkage stability, not individual $\theta$’s. |
| **M6: Component-level ITT (what exactly moves?)** | Identify which specific parent inputs respond to KIAT. | $\Delta M^{(c)}_{hs}$ each component | Treatment dummies + strata FE | Same as M3 but for components: spending, study time, meeting frequency, expectations items, satisfaction. | (1) “Mechanism dashboard” table. (2) Apply multiple-testing correction (see M9). |
| **M7: Component-level augmented learning (which inputs matter for gains?)** | Show which component changes correlate with learning gains while holding treatment fixed (still not fully causal for $\theta$). | $\Delta Y_{is}$ | Treatment dummies + selected $\Delta M^{(c)}$ + strata FE | $\Delta Y_{is} = \alpha_k + \tau'(\cdot) + \sum_c \theta_c \Delta M^{(c)} + \omega$. | (1) Keep number of components limited (or use index). (2) Use M9 correction and interpret carefully. |
| **M8: Heterogeneity (pre-specified only)** | Where are effects larger (e.g., low baseline score group)? | $\Delta Y_{is}$ and/or $\Delta M_{hs}$ | Treatment dummies × subgroup indicator + strata FE | $\Delta Y_{is} = \alpha_k + \sum_k \tau_k T_k + \sum_k \psi_k (T_k \times G_i) + \omega$. Baseline score is used only to define $G_i$, not as ANCOVA regressor. | (1) Interaction table. (2) Limit to 1–2 splits max to avoid fishing. |
| **M9: Multiple-testing control (mandatory for components)** | Prevent false positives when testing many mediator components. | — | — | Apply FDR (BH) or family-wise correction across the component set used in M6/M7. Your own README warns about multiple-testing chaos and recommends indices. | (1) Report both raw p and adjusted q (or adjusted p). (2) Emphasize index results as primary. |
| **M10: Spec robustness (DID form vs FD form)** | Show equivalence / ensure no implementation bug. | $Y_{ist}$ in long format | $T_k \times Post_t$, unit FE | Re-estimate M2–M4 as **FE DID** in long form: $Y_{ist} = \alpha_k + \lambda_t + \sum_k \tau_k (T_k \times Post_t) + u_i + \nu$ and analogous for $M_{hst}$. The DID option is explicitly documented. | (1) Confirm coefficients match FD estimates. (2) If they don’t, your reshape/merge is wrong. |

---

Below is a **single “analysis-ready” variable map** for building the dataset to test **“Do Parental Engagement and Expectations Mediate Learning Gains?”** using KIAT Guru **baseline (2016)** + **endline (2018)**, with **treatment arms from process monitoring**.

### Variable map (what to use + how to treat it)

| Block                                                               | File(s) (wave)                                | Variables to pull                                                                              | Role                          | Treatment / harmonization to one analytic dataset                                                                                                                                                                                                                                               |
| ------------------------------------------------------------------- | --------------------------------------------- | ---------------------------------------------------------------------------------------------- | ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Merge keys (student-level)**                                      | `bahasa_anchor.dta`, `math_anchor.dta` (2018) | `studentid_new`, `childid_new`, `schid_new`, `villageid_new`, `grade`                          | Keys                          | Keep as **string IDs**; enforce uniqueness at the **child-wave** level. Use `childid_new` as primary panel key; use `studentid_new` where needed.                                                                                                                                               |
| **Merge keys (parent module)**                                      | `d_cp.dta` (2018)                             | `childid_new`, `studentid_new`, `parentid_new`, `schid_new`, `villageid_new`                   | Keys                          | Use to merge parent info to the child. If multiple parents per child, keep the prioritized respondent (usually already unique per `childid_new`).                                                                                                                                               |
| **Panel tracking**                                                  | `d_cp.dta` (2018)                             | `dcov01d` (sample type), `dchildid_pnl` (replaced-panel id)                                    | Sample restriction / tracking | Primary analysis for “learning gains” should use **panel kids**: `dcov01d==1 (PANEL)`; treat replacement (`dcov01d==5`) as **not panel** unless you explicitly model replacement.                                                                                                               |
| **Treatment assignment (arms)**                                     | Process monitoring `file_1.dta`               | `kelompok` (treatment group), `schid_new`                                                      | Treatment                     | Merge treatment at **school level** (`schid_new`). Create dummies: `Control`, `SAM`, `SAM+Score`, `SAM+Camera` (labels come from your project convention; `kelompok` is the source).                                                                                                            |
| **Baseline school controls (optional but standard)**                | Process monitoring `file_6_2018.dta`          | `rt_bin`, `rt_mat`, `rt_ipa`, `rt_tot` (UN averages 2015/2016)                                 | Controls                      | Merge by `schid_new` if present in that file (or by concordance in PM structure). Use as **pre-treatment school quality controls**. Standardize (z) across schools.                                                                                                                             |
| **Outcome: Indonesian test score**                                  | `bahasa_anchor.dta` (2018)                    | `bah_score`                                                                                    | Outcome (Y)                   | Convert to **z-score within wave×grade** (recommended). For gains: `Δbah_z = bah_z_endline − bah_z_baseline`.                                                                                                                                                                                   |
| **Outcome: Math test score**                                        | `math_anchor.dta` (2018)                      | `mat_score`                                                                                    | Outcome (Y)                   | Same: **z within wave×grade**; compute `Δmat_z`.                                                                                                                                                                                                                                                |
| **Outcome (baseline wave)**                                         | `bahasa_anchor.dta`, `math_anchor.dta` (2016) | *Variables exist but the local 2016 dictionary has placeholders*                               | Outcome (Y0)                  | You must confirm actual baseline score variable names in the raw `.dta`. Goal is to construct **baseline z-scores** comparable by grade. If only item-level exists, compute total scores first, then standardize.                                                                               |
| **Outcome (follow-up raw answers)**                                 | `j_tes1.dta`, `j_tes2.dta`, `k_tes1.dta`, `k_tes2.dta` (2019) | Item-level Bahasa/Math answers (individual and group)                                          | Follow-up outcomes            | 2019 follow-up ships raw answer files only; no `bahasa_anchor.dta` / `math_anchor.dta` are present. Scores must be derived (or anchored) externally before use.                                                                                                                                |
| **Test participation filter (recommended)**                         | `k_cov.dta` (2016, 2018)                      | `kcov05a` (“child tested?”), plus `kcov06` (grade)                                             | Sample restriction            | Keep `kcov05a==1` to avoid “missing by design” test outcomes. Use `kcov06` to cross-check grade vs anchor `grade`.                                                                                                                                                                              |
| **Mediator 1: Home learning time**                                  | `d_pr2.dta` (2016, 2018)                      | `dpr04`, `dpr05`, `dpr06` (time allocations)                                                   | Mediator (M)                  | Recode special codes (e.g., “don’t know”/“missing”) to `.`; cap extreme values (winsorize 99th pct). Construct **weekly minutes/hours index**: `M_time = z(dpr04)+z(dpr05)+z(dpr06)` / 3 (then z).                                                                                              |
| **Mediator 2: Education spending (fees/costs)**                     | `d_ps.dta` (2016, 2018)                       | `dps01type`, `dps01`/`dps01a`, `dps02` (payment frequency), `dps04a`, `dps07`                  | Mediator (M)                  | **Harmonize money**: `destring` if stored as string; set 0 vs missing carefully. Convert to **monthly equivalent** using `dps02` (“frequency of payment”) , then compute totals (e.g., tuition + uniforms + books where available). Winsorize heavy right tail. Use `log(1+x)` for regressions. |
| **Mediator 3: Education expectations (aspirations)**                | `d_po.dta` (2016, 2018)                       | `dpo01`–`dpo05` (importance/belief about schooling)                                            | Mediator (M)                  | Likert (1–4) with `8=Tidak tahu`, sometimes `9=Missing`  → set 8/9 to missing. Build expectation index as mean of standardized items, then z.                                                                                                                                                   |
| **Mediator 4: Parent agency + school responsiveness**               | `d_po.dta` (2016, 2018)                       | `dpo06`, `dpo07`, `dpo08` (principal seeks input, teacher open to critique, parent reluctant)  | Mediator (M) / mechanism      | Recode 8 to missing. Reverse-code `dpo08` (higher = more reluctance) so that higher means **more agency/openness**. Combine into an index or keep as separate mediators.                                                                                                                        |
| **Baseline child demographics**                                     | `h_data.dta` (2016)                           | `hsex`, `hbirthdate`, `hagrade`                                                                | Controls                      | Create age at baseline from `hbirthdate`; use `hsex` binary; use `hagrade` as grade cross-check. Keep these **pre-treatment**.                                                                                                                                                                  |
| **Baseline household/parent background**                            | `h_data.dta` (2016)                           | `hfedu`, `hmedu`, `hpaud`, `hmarel`                                                            | Controls                      | Use parental education (years) as key confounders for engagement/expectations. `hpaud` as early-childhood baseline control. Recode missing cleanly.                                                                                                                                             |
| **Wave/time variable (constructed)**                                | (all merged files)                            | `wave` ∈ {0=2016, 1=2018}                                                                      | Structure                     | Reshape to **long** (child×wave) or keep wide then compute deltas. For mediation with “learning gains”, you typically need **baseline and endline** in a consistent structure.                                                                                                                  |
| **Learning gain (constructed)**                                     | from outcomes                                 | `Δbah_z`, `Δmat_z`                                                                             | Main dependent variable       | Preferred in your “new setup”: `ΔY = Y_endline − Y_baseline` (per subject). If you instead use ANCOVA, control for baseline score; but for gains, deltas are the core.                                                                                                                          |
| **Mediator change (constructed, if you want “mediating the gain”)** | from mediators                                | `ΔM_time`, `ΔM_spend`, `ΔM_expect`, `ΔM_agency`                                                | Mediation target              | Compute changes the same way as outcomes (endline − baseline). If mediator is only measured endline (not the case here), you cannot do Δ; you’d do post-only mediation with baseline covariates.                                                                                                |

**Minimal “must-have” set (if you want the cleanest first pass):**

* Keys + panel restriction: `childid_new`, `schid_new`, `dcov01d` (panel), `kcov05a` (tested).  
* Treatment: `kelompok` (school-level). 
* Outcomes: `bah_score`, `mat_score` (baseline+endline).
* Mediators: `dpr04-06`, `dpo01-08`, spending core (`dps01*`, `dps02`).   

