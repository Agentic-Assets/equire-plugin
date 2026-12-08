# Changelog

All notable changes to this plugin are documented here.

## 0.2.31 - 2026-12-07

- Packaging: the Claude icon is removed again, and the GitHub repository carries no image files. The Claude directory listing uses its uploaded icon; the ChatGPT and Codex package keeps the icon. No skill or tool behavior change.

## 0.2.30 - 2026-12-07

- Investment workflow and README: when a file upload cannot complete from the assistant, the guidance points to the deal's Documents page or photo gallery in EQUIRE.
- Packaging: the Claude manifest lists the privacy policy, terms, documentation and support links again, which the Claude directory reads for the listing. No tool behavior change.

## 0.2.29 - 2026-12-07

- README: a listed person asks to have their business contact details removed by emailing team@agenticassets.ai.
- Packaging: Claude's plugin icon returns, and both icon copies drop their image metadata. The Claude manifest no longer repeats the listing links, which the Claude directory keeps in its listing. The GitHub repository carries only the Claude, Codex and Cursor manifests; the portable manifests ship in the ChatGPT package. No skill or tool behavior change.

## 0.2.28 - 2026-12-07

- Packaging: the duplicate Claude icon, which no manifest read, is removed. The GitHub repository no longer carries image files; the icon ships in the ChatGPT and Codex package. No skill or tool behavior change.

## 0.2.27 - 2026-12-07

- README: a Business contact information section states where the broker and organization contact details EQUIRE shows come from, the legal basis for showing them, and how a listed person can have them removed. No skill or tool behavior change.

## 0.2.26 - 2026-12-07

- Listing analysis: analyze up to 25 listings at once after the user confirms. For each listing EQUIRE creates its Screening deal, or reuses the one it has, starts its screening run where the organization's autonomy setting allows it, and returns its preliminary screening range. The listing descriptions no longer say listings cannot become deals from a connected assistant.

## 0.2.25 - 2026-12-06

- Deal intake: a new deal records the intended investment plan the user confirms (stabilized acquisition, value-add or ground-up development). The skill asks for it before creating the deal and never infers it from a file. Document and photo attachment and private uploads now require a deal with a known investment plan, and refuse with a link to the deal in EQUIRE until it is set.

## 0.2.24 - 2026-12-02

- Portfolio triage: record a pass on a deal or a Screening Queue prospect with one reason category and an optional note, after the user confirms. A deal pass records the outcome and archives the deal; both can be undone in EQUIRE.
- Portfolio triage: stage an IC decision draft (approve, decline or defer) for a person to record in EQUIRE. A draft is never an IC decision.

## 0.2.23 - 2026-11-26

- The underwriting what-if skill uses the sensitivity grid to rank assumptions by their effect on IRR and the senior debt sizing preview to identify the binding lender constraint and supportable proceeds.

## 0.2.22 - 2026-11-23

- Listing screening: search_listings rows carry collected_at and collection_age, and each successful page carries a coverage note that the result is indexed inventory only, with no live discovery. get_listing carries an availability note for that same snapshot. Nothing is filtered or hidden. The skill states collection_age and coverage when the tool returns them.

## 0.2.21 - 2026-11-23

- Listing copy: the descriptions now name what the assistant can change in EQUIRE with your confirmation, instead of calling what-ifs read-only or saying everything stays within your permissions. No skill or tool behavior change.

## 0.2.20 - 2026-11-19

- Market research: Continue fact review now lives in the Sources sheet of the one-page Market Research report, which replaced its tabs; the skill names it there.
- Packaging: the plugin repository no longer has a root CLAUDE.md, which plugins never load; its maintainer notes are in AGENTS.md.

## 0.2.19 - 2026-11-19

- Updates the OpenAI listing release notes to describe the 0.2.15 through 0.2.18 changes; no skill or tool behavior change.

## 0.2.18 - 2026-11-18

- Listing screening: search_listings takes a mandate_id from list_mandates. The mandate's states and property type fill the filters you leave out (a place you name replaces its states), derived_filters shows what it set and what you overrode, a mandate whose area is text rather than states says the search ran nationally, and a mandate property type with no matching listing type is left unfiltered and says so. Each row then carries its fit: a score, the scorer's tier and the criteria it met or missed (a null score when nothing could be scored, never zero), a match against the mandate's stated criteria, not a recommendation or an underwriting view. A connection without prospecting read access gets no mandate criteria and no fit, and the response says the mandate was withheld. Another organization's mandate is refused. Where the server supports first_collected_since, every search page also returns as_of, the value to pass on the next check, set an hour before the search so a listing collected while it ran is not skipped; listings first collected in that hour repeat on the next check. New means first collected: a listing that becomes searchable later, such as when a photo is added or its status or type changes, is not reported as new. The skill adds a what is new for a mandate flow, and saving a listing now picks the Investment Mandate from list_mandates by name.

## 0.2.17 - 2026-11-18

- Listing screening: the first page of search_listings now returns a total count of every matching listing and a summary with counts by property type and transaction and sale-side price, price per square foot and cap rate figures, each with its sample size, so a count takes one call. A total that could not be read is reported as unknown, never as zero. Where the server supports it, a sale or lease search also returns listings offered both ways; transaction_match in the response says whether that ran (offered), and the skill searches sale_or_lease separately only when it did not. Where supported, a county search covers every stored spelling of the county; otherwise it uses the most common spelling and says so. property_type takes one of nine listed values, and first_collected_since (a date, or a date-time with a zone) finds listings EQUIRE first collected on or after it, with first_collected_at on each row; where the server cannot apply it, the search returns no rows and says so.

## 0.2.16 - 2026-11-17

- Listing screening: search_listings can search a metro area (by name or CBSA code), a county within one state, a ZIP code, a minimum cap rate, or a box around a point. A metro or county name that matches more than one area returns the candidates to choose from instead of a guess, and a name with no match says so instead of reporting zero listings. These area filters leave out listings with no such location on record, and the response says so. City and property type match the stored value exactly. Results now page with next_cursor until has_more is false, past the old limit of a few listings per source; there is still no total count, so the skill counts by paging and says when a count is a lower bound or when a listing refreshed during paging could be missed. Rows are compact by default (detail full returns the previous row with broker contacts and document flags), and notes appear only when they apply to the search. get_listing can read several listings at once with listing_ids and return only the named sections; photos and page text stay one listing at a time. Price per square foot in get_listing is rounded to cents. Listing records now report listing_contract_version 5.

## 0.2.15 - 2026-11-17

- Updates onboarding and listing guidance: valid requested permissions start selected, including Organization Website Knowledge and Search when both are requested. Omitted or blank permission requests offer all supported permissions within the client registration.
- Explains Routine Workflow Updates as the consent and missing-policy organization default, subject to saved organization limits. Users review the final grant before authorizing; existing connections keep their current grants.

## 0.2.14 - 2026-11-05

- Updates the OpenAI listing tagline and requests all supported permissions through a new public client registration. Most requested permissions are preselected at consent; Organization Website Knowledge and Search remain opt-in. Existing grants, organization controls and write ceilings are unchanged.

## 0.2.13 - 2026-11-05

- Explains the optional Organization Website Search permission, encrypted short-lived session access, current-organization scope, and reconnection after expiry. Existing client defaults and grants stay unchanged.

## 0.2.12 - 2026-11-02

- Listing screening: get_listing adds a brochure state (extracted, gated, unavailable, failed, pending, not_selected or withheld) with a plain message, so a brochure behind a broker buyer portal or deal room is reported as one to upload to a deal, not as a missing brochure. Offering memorandum facts are described as preliminary and come from the current extraction only. They now include tenant, building and suite counts, the clear height range, office build-out, parcel numbers, and occupancy and WALT with the date the memorandum states them. In-place rent is not returned. In search results, has_documents counts only documents worth opening and is null when the links could not be read. Search results also add om_withheld, which names a field left empty because its offering memorandum figure came from a document EQUIRE could not match to the listing; get_listing shows that figure with a caveat. Listing records now report listing_contract_version 4.

## 0.2.11 - 2026-11-02

- Declares a registered public OAuth client and default Deal Intake permissions for OpenAI. Existing connections and grants stay unchanged; uploading the package alone does not prove the publisher adopted the new registration. Retains the 0.2.10 listing price-basis behavior.

## 0.2.10 - 2026-11-02

- Listing screening: price and cap rate sorts and the minimum and maximum price now count property prices only. A loan price, starting bid, raise amount or other non-property amount no longer leads a price sort or matches a price range; a sort lists such a listing last and keeps it in the result set, while a price filter excludes it. This holds while classification is on; with it switched off both use the stated amounts. Search results add excluded_by_price_basis, which counts the listings a filter excluded apart from the listings a sort listed last, and records now report listing_contract_version 3. The sale_price_usd value is unchanged.

## 0.2.9 - 2026-11-01

- Adds Deal Intake access guidance for confirmed deal creation and file attachment, preserving administrator choices and existing grants. Updates client setup and permission-upgrade instructions.

## 0.2.8 - 2026-11-01

- Adds confirmed private upload handoff guidance for sandbox files, with hash verification, short-lived completion tickets, credential handling and truthful host acceptance limits.

## 0.2.7 - 2026-11-01

- Listing screening: search and listing records now state what a listing's amount is. A loan sale, auction, capital raise or other non-property amount is labeled (Loan Price, Starting Bid, Raise Amount and so on) and never called an asking price, its price per square foot and cap rate stay withheld, and an unassessed listing makes no structure claim. A classification still pending review keeps its label and says so, a failed lookup is reported as unread, and a lease is marked not applicable. Records add an interest kind, price and size basis, structure badges, a classification state and the gates behind each ratio; sale_price_usd keeps its value beside is_property_price.
- Adds confirmed deal creation, document and property photo intake guidance, with intake status, host file-transfer limits, and explicit retry semantics.

## 0.2.6 - 2026-10-29

- Skills, README and listing copy call a prospecting mandate an Investment Mandate and prospecting results Deal Sourcing results, matching the Deal Sourcing area in EQUIRE; no tool or skill behavior change.

## 0.2.5 - 2026-10-15

- Adds the ChatGPT demo recording link to the OpenAI review metadata; no tool or skill behavior change.

## 0.2.4 - 2026-10-14

- Listing category is now Finance, which matches the plugin's commercial real estate investment purpose; no tool or skill behavior change.

## 0.2.3 - 2026-10-14

- Listing copy rewritten around the analyst's IC preparation; no tool or skill behavior change.

## 0.2.2 - 2026-10-14

- Market research skill: attaching a report now links and indexes it without reading its figures, so a linked-only result is expected. Figures come from the next research run or Continue fact review. Web pages may be turned off on a deployment, while PDF links are supported (a PDF can still be unreachable). Attaching a report that is already linked to the deal reports it as already linked without fetching it again.
- Retrying named report sources now reports skipped sources with a reason, and refuses before starting a run when none of the named sources can be retried.
- A prospect's source count now reads as unknown rather than zero when it could not be read.

## 0.2.1 - 2026-10-13

- The plugin's documentation link now opens the EQUIRE connect guide.

## 0.2.0 - 2026-10-13

- One EQUIRE plugin for Claude, ChatGPT, Codex, and Cursor, published from a single public repository with matching manifests for each host and one shared connection to `https://www.equire.ai/mcp`.
- New onboarding skill: connect EQUIRE, choose an organization, and learn what the assistant can and cannot change.
- Investment workflow skill, previously ChatGPT and Codex only, now ships to every host and covers document evidence across deals, deal notes, diligence items, review-item proposals, and the interactive EQUIRE workspace.
- Every skill now shares the same ground rules, including a confirmation step that states the exact change before any tool that writes or stages a change, no presentation of the assistant's own arithmetic as an EQUIRE figure, and rate changes reported in basis points.
- Underwriting what-if applies a basis-point change to the saved value, and market research keeps deal names, tenants, and prices out of web search requests and states when a run or attached report uses the organization's metered research allowance.
- Market research, portfolio triage, and underwriting what-if skills gained steps for metro trends, weekly activity, and proposal readback.
- 512 px PNG icon for directory listings.

## 0.1.x and earlier

- Separate packages for Claude (five workflow skills) and for ChatGPT and Codex (one investment workflow skill), each connecting to the same EQUIRE server.
