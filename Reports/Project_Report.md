# Future of Cinema vs OTT: Consumer Preferences and the Future of Movie Distribution

**Project type:** Marketing Research & Consumer Behaviour Analytics  
**Research method:** Primary survey, descriptive analysis and exploratory association analysis  
**Sample:** 88 responses in the supplied cleaned survey export

## Executive summary

This project examines how survey respondents choose between a theatrical release, waiting for a standard OTT release, and paying for same-day premium video-on-demand (PVOD). In the 88-response sample, 40 respondents (45.5%) selected cinema, 34 (38.6%) selected OTT, and 7 (8.0%) selected PVOD. A further 7 responses (8.0%) were unspecified and are retained as a data-quality category rather than treated as a real consumer choice. Cinema is the largest single option, but the margin over OTT is modest. The evidence supports a coexistence hypothesis and motivates title-specific release-window and pricing experiments—not a claim that one channel will replace the other.

## 1. Business context and problem

Film distributors, exhibitors and streaming platforms face a channel strategy decision: how should a title be distributed across theatrical, standard OTT and premium early-access windows? Consumers trade off the shared cinema experience, convenience, price and waiting time. The project uses survey evidence to understand stated preferences and to identify business questions worth testing.

## 2. Objectives and research questions

- Describe respondents' profile and reported OTT/cinema usage.
- Compare stated preference for cinema, OTT and PVOD in a hypothetical blockbuster scenario.
- Explore preference patterns by demographic and OTT-use segments.
- Examine associations among ordinal consumer-attitude items.
- Translate results into testable marketing and distribution recommendations.

## 3. Data and methodology

The supplied cleaned CSV contains 88 rows and 27 columns. One row is treated as one survey response. Key fields include age, gender, occupation, income group, city category, cinema visits, OTT usage/subscription, weekly OTT hours, a hypothetical blockbuster choice, preferred release gap, premium OTT price response, and five Likert attitude items. The analysis uses frequency distributions, within-segment cross-tabulations, Likert summaries and exploratory Spearman correlations. Chi-square tests are treated cautiously because small expected cell counts undermine asymptotic approximations.

## 4. Sample profile and data limitations

The sample is concentrated in the 15–24 age group (63 of 88; 71.6%) and students (59 of 88; 67.0%). Female respondents number 47 (53.4%), male respondents 38 (43.2%), and 3 responses are unspecified. Forty-four respondents (50.0%) report small-town/rural location, 24 (27.3%) Tier 2 and 16 (18.2%) metro. This composition is not representative evidence for all Indian movie consumers.

The supplied CSV has 88 records, and the inspected copy contains no exact duplicate rows. Likert item missingness ranges from 3 to 4 records; the open-ended decision factor is missing for 23 records. The OTT numeric-hours field has 34 missing values because the existing cleaning code maps `<1 hour` while the observed category label is `Less than 1 hour`. Use the original categorical hours field until the mapping is fixed. The OTT-user field also contains one ambiguous `yes;no` response and three unspecified entries. Missing and ambiguous values should not be silently recoded.

## 5. Main findings

### 5.1 Stated blockbuster choice

Cinema: 40/88 (45.5%); OTT: 34/88 (38.6%); PVOD: 7/88 (8.0%); Other/unspecified: 7/88 (8.0%). Among the three named options, cinema leads OTT by six respondents. This is a narrow descriptive margin, not proof of a statistically meaningful or population-level advantage.

### 5.2 OTT engagement

The category counts show 35 respondents in the 1–3 hours weekly group, 28 below one hour, 14 in 4–7 hours, 3 in 8–14 hours, 2 in 15+ hours and 6 unspecified. Use category labels, not the flawed numeric conversion, for segmentation.

### 5.3 Attitudes

Among non-missing responses, mean scores (1–5) are: home-movie preference 3.33 (n=85), cinema experience 3.27 (n=84), OTT convenience 3.39 (n=84), premium OTT willingness-to-pay 2.42 (n=84), and ticket-price barrier 3.21 (n=84). These averages are descriptive summaries of ordinal responses; the exact question anchors should accompany any interpretation.

### 5.4 Association analysis

The original notebook reports apparently significant chi-square results for gender, age, city and OTT hours. However, it includes unspecified categories and extremely small cells; its expected cell counts are sparse. After excluding unspecified gender/age/city/hour labels and unspecified choice answers, the diagnostic chi-square tests still have substantial expected-count sparsity. Therefore, do not present these p-values as reliable evidence of demographic association. A larger sample or exact/Monte Carlo methods with a pre-specified grouping plan are recommended.

The existing Spearman output shows a positive association between home-movie preference and OTT convenience (rho about 0.554, pairwise n=81), and weaker positive associations between home preference and premium OTT willingness-to-pay / ticket-price barrier. These are exploratory associations, not causal relationships.

## 6. Marketing and business implications

1. **Cinema remains relevant:** improve the perceived value of theatrical visits through selective bundles, premium formats and event-led experiences; evaluate incremental contribution rather than attendance alone.
2. **OTT is a close alternative:** platforms can emphasize convenience and predictable pricing, while studios should assess the trade-off between theatrical exclusivity and later streaming value.
3. **PVOD requires testing:** stated preference is small in this sample and does not establish a ₹499 price point. Test multiple prices and measure paid conversion.
4. **Use title-specific windows:** family films, spectacle-driven titles and niche releases may justify different channel strategies; this must be tested with title-level commercial data.

## 7. Recommended experiments and KPIs

- Cinema bundle A/B test: incremental paid attendance, average spend and contribution per visitor.
- Release-window comparison: total title contribution across theatrical and digital windows, including potential cannibalisation.
- PVOD randomized price test: conversion, revenue per eligible user, refunds and complaints.
- OTT retention experiment: 30-day retention and discount cost per retained subscriber.

## 8. Conclusion

Within this survey, cinema is the most selected single option, but OTT is close and PVOD has a smaller niche. The results point toward a multi-channel ecosystem rather than a simple cinema-versus-OTT winner. Because the sample is small and skewed toward young students, the conclusions should be used to form hypotheses and design larger studies or commercial pilots—not to estimate national consumer demand.

## 9. Reproducibility and project files

Run notebooks in order: `00_Project_Setup_and_Data_Audit.ipynb`, `01_Exploratory_Data_Analysis.ipynb`, `02_Statistical_Analysis_and_Robustness.ipynb`, and `03_Marketing_Insights_and_Recommendations.ipynb`. Install packages listed in `requirements.txt`. The project preserves the supplied cleaned data export and writes an analysis-ready copy separately.
