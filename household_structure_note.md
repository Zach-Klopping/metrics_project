# Why we removed household structure

Household structure (`X1PARPATTERN`) was the largest source of sample loss after requiring valid college credits and both expected earnings responses. Of the 1,996 students excluded at that stage, 1,643 were missing household structure. For 1,092 of those students, it was the only missing model variable. Almost all missing household structure values were coded as survey nonresponse (`-8`).

We removed household structure from the additive and interaction models for both outcomes in [analysis.ipynb](analysis.ipynb). The models still use HC1 robust standard errors. For each outcome, the additive and interaction models use the same students.

| Outcome | Sample before → after | Additive premium p-value before → after | Joint interaction p-value before → after |
|---|---:|---:|---:|
| College credits | 6,128 → 7,220 | 0.178 → 0.114 | 0.053 → 0.151 |
| Cumulative college GPA | 5,871 → 6,898 | 0.014 → 0.081 | 0.437 → 0.159 |

Income quartile remains jointly significant for both outcomes (p < 0.001). The earnings premium is statistically insignificant at the 5% level for both outcomes after expanding the samples. For college GPA, dropping household structure while keeping the original students still gave a significant premium estimate (p = 0.008). The GPA result changed when the additional students entered the sample.


*** Sample's across two analysis's are slightly different becaise people who dodn't attend college won't have a gpa. 