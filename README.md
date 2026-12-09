# RouterGrowth API Specifications

The official OpenAPI 3.1 specification of the [RouterGrowth](https://www.routergrowth.com) REST API: one API for GTM data and actions (people and company enrichment, work emails and phones, hiring and funding signals, SEO, AI search, social, ads, Google Maps, email and LinkedIn outbound). Pay per call from one prepaid wallet.

- **Spec:** [`routergrowth-openapi.json`](routergrowth-openapi.json) (105 paths, OpenAPI 3.1.0)
- **Live copy:** `https://api.routergrowth.com/openapi.json`
- **Base URL:** `https://api.routergrowth.com`
- **Auth:** `Authorization: Bearer rg_live_...`. Create a key in the [dashboard](https://www.routergrowth.com/dashboard) under Settings, API keys.
- **Docs:** [routergrowth.com/docs/api/overview](https://www.routergrowth.com/docs/api/overview)
- **MCP server:** [RouterGrowth/routergrowth-mcp](https://github.com/RouterGrowth/routergrowth-mcp)

## Quick start

Every job is the same three calls: discover a capability, inspect its schema and exact price, run it.

```bash
curl https://api.routergrowth.com/v1/run \
  -H "Authorization: Bearer $ROUTERGROWTH_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"capability": "contact.find", "input": {"first_name": "Ada", "last_name": "Lovelace", "company_domain": "example.com"}, "max_cost": 0.10}'
```

Import the spec into Postman, Insomnia or any OpenAPI client generator:

```bash
npx @openapitools/openapi-generator-cli generate -i https://api.routergrowth.com/openapi.json -g python -o routergrowth-client
```

## API Endpoints

### Catalog and discovery

- `GET /v1/catalog/capabilities`: List Capabilities
- `GET /v1/catalog/capabilities/{capability}`: Get Capability Route
- `GET /v1/catalog/providers`: List Providers
- `GET /v1/catalog/providers/{provider}`: Get Provider Route
- `GET /v1/catalog/providers/{provider}/endpoints`: List Provider Endpoints
- `GET /v1/catalog/search`: Catalog Search
- `POST /v1/discover`: Discover
- `POST /v1/inspect`: Inspect

### Runs

- `POST /v1/run`: Run Capability
- `GET /v1/runs/activity`: Runs Activity
- `GET /v1/runs`: List Runs
- `GET /v1/runs/{run_id}`: Get Run
- `POST /v1/runs/{run_id}/cancel`: Cancel Run
- `GET /v1/history`: Get History
- `POST /v1/history`: Batch History

### Watches

- `POST /v1/watch`: Create Watch
- `GET /v1/watch`: List Watches
- `POST /v1/watch/{watch_id}/refresh`: Refresh Watch
- `GET /v1/watch/{watch_id}`: Get Watch
- `DELETE /v1/watch/{watch_id}`: Delete Watch

### Events and webhooks

- `GET /v1/events`: List Events
- `POST /v1/webhooks`: Create Webhook
- `GET /v1/webhooks`: List Webhooks
- `GET /v1/webhooks/{webhook_id}`: Get Webhook
- `PATCH /v1/webhooks/{webhook_id}`: Update Webhook
- `DELETE /v1/webhooks/{webhook_id}`: Delete Webhook
- `POST /v1/webhooks/{webhook_id}/test`: Test Webhook

### Tables

- `GET /v1/features`: Get Features
- `POST /v1/features`: Set Features
- `GET /v1/tables`: List Tables
- `POST /v1/tables`: Create Table
- `GET /v1/tables/{name}`: Describe Table
- `PATCH /v1/tables/{name}`: Patch Table
- `DELETE /v1/tables/{name}`: Drop Table
- `PUT /v1/tables/{name}/owner`: Set Table Owner
- `GET /v1/tables/{name}/rows`: Get Rows
- `POST /v1/tables/{name}/rows`: Upsert Rows
- `PATCH /v1/tables/{name}/rows`: Update Rows
- `POST /v1/tables/{name}/rows/query`: Query Rows
- `POST /v1/tables/{name}/rows/delete`: Delete Rows
- `DELETE /v1/tables/{name}/rows/{key}`: Delete Row
- `GET /v1/tables/{name}/export.csv`: Export Csv
- `POST /v1/tables/{name}/import`: Import Csv
- `GET /v1/suppressions`: List Suppressions
- `POST /v1/suppressions`: Add Suppressions
- `POST /v1/suppressions/remove`: Remove Suppressions
- `GET /v1/outbound-guard`: Get Outbound Guard
- `POST /v1/outbound-guard`: Set Outbound Guard
- `GET /v1/clients`: List Clients
- `POST /v1/clients/assign`: Assign Client

### Loops

- `GET /v1/email-alerts`: Get Email Alerts
- `POST /v1/email-alerts`: Set Email Alerts
- `POST /v1/loops`: Create Loop
- `GET /v1/loops`: List Loops
- `POST /v1/loops/preview`: Preview Sequence
- `GET /v1/loops/runs/{loop_run_id}`: Get Loop Run
- `POST /v1/loops/runs/{loop_run_id}/drafts`: Act On Drafts
- `GET /v1/loops/{loop_id}`: Get Loop
- `PATCH /v1/loops/{loop_id}`: Update Loop
- `DELETE /v1/loops/{loop_id}`: Delete Loop
- `POST /v1/loops/{loop_id}/run`: Run Loop Now
- `GET /v1/loops/{loop_id}/contacts`: Sequence Contacts
- `POST /v1/loops/{loop_id}/approve`: Approve Messages
- `POST /v1/loops/{loop_id}/skip`: Skip People
- `PATCH /v1/loops/{loop_id}/contacts/{contact_id}`: Edit Message

### Skills

- `GET /v1/skills`: List Skills
- `POST /v1/skills`: Save Skill
- `GET /v1/skills/{name}`: Get Skill
- `PATCH /v1/skills/{name}`: Share Skill
- `DELETE /v1/skills/{name}`: Delete Skill

### Wallet and plan

- `GET /v1/wallet`: Get Wallet
- `GET /v1/wallet/transactions`: Wallet Transactions
- `POST /v1/wallet/topups/checkout`: Create Topup
- `POST /v1/wallet/topups/x402`: Create X402 Topup
- `GET /v1/wallet/auto-topup`: Get Auto Topup
- `POST /v1/wallet/auto-topup`: Set Auto Topup
- `GET /v1/wallet/invoices`: Wallet Invoices
- `GET /v1/wallet/invoices/{invoice_id}`: Wallet Invoice
- `GET /v1/plan`: Get Plan
- `POST /v1/plan`: Choose Plan
- `POST /v1/plan/cancel`: Cancel Plan
- `POST /v1/plan/portal`: Plan Portal
- `GET /v1/spend-guard`: Get Spend Guard
- `POST /v1/spend-guard`: Set Spend Guard

### API keys

- `GET /v1/api-keys`: List Keys
- `POST /v1/api-keys`: Create Key
- `DELETE /v1/api-keys/{key_id}`: Revoke Key

### Email

- `GET /v1/email/inboxes`: List Email Inboxes

### LinkedIn accounts

- `GET /v1/linkedin/accounts`: List Linkedin Accounts
- `POST /v1/linkedin/accounts`: Connect Linkedin Account
- `DELETE /v1/linkedin/accounts/{name}`: Disconnect Linkedin Account

### Instagram accounts

- `GET /v1/instagram/accounts`: List Instagram Accounts
- `POST /v1/instagram/accounts`: Connect Instagram Account
- `DELETE /v1/instagram/accounts/{name}`: Disconnect Instagram Account

### WhatsApp accounts

- `GET /v1/whatsapp/accounts`: List Whatsapp Accounts
- `POST /v1/whatsapp/accounts`: Connect Whatsapp Account
- `DELETE /v1/whatsapp/accounts/{name}`: Disconnect Whatsapp Account

### Gmail accounts

- `GET /v1/gmail/accounts`: List Gmail Accounts
- `POST /v1/gmail/accounts`: Connect Gmail Account
- `DELETE /v1/gmail/accounts/{name}`: Disconnect Gmail Account

### Team

- `GET /v1/team`: Get Team
- `POST /v1/team/invites`: Create Invite
- `DELETE /v1/team/invites/{invite_id}`: Cancel Invite
- `PATCH /v1/team/members/{user_id}`: Change Role
- `DELETE /v1/team/members/{user_id}`: Remove Member
- `GET /v1/team/access`: Get Access
- `PUT /v1/team/access/{kind}/{ref_id}`: Put Access
- `GET /v1/team/invites/lookup`: Lookup Invite
- `POST /v1/team/invites/claim`: Claim Invite
- `POST /v1/team/invites/accept`: Accept Invite Link
- `POST /v1/team/invites/{invite_id}/accept`: Accept Invite
- `POST /v1/team/invites/{invite_id}/decline`: Decline Invite
- `GET /v1/workspaces`: List Workspaces
- `POST /v1/workspaces/switch`: Switch Workspace

### Referrals

- `GET /v1/referrals`: Get Referrals
- `GET /v1/referrals/terms`: Get Referral Terms

### Feedback

- `POST /feedback`: Report what got in your way
- `GET /.well-known/agent-feedback`: Where agents send feedback (Agent Feedback Protocol discovery)

### Auth

- `POST /v1/auth/request-code`: Request Code
- `POST /v1/auth/verify-code`: Verify Code
- `POST /v1/auth/verify-email/send`: Send Verification Code
- `POST /v1/auth/verify-email/confirm`: Confirm Email
- `POST /v1/auth/set-password`: Set Password
- `POST /v1/auth/sign-in`: Password Sign In
- `GET /v1/auth/whoami`: Whoami
- `GET /v1/connected-apps`: List Connected Apps
- `DELETE /v1/connected-apps/{token_id}`: Revoke Connected App
- `DELETE /v1/auth/session`: Sign Out
- `GET /v1/auth/social/providers`: Providers
- `GET /v1/auth/social/{provider}/start`: Start
- `GET /v1/auth/social/{provider}/callback`: Callback
- `POST /v1/auth/social/exchange`: Exchange
- `POST /v1/auth/password/signup`: Signup
- `POST /v1/auth/password/request-link`: Request Link
- `POST /v1/auth/password/complete`: Complete

## Capabilities

`POST /v1/run` executes one of 109 live capabilities. Each one is routed across several data providers with failover, and `POST /v1/inspect` returns its input schema and price before you run it. The live list is always at `GET /v1/catalog/capabilities` (no key needed).

### People, companies and contacts

| Capability | What it does |
| --- | --- |
| `company.enrich` | Company firmographics |
| `company.search` | Company search |
| `contact.decision_maker` | Decision maker email by role |
| `contact.find` | Find and verify work email |
| `contact.phone` | Phone number lookup |
| `contact.verify` | Email deliverability check |
| `people.search` | People search |
| `person.enrich` | Person enrichment |

### Company signals

| Capability | What it does |
| --- | --- |
| `company.funding` | Funding rounds |
| `company.jobs` | Open jobs |
| `company.technologies` | Technology stack lookup |
| `funding.companies` | Companies by their latest round |
| `funding.people` | Founders of funded companies |
| `funding.rounds` | Recent funding rounds feed |
| `investor.people` | Find angels and lead partners |
| `investor.profile` | Investor firm profile |
| `investor.search` | Find investor firms |
| `technology.changes` | Software start and stop signals |
| `technology.customers` | Companies using a product |
| `technology.products` | Tracked products lookup |

### SEO

| Capability | What it does |
| --- | --- |
| `googleanalytics.account` | Connect Google Analytics |
| `googleanalytics.accounts` | Your Google Analytics connections |
| `googleanalytics.properties` | Your Analytics properties |
| `googleanalytics.report` | Report from your Google Analytics |
| `searchconsole.account` | Connect Search Console |
| `searchconsole.accounts` | Your Search Console connections |
| `searchconsole.performance` | Search performance of your site |
| `searchconsole.sites` | Your Search Console sites |
| `seo.backlinks` | Backlinks and referring domains |
| `seo.competitors` | Organic competitors |
| `seo.domain_overview` | Domain organic overview |
| `seo.keywords` | Keyword volume and ideas |
| `seo.page_audit` | On-page audit |
| `seo.ranked_keywords` | Keywords a domain ranks for |
| `seo.serp` | Live SERP results |

### AI search

| Capability | What it does |
| --- | --- |
| `aeo.answer` | AI assistant answer |
| `aeo.keywords` | AI search volume |
| `aeo.mentions` | AI mentions |

### Social

| Capability | What it does |
| --- | --- |
| `social.comments` | Post comments |
| `social.posts` | Social posts and content |
| `social.profile` | Social profile lookup |
| `social.search` | Social post search |

### Ads

| Capability | What it does |
| --- | --- |
| `ads.search` | Competitor ad creatives |

### Local

| Capability | What it does |
| --- | --- |
| `local.places` | Google Maps places |

### Reviews

| Capability | What it does |
| --- | --- |
| `reviews.search` | Business reviews |

### News

| Capability | What it does |
| --- | --- |
| `news.search` | News search |

### Web

| Capability | What it does |
| --- | --- |
| `web.extract` | Page to records |
| `web.scrape` | Website scrape |
| `web.search` | Agent web search |

### Creative

| Capability | What it does |
| --- | --- |
| `creative.image` | Image generation |
| `creative.image_edit` | Image edit |
| `creative.remove_background` | Background removal |
| `creative.speech` | Voiceover |
| `creative.upscale` | Image upscale |
| `creative.video` | Video generation |

### Outbound and connected accounts

| Capability | What it does |
| --- | --- |
| `domain.dns` | Write DNS records |
| `domain.register` | Register a domain |
| `domain.search` | Domain search |
| `email.domain` | Your sending domain |
| `email.inbox` | Agent inbox |
| `email.inboxes` | Your inboxes and domains |
| `email.messages` | Read inbox |
| `email.send` | Send email |
| `email.warmup` | Inbox warm-up |
| `email.warmup_status` | Warm-up progress |
| `gmail.account` | Connect Gmail |
| `gmail.accounts` | Your Gmail accounts |
| `gmail.messages` | Read Gmail email |
| `gmail.send` | Send or reply through Gmail |
| `hubspot.account` | Connect HubSpot |
| `hubspot.accounts` | Your HubSpot connections |
| `hubspot.upsert` | Push contacts to HubSpot |
| `instagram.account` | Your Instagram account |
| `instagram.accounts` | Your Instagram accounts |
| `instagram.message` | Instagram DM |
| `instagram.messages` | Read Instagram inbox |
| `instagram.profile` | Instagram profile |
| `jira.account` | Connect Jira |
| `jira.accounts` | Your Jira connections |
| `jira.issue` | Create a Jira issue |
| `jira.projects` | Your Jira projects |
| `jira.search` | Search Jira issues |
| `linkedin.account` | Your LinkedIn account |
| `linkedin.accounts` | Your LinkedIn accounts |
| `linkedin.comment` | LinkedIn comment |
| `linkedin.invitations_sent` | LinkedIn invitations sent |
| `linkedin.invite` | LinkedIn connection request |
| `linkedin.message` | LinkedIn message |
| `linkedin.messages` | Read LinkedIn inbox |
| `linkedin.post` | Publish on LinkedIn |
| `linkedin.profile` | LinkedIn profile |
| `linkedin.search` | LinkedIn people search |
| `salesforce.account` | Connect Salesforce |
| `salesforce.accounts` | Your Salesforce connections |
| `salesforce.query` | Read Salesforce with SOQL |
| `salesforce.upsert` | Push leads or contacts to Salesforce |
| `slack.account` | Connect Slack |
| `slack.accounts` | Your Slack connections |
| `slack.channels` | Your Slack channels |
| `slack.message` | Post to Slack |
| `teams.account` | Connect Microsoft Teams |
| `teams.accounts` | Your Microsoft Teams connections |
| `teams.channels` | Your Teams channels |
| `teams.message` | Post to Microsoft Teams |
| `whatsapp.account` | Connect WhatsApp |
| `whatsapp.accounts` | Your WhatsApp accounts |
| `whatsapp.message` | Send WhatsApp message |
| `whatsapp.messages` | Read WhatsApp inbox |
| `whatsapp.profile` | WhatsApp profile |

## Updates

This file is a copy of the live spec, taken on 2026-12-09. When they differ, the live copy wins. Found a mistake? Open an issue.

## License

[MIT](LICENSE)
