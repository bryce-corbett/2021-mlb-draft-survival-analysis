# From Draft Day to the Big Leagues
Survival analysis of the 2021 MLB Draft class.
STAT 4770 final project, Cal Poly, Fall 2026.
Team: Bryce Corbett, Scarlet Kwan, Sofia Jachno

## Question
How long does it take drafted players to reach MLB, and do school
type and draft round change the chance of getting there?

## Data
565 players who signed after the 2021 draft, pulled from the public
MLB Stats API. Followed from draft day (July 11, 2021) to
September 30, 2026. Leaving baseball is treated as a competing event.

## Methods
- Kaplan-Meier, log-rank tests
- Cumulative incidence and Gray's test
- Cox proportional hazards (unadjusted, adjusted, stratified)
- Fine-Gray model
- Diagnostics: Schoenfeld residuals, dfbeta, deviance residuals

## Key findings
- Draft round is the strongest predictor of reaching MLB.
- After adjusting for round, high school players were less likely
  to debut than 4 year college players (HR = 0.54, SHR = 0.59).
- Treating players who left as censored overstates debuts
  (32% vs 24% within five years).

## Files
- writeup.pdf - full report
- writeup.qmd - Quarto source
- data/ - cleaned data

## How to run
Open writeup.qmd in RStudio and render. Needs the survival, cmprsk,
and knitr packages.
