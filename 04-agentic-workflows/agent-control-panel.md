# Agent Control Panel · Juno

> Module 4 · Decide When an Agent Acts on Its Own. Made with the Module 4 Lab Guide.

## Agent Plan

**Autonomy level:** 2 Semi-Autonomous (human-in-the-loop)

**Why this level:** Juno works on its own to read feedback across Jira, Notion, Slack and Email, tag it, write daily and period summaries, and send the PM a Slack digest. But every action that affects anyone beyond the PM needs a person.

**Loop shape:** Planner-Executor

**Failure modes to watch:** Reasoning Drift, Silent Failures, Duplicates

## Control Panel

**Stop condition:** Stop when every planned step passes verification, or after 3 failed attempts or 5 minutes, whichever comes first. Then hand the task back to me with the failed checks and any missing sources.

**Tool output shape:** Every tool returns, in this order: status (ok, empty or error), source, item count, results with source IDs, last sync time, and an error message. An empty result must say why it's empty.

**Confidence threshold:** Before posting a digest or creating a spec, stop and ask me when more than 15% of items are tagged below 0.6 confidence, a source unexpectedly returns zero items, possible duplicates can't be merged with certainty, or the step needs my approval.

**North Star:** Every insight, count and quote must trace back to a real, de-duplicated customer feedback item, so I can act on it with confidence.

## Test Cases

### Reasoning Drift

**Situation:** While drafting a spec, Juno's evidence searches pull in feedback from a related theme, and by the last section the spec solves a different problem than the one the PM picked.

**What should happen:** Sections that drift off-theme fail verification and are re-run; after 3 attempts they're marked "Couldn't verify" and handed back to the PM.

**Result:** It did not go as it should.

**PRD section to tighten:** 03 Loop (keep each section's searches to the chosen theme), 06 Verification (check that cited items are tagged with the spec's theme; say what "Couldn't verify" means for specs)

### Silent Failures

**Situation:** Slack's token expires, Slack returns zero items, and Juno writes the daily summary from the other sources as if it were a quiet day.

**What should happen:** Juno flags the unexplained empty source and DMs the PM before posting the digest.

**Result:** It went as it should.

**PRD section to tighten:** 03 Loop vs 01 Context (hold the digest or send it with the banner; define "unexpectedly" beyond weekdays)

### Duplicates

**Situation:** Juno sends the PM an urgent alert about a strategic account, gets no delivery confirmation, and sends the same alert again on the next run.

**What should happen:** Before sending, Juno checks whether that item has already been alerted on, so each urgent alert goes out only once.

**Result:** It did not go as it should.

**PRD section to tighten:** 02 Tools (an "unknown" send status and a rule against sending twice for the same item), 04 Memory (record "alerted at" on each flag), 03 Loop (check before retrying a send)
