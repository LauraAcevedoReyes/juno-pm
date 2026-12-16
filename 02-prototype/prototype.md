# Juno PM · Feedback briefing prototype

**Live prototype:** https://claude.ai/artifact/YL2oG8EZPDne3CGbYUGKRo

## What this prototype shows

This prototype shows how **Juno PM** turns scattered customer feedback into decisions a PM can act on, without anyone reading every ticket, thread and email by hand.

### The flow

1. **Collect:** Juno pulls feedback from Jira, Notion, Slack and Email into one place.
2. **Sort:** each piece of feedback is tagged with a theme, customer segment, sentiment and urgency.
3. **Summarize daily:** every day gets a short summary with the top insights, quotes linked to their source, and urgent issues flagged for the PM.
4. **Deliver:** each morning Juno sends the PM a Slack digest of the day before. Its **Open in dashboard** button goes straight to that day's summary.
5. **Roll up for any period:** the daily summaries combine into a monthly view the PM controls with a date filter. It shows what's leading, what changed and where frustration is concentrated.
6. **Check the evidence:** the PM can look into each theme by channel and segment, and read the customer quotes behind it.
7. **Correct:** if Juno tags an item with the wrong theme, the PM fixes it in one click, and every count updates. The PM's tag always wins.
8. **Act:** the PM accepts or dismisses each suggested next step, and turns any of them into a product spec with one click.

### When things go wrong

A **Demo scenario** switch in the header shows how Juno behaves when it can't do its job fully, instead of failing silently:

- **Source down:** a banner and the sync status say Notion hasn't synced, and today's numbers are marked as partial.
- **Summary fails verification:** Juno holds the daily summary back, says why, and shows the raw items instead of numbers it can't trace.
- **Unknown segment:** senders Juno can't match to a CRM account are labelled "Segment unknown" rather than guessed.

### What it proves

A PM can go from raw feedback across several channels to a prioritized, evidence-backed next step in a few minutes, instead of hours of manual synthesis, and can see and correct Juno's work when it's wrong or incomplete.

### What's mocked

- All feedback, accounts and quotes are fictional.
- The summaries are assembled from that sample data rather than written by a live AI model.
- The Slack digest is a preview inside the page; nothing is sent to Slack.
- **Create spec** and **Open in Word** are placeholders that only show the interaction.
- Corrections, accepts and dismissals reset when the page reloads.
