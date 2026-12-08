# validacion_de_hipotesis_de_negocio_con_pruebas_estadisticas
Business Hypothesis Validation Using Statistical Tests (A/B Testing).

Statistical analysis of an A/B experiment on the landing page of an ecommerce company, to decide which version to implement based on conversion rate, average spend, and behavior by traffic channel and user type.

The tools used in Python are pandas, scipy, statsmodels, seaborn and matplotlib, within a Jupyter Notebook.

Executive summary

Context & objective:

Central question of the analysis: which landing page version (A or B) generates a higher conversion rate and higher average spend per user, and what differences exist by traffic source and user type?

The analysis shows that page B outperforms page A in both conversion rate and average spend, with statistically significant differences. Traffic source has a significant but small association with conversion, while user type shows no relationship.

Data coverage:

The analysis covers 40,000 users exposed to the experiment during January 2026 (from the 1st to the 28th), evenly distributed between version A (19,982) and version B (20,018). The dataset (landing_experiment.csv) includes region, device, traffic source, user type, conversion and spend, and has no null values or duplicate users. Of the total, 5,706 users (14.3%) converted.

Methodology:

Verifying that each user_id was unique. To compare average spend, only users who converted were considered, since gasto (spend) is 0 for the rest.

Statistical tests were applied according to the type of question:

Average spend (A vs. B): Levene's test to compare variances and Welch's t-test (equal_var=False).
Conversion rate (A vs. B): two-proportion z-test.
Conversion by traffic source and by user type: chi-square test of independence.

The results were supported with count and proportion charts for each categorical variable.

- By traffic source, Email has the highest conversion rate (14.99%), followed by Ads (14.74%), Referral (13.88%) and Organic (13.79%). 
- Organic contributes the largest volume of conversions (2,480), but because it concentrates more traffic, not because it has the best rate.
- The rates for New users (14.36%) and Returning users (14.09%) are practically the same.

Recommendations

It is recommended to implement page B as the default version, since it outperforms A in conversion and average spend with statistically significant differences. Regarding channels, Email and Ads should be evaluated for their higher relative efficiency, and Organic should be reviewed for its volume scale, but before reallocating budget, information on costs, CAC, revenue per channel and ROI is needed. Since user type is not related to conversion, segmenting the strategy by this criterion is not recommended.
