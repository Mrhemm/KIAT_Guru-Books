## 1. About KIAT and the data availability

From the main KIAT impact evaluation (“Scores, Camera, Action”) and the World Bank report, the parent/household survey includes, at least:

* **Education expenditures** on the child in the previous academic year (books, uniforms, fees, etc.). ([RISE Programme][1])
* **Parental time investments**:

  * time helping with homework,
  * attending school meetings,
  * visiting school to talk with teachers (they explicitly mention increased time and money invested). ([RISE Programme][1])
* **Expectations / beliefs**:

  * expectations about the child’s future education level,
  * satisfaction with teacher service and school quality. At baseline, parents reported high satisfaction despite poor learning, interpreted as low expectations or lack of information. ([World Bank][2])

Gaduh et al. report that in treatment communities:

* Education expenditures increase by about IDR 29,000 (≈ USD 2) on average. ([RISE Programme][1])
* Parents spend more time on children’s education (homework, school meetings). ([RISE Programme][1])

But they treat this as supporting evidence, not the central focus of the paper. That’s exactly the gap you’re targeting: putting **parental behaviour and beliefs** at the centre as the mechanism.

So yes: the data are there, and they already show non-zero effects. You’re not gambling on missing variables.

---

## 2. Sharpened research question and hypotheses

### Research question (paper-ready)

> How much of KIAT Guru’s impact on student learning in remote Indonesian primary schools is mediated through changes in parental engagement and expectations?

You can split this into subquestions:

1. **Treatment → parents**:
   Do KIAT interventions (SAM, SAM+Score, SAM+Cam) increase parental engagement (time, spending, participation) and shift expectations and satisfaction?
2. **Parents → learning (conditional)**:
   Are higher parental engagement and expectations associated with better student learning outcomes, controlling for treatment and baseline learning?
3. **Mediation / channels**:
   How much does the estimated treatment effect on learning shrink when parental engagement and expectations are included in the model?

### Hypotheses (testable)

H1. KIAT treatments, especially SAM+Cam, **increase parental investments** in children’s education (time and money) relative to pure control schools. ([RISE Programme][1])
H2. KIAT treatments **raise parental expectations** regarding their child’s educational attainment and reduce the mismatch between perceived and actual learning (parents become more “aware”). ([World Bank][2])
H3. Students whose parents increase engagement more strongly show **larger gains in learning**, even after controlling for treatment and baseline test scores.
H4. When parental engagement and expectations are included in the learning regression, the **coefficient on KIAT treatment arms declines**, suggesting that part of the program’s effect operates through parental channels (partial mediation).

You are not claiming full formal mediation like in a structural model; you are doing **reduced-form plus mediation discussion**.

---

## 3. Empirical strategy

Assume:

* School (s) in treatment arm (k \in {\text{Control}, SAM, SAMScore, SAMCam}).
* Time (t \in {\text{baseline}, \text{endline}}). You can optionally add follow-up.
* Student (i) linked to a parent/household (h). In practice, the parent data may be attached to the “target child”.

### 3.1. Step 1 – ITT of treatment on parental mechanisms

Define key mediators (M_{hst}):

* (M^{time}_{hst}): time helping with homework, frequency of visits to school / meetings.
* (M^{money}_{hst}): education spending for the child in last academic year. ([RISE Programme][1])
* (M^{exp}_{hst}): expected completed education (e.g. junior secondary, senior secondary, tertiary).
* (M^{sat}_{hst}): satisfaction with teacher service/school quality.

Treatments:

* Dummy indicators: (SAM_s), (SAMScore_s), (SAMCam_s). Control is omitted baseline.

Recommended form: **ANCOVA** (better power and standard in RCTs) rather than pure DID. For each mediator (M):

[
M_{hs,1} = \alpha

* \beta_1 SAM_s
* \beta_2 SAMScore_s
* \beta_3 SAMCam_s
* \gamma M_{hs,0}
* \delta' X_{hs,0}
* \theta_z Z_s
* \epsilon_{hs}
  ]

- Subscript 0 = baseline, 1 = endline.
- (X_{hs,0}): baseline household covariates (parent education, poverty, etc.).
- (Z_s): stratification fixed effects (district, remoteness strata).
- Cluster SEs at school or village level.

Interpretation:

* (\beta_1,\beta_2,\beta_3) are **ITT effects** of each KIAT arm on parental mechanism (M), controlling for baseline (M).
* This is fully causal since treatment is randomized at school level.

You can also estimate a simpler **DID** version:

[
M_{hst} = \alpha

* \lambda_t
* \beta_1 (SAM_s \times Post_t)
* \beta_2 (SAMScore_s \times Post_t)
* \beta_3 (SAMCam_s \times Post_t)
* \delta' X_{hs,0}
* \theta_z Z_s
* u_{hs} + \epsilon_{hst}
  ]

where (Post_t = 1) at endline, (u_{hs}) is a household FE if you truly have panel parents.

In practice, ANCOVA at endline with baseline control is enough for a course paper.

### 3.2. Step 2 – ITT of treatment on learning (reduced form)

Define student test score (Y_{is1}) (standardized Indonesian and/or math scores at endline). ([RISE Programme][3])

Baseline score (Y_{is0}) from initial tests.

Standard ANCOVA learning regression:

[
Y_{is1} = \alpha

* \tau_1 SAM_s
* \tau_2 SAMScore_s
* \tau_3 SAMCam_s
* \phi Y_{is0}
* \delta' X_{is0}
* \theta_z Z_s
* \eta_{is}
  ]

- (\tau_1,\tau_2,\tau_3) = ITT learning effects of each arm (you will reproduce something close to Gaduh et al.’s main results). ([RISE Programme][1])

You need this as your baseline to compare with mediated models.

### 3.3. Step 3 – Learning regression with parental mediators

Now include parental mediators in the learning regression. For each mediator (you can start with one composite index, then separate dimensions):

[
Y_{is1} = \alpha

* \tau'_1 SAM_s
* \tau'_2 SAMScore_s
* \tau'_3 SAMCam_s
* \theta M_{hs1}
* \phi Y_{is0}
* \delta' X_{is0}
* \theta_z Z_s
* \eta_{is}
  ]

Key objects:

* (\theta): association between parental mechanism (M) and learning, holding treatment and baseline performance constant.
* (\tau'_k): remaining direct effect of treatment arm (k) on learning after controlling for (M).

**Mediation logic (non-structural):**

* If:

  * Step 1: (\beta_k) (treatment → (M)) significant, and
  * Step 3: (\theta) significant, and
  * (|\tau'_k| < |\tau_k|) (treatment effect shrinks when (M) is in the model),

  then you can argue that **some of the treatment effect is mediated through changes in parental behaviour/beliefs**.

You can quantify the percentage reduction:

[
\text{Share mediated (rough)} \approx \frac{\tau_k - \tau'_k}{\tau_k}
]

for each treatment arm (k).

Important: be honest that (\theta) is **not causal** unless you make stronger assumptions (no unobserved confounders of M–Y link). Under syllabus constraints, you treat this as **suggestive evidence** about channels.

### 3.4. Optional: build a parental engagement index

To avoid multiple-testing chaos, you can build:

* (M^{eng}_{hs1}): standardized index of parental engagement (PCA or simple average of z-scores of time and attendance variables).
* (M^{exp}_{hs1}): standardized expectations index.

Then run the mediation exercise separately for (M^{eng}) and (M^{exp}), plus maybe one combined index.

This keeps the paper focused and reduces noise.

### 3.5. Identification and assumptions

What is causal and what is not:

* **Causal:**

  * Treatment → parental mechanisms (Step 1)
  * Treatment → learning (reduced form, Step 2)

  Because treatment is randomized at school level; you control for baseline outcomes and stratification.

* **Not fully causal (but informative):**

  * The exact proportion of the learning effect “explained” by parental mechanisms. For that you assume:

    * no important unobserved factors that affect both (M) and (Y) after controlling for baseline, treatment, and observed covariates;
    * that reverse causality (endline learning influencing reported (M)) is limited.

You acknowledge these limitations explicitly in the discussion.

---

## 4. Threats and how you handle them

1. **Selective attrition of parents or students**
   * Check if attrition rates differ by treatment arm and baseline covariates. ([RISE Programme][1])
   * If strong differences exist, you can:

     * Include controls for baseline covariates strongly predictive of attrition.
     * Optionally use IPW: weight observations by inverse probability of being observed at endline.

2. **Measurement error in parental variables**
   * Self-reported time and spending are noisy.
   * Using an index reduces noise; you can also aggregate to school level (average parental engagement in school (s)) and run school-level regressions as robustness.

3. **Within-school clustering and spillovers**
   * Parents talk to each other; treatment is at school level, so this is part of the treatment effect, not a threat.
   * Just use proper clustering of SEs at school/village.

4. **Multiple mediators and multicollinearity**
   * Parental engagement variables are correlated. Start with separate models for:
     * engagement index only,
     * expectations index only,
     * then a model including both.
   * Report that collinearity might make individual coefficients unstable but that the overall “shrinkage” of (\tau_k) is robust.


### 1. Research question and contribution

Remote primary schools in Indonesia suffer from chronically low learning outcomes despite large increases in education spending and teacher allowances over the past two decades.([World Bank][1]) In this context, the KIAT Guru program combines community-based social accountability (“Service Agreement” and “Community Score Card”) with performance-based incentives linked to the Teacher Special Allowance (TSA) for teachers in remote areas.([NBER][2]) Randomized assignment of 270 eligible schools across five remote districts into a control group and three treatment arms—social accountability only (SAM), SAM plus performance pay based on teacher presence (SAM+Cam), and SAM plus performance pay based on teacher service quality (SAM+Score)—has been shown to improve student learning, especially under SAM+Cam.([NBER][2])

Existing impact evaluations focus on two main margins: teacher behaviour (attendance, time on learning-enhancing activities) and student learning outcomes.([NBER][2]) Recent work documents that KIAT Guru interventions also increase parental investments in children’s education—higher education expenditures, reduced child labour, more hours supervising study at home, and more meetings with teachers—again with the largest impacts under SAM+Cam.([NBER][2]) However, these parental responses are treated as secondary outcomes; there is no systematic attempt to quantify how far the learning gains operate through changes in parental engagement and expectations, rather than only through direct effects on teachers. Complementary qualitative and conceptual work on “coherence” in community accountability emphasises that information and motivation of parents are central to KIAT Guru’s theory of change, but this is not turned into a formal mediation analysis.([RISE Programme][3])

This paper addresses that gap by asking: **to what extent do changes in parental engagement and expectations mediate the impact of KIAT Guru on student learning in remote Indonesian primary schools?** We first estimate the intent-to-treat (ITT) effects of each KIAT treatment arm on parental behaviours and beliefs, using the randomized school-level assignment and panel household surveys. We then examine the association between these parental mechanisms and student learning outcomes, conditioning on treatment and baseline test scores. Finally, we compare treatment coefficients in learning regressions with and without parental mediators to provide reduced-form evidence on the share of KIAT Guru’s learning impact that is plausibly channelled through parents. In doing so, the paper moves parental engagement from a narrative side effect to a quantified mechanism within a well-identified RCT framework.

---

### 2. Data and methodology

#### 2.1 Data and setting

The study uses microdata from the KIAT Guru impact evaluation. Eligible schools are primary schools under the Ministry of Education and Culture located in remote villages at least one hour from the district capital, with at least 70 students and at least three TSA-receiving teachers in 2017.([NBER][2]) A total of **270 schools** in **220 villages** across **five districts** (Ketapang, Sintang, Landak in West Kalimantan; East and West Manggarai in East Nusa Tenggara) were selected.([NBER][2]) Schools were randomly assigned, within strata defined by village connectivity and school characteristics, to one of four groups: Control, SAM, SAM+Cam, and SAM+Score.([NBER][2])

Three survey waves were conducted: a **baseline** in late 2016–early 2017, an **endline** roughly one year after implementation (early 2018), and a **follow-up** in 2019 for a subset of treatment arms.([NBER][2]) At each wave, the evaluation team collected: (i) student learning assessments in Indonesian and mathematics for all students in grades 1–5 at baseline and the same cohorts at endline; (ii) an unannounced Teacher Absence Survey; and (iii) structured interviews with principals, teachers, village officials, school and user committees, and a **random sample of 20 households per school** with children enrolled in the participating school, plus all panel parents.([NBER][2]) Parents were asked detailed questions on socio-economic characteristics, perceptions of school quality, interaction with teachers and schools, and their monetary and time investments in children’s education.([NBER][2])

For this paper, the main analysis focuses on the balanced panel of children and their surveyed parents observed at both baseline and endline in the 270 schools, using the student learning assessment (SLA) scores and household survey data. Learning outcomes are measured as grade-adjusted standardized scores combining Indonesian and mathematics, following the original evaluation.([NBER][2]) Parental mechanisms are constructed from the household survey: education expenditures in the past academic year, indicators of child labour, total weekly hours in which the child is accompanied while studying at home, frequency of parent–teacher meetings, satisfaction with school and teacher, and expectations about the child’s highest future education level.([NBER][2]) Where appropriate, we standardize and aggregate these dimensions into indices of parental engagement and parental expectations.

#### 2.2 Outcomes and mediators

Let (Y_{is1}) denote the grade-adjusted standardized learning score at endline for child (i) in school (s), and (Y_{is0}) the corresponding baseline score. The primary outcome of interest is (Y_{is1}). Parental mechanisms are denoted (M_{hs1}), where (h) indexes the parent or household associated with child (i). We distinguish:

* (M^{eng}_{hs1}): a standardized **parental engagement index** combining education expenditures, hours accompanying study, and number of meetings with teachers.
* (M^{exp}_{hs1}): a standardized **expectations index**, based on reported desired/expected educational attainment and satisfaction with the child’s learning and school quality.
* In robustness checks, we also examine the individual components (e.g. expenditures, accompaniment hours) separately.

Baseline values (M_{hs0}) are constructed analogously wherever the variables are available at baseline.

#### 2.3 Empirical strategy

Because schools were randomly assigned to treatments conditional on strata, the causal effect of KIAT Guru on parental behaviours and learning can be estimated using standard RCT estimators. We follow the main evaluation and use **ANCOVA** specifications, which have higher power than pure difference-in-differences in this setting.([NBER][2])

Let (SAM_s), (SAMScore_s), and (SAMCam_s) be dummy variables indicating the treatment arm for school (s), with Control as the omitted category. Let (\alpha_k) be strata fixed effects, (X_{is0}) a vector of baseline child and household characteristics, and (Z_s) baseline school characteristics.

**Step 1: ITT effects on parental mechanisms (treatment → M).**

For each mediator (M) (either an index or component), we estimate:

[
M_{hs1} = \alpha_k

* \beta_1 SAM_s
* \beta_2 SAMScore_s
* \beta_3 SAMCam_s
* \gamma M_{hs0}
* \delta' X_{hs0}
* \eta' Z_s
* \varepsilon_{hs}.
  ]

Here (\beta_1, \beta_2, \beta_3) capture the ITT impact of each KIAT arm on parental behaviour or expectations at endline, controlling for baseline levels and covariates. Standard errors are clustered at the school level. This step provides causal estimates of how KIAT Guru changes parental engagement and expectations, building on but extending the descriptive analysis of parental investments in the existing evaluation.([NBER][2])

**Step 2: ITT effects on student learning (treatment → Y).**

We reproduce and slightly adapt the main learning specification:

[
Y_{is1} = \alpha_k

* \tau_1 SAM_s
* \tau_2 SAMScore_s
* \tau_3 SAMCam_s
* \phi Y_{is0}
* \delta' X_{is0}
* \eta' Z_s
* \nu_{is}.
  ]

The coefficients (\tau_1, \tau_2, \tau_3) represent the causal impact of each treatment arm on endline learning, relative to control, conditional on baseline achievement and covariates. As in the original study, we expect SAM+Cam to yield the largest learning gains (around 0.17–0.20 standard deviations after one year).([NBER][2])

**Step 3: Reduced-form mediation analysis (treatment + M → Y).**

To assess the extent to which changes in parental mechanisms mediate the treatment effect on learning, we augment the learning regression with (M_{hs1}):

[
Y_{is1} = \alpha_k

* \tau'_1 SAM_s
* \tau'_2 SAMScore_s
* \tau'_3 SAMCam_s
* \theta M_{hs1}
* \phi Y_{is0}
* \delta' X_{is0}
* \eta' Z_s
* \upsilon_{is}.
  ]

We estimate separate models for (M^{eng}) and (M^{exp}), and then a combined model including both indices. The parameter (\theta) captures the association between the parental mechanism and learning, conditional on treatment and baseline controls. Comparing (\tau'_k) with (\tau_k) from Step 2 allows us to quantify how much the estimated treatment effect shrinks when parental behaviours or expectations are held constant. A simple measure of the share of the effect “explained” by mediator (M) is:

[
\text{Share mediated}_k \approx \frac{\tau_k - \tau'_k}{\tau_k},
]

for each treatment arm (k \in {SAM, SAMScore, SAMCam}).

This is a **reduced-form mediation** exercise, not a full structural identification of causal mediation. The treatment → M and treatment → Y links are causal because of randomization; the M → Y link is interpreted more cautiously as an adjusted association.

#### 2.4 Identification assumptions and limitations

The identification of ITT effects in Steps 1 and 2 relies on standard RCT assumptions: random assignment within strata, no interference across schools conditional on treatment, and balanced attrition. The original evaluation finds good covariate balance and no strong evidence that attrition differs systematically across treatment arms; we replicate and report these checks.([NBER][2])

The mediation step additionally assumes that, after controlling for baseline outcomes, covariates, treatment status, and strata, there are no unobserved factors that jointly determine both parental mechanisms and endline learning in a way that would fully confound (\theta). This is a strong assumption, so we interpret the mediation results as **suggestive evidence on channels**, not as exact causal decompositions. To probe robustness, we plan to: (i) construct alternative engagement indices; (ii) re-estimate models using school-level averages of parental indices to reduce idiosyncratic measurement error; and (iii) apply inverse-probability weights if attrition is found to depend on observables.([NBER][2])

[1]: https://documents1.worldbank.org/curated/en/552081590478574722/pdf/Community-Participation-and-Teacher-Accountability-Improving-Learning-Outcomes-in-Remote-Areas-of-Indonesia.pdf "World Bank Document"
[2]: https://www.nber.org/system/files/working_papers/w30758/w30758.pdf "Does Performance Pay Enhance Social Accountability? Evidence from Remote Schools in Indonesia"
[3]: https://riseprogramme.org/sites/default/files/2022-02/Role_Coherence_Strengthening_Community_Accountability_Indonesia.pdf?utm_source=chatgpt.com "The Role of Coherence in Strengthening ..."

