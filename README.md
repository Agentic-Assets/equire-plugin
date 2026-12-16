# EQUIRE plugin

[EQUIRE](https://www.equire.ai) is a governed commercial real estate deal workspace for acquisitions and investment teams, built by [Agentic Assets](https://agenticassets.ai). When the offering memorandum, rent roll, and T-12 disagree, the team needs to know which figure to trust before investment committee, not during it. This plugin connects a compatible AI assistant (Claude, ChatGPT, Codex, or Cursor) to your EQUIRE account and adds skills for deal briefings, portfolio triage, underwriting what-ifs, listing screening, market research, and diligence. The skills instruct the assistant to use only what EQUIRE returns from the deals, documents, valuation models, listings, and research you can access, and to state each figure's source and release basis. It requires an EQUIRE account.

## Skills

Ask for a workflow by name, or describe what you need and the assistant picks the matching skill.

- **onboarding**: connect EQUIRE, choose an organization, and learn what the assistant can and cannot change.
- **deal-briefing**: an investment-committee-style briefing on one deal, with cited source excerpts.
- **portfolio-triage**: what needs attention across the portfolio, ranked by open risk, with side-by-side deal comparisons.
- **underwriting-what-if**: sensitivities through a deal's saved valuation model that save nothing; on request, it stages an assumption change for approval after you confirm.
- **listing-screening**: search EQUIRE's market listing index, see what is new for one of your Investment Mandates with each listing's fit, inspect offering memorandum facts with their caveats, and queue a listing for screening after you confirm.
- **market-research**: broker reports, supply, comparable sales, and metro trends for a deal, run only from a plan you approve.
- **investment-workflow**: document evidence across deals, deal notes, diligence items, review-item proposals, and the interactive EQUIRE workspace.
- **firm-brain**: answer firm-wide questions from reviewed firm memory, Firm Vault, Brand Kit, and retained website evidence, and stage firm documents or knowledge notes with clarifying questions for administrator review.
- **house-format** helps organization administrators inspect an IC memo template, save a draft after confirmation and preview a fictional memo with the firm's branding. Publish in House Format Studio.

## Connect

Official EQUIRE listings for [Claude](https://claude.ai/customize/plugins/id/ba92be66-83e4-4b34-8e6e-5907127ef924%40anthropic-plugin-directory) and [ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6ad0419de3708191a3b4f8a520b334fc).

EQUIRE's server address is https://www.equire.ai/mcp. Add EQUIRE where your assistant lists it, or as a custom connector with that address where your plan allows custom connectors, then sign in with your EQUIRE account. The plugin never asks you to type sign-in details into the conversation. A connector added on its own reaches EQUIRE's tools but not this plugin's skills.

EQUIRE shows its own consent screen during sign-in. You choose which organizations to share, which permissions to grant, and a write level: Read Only, Reads & Staged Changes, Deal Intake, or Routine Workflow Updates. Your assistant can request any supported permission. If it omits the request or sends a blank one, EQUIRE uses the assistant's registered defaults. Requested permissions start selected. Review the permissions and the final grant summary before authorizing. Consent starts at Routine Workflow Updates, lowered when a selected organization's saved Assistant access policy requires it. Organizations without a saved policy also default to Routine Workflow Updates; saved administrator limits remain in force. Review or revoke the connection at any time in EQUIRE. Connect EQUIRE once per assistant; a second connection to the same server shows every tool twice.

Organization Website Knowledge covers retained public website pages, reported investments, sourced people, updates, and website search across authorized organizations without a separate expiring session sign-in. When offered, choose Company Brain Only to read firm knowledge or Company Brain + Contribute to also submit documents and notes. Neither grants access to deal rooms.

If EQUIRE allows a tool your assistant lacks, granting more permissions will not add it. Open Organization in EQUIRE to explore shared knowledge or Memory to contribute.

## What the assistant can change

The assistant reads only the organizations and permissions you grant. With Reads & Staged Changes, it can stage valuation and review proposals that a person on your team approves in EQUIRE. With Deal Intake, it can create a deal and attach transferable documents and property photos to a permitted deal after confirmation. Existing connections retain their granted permissions and write level until you reconnect and authorize a new grant. With Routine Workflow Updates, it can also add deal notes, create or update diligence items, queue a listing for screening under one of your Investment Mandates, analyze listings into Screening deals (each starts its screening run where your organization allows it), attach report links you supply to a deal, and start market research from a plan you approved. The skills instruct the assistant to state each change and wait for your confirmation first, and your assistant may also ask you to approve each write. File attachment accepts an original file the host can pass along, or a private upload handoff that EQUIRE prepares. Both were checked in ChatGPT and Claude with test files; what your host allows still determines whether a file can transfer. If the host cannot transfer bytes, upload through the deal's Documents page or photo gallery in EQUIRE. EQUIRE's tools cannot delete deals, approve or release data, make investment committee decisions, or create share links. What your assistant does with returned data in the conversation, including through other connectors you have enabled, is governed by your assistant and how it is configured.

## Data and privacy

This package contains a connector definition and skill instructions only. It runs no code and reads no files on your machine. When you use it, your requests and the EQUIRE data they return pass between your AI assistant and one server, `https://www.equire.ai/mcp`, operated by Agentic Assets, under the permissions you granted. Market research runs, attached report links, and listing photo lookups fetch public web pages from EQUIRE's servers, not from your machine. A research run sends search queries to web search providers, built from the deal's market scope (metro, submarket, and property type) and, for a custom search, the request text you approve. EQUIRE processes your data as described in its privacy policy and records each tool call in your organization's audit log. EQUIRE data your assistant receives is then handled under your AI provider's terms and your organization's policies for that assistant. Privacy policy: https://www.equire.ai/privacy

## Business contact information

Some EQUIRE results include the business contact details of named people. EQUIRE shows only details that those people or their firms have already made public:

- **Brokers on listings:** name, title, brokerage, work email address, and work phone number, as the brokerage posts them with a commercial real estate listing on its website so that buyers and investors can ask about the property. EQUIRE shows them as posted.
- **People at an organization:** names, titles, offices, and published work contact details from that organization's own public web pages, such as its team and about pages, each shown with where it was found.

EQUIRE does not use data brokers or paid contact vendors, does not read pages behind a login, and does not collect personal contact details such as a personal email address, personal phone number, or home address.

**Legal basis.** EQUIRE processes this publicly posted business contact information on the basis of legitimate interests (Article 6(1)(f) of the GDPR and the UK GDPR). Professionals publish these details so that investors and other businesses can contact them about properties and business, and EQUIRE shows them for that same purpose.

**Opting out.** If your business contact details appear in EQUIRE and you want them removed, email team@agenticassets.ai with your name and the listing or page where they appear. We will remove them from what EQUIRE shows.

## Scope and limits

EQUIRE supports investment analysis and decision workflows. It is not investment, legal, tax, or appraisal advice, and it does not replace your team's review. Coverage depends on the documents and data in your workspace, and the skills disclose thin evidence, permission limits, and preliminary figures rather than filling gaps. Writes depend on your permissions, write level, role and organization billing status. Viewers can contribute to Firm Brain with Firm Memory and staged access. Only deal editors can change deal records. Market research uses your organization's metered research allowance. Host support and your account permissions determine which features are available.

## Support and terms

Support: [contact EQUIRE](https://www.equire.ai/contact). Report a suspected vulnerability privately to security@agenticassets.ai, never in a public issue. These files are offered under the MIT terms; the EQUIRE service is governed by the [terms of service](https://www.equire.ai/terms).

## Source

Published from internal source. Each release replaces these files. Issues are welcome; changes arrive in the next release.
