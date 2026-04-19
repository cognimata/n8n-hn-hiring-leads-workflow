# n8n-hn-hiring-leads-workflow

An importable n8n workflow (single JSON file) that mines the latest Hacker News
**"Ask HN: Who is hiring?"** thread for outbound lead-generation prospects.
It filters the top-level comments by your Ideal Customer Profile (ICP)
keywords, extracts any URLs and email addresses the hiring company left in the
post, and outputs one structured lead per matched comment — all via the free,
credential-free [HN Algolia public API](https://hn.algolia.com/api).

## What you get

Each matched comment becomes one lead item with fields like:

```json
{
  "source": "hn-who-is-hiring",
  "threadId": 12345678,
  "threadTitle": "Ask HN: Who is hiring? (April 2026)",
  "commentId": 12345700,
  "author": "hn_username",
  "postedAt": "2026-04-01T15:03:12.000Z",
  "matchedKeywords": ["python", "remote"],
  "headline": "Acme Robotics | Senior Python Engineer | Remote (US)",
  "urls": ["https://acme.example/careers"],
  "emails": ["hiring@acme.example"],
  "permalink": "https://news.ycombinator.com/item?id=12345700",
  "excerpt": "Acme Robotics | Senior Python Engineer | Remote (US) ..."
}
```

Plug the final node into Google Sheets, a CRM, Slack, a webhook, or whatever
your outbound stack uses — the workflow stops at the extraction step so you
own the delivery side.

## Why this is useful

The monthly HN "Who is hiring?" thread is a high-signal, public roster of
companies actively investing in a specific tech stack. If you sell into
engineering-led companies (devtools, recruiting infra, compliance, observability,
agencies, staffing, consulting), filtering that thread by your ICP gives you a
fresh, self-declared list of prospects every month — with their contact URLs
and emails already in the post.

## Nodes

The workflow is a 6-node linear pipeline:

1. **Manual Trigger** — click *Test workflow* to run it ad-hoc.
2. **Set ICP Filter** — edit the `icpKeywords` array (default
   `["python", "remote", "ai"]`) and `maxLeads` cap (default 50).
3. **Find Latest Hiring Thread** — HTTP GET to the HN Algolia
   `search_by_date` endpoint, filtered to stories by the official
   `whoishiring` account.
4. **Pick Story Id** — Code node that selects the most recent hit whose title
   starts with *"Who is hiring"* (the account also posts *"Who wants to be
   hired?"* and *"Freelancer?"* threads).
5. **Fetch Thread Comments** — HTTP GET to
   `https://hn.algolia.com/api/v1/items/<story-id>`, which returns the
   thread and every nested comment.
6. **Extract Leads** — Code node that flattens the top-level comments,
   strips HTML entities, applies the ICP keyword filter (ANY-match semantics),
   and extracts URLs plus email addresses from each matched post.

No credentials, no API keys, no third-party SaaS. The HN Algolia API is
public and unauthenticated.

## Quickstart

You need a running n8n instance — the workflow is deliberately vanilla and
works on self-hosted n8n, n8n Cloud, and Desktop alike.

### Option A — Import via the n8n UI

1. Download `hn-hiring-leads.workflow.json` from this repo.
2. In your n8n instance, open **Workflows → Import from File**.
3. Select the downloaded JSON. n8n creates the workflow but does not activate it.
4. Open the **Set ICP Filter** node and edit `icpKeywords` to match your ICP
   (e.g. `["golang", "kubernetes", "fintech"]`). Adjust `maxLeads` if needed.
5. Click **Test workflow** (top-right). The **Extract Leads** node's output
   panel will show one item per matched comment.

### Option B — Import via the n8n CLI

```sh
# Clone this repo (or download just the JSON).
git clone https://github.com/cognimata/n8n-hn-hiring-leads-workflow.git
cd n8n-hn-hiring-leads-workflow

# Import into your n8n instance.
n8n import:workflow --input=hn-hiring-leads.workflow.json

# Then open the workflow in the UI, edit ICP keywords, and run it.
```

### Required credentials

**None.** The HN Algolia API is free and public. If you later wire the
**Extract Leads** output into a downstream node (Google Sheets, HubSpot,
Slack, etc.), configure those credentials the way you normally would — this
workflow does not touch them.

## Tuning the filter

- The `icpKeywords` match is **ANY-of**, case-insensitive, substring. A
  comment is kept if it contains at least one keyword.
- Set `icpKeywords` to `[]` to disable filtering and return every top-level
  comment in the thread (capped at `maxLeads`).
- For stricter matching (e.g. ALL-of), replace the `matched.length === 0`
  check in the **Extract Leads** node with `matched.length !== keywordsLower.length`.

## Caveats

- HN "Who is hiring?" threads are posted monthly, typically on the 1st. The
  workflow always resolves to the **most recent** one; running it mid-month
  re-pulls the same thread, which is usually what you want.
- Only top-level comments are scanned — by HN convention, those are the job
  posts themselves; replies are noise.
- URL/email extraction is regex-based and best-effort. Expect some false
  negatives (links hidden behind "email in profile") and the occasional
  false positive (an email address quoted as an example).
- Respect HN's implicit etiquette: use these leads for targeted, relevant
  outreach, not spam.

## Sources

The workflow and documentation were informed by:

- [Hacker News Search powered by Algolia (API reference)](https://hn.algolia.com/api)
- [n8n community: Lead Generation Automation Workflows](https://n8n.io/workflows/categories/lead-generation/)
- [n8n: Automate lead generation with Apollo, AI, and Instantly.ai (template)](https://n8n.io/workflows/6983-automate-lead-generation-and-personalized-outreach-with-apollo-ai-and-instantlyai/)
- [n8n: Scrape Google Maps by area & generate outreach messages (template)](https://n8n.io/workflows/6993-scrape-google-maps-by-area-and-generate-outreach-messages-for-lead-generation/)
- [How to Automate Lead Generation with n8n (2026 Guide)](https://ai.exoticaitsolutions.com/blog/how-to-automate-lead-generation-with-n8n-the-complete-2026-guide/)
- [Intuz: How to Automate B2B Lead Generation Using n8n](https://www.intuz.com/blog/how-to-automate-b2b-lead-generation-using-n8n)

## License

MIT — see [LICENSE](LICENSE).
