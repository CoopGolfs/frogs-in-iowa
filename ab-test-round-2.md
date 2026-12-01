# A/B Test Plan, Round 2: Home Page Headline (1 to 7 rating)

Cooper Jennings · MKTG:4400 Digital Marketing · Fall 2026
Site: https://coopgolfs.github.io/frogs-in-iowa/

> **Status of this file (read first).** This file was written and committed on **30 November 2026**, *after* the Round 2 trials were run on **19 November 2026**. It records the design that the Round 2 workbook used. It is **not** a plan that existed before the data, and its commit timestamp does not claim to be. Round 1, whose plan (`ab-test-plan.md`) was committed on 6 November before any trial, remains the graded test. Round 2 is a second, exploratory test and is not a replacement for Round 1. Results and problems are in `ab-test-round-2.md`.

## 1. The page and the single element being changed

- **Page:** home page.
- **Element:** the headline (H1). Nothing else differs between versions.

| Version | Headline | Where it lives |
|---|---|---|
| A (current) | Iowa Frog Sounds: Find Out What You Heard Near the Water | `index.html` |
| B | Heard a Frog or Toad Tonight? Match the Sound to the Species | `index-b.html` (noindex, not in the sitemap) |

The page text shown to the model is the same frozen text used in Round 1 (see Section 3 of `ab-test-plan.md`).

## 2. Hypothesis and reasoning

**Prediction:** Version B will receive a higher mean likelihood-to-keep-reading rating (1 to 7) than Version A, by at least 0.5 rating points. This could turn out wrong in either direction.

**Reasoning:** The headline is the first thing an impatient searcher reads. Version A describes the site. Version B asks the question the visitor is sitting with ("Heard a frog or toad tonight?"), so it should look more likely to answer them quickly.

**Why a second round:** Round 1 asked a yes/no question and all 100 answers were "yes," so it could not separate the headlines. A 1 to 7 rating gives the answers room to differ.

**About the 0.5 figure:** it was a placeholder in the workbook template and was not changed before the trials. It is stated here as the threshold the workbook used, not as an independently reasoned prediction.

## 3. Model, persona, prompt and assignment

- **Model:** Claude Sonnet 5.5 in claude.ai, checked in the model menu for every trial.
- **Settings:** extended thinking off, web search off, memory off. A brand-new chat for every trial with no memory of earlier trials.
- **Page given to the model:** the full frozen page text, pasted into the chat, the same way every time.
- **Persona:** an impatient Iowa City homeowner who just heard an unfamiliar noise at night.
- **Assignment:** 50 trials for A and 50 for B, in a randomly shuffled order that was fixed in the workbook (Trials sheet, column B) before the first trial.

**Exact prompt (identical for every trial; the page text follows it):**

> You are a homeowner in Iowa City who just heard an unfamiliar noise outside your bedroom window at night. You have been searching for ten minutes, you are impatient, and you only keep reading a page if it looks like it will answer your question quickly. Read the web page below and decide whether you would keep reading to find out what is making the noise. On a scale from 1 (definitely would not keep reading) to 7 (definitely would keep reading), rate how likely you are to keep reading this page to find out what is making the noise. Start your answer with the number alone, then give one sentence of reasoning.

The only change from the Round 1 prompt is its last sentence, which was "Answer yes or no, then give one sentence of reasoning."

## 4. Primary outcome and how it is measured

- **Outcome:** the rating (a whole number from 1 to 7) given in each answer.
- **Measurement:** the first number in the answer is recorded in the workbook. An answer with no number is recorded as "none," kept, reported and left out of the averages. Trials are never rerun, except a technical failure where no answer was produced.

## 5. Sample size and dates

- **Sample size:** 100 trials, 50 per version. All 100 were collected, with no stopping early.
- **Date:** all 100 trials were run on 19 November 2026.

## 6. The comparison, and what counts as support

- **Comparison:** the difference in mean rating, B minus A, tested with a Welch two-sample t-test (two-sided, significance bar 0.05) with a 95% interval.
- **Support for the hypothesis:** p below 0.05 **and** B higher than A by at least 0.5 points.
- **Other readings used by the workbook:** B higher by more than chance but by less than 0.5 is "partly supported"; no difference larger than chance is "inconclusive"; A significantly higher is "not supported."
- **Added checks:** because the ratings turned out almost all 5s and 6s, the results file also reports a Mann-Whitney test and Fisher's exact test on "rated 6 or higher." These were added after seeing the data and are reported as robustness checks, not as the primary comparison.

## 7. Stopping rule

Collect all 100 trials, with no peeking and no early stop.

## What actually happened

See `ab-test-round-2.md` for the results, the departures from this design (no plan committed first, trials run after the 17 November launch date, the November date confound) and the known problems. The raw data, with every full output, is in `AB_TEST.xlsx`.
