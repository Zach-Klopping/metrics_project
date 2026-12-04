Outcome Measure (Main): 

| `X4EVRATNDCLG` | Ever attended college or trade school after high school by February 2016; imputed version, coded 0/1 |

Outcome Measure (Secondary):

| `X4PS1LEVEL` | First institution's level: four-year, two-year, or less than two-year |

Causal Effects: 
| `X2FAMINCOME` | Family income from all sources in 2011 |

* | Expected financial returns | `X2S2EARNHS`, `X2S2EARN2YPUB`, `X2S2EARN4Y` | Expected annual starting earnings with a high school diploma, two-year degree, or four-year degree |

* This will be a variable we calculate that is the difference between a four-year degree earnings beliefs and high school diploma earnings beliefs. 

Interaction Term

Controls: 
| `X3TGPAWGT` | Overall honors-weighted GPA |

| `X1RACE` | Baseline student race/ethnicity composite; recommended baseline control |

| `X1SEX` | Baseline student's sex composite, drawn from student/parent questionnaires and the school roster | 1 = male, 2 = female, -9 = missing |

| `X1PARPATTERN` | Baseline household parent/guardian relationship pattern; recommended household structure measure |

| `X1TXMTSCOR` | Standardized math assessment scores in 2009



Alternative Specification (Instead of Income): 
| `X1PAREDU` | Highest education attained by either parent living in the household |

| Expected financial returns | `X2S2EARNHS`, `X2S2EARN2YPUB`, `X2S2EARN4Y` | Expected annual starting earnings with a high school diploma, two-year degree, or four-year degree |