# PartsTech API integration and MCP server: connect PartsTech to ChatGPT, Claude and any AI agent

**PartsTech API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your PartsTech account.** PartsTech has no official MCP server and no ChatGPT or Claude app; its Parts Ordering API is for software developers who sign an agreement (checked 26 Nov 2026). Cotlet.dev connects your own signed-in PartsTech account to any AI agent, so you ask in plain words and the AI helps you quote tomorrow's jobs across suppliers, track open orders and read spend by supplier.

## What you can ask

> Here are tomorrow's jobs. Search PartsTech for every part and list price and ETA by supplier, with the best option marked.

> Which PartsTech orders are not delivered yet and when are they due? Flag anything that will miss the job's promised time.

> How much did I spend with each supplier last month and on which parts? Put it in a sheet.

> Check the parts on this month's invoices against my markup matrix. List the ones sold under 60% margin.

> I need these shop supplies: brake fluid, wire loom, butt connectors. Search PartsTech for each and list what is missing so I can buy it elsewhere.

## What independent repair shop owners, service advisors and parts buyers ask their AI to do in PartsTech

From independent repair shop owners, service advisors and parts buyers' posts on Reddit, forums, review sites and the PartsTech help center (checked 26 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Quote tomorrow's jobs across suppliers | "Here are tomorrow's jobs. Search PartsTech for every part and list price and ETA by supplier, with the best option marked." | When you ask |
| Track open orders and ETAs | "Which PartsTech orders are not delivered yet and when are they due? Flag anything that will miss the job's promised time." | Daily |
| Spend by supplier | "How much did I spend with each supplier last month and on which parts? Put it in a sheet." | Monthly |
| Parts margin check | "Check the parts on this month's invoices against my markup matrix. List the ones sold under 60% margin." | Weekly |
| Shop supplies PartsTech does not show | "I need these shop supplies: brake fluid, wire loom, butt connectors. Search PartsTech for each and list what is missing so I can buy it elsewhere." | When you ask |
| Connect my supplier accounts | "Add my Worldpac and RepairLink accounts as suppliers in PartsTech. I will give you the account numbers." | When you ask |
| Tire quotes for the week | "Quote these tire sizes with the 3 cheapest tire suppliers and give me a price with my markup." | When you ask |
| Order history to a sheet | "Put every PartsTech order from the last quarter in a sheet with supplier, part, cost and repair order." | Your own endpoint, called from a sheet or n8n |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## PartsTech API

PartsTech has a Parts Ordering API, but keys go only to software developers who sign an Order Form, and a shop does not get a key (checked 26 Nov 2026). With Cotlet.dev you build your own PartsTech API: show your AI agent a job once in your signed-in PartsTech account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/partstech

Endpoints you can build in a few minutes (none of them exists until you build it):

- `open-orders`: Orders not delivered yet with supplier and ETA
- `spend-by-supplier`: Spend by supplier and month
- `parts-quote`: Price and ETA by supplier for a vehicle and a part list
- `order-history`: Orders for a date range with supplier, part, cost and repair order
- `margin-check`: Parts sold under a margin you set, against your markup matrix
- `supplier-add`: Add a supplier account with the number you give, after your OK

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/open-orders`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its PartsTech tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"partstech":{"command":"uvx","args":["partstech-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t partstech-mcp .
docker run -i --rm -e COTLET_API_KEY partstech-mcp
```

Tools: `partstech_guide`, `partstech_status`, `partstech_open`, `partstech_read`, `partstech_click`, `partstech_type`, `partstech_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install partstech-mcp        # or run it once: uvx partstech-mcp connect
partstech-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 partstech_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 partstech_agent.py status    # is PartsTech ready in your Cotlet.dev account
python3 partstech_agent.py guide     # PartsTech screens and sign-in link
python3 partstech_agent.py read      # open PartsTech, read the page, close the browser
python3 partstech_agent.py tools     # list Cotlet.dev tools
python3 partstech_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in PartsTech

These are real jobs PartsTech users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in PartsTech account.

### Quotes and parts search

#### Can AI search PartsTech for every part on tomorrow's jobs and show price and ETA by supplier?

Yes. PartsTech searches many suppliers at once, one job at a time. With Cotlet, ChatGPT or Claude works in your signed-in PartsTech account, searches every part on your list and shows price and ETA by supplier with the best option marked. It orders nothing.

Ask your agent: "Here are tomorrow's jobs. Search PartsTech for every part and list price and ETA by supplier, with the best option marked."

#### Can AI quote my tire sizes across the cheapest tire suppliers in PartsTech and add my markup?

Partly. PartsTech's tire comparison needs the Plus or Complete plan to reach all tire suppliers. With Cotlet, your agent searches each tire size in your signed-in account, picks the 3 cheapest suppliers and adds your markup to each price. It orders nothing.

Ask your agent: "Quote these tire sizes with the 3 cheapest tire suppliers in PartsTech and give me a price with my markup of 30 percent."

#### Can AI search PartsTech for my shop supplies and tell me which ones it does not show?

Yes. With Cotlet, ChatGPT or Claude searches each item on your list in your signed-in PartsTech account, such as brake fluid or butt connectors, and lists what it found and what is missing so you can buy those elsewhere. It orders nothing.

Ask your agent: "I need brake fluid, wire loom and butt connectors. Search PartsTech for each and list what is missing so I can buy it elsewhere."

#### Can AI add my Worldpac and RepairLink supplier accounts to PartsTech?

Partly. PartsTech has you add each supplier with your own account number. With Cotlet, your agent opens the supplier setup in your signed-in PartsTech account, fills in the numbers you give it and saves each supplier. Cotlet does not store passwords, so you type any password yourself. Nothing is saved until you say yes.

Ask your agent: "Add my Worldpac and RepairLink accounts as suppliers in PartsTech. I will give you the account numbers. Stop before saving."

### Orders, spend and margin

#### How do I see which PartsTech orders are not delivered yet and flag the ones that will miss the promised time?

Yes. With Cotlet, ChatGPT or Claude reads Recent Orders in your signed-in PartsTech account, lists every order not delivered yet with its supplier and ETA and flags the ones that miss the time you promised the customer. It changes nothing.

Ask your agent: "Which PartsTech orders are not delivered yet and when are they due? Flag anything that will miss the job's promised time."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to email you the late orders.

#### How much did I spend with each supplier in PartsTech last month, and can I get it in a sheet?

Yes. PartsTech Analytics shows order frequency, average price, brands and your most used supplier. With Cotlet, your agent reads Analytics and Recent Orders in your signed-in account and puts spend per supplier and per part in your Google Sheet. Nothing is added until you say yes.

Ask your agent: "How much did I spend with each PartsTech supplier last month and on which parts? Put it in my Google Sheet."

As an API endpoint: Yes. Save the report as an endpoint in Cotlet that returns spend by supplier and month as JSON, and call it monthly from n8n, Make or Zapier.

#### Can AI check the parts on my invoices against my PartsTech markup matrix and list the low-margin ones?

Partly. PartsTech keeps your retail pricing matrix on the Plus plan, and it shows what you paid. With Cotlet, your agent compares the cost of each part with your matrix and the price on your invoices, signed in in the same Cloud Browser, and lists parts sold under 60 percent margin. It changes nothing.

Ask your agent: "Check the parts on this month's invoices against my PartsTech markup matrix and list the ones sold under 60 percent margin."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to email you the low-margin parts.

#### How do I get my PartsTech order history into a spreadsheet without an API key?

Yes. PartsTech gives API keys only to software developers who sign an agreement, not to a shop. With Cotlet, your agent opens Recent Orders in your signed-in account and adds each order to your sheet with supplier, part, cost and repair order. Nothing is added until you say yes.

Ask your agent: "Put every PartsTech order from the last quarter in my Google Sheet with supplier, part, cost and repair order."

As an API endpoint: Yes. Save the read as an endpoint in Cotlet that returns your orders as JSON, and call it weekly from n8n, Make or Zapier to keep the sheet up to date.

## Questions from PartsTech users

**Does PartsTech have an API?**

PartsTech has a Parts Ordering API, but keys go only to software developers who sign an Order Form, and a shop does not get a key (checked 26 Nov 2026). With Cotlet.dev you build your own PartsTech API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/partstech

**How do I connect PartsTech to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to PartsTech once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no PartsTech API key.

**Is there a way to use Claude with PartsTech?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own PartsTech account.

**Is there a PartsTech MCP server?**

PartsTech has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own PartsTech account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Can I get PartsTech orders into a spreadsheet without an API key?**

Yes. AI opens Recent Orders in your PartsTech account, reads them and fills your sheet. Your own endpoint can return the same data to another tool.

**Does PartsTech have an API for my shop?**

PartsTech has a Parts Ordering API, but keys go to software developers who sign an agreement. A shop does not get a key. AI works in your PartsTech account instead.

## Find it on

- [PartsTech on Cotlet.dev](https://cotlet.dev/integrations/mcp/partstech?utm_source=github&utm_medium=readme&utm_campaign=partstech&utm_content=find)
- [PyPI package partstech-mcp](https://pypi.org/project/partstech-mcp/)
- [Odel](https://odel.app/modules/cotlet/partstech)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/partstech/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/partstech?utm_source=github&utm_medium=readme&utm_campaign=partstech

Start free: https://cotlet.dev/signup?app=partstech&utm_source=github&utm_medium=readme&utm_campaign=partstech
