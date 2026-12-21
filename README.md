# Which College Majors Are Safest from AI?

### An Exploratory Analysis of AI Exposure Across 285 Academic Majors and 1,505 Occupation Mappings

**TidyTuesday – October 20, 2026**

## Project Overview

Artificial intelligence is changing the way industries operate, raising questions about how different careers and academic disciplines may be affected.

This project investigates how AI exposure varies across college majors and occupations, whether graduate weighting changes academic-field averages, and whether AI exposure is associated with median starting salaries.

The analysis was conducted using R and the Tidyverse ecosystem.

## Research Questions

- Which academic fields have the highest and lowest average AI exposure?
- Does weighting academic fields by the number of graduates change the results?
- Which occupations have the highest and lowest AI exposure?
- Is there a relationship between AI exposure and median starting salary?

## Datasets

Two datasets were used:

| Dataset | Description |
|---|---|
| `ai_salary_majors` | 285 academic majors with salary, AI exposure, and graduate information |
| `major_occupations` | 1,505 records connecting academic majors to occupations and AI exposure scores |

The datasets were combined using the Classification of Instructional Programs code (`cip4`).

## Tools & Technologies

- **R**
- **Tidyverse**
- **dplyr** – Data manipulation and aggregation
- **ggplot2** – Data visualization
- **R Markdown** – Reproducible reporting

## Analysis

![tidytuesday3](screenshots/tidy3.png)

The project includes:

- Data cleaning and exploratory data analysis
- Missing-value analysis
- Dataset joins and relationship analysis
- Average AI exposure across academic fields
- Graduate-weighted averages
- Occupation-level exposure rankings
- Pearson correlation analysis
- Simple linear regression
- Data visualization using ggplot2

![tidytuesday1](screenshots/tidy1.png)

## Key Findings

- AI exposure varied considerably across academic fields and occupations.
- Mathematics and Statistics, Philosophy and Religious Studies, and English Language and Literature were among the fields with the highest average AI exposure.
- Several hands-on and technical disciplines appeared among the lower-exposure fields.
- Graduate weighting changed exposure estimates for certain academic fields, particularly Psychology and Social Sciences.
- AI exposure had virtually no linear relationship with median starting salary in this dataset.

![tidytuesday2](screenshots/tidy2.png)

## Project Files

- `tidytuesday_ai_analysis.Rmd` – R Markdown source code
- `tidytuesday_ai_analysis.html` – Rendered HTML report

## Data Source

[TidyTuesday – October 20, 2026](https://github.com/rfordatascience/tidytuesday/tree/main/data/2026/2026-10-20)

## Limitations

AI exposure scores do not directly measure the probability that an occupation will be eliminated. The analysis examines associations and patterns rather than establishing causal relationships. Graduate-weighted averages are aggregate estimates and do not represent the individual exposure of every graduate.

---

**Author:** Ricardo Urbina  
**Project:** TidyTuesday – October 20, 2026
