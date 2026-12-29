<!-- Generated from Via's internal docs. Edits made in this public repo are overwritten on the next sync. -->

# Via AI MCP Server

Via AI's MCP server gives AI assistants access to your professional network, so they can find people and companies and show how well connected you are to each one, all through natural conversation. It also lets them make changes in your Via workspace: creating, editing and deleting lists and networks, importing your connections, saving research notes and exporting results. Before Via deletes or archives a list, network or saved notes, removes rows or list members, or exports results, it shows a preview and waits for you to confirm. Other changes, including edits, run when you ask for them. The connector drafts introduction emails but never sends outreach or intro emails for you. Via sends list-brief notifications to a list's recipients according to the list's notification settings.

## Features

- **Profile links**: People, companies, and introduction routes link to Via profiles.
  Results include LinkedIn profiles, company websites, locations, and relationship
  context when available.
- **People search**: Find people in your network by name, company, role, title,
  function, seniority, location, email or LinkedIn URL. Preserve all supplied
  constraints in one query. An exact identity match and a qualifying network
  relationship are different facts; missing relationship evidence stays unknown.
- **Company search & Market Map**: Find companies by name, domain or ordinary search language,
  with employee count, industries and Access when available. In interactive MCP Apps clients,
  switch any Companies result between **Table** and **Market Map** to view a proportional
  **Landscape** bento logo wall or a 2D **Matrix** (Industry × Reachability tier) with warmth-coded
  logo tiles, a live hover connector inspector, reachability filters, one-click drill-down into
  connected people, and Target List saving.
  For an XLSX, CSV or TSV file you can open that is already uploaded to Via,
  `company_file_source.columns` selects the matching name, website/domain and
  company LinkedIn columns together, keeping each source row. Conflicting
  identifiers stay ambiguous, and a company Via cannot identify is reported
  separately from a known company you have no route to. This does not read files
  or chat history from the assistant's client.
- **Access on every row**: Every person or company result carries a compact summary of how
  well you can reach them -- no extra query required.
- **Pathways**: Select a person from a result to open the routes connecting you to them,
  with the evidence behind each one (shared work history, education, email, meetings, and
  more).
- **Relationship enrichment**: Read selected people's relationship facts as a reusable
  payload for your CRM, agent, or workflow. `read_relationship_evidence` defaults to
  `detail: "brief"`: up to three whole facts and 1 KiB of facts per relationship.
  Identities, relationship direction, evidence status, and missing coverage remain
  explicit. `factoid_count` counts returned facts; `total_factoid_count` and
  `factoids_truncated` show when more are available. Request `detail: "full"` for
  all published facts, or use `row_ids` to select up to 200 people from a saved result.
  Without `row_ids`, `limit` defaults to 25. Brief and full modes cover the same
  selected people. Another connected app can consume this payload; this read does
  not update your CRM or send email.
- **Target List statuses**: Open a list to see each member's status by its name
  on that list. “Not set” means no status was chosen. “Unavailable” means the
  saved value has no matching label. A saved result without roster data has no
  member statuses. Only statuses and members you can see are returned.
- **CSV exports**: Export the complete saved result or Target List, not just its
  displayed page. After you confirm, the response includes the CSV as an embedded
  file and a private download link. A compatible client can save the file without
  a browser session. Opening the download link in a browser requires signing in
  as the person who exported it, in the same Via account. The file stays available
  for later download. People CSVs list the same suggested connectors as People
  tables. Exporting never sends the file to another person or confirms client
  delivery.
- **Target lists**: Save a complete People or Companies result, reopen a saved list,
  and review its targets, next actions, and history. Saved lists show their latest
  recorded Access while background checks update it. Opening a list also shows its
  saved Networks, source identities, and relationship rules; it does not change the
  Networks selected for your search or start another Access query. Saving never
  starts outreach.
  People and Company Lists stay separate: adding the other kind of target, or a
  mix, returns `target_list_target_kind_mismatch` in the structured error and
  leaves the List unchanged. The reply names the List's kind, suggests a List of
  the matching kind, and says nothing was saved. Company Lists can keep source
  companies that Via could not identify. If company lookup is temporarily
  unavailable, no List is created. Existing mixed Lists remain unchanged.
  To find People **at companies in a saved Company List**, use
  `run_network` with `show: "people"` and
  `to: {"lists": ["List name or id"]}`. All currently readable Company members
  constrain the employers, and a People List contributes each member's current
  employer; a preview is not the population. When the call names no
  `from.networks`, Via searches the List's shared networks by their stored keys
  and says so first ("Searched through: ... (shared on <List>)"); a shared network
  you cannot open is left out and named, and with none left Via searches your network. If fewer than 10
  direct matches come back and no degree was asked for, the same call also searches
  one warm or good introducer away and reports "N direct, M via one introducer".
  Use `to.any_of` for alternative role criteria, or `to.titles` for literal title words.
  By contrast, `to.lists` selects members **on** Lists of the requested result kind.
  Already-supported empty Company saves retain Company kind and their source Networks.
- **Seniority**: Broad two-hop People searches default to Director and above.
  Direct-only searches and searches for specific people do not use that default.
  In `run_network`, use `to: {"seniority": ["junior"]}` for junior roles or
  `to: {"seniority": ["junior", "mid", "senior"]}` for individual contributor
  levels. `entry` and `ic` are not searchable levels. A search with only
  unsupported levels is refused. For mixed levels, check `not_found.words`
  for unapplied terms. Use `to: {"include_all_levels": true}` for all levels.
- **Relationship details**: Use `read_relationship_evidence` with `detail: "full"`
  and `perspective: "connector_to_target"` to check introducers on a People
  result. On a Pathway, the default returns both hops. When available, the
  `relationship` field includes dated shared employers and evidence types.
  To see more mutuals, repeat the same request with `mutual_offset` set to
  the fact's `mutual_page.next_offset`. Stop when it is null. Each page covers
  up to 25 connections. A missing name still counts toward the total.
- **Intro draft hand-offs**: Your assistant can list the intro drafts you queued
  inside Via, read one's brief and mark it drafted or skipped. Your separate mail tool owns the draft and send; Via
  never sends intro or outreach emails. The connector only sees your own queued hand-offs.
- **Intro emails**: Your agent can read your own writing profile, including your
  intro email instructions and remembered wording, and write or rewrite an email
  asking a connection to introduce you. To draft for a member of your active
  Team or one of its Networks, set `sender_person_id` to their Via person ID.
  Via uses their public profile and work history, not their mailbox, notes or
  writing profile. You own the draft. Edits by draft ID keep the saved sender
  unless you specify a different one. Nothing is sent.
- **Built-in skills & prompts**: The MCP server publishes the **Network Workflow** skill
  plus five network workflows (**Account Research**, **Warm Market Map**,
  **Connector Asks**, **Pre-Meeting Brief**, and **Customer & Portfolio Check-in**)
  directly over MCP: as skills (`io.modelcontextprotocol/skills`)
  for clients that support Skills over MCP, and as prompts (`prompts/list`) for every MCP
  client. `prompts/list` also offers four quick-start prompts, such as finding who can
  introduce you to a company. No separate plugin or ZIP install is required, and every
  workflow guide stays current automatically with each server release.

## Setup

### Onboard your agent

In Via's account menu, choose **Configure agent → MCP**, then click the
**Onboard your agent** pill at the top of the page.
The MCP tab has setup steps, the server URL, and expandable instructions for each client.
The same pill is also available in **Integrations** and **Extensions**.
Paste the copied request into Antigravity App, Claude, ChatGPT, Codex, Grok Bot, or Meta Muse.
The public [agent setup guide](https://app.connectvia.ai/get-started.md) gives each client
its own connection steps and requires an authenticated profile check before reporting success.
The pill copies the same universal prompt from every entry point.
Copying the request does not connect an account or authorize access. Custom-connector
availability depends on the client and account; the guide reports unsupported setup steps.

The guide can be fetched without signing in. Your data and Via's tools still
require you to sign in to Via.

### Prerequisites

- A [Via AI](https://www.connectvia.ai) account

### Antigravity App

After you paste the setup request and your agent adds Via:

1. Refresh the server list in **Plugins → Installed → MCP Servers**. Restart Antigravity if needed.
   Wait for `via-ai` to appear. This can take a few minutes.
2. Once `via-ai` appears, click **Authenticate** next to it. Sign in and approve Via in your browser.
   If prompted, enter the code only in Antigravity's **Enter authorization code** field and click **Submit**. Never paste it into chat.
3. Wait for Antigravity to reconnect. Then ask **Test my Via connection**.
   Only a successful `get_authenticated_user` call confirms the connection.

If you tested too early and there are no Via tools yet, refresh the server list and wait for `via-ai` before continuing.
If Via is already connected, skip setup and ask for the profile check.

The [Antigravity App guide](https://antigravity.google/docs/mcp) explains how to show **MCP Servers**
in the **Software Engineering** layout if the **Knowledge Work** layout hides it.

### Claude.ai / Claude Desktop

Add Via AI as a custom connector:

1. Open Claude and click **Customize** in the left sidebar.

   ![Customize in the Claude sidebar](docs/assets/mcp/customize-sidebar.png)

2. Select **Connectors**, click **Add**, and choose **Add custom connector**.

   ![Add custom connector from the Connectors panel](docs/assets/mcp/add-custom-connector.png)

3. In the **Add custom connector** dialog, enter a name (e.g. `Via AI`) and the server URL
   `https://mcp.connectvia.ai/mcp`, then click **Continue**. On the next screen, keep the detected
   settings and click **Add**.

   ![Add custom connector dialog with the Via AI URL](docs/assets/mcp/connector-dialog.png)

4. Follow the OAuth flow to authorize your Via AI account.

### Claude Code

```
claude mcp add --transport http via https://mcp.connectvia.ai/mcp
claude mcp login via
```

Interactive results need an MCP Apps-capable client such as Claude.ai or Claude Desktop.
Data-only clients can read result rows and request a selected person's Pathways through tools.
Responses include each result row once, with page counts that match the returned rows.
The result-row tool accepts either the returned continuation cursor or the next-page
address. Paging reads the saved result and does not repeat the query.
If a page is still loading or temporarily unavailable, retry the same page
with the same results link and cursor. An expired or inaccessible result
does not become available by retrying.

Or add it to your Claude Code configuration directly:

```json
{
  "mcpServers": {
    "via": {
      "type": "http",
      "url": "https://mcp.connectvia.ai/mcp"
    }
  }
}
```

### Codex

Add the server to `~/.codex/config.toml`:

```toml
[mcp_servers.via]
url = "https://mcp.connectvia.ai/mcp"
```

Then sign in with dynamic client registration:

```
codex mcp login via --oauth-client-registration dcr
```

Codex's default client registration does not work with Via's sign-in, so keep the
`--oauth-client-registration dcr` flag.

### Grok

```
grok mcp add via https://mcp.connectvia.ai/mcp
```

Grok opens Via's sign-in in your browser the first time it connects. `grok mcp doctor`
checks the connection.

### ChatGPT

Add Via as a custom MCP connector using `https://mcp.connectvia.ai/mcp`, then
complete the existing Via sign-in. Claude and ChatGPT use the same server URL,
authentication and tool catalog. Custom connector availability depends on your
client and account. Via is not yet listed in ChatGPT's app directory.

### Shared tool interface

The default connection exposes your signed-in profile, network search, paging, selected-person Pathways,
relationship evidence, display, queued intro draft hand-offs, intro email drafts, and saving research
notes you provide to Via's records of the people and companies they mention (`delete_capture` undoes
one save). Workspace actions are
individually named and publish their complete input schemas. Related fields and
bounded bulk selections stay together in one action. Existing permissions and
confirmation requirements remain enforced by the same Via services.

Ordinary requests return data. An explicit request to display or interact with a
result opens that saved result in the Via App, without another search. App
controls have four additional helpers that only the interactive view calls. Clients
that do not declare MCP Apps support do not see the three filter and company helpers;
the save helper stays listed and its description names the tool to use instead. Your client may need
to refresh its connection to see the updated tool list.

Reading, displaying, or selecting a person from a result never reruns its search.
If the result has expired, run a new search to get current results. Select a
person from those results rather than reusing an old row ID.

Saved Networks may be owned by your active Team: use `owner_team_id` and an
`operation_key` with `create_saved_network`, then the returned
`team-network:UUID` key with `update_saved_network`. Active Team members can
create Team Networks and add people in batches using `add.operation_key`.
Team managers can rename or delete Team Networks and change the Team default.
Use Via directly to remove or move members. `set_team_default_network`
previews the exact Network it will set and needs confirmation before saving it.

To search through a Team or shared Network, pass its complete `key` from
`list_networks` in `run_network`'s `from.networks`. Keep the `team-network:`
or `shared:` prefix. Set `from.me` to `false` to exclude your own network.

Only a fresh search without an explicit lens adopts the active Team's default
Network, at first degree. With no Team default it uses Personal at both degrees.
A search that names its own Networks, Lists, results or connection degrees, or
continues a saved result, keeps its own scope. Changing a default does not
rewrite prior results. If Via cannot read the Team default, the fresh search
stops instead of silently searching a different set of people.

### Authentication

Via AI uses OAuth 2.0 through WorkOS AuthKit, with standard MCP resource-server discovery.
When you first connect, you'll be redirected to Via AI's login page to authorize access.
Use the same verified email you use to sign in to your existing Via account.
If you belong to more than one Via organization, pick the one to connect on that page.
Tokens are automatically refreshed.

### Account readiness

New accounts may need a short onboarding step (Terms acceptance and profile) at
[app.connectvia.ai](https://app.connectvia.ai). `get_authenticated_user` reports that
step's state, whether your own network has connections yet, and whether Email and a
LinkedIn export are connected. Until your network has connections, searches cannot use your
own relationships: install the Via Browser Agent or connect Email.

To let your AI agent do this setup for you, paste this request into it:
`Set up Via for me. Fetch https://app.connectvia.ai/get-started.md and follow it.`

## Companion skill / plugin

Via serves the official **Network Workflow** skill and five ready-to-run workflow skills
(**Account Research**, **Warm Market Map**, **Connector Asks**, **Pre-Meeting Brief**,
and **Customer & Portfolio Check-in**) directly from the MCP server via the
`io.modelcontextprotocol/skills` extension (`skills/list`, `skills/get`,
`resources/read` on `skill://` URIs, and `resources/directory/read`). The five workflows
are also standard MCP prompts, alongside four quick-start prompts, for nine prompts in
`prompts/list`. Clients that support Skills over MCP (such as Claude, Claude Code, and VS Code)
discover and load these skills on demand automatically when you connect — no ZIP download
or manual install is required, and updates arrive automatically with each server release.

The **Network Workflow** skill teaches the assistant to use one typed query per request,
read the Access summary already on each row, and open Pathways only from a selected person.
Ordinary requests use Via's returned data; interactive requests display the saved result
without another query or a duplicate table.

For local or offline setups that still prefer a file archive, the optional **Via** plugin
and standalone skill ZIPs remain available once you're signed in at
[app.connectvia.ai](https://app.connectvia.ai) in the **Downloads** section of the
**Via for Claude** card. The plugin installs by uploading its ZIP in Claude's
**Customize -> Plugins**; standalone skills unzip alongside your custom connector.

The companion archive is optional. Downloads remain your choice in Via's setup card;
the connector does not need a local skill installation to work.

Skill version `2026.12.21.1` and plugin version `1.2.2` use the tools listed below.
The companion keeps information from your other sources separate from Via's results.
It reads relationship evidence for several people at once and checks each step of an
introduction route through the selected person's Pathways. Missing evidence stays
unknown. The assistant never downloads or installs a companion update without your
explicit approval, and the connector keeps working without the companion.

## Tools

Every tool publishes the same readable name in `title` and `annotations.title`.
`run_network` accepts `from` (network scopes, degree, strength), `to` (people, companies,
roles, functions, seniority, titles, any_of, industries, organization_types, locations,
countries, stages, headcount bounds, past_companies, portfolio_of, recorded_roles, lists), `show`
(`people|companies|connectors|roles|industries`), `attachment_id` (from `stage_csv`),
and `handle`/`offset` for paging.

Use `to: {"organization_types": ["vc_pe_investor"]}` to find investment firms
or people who work at them. Only companies with a matching recorded type qualify.
If a type covers more than 30,000 employers, narrow the People search to named
companies or search Companies instead.

Use `to: {"portfolio_of": ["Sequoia Capital"]}` to find companies an investor
backs or people who work at them. Name up to 20 investors. Via infers these
relationships from current board roles, not funding records. If no portfolio
is recorded for a known investor, that does not mean it has no investments.

For People, use `to: {"companies": ["Acme"], "recorded_roles": ["board_member"]}`
to find current directors, chairs and trustees. You can also ask for
`past_board_member`, `advisory_board` or `board_observer`. Scope the search to
companies or organization types. These are recorded seats, not a complete roster.

When you name a person, you can add their employer's `domain` or `company` name beside `name`; it only picks among people with that name and says which one it picked.
The hint matches the current employer first, then any other current or past position in
that person's own work history. When the name still matches several people, the question
lists each with their title, company, LinkedIn URL and id to retry with, and says when
none of them lists the hinted employer.

For a two-hop People result, `access_connector` names the person on the winning
route when their identity is available. The two edge scores describe that
route, not the number of mutual connections.

<!-- BEGIN GENERATED TOOLS -->

### Read-only queries

| Tool                            | Description                                                                                                                |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `run_network`                   | Search reachable people, companies, connectors, roles, or industries across your Via Networks.                             |
| `get_authenticated_user`        | Read your Via profile, onboarding status and network readiness.                                                            |
| `list_teams`                    | List your Teams, including your personal Team, and see which one Via is working in.                                        |
| `list_networks`                 | List the Networks you can use in the Team Via is working in, and that Team's default Network.                              |
| `resolve`                       | Look up people, companies, roles, places, or industries and return their Via IDs.                                          |
| `read_outreach_handoffs`        | List the intro draft hand-offs you queued in Via for your own assistant to write, or read one with its brief and draft.    |
| `get_writing_profile`           | Read your own writing profile, including your intro email instructions, remembered wording and custom parts.               |
| `read_saved_network`            | Read one of your saved Networks and its members.                                                                           |
| `summarize_results`             | Summarize a result, saved Network or Target List by company, role, industry, seniority or location.                        |
| `read_saved_workflows`          | Read the saved Via workflows of your active Team, with their schedules and recent runs.                                    |
| `read_target_lists`             | Browse your Target Lists, saved results, member statuses, and activity.                                                    |
| `render_network_result`         | Display a completed People or Companies result.                                                                            |
| `read_network_result_page`      | Read rows or progress from a saved search without running a new search.                                                    |
| `open_selected_person_pathways` | Read introduction routes for one or up to 25 selected people, starting with your selected Networks plus top other ways in. |
| `read_relationship_evidence`    | Read People or Pathway relationships, including confirmed LinkedIn connections, shared employment and paged mutual names.  |

### Actions

These manage Via workspace data and settings, including Target Lists, saved Networks and result views. Some actions delete or replace data and require confirmation. They do not send outreach messages.

| Tool                         | Description                                                                                                       |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `switch_team`                | Switch the Team Via works in, after a preview you confirm, and keep that choice across sessions.                  |
| `complete_outreach_handoff`  | Mark a queued intro draft hand-off as drafted or skipped once your assistant has handled it.                      |
| `draft_intro`                | Save or rewrite an intro request for yourself or someone in your active Team or its Networks, without sending it. |
| `capture_to_dossier`         | Save research notes you provide to the Via records of the people and companies they mention.                      |
| `delete_capture`             | Delete notes you saved to Via, with every record entry they created.                                              |
| `stage_csv`                  | Stage a CSV file or mint a private Via upload link to get an attachment ID for searches, lists, and imports.      |
| `explore_person_network`     | See the people a selected person knows whom you can reach, optionally filtered by role.                           |
| `refine_network_result`      | Filter, sort, trim, group or re-rank a result into a new result, keeping the original.                            |
| `create_target_list`         | Create an editable Target List with a name, an optional goal and optional starting members.                       |
| `update_target_list`         | Rename a Target List, change its goal, or add a note to its activity.                                             |
| `set_team_default_network`   | Set the selected Team's default Network for fresh automatic searches.                                             |
| `create_saved_network`       | Save a group of people as a named Network from a result, a list of people or a file.                              |
| `update_saved_network`       | Add people to a saved Network or rename it.                                                                       |
| `import_connections`         | Import your own or your Team's authorized connection list from a file or pasted profiles.                         |
| `remove_network_result_rows` | Remove matching rows from a result after you confirm the change.                                                  |
| `export_results`             | Export a result or a Target List's targets as a CSV file and private download link.                               |
| `add_target_list_members`    | Add people or companies to a Target List.                                                                         |
| `remove_target_list_members` | Remove people or companies from a Target List after you confirm the change.                                       |
| `set_target_list_networks`   | Choose which Networks a Target List draws its people from, after you confirm the change.                          |
| `archive_target_list`        | Archive a Target List after you confirm the change.                                                               |
| `delete_saved_network`       | Delete one of your saved Networks after you confirm the change.                                                   |
| `set_active_icp`             | Set, clear or switch the ideal customer profile that guides your searches after you confirm it.                   |
| `create_slack_embed_link`    | Create a short-lived view link to one person's introduction paths for a chat app's side panel.                    |
| `save_result_as_target_list` | Save a People or Companies result as a read-only snapshot without starting outreach.                              |

<!-- END GENERATED TOOLS -->

## Usage Examples

For a connections CSV attached in Claude, read the file in Claude and pass its
contents as `csv_text` (up to 131,072 characters). Keep `network_owner_query`
if the connections belong to someone else. `attachment_id` refers to a file
already uploaded to Via, not a path on the client's filesystem. For a larger
file, use Via's file upload rather than truncating the CSV.

When creating a Target List from results, select all matching rows or choose
individual rows as its starting members. A result link alone does not add them.
Narrow the results first to preserve a filter or limit. Lists created here
start quiet. Adding members here does not start research on them or change
an existing list's settings.

When adding specific people or companies to an editable Target List, include
the search link to limit the addition to that search. If any requested member
is outside the search, nothing is added.

### Example 1: Finding warm introductions to a target company

**User prompt:** "How am I connected to people at Stripe? I'm looking for warm
introductions."

**What happens:** Claude calls `run_network` once for people at Stripe. The first response
lists each person with how close they are to you (1° or 2°) and who can introduce you.
Reading the saved result adds each person's Access rating (Strong, Moderate or Light) and
their full list of introducers, without repeating the search. If you ask to browse or interact
with the result, Claude displays that same saved result.
Selecting a promising person in the interactive view opens their Pathways: the routes
connecting you to them, with the evidence behind each one, such as shared work history or
email activity.

### Example 2: Researching a prospect before outreach

**User prompt:** "Look up john.smith@acme.com and tell me how we're connected."

**What happens:** Claude calls `run_network` once with `show: "people"` and
`to: {"people": [{"name": "john.smith@acme.com"}]}` for that exact person. The row shows
how close they are to you and who can introduce you; reading the saved result adds their
Access rating and likely introducers. Select the row to open their Pathways, showing
the strongest route in along with its supporting evidence. The address in this example
is a placeholder and returns no match; use a real person's email, LinkedIn URL or name
to see a result.

To open a Person's Pathways, use the returned People result link and copy
the selected person's row handle exactly. Do not substitute a person identifier,
an incomplete result link or a Companies row. A person on a later page works
the same way: read that page from the saved result, then select its row
without repeating the search.

### Example 3: Comparing target accounts

**User prompt:** "Compare Stripe and HubSpot by how well my network can reach them."

**What happens:** Claude calls `run_network` once with a Companies result and the
2 named targets. It then reads the saved result for each company's Access rating and
introducers, and reports unresolved or incomplete results separately. You can ask to display
the same result or explicitly save it as a Target List. Saving does not start outreach.

When you ask for a summary of the current result, Via counts the complete
visible view, including rows beyond its first page. The summary respects the
result's relationship-strength selection and does not run another search.

## Working with other connectors

Via supplies network results, relationship evidence and Via workspace actions. Your
assistant can combine these with separately authorized CRM, prospecting, call-recorder
or messaging connectors. Those connectors own their reads, writes and sends; connecting
Via alone does not grant access to them or to your chat history.

Paste company names or domains for a direct query. Column references work only for a file
already uploaded to Via, using its attachment ID. They cannot read arbitrary files attached
to your assistant's chat.

## Teams

The connector starts in the organization you chose when you signed in. Ask for
`list_teams` to see every Team you belong to, including your personal Team; it marks
the Team Via is working in. `switch_team` shows a preview first and switches only
after you confirm. The switch is saved per connected app: it lasts across that app's
sessions, and your other connected apps (for example, Claude and Codex) each keep their
own Team. When you belong to more than one Team, every result starts with "Working in Team:
<name>". `list_networks` lists the saved, shared and Team Networks of the Team Via is
working in, with the key each one uses in a query or Target List. A sign-in that names no
organization works in your default Team, the same one the Via web app opens. If you lose
membership in the Team you switched to, the switch is dropped and the next result says
so once. Reconnecting the same app keeps its switch, even if you pick a different
organization when you sign in; call `switch_team` to change it. If your app registers
with Via again when it reconnects, Via treats it as a new connected app, and it starts in
the organization you pick. The Via web app's team selection is separate and is not
changed.

In the interactive Target Lists directory, **Access** shows how you can view
each list. Team members can have access without an invitation. A Personal list
can have multiple managers. **Unknown** means Via could not verify access,
not that the list is private.

## Troubleshooting

- **Connection or account issue:** Finish any required Terms/profile steps in Via.
  Reconnect the custom connector if its authorization has expired or you revoked it.
  `get_authenticated_user` shows your signed-in profile.
- **Trial ended:** A personal account whose Via trial has ended gets a tool error with
  code `personal_plan_required` and a billing link. Subscribe in Via, then retry.
- **Person signals disabled:** If the person view returns `enabled: false` and
  `status: "disabled"`, Via did not read the timeline or relationship hypotheses.
  This does not mean the person has no activity.
- **Reading an error:** Every tool error begins `Error [code]:` and, when there is a
  next step, ends with `Next:`. The same `code`, and any `retryable`,
  `retry_after_seconds` or `next_step`, are in `structuredContent`, so a client that
  reads only one channel still sees them.
- **Person lookup unavailable:** If `run_network` returns `resolution_unavailable`
  with `resolution_kind: person`, wait `retry_after_seconds` and retry the same
  search once. This also applies to people in a staged file. If the retry fails,
  report the error rather than treating those people as unmatched.
- **Rate limited:** An HTTP 429 response carries a `Retry-After` header and a JSON body
  with `retry_after_seconds`. Wait that long, then repeat the same call once.
- **Expired or invalid token:** A 401 response whose `WWW-Authenticate` header includes
  `error="invalid_token"` means the token you sent was rejected. Reconnect the connector
  to get a new one. Without that error, no token was sent.
- **Results still running:** Continue reading the same result. Pending or failed work does
  not mean that your network has no matches.
- **Invalid inputs:** Correct only the named fields, preserve every requested
  filter and network, and retry once. Use JSON arrays, `to.people` for people,
  emails, or profile URLs, and `to.companies` for employers or company domains.
  Unambiguous corrections are disclosed in
  `structuredContent.coercions` and warnings; conflicting inputs need clarification.
- **Pathways input error:** Correct the indicated fields before another call.
  Copy the returned People result link and selected person row handle exactly;
  remove unsupported fields. For a Companies result, request People with
  `run_network` and preserve the original filters and Networks. Do not
  repeat a permanent error unchanged. If the result has expired,
  follow its search-again guidance.
- **Pathways temporarily unavailable:** When a page, export, or relationship
  evidence request returns `pathway_owner_unavailable` with `retryable: true`,
  retry the same request at most once. If it still fails, report the failure,
  not an empty set of paths.
- **No exact person match:** Check the reported search scope or supply an exact
  identifier. Searching a broader network or connection degree requires your
  explicit choice; an empty result does not establish that a person is unknown.
- **Ambiguous names or Lists:** Choose from the authorized candidates rather
  than guessing. Use `read_target_lists` to discover a List's exact identifier.
  Network-name candidates and Target List candidates are different selections.
- **No interactive table:** Use a client with MCP Apps support, or ask for data rows.
- **Missing relationship evidence:** Request it for selected rows or open the person's
  Pathways. Deferred evidence does not arrive through repeated page reads alone.
- **Need help:** Contact support below with your client and the error message.
  Do not send access tokens or private network exports.

## Privacy Policy

[Via AI Privacy Policy](https://www.connectvia.ai/privacy)

## Terms of Service

[Via AI Terms of Service](https://www.connectvia.ai/tos)

## Support

- **Email:** support@connectvia.ai
- **Website:** [connectvia.ai](https://www.connectvia.ai)
