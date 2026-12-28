# 8Raise: investor discovery for AI assistants

**Find investors for your startup, fund or real estate deal directly inside Claude, ChatGPT or Perplexity.**

8Raise is a hosted MCP server. It searches our own investor database of VCs, LPs, family offices, angels and wealth advisers, and returns ready-to-contact investors: names, titles, firms, LinkedIn profiles, emails and fund data, without leaving your AI assistant.

- **Website:** https://8raise.com
- **Setup guide (with screenshots):** https://8raise.com/connect
- **Server URL:** `https://mcp.8raise.com/mcp`
- **Support:** hi@8raise.com

---

## Who it's for

- **Founders raising a round** (pre-seed to Series B): VCs and angels that match your stage, sector and geography.
- **Fund managers raising LP capital:** pension funds, endowments, foundations, family offices, fund-of-funds, sovereign wealth funds and insurers.
- **Real estate operators:** capital partners with real estate mandates.
- **Anyone selling through wealth advisers:** US registered investment advisers (RIAs) by size and state.

## What it does

Four search modes, picked automatically from your request:

| Mode | Finds |
|---|---|
| **VC** | Partners and principals at VC and PE firms, angel networks, corporate VCs, accelerators. Filters: stage, sector, geography, investor type, and Advanced filters (2+ sectors, fund size, fund vintage, deal type). |
| **Real Estate** | RE private equity, REITs, developers and operators, RE investors. Filters: geography, RE investor type, strategy. |
| **LP** | Allocators who invest into funds. Filters: LP type, minimum AUM, geography (country). |
| **RIA** | US registered investment advisers. Filters: AUM band and US state. |

Four ways to find investors:

- **Describe the people** you want and 8Raise runs a search.
- **You already have firm names:** 8Raise finds the right contacts at each firm (enrich a list).
- **Lookalike:** investors who backed companies like yours.
- **Firm Finder:** describe the firms you want (for example "multi-family offices in Brazil that invest pre-IPO") and get a firm list to review.

Each investor comes with name, title, firm, LinkedIn profile, email (about 65-75% hit rate; we never guess an address, and any we cannot confirm is left out), phone where available, fund data and a relevance score. Tiers 1.5 and 2 add research: recent deals, news, talks, a fit summary and an opener, and at tier 2 the firm's thesis and recent deals.

Results show in chat (top 3), on your dashboard (the full list), and as a CSV or Excel export. You can push them to HeyReach for LinkedIn outreach or to Instantly for email outreach (only people with an email we can use), send them to your own HubSpot (firms as companies, investors as contacts, one deal per firm in your raise pipeline) or your own Attio (firms, their people, and one line per firm on your raise list), or have a campaign built from them as a draft you review.

## How to ask

Say it in your own words. 8Raise checks every person against what you wrote, by meaning, not only against filters.

- **A need in words:** "angel investors in New York who studied or worked in India". People it cannot be shown for are left out.
- **A share for each place:** "10 per country in Germany, France and Spain". Each place gets its share.
- **Several kinds:** "VCs and angels". The kinds take turns in the list.
- **Size:** "small funds" or "funds under $200 million".
- **Angels:** a day job leaves nobody out. The search looks for proof that the person invests, and checks that the LinkedIn profile is the same person.

The plan shows what the search will hold before anything runs. A short honest list beats a full wrong one: the search never fills a list with people off the ask.

## How it works in chat

1. You describe who you want.
2. 8Raise shows the search it will run. Nothing runs until you say go.
3. You pick the delivery tier (1, 1.5 or 2 credits per investor).
4. It runs. Big searches run in the background and are checked every 30 seconds.

A search of 50 investors or more offers a 10 investor test run first. When the test looks right, the rest is shown as a new card, with new people only.

## Plan a campaign

Ask for searches the way a fundraising team plans a client campaign:

- **Suggest searches:** describe the company or fund and the raise, and 8Raise suggests 2 to 4 searches (for example the core VCs for the round, then angels, corporate VCs or family offices). Some suggestions are firm lists, for firm types the filters cannot pin down, like single family offices. Each suggestion is a card you confirm first.
- **Find more like these:** more investors like the ones who replied to your HeyReach or Instantly campaigns (the replies your tool marked interested), the ones you marked in your pipeline, saved leads with a tag, a past search, or names you give. New people only.
- **Your raise pipeline in HubSpot:** connect your HubSpot once (a HubSpot service key, on the Integrations page of your dashboard, for one workspace or all of them) and say "send these investors to HubSpot". 8Raise makes the pipeline with its stages, adds the firms, the investors and one deal per firm with no doubles, and moves each deal forward when you mark an investor in 8Raise. A workspace with its own key only ever sends to its own HubSpot, so each client of a fundraising team stays apart.
- **Your raise list in Attio:** connect your Attio once (an access token from your Attio, on the Integrations page of your dashboard, for one workspace or all of them) and say "send these investors to Attio". 8Raise makes a raise list with its stages, or uses one you have, adds the firms, their people and one line per firm with no doubles, and puts the research in a note. A firm moves to its next stage when you mark an investor in 8Raise, or when they answer you on LinkedIn (HeyReach). What your team typed stays.
- **Keep your own list right:** pick a list of investors in your HubSpot or Attio, up to 1,000 people. 8Raise checks where each person works now and fills in what is missing there. A new firm, title or email is changed only after your yes, and nothing is deleted.
- **See how your outreach is going:** ask "how is my outreach going?" and 8Raise reads your own HeyReach (LinkedIn) or Instantly (email): who replied, who your tool marked interested, which investor types and countries reply best, and what they said. It never sends a message or an email; a new campaign from your best one is always a draft.

## Install

Use this URL in every client: `https://mcp.8raise.com/mcp` (with `/mcp` at the end). Step-by-step screenshots for each client are at https://8raise.com/connect.

- **Claude (claude.ai or Claude Desktop):** Customize > Connectors > + > Add custom connector, paste the URL, then sign in. Start a new chat and say "hi".
- **ChatGPT:** turn on Developer Mode, then create an app with the URL and sign in.
- **Perplexity (Pro, Max or Enterprise):** Customize > Connectors > + Custom connector, choose Remote, Authentication OAuth, paste the URL.
- **Claude Code and config-file clients:** use an API key from Dashboard > Settings > API key: `claude mcp add --transport http 8raise https://mcp.8raise.com/mcp --header "Authorization: Bearer 8r_..."`.

Any client that supports the [Model Context Protocol](https://modelcontextprotocol.io) with OAuth 2.1 (PKCE) can connect.

## Example prompts

```
"Find 20 seed-stage fintech VCs in Germany and France."

"Find family offices in Spain that invest in real estate."

"I'm raising a $20M emerging-manager fund. Find US endowments and
 fund-of-funds that back first-time managers."

"Find wealth advisers in Texas and Colorado managing $100M to $500M."

"Here are 30 firm names: find the partners and their emails."

"Find investors who backed companies like ours: an AI code-review tool raising a seed round."

"Who invested in Monzo? Then find me the partners at the firms I pick."

"Suggest searches for my client: UK software for small business payments,
 raising a 2 million pound seed. 100 investors in total."

"Find more investors like the ones who replied to my HeyReach campaigns."

"The third and fifth investors are not a fit: they only do growth rounds."

"How is my HeyReach outreach going? Who is waiting for my answer?"

"Send the ones with an email to my Instantly campaign."

"Send these investors to my HubSpot pipeline, in a list called Seed VCs."

"Send these investors to my raise list in Attio."

"Are the people on my HubSpot list Seed VCs still at their firms? Fill in what is missing."
```

## Tools

69 tools become available to your assistant:

**Search**
- `get_started` (welcome, plan and credits), `search_tips` (how to get the best results)
- `refine_query` (turns your request into a search), `search_investors` (runs it), `check_search_status` (polls a long search), `cancel_search` (stops a running search before it is charged)
- `list_advanced_options` (Advanced, LP and RIA filter menus)
- `export_results` (CSV or Excel: a download link that works for one hour, the same file as the dashboard's Download button; a search or a firm contacts run)
- `show_results` (shows a finished list as a table inside the chat, in apps that draw pages; other apps get the first rows and the dashboard link)
- `show_plan` (shows the plan of a search or a run as a card inside the chat before anything is charged, with its price and a Run button, in apps that draw pages; other apps get the plan as a few short lines), `plan_card_click` (used by the card itself when you press Run, not by the assistant)
- `suggest_searches` (2 to 4 searches planned for a client or a raise, or more like the investors who replied; each one a card to confirm), `continue_search` (the rest of a test run, or more of any search, new people only)

**Enrich a list, Lookalike and Firm Finder**
- `enrich_companies` (the right contacts at firms you name; or name the people you want, each with their firm, and only they are looked up and delivered, with the ones we could not find named), `check_enrichment_status`, `cancel_enrichment` (stops a running job; delivered contacts stay)
- `discover_investors` (Lookalike), `find_firms` (Firm Finder), `check_discovery_status`, `approve_discovery`, `cancel_discovery` (stops a run before its firm list is delivered and charged)
- `find_company_investors` (who invested in a company you name: a firm list for review, with the round each firm joined; only firms found to have invested are listed, then you pick the firms to get contacts at)

**Other investor asks**
- `find_person` (an investor by their name: who they are and where they work today, then their contact details if you want them; people in investing only)
- `check_my_list` (your own list of people, sent in the chat or kept in your HubSpot or Attio: is each one still at the firm, with the same title, and does the email still work; four levels, from a check at 0.5 credit a person to the full research at 2; a person we cannot find is not charged; for a list in HubSpot or Attio the empty fields are filled in there, and a new firm, title or email only after your yes)
- `investor_question` (a question about investors or fundraising, answered from our database and the web with its sources; no credits, a daily limit)
- `my_leads` (counts and lists from the leads your account already holds: by firm, place, title or type)

**Warm investors (the investors you already know)**
- `warm_investors_start` (starts a list for your raise and reads your LinkedIn data file, your Gmail contacts file, or both: who in your network is an investor, of which type, and how well you know each one; someone in both files counts once; not charged), `warm_investors_status` (where a list is, what each step found, and what the next step costs)
- `warm_investors_run` (the next step: the fit check against your raise, 1 credit for every 20 people; research on the people who fit, with a grade and a custom line, 1 credit a person we find research for; messages for each group, not charged; emails, 0.5 credit for each email found; a paid step first shows you the price and waits for your yes)
- `warm_investors_people` (the people on a list, best first, with the fit check and the grade), `warm_investors_save_message` (your own wording for a message), `warm_investors_export` (the final list as CSV)
- `warm_investors_campaign` (the final list as a draft campaign in HeyReach or Instantly, each person with their own message; nothing is sent until you press Start)

**Saved leads and searches**
- `save_lead`, `unsave_lead`, `list_saved_leads`, `tag_lead`
- `save_search`, `list_saved_searches`, `rerun_search`, `delete_saved_search`

**Outreach (HeyReach for LinkedIn, Instantly for email, HubSpot or Attio for your CRM)**
- `list_outreach_destinations` (your campaigns and lists in HeyReach or Instantly, your HubSpot deal pipelines and lists, or your Attio lists and their stages), `send_to_heyreach`, `create_heyreach_campaign` (a campaign from your delivered investors, always a draft until you say start)
- `send_to_instantly` (investors with an email we can use go to an Instantly campaign, an existing list or a new list; the ones without one are named), `create_instantly_campaign` (an email campaign with your emails, the time zone and hours of the people it reaches; always a draft until you say start)
- `send_to_hubspot` (firms go to HubSpot as companies and investors as contacts, with one deal per firm in your raise pipeline and, if you name a campaign, a HubSpot list; no doubles), `create_hubspot_pipeline` (the raise pipeline with our stages or your own, or check one you have), `sync_hubspot` (moves each firm's deal to match the marks you set in 8Raise and your HeyReach outreach: a LinkedIn request or message is Contacted, a reply is Replied, and each LinkedIn message is logged on the contact and the deal; it also runs on its own every 10 minutes)
- `send_to_attio` (firms go to Attio as companies and investors as people, with one line per firm on your raise list, and the research in a note; no doubles), `create_attio_list` (the raise list with our stages or your own, or check one you have), `sync_attio` (moves each firm to the stage that matches the marks you set in 8Raise and your HeyReach outreach; it also runs on its own every 10 minutes)
- `set_pipeline_status` (where investors are: contacted, replied, meeting, passed or invested; HubSpot deals and Attio lists follow)
- `get_outreach_report` (how your campaigns are going: replies and interested per campaign, and the investor types and countries that reply best), `get_outreach_replies` (the conversations, for example the ones waiting on your answer). Both read HeyReach or Instantly.

**Messages to a whole list**
- `write_list_messages` (a first message to everyone on a list: one text for each kind of investor, a line of their own for each person, a follow up and a subject; 1 credit for 50 written lines, and you see the price and the texts before anything is written)
- `get_list_messages` (reads them, with what to look at before they go out), `change_list_messages` (your wording for a group or for one person, or take somebody out)
- `draft_list_messages` (a draft campaign in HeyReach or Instantly, or drafts for Gmail; nothing is sent by us), `emails_to_draft` (hands the emails to the Gmail tool of your own assistant, 25 at a time)

**Pipeline board**
- `get_pipeline` (your columns, who stands where, amounts, notes, open tasks and the next meetings), `update_pipeline` (move an investor, add a note, a task or an amount)

**Exclusions and marks**
- `upload_exclusion_list` (people or firms to skip), `import_linkedin_connections` (skip your LinkedIn network). Both apply to the workspace you name, or to all of them. With more than one workspace, Claude asks which one.
- `mark_not_a_fit` (mark delivered investors as not a fit, with your reason; they do not come back in that workspace's searches, a reason that names a kind of investor, such as "only growth rounds", becomes a rule your next searches follow, and every mark can be undone)
- `mark_good_fit` (mark delivered investors as a good fit, with what you like about them; nobody is taken out, what you like, such as "small funds that lead seed rounds", is saved and your next searches pick investors like that first, and every mark can be undone)

**Account**
- `get_usage` (credits left), `get_billing_info` (plans and prices), `manage_subscription` (your plan; for upgrades and cancelling it gives you the dashboard link)

Schedules and memory live in the 8Raise Agent on the dashboard, not in the connector.

## Credits and plans

You pay in credits, per new investor delivered:

- **Tier 1:** 1 credit (investor details).
- **Tier 1.5:** +0.5 for investor research, charged only when it finds a real deal, news item or talk.
- **Tier 2:** another +0.5 for firm research, given back when it finds nothing.
- RIA advisers are always 1 credit. Investors already delivered to you are free. Failed or cancelled searches cost nothing.
- Lookalike and Firm Finder: 0.25 credits per new firm on the delivered list; contacts at the firms you approve cost the normal rate.

| Plan | Credits / month | Per-search max | Price |
|---|---|---|---|
| Free trial | 10 | 10 | $0 |
| Solo | 275 | 50 | $99 / mo |
| Starter | 550 | 100 | $179 / mo |
| Growth | 1,650 | 300 | $529 / mo |
| Pro | 3,300 | 1,000 | $1,059 / mo |

Every plan has every feature; plans differ only in credits. Quarterly billing saves 10% and annual saves 20%. Solo customers who joined before 21 Nov 2026 keep $59 with 165 credits. Full pricing: https://8raise.com/#pricing. Change or cancel your plan on the dashboard.

## Privacy and data

- **Sign-in:** OAuth 2.1 with PKCE
- **What we store:** your account, search history, saved leads and searches, exclusion lists, credit usage. Saved leads, saved searches and exclusion lists belong to your account only.
- **Warm investors:** the investors found in the LinkedIn file you upload, with the last message from each side for those investors only. We never keep your full chats. From a Gmail contacts file we read names, email addresses, firms and job titles, never phone numbers, birthdays or notes. Contacts who are not investors are counted, then their details are deleted. Only your team sees the list.
- **Your lists in HubSpot or Attio:** when you pick a list to check, we read the name, firm, job title, email and LinkedIn link of the people on it. We do not use your deals, your emails or the notes you wrote. What we find ourselves about an investor, like the firm they work at today, can be saved in our investor database, as with any search. What you keep on them, like their email address, is not.
- **Investor replies:** when HeyReach or Instantly is connected, we note how investors answer your campaigns (yes or no, and what they say they invest in) to keep investor details right. The words of those chats stay private to your account. You can turn this off on the Integrations page, and turning it off deletes what we kept.
- **What we do not store:** your chats with the AI assistant
- **Privacy policy:** https://8raise.com/privacy
- **Terms:** https://8raise.com/terms

Where the data comes from: our own investor database, built by our team over 7+ years of fundraising work. Every search then checks and enriches each lead with our own system. We never share account data with third parties.

## Support

- **Bugs:** open an issue in this repo
- **Questions, billing, partnerships:** hi@8raise.com

## License

MIT, see [LICENSE](./LICENSE).

This repository holds public metadata, install instructions and the MCP manifest. The server is closed-source and hosted by 8Raise. Using `https://mcp.8raise.com/mcp` is governed by the [8Raise Terms of Service](https://8raise.com/terms).
