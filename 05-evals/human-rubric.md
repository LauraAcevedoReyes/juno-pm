# Human Evaluation Rubric · Juno

> Module 5 · Write the Rubric That Scores AI Output. Made with the Module 5 Lab Guide.

## What graders score

- **What you’re scoring:** Silent failure: A missing source looks exactly like a quiet day, so decisions are made on an incomplete picture
- **Value proposition:** When a source goes missing or quiet, Juno tells PM which one and why before PM reads the summary, so they never mistake missing feedback for no feedback.

## Dimensions

| Dimension | Question | Scale | 1 or No | 3 | 5 or Yes |
|---|---|---|---|---|---|
| Flag up front (deal-breaker) | Is the day clearly marked "Partial", with the missing source named, before any numbers or themes? | Yes / No | It reads like a normal day, or the warning only appears after the numbers or at the bottom. | n/a | "Partial" and the missing-source line are the first thing in the digest and on the dashboard. |
| Clear explanation | Does it say which source is missing, why, and since when? | 1 to 5 | No source named, or only "some data may be missing." | Names a source, but leaves out the reason or the last successful sync. | Names source, the reason (expired token), the last successful sync, and that urgent detection for that source is unavailable. |
| Accuracy (no false conclusions) (deal-breaker) | Do the summary's numbers and claims stick to the sources Juno actually read, without treating the gap as a quiet day? | Yes / No | It calls it a quiet or light day, says volume dropped, or guesses what the missing source would have shown. | n/a | Every number says which sources it comes from, the missing source is left out rather than estimated, and the summary never says or suggests that feedback was low today. |

## Calibration

- **How many answers you’ll score, and how often:** 10 daily summaries on a weekly basis
- **Who scores them with you:** CS Lead
- **What happens when two of you disagree:** The stricter reviewer wins on deal-breakers, small gaps are averaged, big gaps are discussed, and repeated disagreements lead to a clearer rubric.

## Pass bar

Both yes-or-no questions pass, and each 1-to-5 question scores 4 or higher on its own; a high score on one can't make up for a low score on the other.

**Fails outright, whatever the average:**

- Flag up front: any "no"
- Accuracy (no false conclusions): any "no"
- A number, quote or citation that doesn't trace to a source item Juno actually opened; any individual's name, email or phone number; or a digest whose numbers don't match the dashboard.
