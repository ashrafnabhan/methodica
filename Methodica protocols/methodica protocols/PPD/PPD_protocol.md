---
bibliography: references.bib
csl: vancouver.csl
---

# Mode of Delivery, In-Hospital Mistreatment, and Postpartum Depression: A Case-Control Study Protocol

*Study Protocol*

+------------------+------------------------------------------------------------------------------------------------------+
| **Field**        | **Detail**                                                                                           |
+==================+======================================================================================================+
| Protocol title   | Mode of delivery, in-hospital mistreatment, and postpartum depression: a case-control study protocol |
+------------------+------------------------------------------------------------------------------------------------------+
| Protocol version | Version 1.0                                                                                          |
+------------------+------------------------------------------------------------------------------------------------------+
| Version date     | 14 September 2026                                                                                    |
+------------------+------------------------------------------------------------------------------------------------------+
| Institution      | Faculty of Medicine, Ain Shams University                                                            |
+------------------+------------------------------------------------------------------------------------------------------+
| Study sites      | Ain Shams University Hospitals, Cairo, Egypt                                                         |
+------------------+------------------------------------------------------------------------------------------------------+

# Part A — General Info

## 1. Title

Mode of delivery, in-hospital mistreatment, and postpartum depression among postpartum women: a case-control study protocol.

## 2. Protocol Version

+--------------------+-------------------+-----------------------------------------+
| **Version number** | **Version date**  | **Summary of changes**                  |
+====================+===================+=========================================+
| Version 1.0        | 14 September 2026 | Original version — no prior amendments. |
+--------------------+-------------------+-----------------------------------------+

## 3. Protocol Summary

**Background**: Postpartum depression (PPD) is a common complication of the postpartum period with adverse consequences for maternal well-being, infant development, and the wider family. The independent contributions of mode of delivery (cesarean section versus vaginal delivery) and of women's experience of mistreatment during childbirth to the risk of PPD remain incompletely characterized, particularly after accounting for major maternal morbidity.

**Design**: Unmatched case-control study conducted in a single tertiary obstetric setting.

**Participants**: Cases are postpartum women who screen positive for depression on a validated instrument, confirmed by clinical assessment; controls are postpartum women from the same source population who screen negative, recruited over the same period.

**Main exposure:** mode of delivery (cesarean section vs vaginal delivery).

**Other exposure of interest:** mistreatment experienced during the hospital stay for childbirth.

**Confounders:** peripartum hysterectomy, postpartum hemorrhage, blood transfusion, ICU admission, perinatal death.

**Analysis**: Multivariable logistic regression will be used to estimate adjusted odds ratios (aOR) with 95% confidence intervals for the association of each exposure with PPD.

## 4. Sponsor and Funder Details

This is an investigator-initiated study based at the Faculty of Medicine, Ain Shams University. No external funding has been obtained; the study will be conducted using departmental resources

## 5. Conflict of Interest Statement

The investigators declare that they have no financial or non-financial competing interests that could be perceived to influence the design, conduct, analysis, or reporting of this study.

## 6. Investigators

### 6a–6c. Names, affiliations, and contact details

+------------------------+-------------+-------------------------------------------+-------------+
| **Role**               | **Name**    | **Affiliation**                           | **Contact** |
+========================+=============+===========================================+=============+
| Principal Investigator | Name        | Faculty of Medicine, Ain Shams University | Email       |
+------------------------+-------------+-------------------------------------------+-------------+
| Co-investigator        | Name        | Faculty of Medicine, Ain Shams University | Email       |
+------------------------+-------------+-------------------------------------------+-------------+
| Research fellows       | Name        |                                           | Email       |
+------------------------+-------------+-------------------------------------------+-------------+

# Part B — Introduction

## 7. Background, Prior Research, and Rationale

### 7a. Background

Postpartum depression (PPD) is a non-psychotic depressive episode occurring in the weeks to months following childbirth. It is associated with impaired maternal functioning, disrupted mother-infant bonding, and downstream effects on child cognitive and emotional development. Identifying modifiable, care-related risk factors for PPD is a priority for maternity services. [@Howard2014; @Gopalakrishnan2024]

### 7b. Review of prior research

Existing literature on the association between cesarean delivery and PPD is inconsistent, with some studies reporting increased risk after cesarean (particularly unplanned or emergency cesarean) and others finding no association once indication for delivery and peripartum complications are accounted for. Separately, a growing body of work has linked women's experience of disrespectful or abusive care during labor and delivery to adverse postpartum psychological outcomes. [@Khamidullina2025; @Liu2022]

### 7c. Rationale

Evidence remains limited on the independent associations of mode of delivery and mistreatment during childbirth with PPD, particularly after accounting for major maternal morbidity and perinatal mortality. This gap is particularly evident in low- and middle-income countries (LMICs), where evidence remains limited. [@Roddy2023]

The present study addresses this gap by examining both exposures simultaneously within a single analytical framework and generating locally relevant estimates in a setting where such evidence is currently scarce.

## 8. Aims, Objectives, and Analytic Intent

### Aim

To investigate the relationship between mode of delivery, hospital mistreatment, and postpartum depression among postpartum women.

### Primary Objective

To determine whether cesarean section is associated with increased odds of postpartum depression compared with vaginal delivery.

### Secondary Objectives

1.  To assess the association between mistreatment during hospital childbirth and postpartum depression.

2.  To estimate the magnitude of association after adjustment for major obstetric complications.

3.  To evaluate whether the association between cesarean delivery and postpartum depression remains after controlling for confounders.

### Hypotheses

#### Primary Hypothesis

Women who delivered by cesarean section have higher odds of postpartum depression than women who delivered vaginally.

#### Secondary Hypothesis

Women exposed to mistreatment during childbirth have higher odds of postpartum depression than women not exposed to mistreatment.

### Research Intent

The study aims to estimate **associations** between childbirth exposures and postpartum depression.

# Part C — Methods

## 9. Study Design and Setting

### 9a. Study design

Hospital-based **unmatched case-control study**.

**Time Dimension**

Retrospective assessment of exposure among postpartum women..

### 9b. Study setting

The study will be conducted in the follow-up clinic in a tertiary referral maternity unit affiliated with the Faculty of Medicine, Ain Shams University, Cairo, Egypt. Typical annual delivery volume is approximately 16,000 deliveries.

## 10. Study Schedule

+---------------------------------------------+-----------------------+
| **Milestone**                               | **Planned timeframe** |
+=============================================+=======================+
| IRB approval                                | Month 1-2             |
+---------------------------------------------+-----------------------+
| Finalizing data collection tools            | Month 2               |
+---------------------------------------------+-----------------------+
| Training of data collectors                 | Month 3               |
+---------------------------------------------+-----------------------+
| Participant recruitment and data collection | Months 3–6            |
+---------------------------------------------+-----------------------+
| Data entry, cleaning, and management        | Months 3–7            |
+---------------------------------------------+-----------------------+
| Statistical analysis                        | Months 7–8            |
+---------------------------------------------+-----------------------+
| Report preparation                          | Months 8–9            |
+---------------------------------------------+-----------------------+

## 11. Sample Size

The sample size will be calculated (in R v4.6 [@RCoreTeam2026] using epiR package v2 [@fleiss2003; @epiR2093]) for unmatched case-control studies using:

- Expected prevalence of cesarean delivery among controls: 0.6

- Minimum detectable odds ratio: 4

- 80% statistical power

- 95% confidence level

- Case:control ratio of 1:2

epi.sscc(OR = 4,p0 = .6,n = NA,power = .8,r = 2,sided.test = 2,conf.level = .95,method = "unmatched")

Assuming a control-group cesarean section prevalence (p0) of 60%, and specifying a minimum detectable odds ratio of 4.0 (giving a corresponding case-group prevalence, p1, of approximately 85%), with a two-sided α of 0.05 and 80% power, the calculation yields 33 cases and 66 controls.

## 12. Sampling Frame and Sampling Strategy

Sampling frame: all women who deliver at the study hospital and attend the routine postpartum follow-up visit within the defined postpartum window during the study period.

Sampling strategy: consecutive sampling of eligible women presenting for postpartum follow-up will be screened for depressive symptoms. Women who screen positive (cases) and a comparison group of women who screen negative (controls), drawn from the same source population and recruitment period, will be invited to participate, in an approximate 1:2 case-to-control ratio. Controls will not be individually matched to cases but will be broadly restricted to the same recruitment period to reduce time-related confounding.

## 13. Participant Selection

### Case definition

Postpartum women who (a) deliver at the study hospital, (b) attend follow-up between 4 and 12 weeks postpartum, and (c) screen positive for depressive symptoms on a validated instrument (Edinburgh Postnatal Depression Scale (EPDS) score ≥10), with the diagnosis confirmed by a structured clinical interview consistent with DSM-5 criteria for a major depressive episode with peripartum onset.

### Control definition

Postpartum women delivering at the same hospital during the same recruitment period, assessed at a comparable postpartum interval, who screen negative on the same instrument (EPDS \<10) and report no current or past diagnosis of a depressive or other major psychiatric disorder.

### Inclusion criteria (cases and controls)

- Age 18–45 years
- Delivered within previous 12 months
- Willing and able to provide informed consent

### Exclusion criteria (cases and controls)

- Pre-existing, previously diagnosed psychiatric disorder or antenatal depression documented before delivery
- Known current substance use
- Significant cognitive impairment precluding valid interview

## 14. Study Variables and Data Sources

+-------------------------------------------+------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------+
|                                           |                  |                                                                                                                                                                                                                                                                                                         |                               |
+===========================================+==================+=========================================================================================================================================================================================================================================================================================================+===============================+
| **Variable**                              | **Role**         | **Definition**                                                                                                                                                                                                                                                                                          | **measurement - Data source** |
+-------------------------------------------+------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------+
| Postpartum depression                     | Outcome          | EPDS score ≥10 confirmed by structured clinical interview (DSM-5 criteria)                                                                                                                                                                                                                              | Interview                     |
|                                           |                  |                                                                                                                                                                                                                                                                                                         |                               |
|                                           |                  |                                                                                                                                                                                                                                                                                                         | Clinical assessment           |
+-------------------------------------------+------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------+
| Mode of delivery                          | Main exposure    | Cesarean section vs vaginal delivery (with sub-classification of elective vs emergency cesarean)                                                                                                                                                                                                        | Questionnaire                 |
+-------------------------------------------+------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------+
| Mistreatment during childbirth            | Exposure         | Self-reported experience of disrespectful or abusive care during labor and delivery, assessed with a validated mistreatment-during-childbirth instrument covering the following domains: physical abuse, verbal abuse, stigma/discrimination, failure to meet professional standards, and poor rapport. | Questionnaire                 |
+-------------------------------------------+------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------+
| Peripartum hysterectomy                   | Confounder       | Hysterectomy performed during or immediately after the index delivery (yes/no)                                                                                                                                                                                                                          | Medical records               |
+-------------------------------------------+------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------+
| Postpartum hemorrhage                     | Confounder       | Estimated blood loss ≥ 500 mL (vaginal) or ≥ 1000 mL (cesarean), or clinical diagnosis per hospital protocol (yes/no)                                                                                                                                                                                   | Medical records               |
+-------------------------------------------+------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------+
| Blood transfusion                         | Confounder       | Receipt of blood or blood products during the peripartum period (yes/no)                                                                                                                                                                                                                                | Medical records               |
+-------------------------------------------+------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------+
| ICU admission                             | Confounder       | Admission to intensive/high-dependency care during the peripartum period (yes/no)                                                                                                                                                                                                                       | Medical records               |
+-------------------------------------------+------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------+
| Perinatal death                           | Confounder       | Death of a fetus or newborn occurring from 28 completed weeks of pregnancy through the first 7 completed days of life (yes/no)                                                                                                                                                                          | Medical records               |
+-------------------------------------------+------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------+
| Sociodemographic and obstetric covariates | Other covariates | Maternal age, parity, gestational age, education, socioeconomic status, pregnancy intendedness, breastfeeding status, smoking during pregnancy, general anesthesia. \| Interview                                                                                                                        |                               |
+-------------------------------------------+------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------+

## 15. Data Management

Data will be collected on a structured case report form and entered into a password-protected electronic database. Each participant will be assigned a unique study identifier; identifying information will be stored separately from the research dataset. A random sample of entries will undergo double data entry to check for transcription errors. Access to the identifiable dataset will be restricted to named study personnel.

## 16. Blinding Procedures

Given the nature of the exposures and outcome, blinding of participants to their own delivery mode or mistreatment experience is not applicable. Where feasible, interviewers administering the depression screening instrument will be kept unaware of the participant's mode of delivery and prior mistreatment responses to limit interviewer bias. Statisticians conducting the primary analysis will work with a de-identified dataset.

## 17. Potential Biases

- Recall bias: retrospective self-report of mistreatment during childbirth may be influenced by current mood state; mitigated by administering validated instruments within a defined, relatively short postpartum window and using structured, behaviorally anchored questions.
- Selection bias: women with depressive symptoms may be less likely to attend postpartum follow-up; mitigated by active screening of all eligible attendees and women attending the psychiatry unit.
- Interviewer bias: mitigated through use of validated instruments, standardized interviewer training, and partial blinding as described above.

## 18. Statistical Analysis Plan

Descriptive statistics will summarize baseline characteristics of cases and controls (frequencies and percentages for categorical variables; means with standard deviations or medians with interquartile ranges for continuous variables, as appropriate to their distribution). Comparisons between cases and controls will use the chi-square test (or Fisher's exact test for small expected cell counts) for categorical variables, and the independent-samples t-test or Mann-Whitney U test for continuous variables.

Univariable logistic regression will be used to estimate crude odds ratios (OR) with 95% confidence intervals for the association between each exposure/covariate and postpartum depression. Variables associated with the outcome at a pre-specified threshold (p \< 0.2) in univariable analysis, together with mode of delivery, mistreatment during childbirth, and the five pre-specified confounders (hysterectomy, postpartum hemorrhage, blood transfusion, ICU admission, perinatal death), will be entered into a multivariable logistic regression model to estimate adjusted odds ratios (aOR) with 95% confidence intervals.

Model diagnostics will include assessment of multicollinearity (variance inflation factors) and goodness-of-fit. A pre-specified interaction term between mode of delivery and mistreatment during childbirth will be tested to explore possible effect modification.

A two-sided p-value \< 0.05 will be considered statistically significant.

Analyses will be conducted using R v4.6 [@RCoreTeam2026].

## 19. Withdrawals and Replacements

### 19a. Withdrawals

Participation is voluntary; participants may withdraw at any time without any effect on their clinical care. Data collected up to the point of withdrawal will be retained for analysis unless the participant specifically requests deletion.

### 19b. Replacements

Enrolled participants who withdraw before completing data collection will be replaced by the next eligible participant meeting the same case or control status, to preserve the target sample size.

## 20. Handling of Missing Data

The extent and pattern of missing data will be described for each variable. If missingness is \<5% and plausibly random, a complete-case analysis will be performed. If missingness is more substantial, multiple imputation will be considered, and results will be compared between complete-case and imputed analyses as a sensitivity check.

## 21. Follow-up

This study involves a single postpartum assessment of exposure and outcome status and does not include longitudinal follow-up.

## 22. Study Monitoring

The principal investigator will review recruitment logs, data completeness, and protocol adherence on a monthly basis throughout the recruitment period. Any protocol deviations will be documented and reported to the ethics committee as required.

## 23. Training of Data Collectors

All interviewers and data collectors will receive standardized training before recruitment begins, covering: the study protocol and eligibility criteria; the informed consent process; standardized administration of the depression screening instrument and mistreatment questionnaire; recognition of and response to disclosures of self-harm or suicidal ideation (including a pre-specified referral pathway to psychiatric services); and consistent data recording procedures. Training will be documented and refreshed if new staff join the study team.

## 24. Quality Assurance

- Piloting of all data collection instruments on a small sample (approximately 10% of the target sample size) not included in the main analysis, to assess clarity, cultural acceptability, and administration time.
- Periodic supervision and spot-checks of interviews by the principal investigator or a designated co-investigator.
- Data discrepancy resolution for a random subset of records.
- Documented standard operating procedures for recruitment, consent, interviewing, and data handling.

# Part D — Ethical considerations

## 25. Ethical Approval

This protocol will be submitted for review and approval to the Research Ethics Committee, Faculty of Medicine, Ain Shams University, prior to the start of recruitment. Recruitment will not begin until written approval has been obtained; any subsequent amendments will be submitted for approval before implementation.

## 26. Informed Consent

### 26a. Consent process

Written informed consent will be obtained by trained members of the research team from all participants after a full explanation, in Arabic, of the study's purpose, procedures, risks and benefits, confidentiality safeguards, and the voluntary nature of participation, including the right to withdraw at any time. For participants who are unable to read, the consent form will be read aloud in the presence of an impartial witness, who will co-sign the form.

### 26b–26c. Consent documentation

Consent will be sought from all participants; no waiver of consent is planned. Consent forms and any translated versions will be maintained as an annex to this protocol and made available upon request from the principal investigator.

## 27. Risks, Adverse Events, Confidentiality, and Incentives

### 27a–27b. Risks and management of study-related events

Anticipated risks are minimal and primarily psychological — for example, mild discomfort when discussing the childbirth experience or mood symptoms. Participants who screen positive for significant depressive symptoms, or who disclose suicidal ideation or intent, will be referred through a pre-specified pathway to the hospital's psychiatric service for further assessment and care, regardless of their case/control status. Any such referral will be documented.

### 27c. Data confidentiality

Study data will be pseudonymized using a unique study identifier; the key linking identifiers to study data will be stored separately and securely, accessible only to the principal investigator. Data will not be shared in an identifiable form outside the research team.

### 27d. Incentives

No monetary incentives will be offered for participation, to avoid undue inducement.

## 28. Public and patient Involvement

Prior to finalizing the data collection instruments, feedback on the clarity, cultural acceptability, and sensitivity of the items — particularly those addressing mistreatment during childbirth and depressive symptoms — will be sought from a small group of postpartum women who will not be included in the main study sample, and their feedback will be incorporated into the final tools.

# Part E — Reporting and Dissemination

## 29. Communication and Dissemination of Results

### 29a. Communication to stakeholders

Study findings will be reported to the Research Ethics Committee on completion of the study and shared with the hospital administration. A plain-language summary of aggregate findings will be made available to participants who request it.

### 29b. Publication and data-sharing arrangements

Findings will be submitted for publication in a peer-reviewed journal and presented at relevant scientific conferences, irrespective of the direction or statistical significance of the results.

### 29c. Authorship

Authorship will be determined in accordance with the International Committee of Medical Journal Editors (ICMJE) recommendations, based on substantial contribution to conception/design, data acquisition/analysis/interpretation, drafting or critical revision, and final approval of the manuscript.

# Part F — Others

## 30. Use of Large language models

Generative AI tool (Claude) was used to assist in structuring this document according to the SPIROS checklist. [@Mahajan2023] All AI-assisted content has been reviewed, verified, and edited by the investigators, who take full responsibility for the scientific accuracy, integrity, and originality of the final protocol.

## 31. Source of Funding

This is an investigator-initiated study based at the Faculty of Medicine, Ain Shams University. No external funding has been obtained; the study will be conducted using departmental resources

## 32. Open science

### 33a. Study registration

The protocol will be registered on the Open Science Framework (OSF) before data collection begins.

### 33b. Data sharing plan

Upon publication and subject to Research Ethics Committee approval, a de-identified participant-level dataset, the statistical analysis plan, and study instruments (case report form, mistreatment questionnaire, and informed consent form) will be made available to qualified researchers upon reasonable request to the institution. Access to the dataset will be subject to applicable Egyptian laws and regulations and any required clearance or approval from the relevant national security authorities.

# References