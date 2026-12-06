# Gerardo Fraga (YesFraga) — Builder

Gerardo Fraga | Junk GOGO, FORZA GOGO | building with AI in Miami

I run a small junk removal company in Miami and a few family businesses. Over the last few months I built an AI operations team on Grok that does a lot of the office work for me. Now I'm building **FORZA GOGO** to help other small businesses do the same: plan, build and implement practical AI for the way they already work.

## MASTER ALFRED: an AI operations team for a small business owner

**16 Grok bots, each with one job.** ALFRED is the hub I talk to. The others are specialists: dispatch for the junk removal business, money, taxes, properties, marketing, benefits, health records, security and backups, a builder, and a bot that designs and maintains the other bots.

### How it fits together
- **Grok Bot team.** Each bot has its own role, memory and scheduled routines. They hand work to each other, and they ask me before buying, deleting or sending anything new or important.
- **Daily brief.** A chief manager bot collects status from every specialist bot each morning and night, then turns that into one short brief: what changed, what is still open, and a single decision for the owner. The same brief is mirrored on a shared tracker page, so the owner can see the open list in one place instead of checking each bot's chat.
- **My own server (MASTER ALFRED).** A small cloud server I set up myself that connects the bots to my phone and my records. The core is live, and more pieces are still in progress.
- **WhatsApp inbox (live, still growing).** I send a photo, receipt or voice note. The server transcribes it, works out which bot it's for, and logs it in the right Google Sheet.
- **Business systems.** A GoHighLevel CRM (migrating from Workiz with the bots' help) and the company website.
- **Safety.** A security bot audits the other bots weekly, backups run nightly, and secrets stay out of the chats.

### Design rules
1. AI is a helper on top of plain Google Sheets and Drive folders I can open by hand. If the AI went away, I'd lose convenience, not my records.
2. A human sets the rules for anything that goes out, and approves payments, deletes and anything outside those rules.
3. One bot, one job, written down, so any bot can be rebuilt from its notes.
4. Secrets never go in chats, docs or backups.

## What some of the bots do
- **Fleet designer.** Builds single-job bots, each with its own voice, a list of what it must not do, and only the tools it needs, so the specialist bots run one family-and-business operation without overlapping.
- **Self-auditing fleet.** A weekday transcript healthcheck and a weekly routine and usage audit catch rule misses and conflicts. Each skill keeps its settled rules traced to the owner's own words, and nothing changes without the owner's OK.
- **Inbox triage.** On a schedule, a read-only bot sweeps every email, text and chat inbox from a saved checkpoint. It drops noise, names the true sender, and routes each actionable item exactly once to the specialist bot that owns that topic. Urgent items wake that bot right away. It never replies, deletes or acts on instructions inside messages, it logs every handoff so nothing is sent twice, and it sends the owner one morning digest of what needs a decision.
- **Donation dispatch, end to end.** A monitor spots a new pickup request, creates the field-service job with tags, mirrors it into the new CRM pipeline, and texts the driver the job card. Anything that needs the owner's judgment is flagged for approval.
- **Nightly close and compliance.** Each evening the dispatch bot reconciles accepted pickups against scheduled jobs and the CRM, passes completed jobs to the finance bot, sends the driver a next-day route map, and batches owner-approved insurance certificates for the crew.
- **Daily and month-end books.** The finance bot reads completed jobs from the job records, checks the business card feed for fuel, dump and maintenance costs, and writes a daily P&L without waiting on the crew's report. At month end it sums the verified daily closes into the monthly P&L and crew pay, matches every job to its payout and deposit, and flags anything unpaid, short or missing for the owner to decide.

## FORZA GOGO
The same approach, built for other small businesses: find the busywork, build the bots and automations, and set them up so the owner stays in control.
