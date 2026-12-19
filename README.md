# Startup gender perception

How do people judge a startup founder's chances based on gender, age, education and background? This 2021 analysis uses a survey in which respondents rated hypothetical founder profiles, and looks at how ratings and response times differ by founder trait and by the respondent's own gender.

**Author:** Dr Preet Deep Singh (written while at Invest India, 2021).

**Early finding.** Ratings differ by founder gender and background, and respondents take different amounts of time depending on the profile they rate.

The work was later developed into the 2026 paper on founder gender and lay evaluations of startups ("Lack of Fit Without a Penalty?"), which is tracked outside this repository.

## Files
| File | What it is |
|---|---|
| `20210825Restart.R` | Loads the survey response files, renames columns and builds the analysis tables |
| `20210827GenderStartups1.Rmd` / `.pdf`, `20210827GenderStartups2.Rmd` | Drafts on founder gender |
| `20210901FounderEducation.Rmd` / `.pdf` | Founder education |
| `20210903FounderAge.Rmd`, `20210903FounderAge2.Rmd` (+ PDFs) | Founder age |
| `20210928FounderBackground.Rmd` / `.pdf` | Founder background (failed founder, government-employee parent and so on) |
| `Female12th.csv` | One of the survey response files |

## Data
The survey data are proprietary. Only `Female12th.csv` is in the repository; the scripts expect the other response files (for example `FailedFounder.csv`, `MaleIITIIM.csv`) in the working directory.

## Reproduce
Put the response CSVs in the repository folder, install `dplyr`, `stargazer`, `lubridate` and `formatR`, then knit any of the Rmd files.
