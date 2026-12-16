# AI PRD · Juno

## Problem & user

RocketShip PMs spend 5+ hours a week reading feedback scattered across Jira, Notion, Slack and Email. Patterns surface late, urgent enterprise risks get missed, and roadmap debates lack cited evidence. Primary user: the product manager who owns a product area. Secondary: product leadership, who read the period summaries. Juno sends each PM a daily digest in their Slack DM that links to the Juno dashboard, where they explore themes, evidence and suggested next steps.

## The harness

| Surface | Specification |
|---|---|
| 01 Context | Jira, Notion, Slack, the feedback inbox and CRM account data, synced every 15 min; no private DMs, personal email or individual contact details |
| 02 Tools | 10 read, 3 draft, 1 send (digest and urgent alerts to the PM's own Slack DM, linking to the dashboard, each sent once per send key); every tool returns one fixed shape, including an "unknown" status for unconfirmed sends; no writes to Jira, Notion or CRM; no customer messaging |
| 03 Loop | Planner/Executor with fixed plans (coded steps for scheduled work, the Spec Template for specs, with evidence filtered to the chosen theme); stops after 3 attempts or 5 minutes per task; never re-runs an unconfirmed send; hands back to the PM on repeated verification failure, outage or low tagging confidence |
| 04 Memory | Theme list (team), PM preferences (user), summaries as source IDs (team), urgent flags and a send log (team); raw messages never persist; a human correction always wins |
| 05 Permissions | read auto · draft auto for summaries, confirm for specs · write auto to Juno's own store only, blocked for Jira, Notion and CRM · send auto to the PM's DM only, blocked everywhere else |
| 06 Verification | Citations resolve, counts reconcile exactly, quotes match word for word, zero personal data, urgent flags traceable to a rule, duplicates merged, no unexplained empty sources, no repeat sends, spec evidence on-theme, digest matches the dashboard; failures are shown, never dropped |

## 01 Context · Data Requirements

- **North Star (restated at every step):** every insight, count and quote must trace back to a real, de-duplicated customer feedback item, so the PM can act on it with confidence.
- **Required sources:**
  - Jira: SUP (support) and CS (customer success) projects, plus RS feature-request issues.
  - Notion: the Customer Call Notes and Research databases, the Roadmap page, the Theme List page and the Spec Template.
  - Slack: #cust-feedback, #cs-escalations and connected `#shared-*` customer channels.
  - Email: the product-feedback shared inbox.
  - CRM: account name, segment, ARR tier, renewal date and account owner.
  - The PM's priorities doc in Notion.
- **Deliberate exclusions:**
  - Private DMs and unconnected private channels: employee privacy, and they aren't customer feedback.
  - Personal inboxes: not a sanctioned feedback channel.
  - Attachments: cost, and a personal-data risk.
  - Billing and payment data: not needed to judge themes.
  - Individual contacts' names, emails and phone numbers: Juno works at the account level only.
- **How fresh it must be:**
  - Sources sync incrementally every 15 minutes; CRM syncs nightly.
  - A new item appears in tags, counts and the dashboard within 30 minutes.
  - An item that matches an escalation rule reaches the PM's Slack DM within 30 minutes.
  - The daily summary is built at 07:00 local time from data up to midnight, and the digest is posted by 07:15.
- **When a source is unreachable:**
  - Juno degrades loudly, from the first failed sync. The dashboard and the digest carry a banner naming the missing channel, the reason and its last successful sync; the day's summary is marked "Partial"; and urgent detection is marked "unavailable" for that channel.
  - If the CRM is down, items are tagged "segment unknown".
  - If every source is down, no summary is produced; the PM gets a DM saying why.

## 02 Tools · System Capabilities

- **The verb list:**
  - Read:
    - `jira.search_issues`, `jira.get_issue`
    - `notion.query_database`, `notion.get_page`
    - `slack.read_channel_history`, `slack.get_thread`
    - `email.search_inbox`, `email.get_message`
    - `crm.get_account`
    - `memory.read`
  - Draft:
    - `summary.write_daily` and `summary.write_period`: saved to Juno's own store and shown on the Juno dashboard
    - `spec.create_word_draft`: a new Word doc from the Spec Template
  - Write (internal only):
    - `memory.write`, governed by section 04
  - Send:
    - `slack.post_dm_to_pm`: the requesting PM's own DM only. Posts two message types:
      - the daily digest: headline, top 3 themes with counts, urgent items, and a link that opens that day on the dashboard;
      - urgent alerts: account, theme, a quote and a link to the item on the dashboard.
    - Every send carries a send key: the date for a digest, the source item ID for an urgent alert. Before sending, Juno checks the send log in memory and never sends the same key twice.
  - Output shape: every tool returns, in this order, status (ok, empty, error or unknown), source, item count, results with source IDs, last sync time, and an error message. An empty result must say why it's empty, so a silent failure can't pass as a quiet day. `unknown` is for a send whose outcome can't be confirmed, such as a timeout after the request was made.
- **Deliberate omissions:**
  - Any Jira or Notion write, such as labelling issues or editing pages: they are shared records other teams triage from. Juno cites and links to them instead of changing them.
  - `jira.create_issue`, `jira.transition_issue` and `jira.delete_issue`: Juno informs the backlog; it doesn't run it.
  - `email.send` and any customer-facing reply: replies to customers belong to CS, and a wrong message can't be taken back.
  - `slack.post_channel`: digests go to the PM, who decides what to share.
  - Any CRM write: account data belongs to Sales and CS.

## 03 Loop · AI Costs & Latency

- **Turn ceiling:**
  - Loop shape: Planner/Executor. Juno never writes its own plan.
    - Scheduled work (tagging, daily summary, digest, period summaries): the plan is fixed in code as fetch → synthesize → verify, with one paginated fetch per source.
    - Spec drafts: the Spec Template is the plan, and each section is one executor step with at most 3 evidence-search tool calls. Every search is filtered to items tagged with the spec's chosen theme, and the chosen theme and recommendation are restated with the North Star at every step. Evidence from another theme can only be added by the PM.
  - Stop condition: a task ends when every planned step passes verification, or after 3 failed attempts or 5 minutes, whichever comes first. A failed check re-runs only the failed steps, with the failure noted.
  - Sends are never re-run blindly. A send that returns `error` (rejected before delivery) may be retried after Juno confirms its send key isn't in the send log. A send that returns `unknown` is not retried: its key is logged as "delivery unconfirmed", the item shows as unconfirmed on the dashboard, and it is listed once in the next digest's urgent section.
  - Tagging one item: 1 attempt plus 1 retry.
- **Escalation trigger:** before posting a digest or creating a spec, Juno checks these conditions, and stops and DMs the PM when the conditions below are met. For a missing or unexpectedly empty source, the digest is still posted on time but is marked "Partial" and opens with the missing source, the reason and its last successful sync; that partial digest is the DM. It never presents a partial day as complete.
  - verification still fails after attempt 3;
  - a required source has been unreachable for more than 2 hours;
  - more than 15% of a day's items fall below 0.6 tagging confidence, in which case Juno proposes a new or merged theme for the PM to approve;
  - a source returns `error`, or unexpectedly returns zero items. "Unexpectedly" means zero when that source's average for the same day of the week over the last 4 weeks is 1 item or more. This covers weekends as well as weekdays;
  - possible duplicates across channels can't be merged with certainty;
  - an item matches an escalation rule;
  - the next step needs a confirm-tier or blocked action;
  - a spec section finds no cited evidence within its 3 search calls, in which case the section is marked "No evidence found" for the PM to fill in.
- **Latency and cost target:**

  | Task | Latency | Cost |
  |---|---|---|
  | Tag one item | p95 under 3 s | under $0.002 |
  | Daily summary and Slack digest | posted by 07:15 local | under $0.25 together |
  | Period summary, up to 90 days | p95 under 30 s | under $0.50 |
  | Spec draft | under 60 s | under $0.40 |

  The hard cap is $150 per PM workspace per month. Juno alerts the PM at 80%, and at 100% it pauses until the PM approves more.

## 04 Memory · Data Requirements

- **What persists, at what scope:**
  - Turn: raw source text fetched for a task. Discarded when the task ends.
  - Session: working notes and in-progress drafts. Cleared when the session closes.
  - User (one PM): priorities, preferred summary format, and accept/reject decisions on recommendations.
  - Team (product org):
    - the theme list and a versioned change log;
    - daily and period summaries, stored as aggregates plus source IDs, never message bodies (quotes are fetched again from the source at render time);
    - urgent-account flags, with status (open or resolved) and alert state (not sent, sent with timestamp, or delivery unconfirmed);
    - a send log of every digest and urgent alert, by send key, with its outcome;
    - an index of created specs (link, theme, date).
  - Never persisted: raw messages, attachments, individuals' personal data.
- **How long it keeps it:**

  | Fact | Kept for |
  |---|---|
  | Theme list and change log | Indefinitely, versioned |
  | Summaries | 18 months |
  | PM preferences and decisions | 12 months; the PM can view and delete them at any time |
  | Urgent flags | Until resolved, plus 90 days |
  | Send log | 90 days |
  | Spec index | Indefinitely; the doc itself lives in Word |
  | A source item that is deleted at the source | Its quote is removed and marked "source removed" on the next sync |

- **Write rules:**
  - A human always outranks the model.
  - When the PM retags an item, that tag is locked: Juno never overwrites it and uses it as a tagging example.
  - Only a PM can add, rename or merge a theme; Juno can only propose.
  - When two humans disagree, the theme's owner wins, then the most recent edit.
  - Every write is logged with its author (human or Juno) and a timestamp.

## 05 Permissions · AI Risks & Mitigations

| Side-effect class | Tier |
|---|---|
| read | auto |
| draft | auto for summaries · confirm for spec drafts |
| write | auto for Juno's own memory and summary store · blocked for Jira, Notion and CRM |
| send | auto to the requesting PM's own Slack DM · blocked to any other recipient |

**Justification:**
- **Spec drafts (confirm):** a spec is a shared document others will act on. It can be deleted, but the PM should decide which recommendation earns a spec; the "Create spec" click is that confirmation.
- **External writes (blocked):** Jira, Notion and the CRM are shared records that other teams triage and report from. A wrong label spreads before anyone notices, so Juno reads and links to them but never changes them.
- **Send to the PM's own DM (auto):** the only reader is the owner, so the reach is one person, and a bad digest is corrected without anyone else seeing it. The digest links to the dashboard, where every number shows its evidence.
- **Send to anyone else (blocked):** customer or channel messages can't be unsent, and a wrong claim or leaked quote carries reputational and contract risk.

## 06 Verification · AI Testing & Measurement

- **The check before output ships:**

  | Check | Bar |
  |---|---|
  | Every insight, quote and flag links to at least one source ID that resolves | 100% |
  | Every count, share and change recomputed in code from tagged items | Matches exactly |
  | Quotes match the source text word for word | 100% |
  | Personal-data scan: no individuals' names, emails or phone numbers; account names only | Zero hits |
  | Each urgent flag traces to a named escalation rule (e.g. Strategic or Enterprise account, negative sentiment, renewal within 90 days, or an SLA or security blocker) | 100% |
  | Likely duplicates across channels (same account, same issue, within 7 days) are merged into one item before counting; uncertain pairs go to the PM | No unmerged duplicates in any count |
  | Each source's item count is compared with its average for the same day of the week over the last 4 weeks; every empty or error result carries its reason | No unexplained empty source; no partial day shown as complete |
  | The Slack digest's numbers and text come from the dashboard summary it links to, and the link opens that day | Exact match; link resolves |
  | Each digest and urgent alert is sent at most once per send key, checked against the send log before sending | Zero repeat sends |
  | Spec drafts: every item cited in a section is tagged with the spec's chosen theme, and the section addresses that theme's recommendation | 100% on-theme |

  Offline, every week:
  - The PM labels a sample of 50 items. Bars: theme accuracy at least 85%, urgency recall at least 95%.
  - The recommendation acceptance rate is tracked.
- **Failure behavior:**
  - Within the loop, Juno fixes and re-checks: it recomputes counts and replaces quotes that don't match.
  - After attempt 3, sections that passed ship, and each failed section is replaced by a visible "Couldn't verify" notice on the dashboard. The digest says which sections couldn't be verified and links to them, and the PM gets a DM listing the failed checks and the source IDs involved.
  - In a spec draft, a section that is still off-theme or unverified after attempt 3 is replaced in the Word doc by a "Couldn't verify" notice listing the failed check and the off-theme source IDs. The draft is still created so the PM can finish it, and the PM gets a DM naming the sections to review.
  - If the digest doesn't match the dashboard, Juno rebuilds it from the dashboard summary. It never posts a number the dashboard doesn't show.
  - A personal-data failure blocks the whole output, digest included, until it is redacted and passes again.
  - Every failure is logged and added to the evaluation set.

## Out of scope

Juno will not:
- send email or Slack messages to anyone except the requesting PM, reply to customers, or post in channels (blocked);
- write to Jira, Notion or the CRM, including labelling, editing, creating, transitioning or deleting issues and pages (blocked);
- read private DMs, personal inboxes or attachments;
- publish or share specs;
- prioritize the roadmap or commit to dates.

Each of these is a deliberate decision, not a gap.
