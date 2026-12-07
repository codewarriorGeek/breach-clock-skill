# Breach Clock skill for coding agents

An open skill that tells AI coding agents when to ask **Amanah Breach Clock** about privacy law: before personal data moves to a new service, cloud region, country or AI provider, and when a possible personal-data incident turns up.

Breach Clock is a Forge app for Jira. It keeps a Data Map of where personal data lives and works out, with a deterministic engine and cited law packs, which privacy laws apply (EU GDPR, UK GDPR, Saudi PDPL, UAE PDPL, India DPDP, CCPA/CPRA), whether a transfer needs a mechanism, and when each breach notice is due. Built for Atlassian Codegeist 2026.

## What the agent can call

| Tool | What it does |
|---|---|
| `check-data-transfer` | May personal data move from these systems or regions to that region or country? Status per law, the reason, and fixes ranked least disruptive first. |
| `laws-for-system` | Which laws apply to a system or cloud region, why, and the breach deadline each sets. |
| `get-data-map` | Systems, regions, countries and data categories, plus markets and controller country. |
| `open-privacy-review` | Creates a Jira work item for the privacy team with the transfer check attached. |
| `report-privacy-incident` | Creates an incident with the privacy-incident label, so the breach clocks start. A person confirms the facts. |
| `get-breach-clock`, `list-breach-clocks` | Notification deadlines for one incident, or every open one. |

Every call runs with the signed-in user's own Jira permissions. The tools never contact a regulator, confirm incident facts or draft notices: people do that in Jira.

## Set up

1. Install Amanah Breach Clock on your Jira site and fill in the Data Map (or load the demo) under **Apps > Amanah Breach Clock**.
2. A site admin turns on the MCP tools: **admin.atlassian.com > Apps > Sites > (your site) > Connected apps > Amanah Breach Clock > Tools**.
3. Add the MCP server to your agent's MCP client (HTTP transport):

   ```
   https://mcp.atlassian.com/forge/728a1c44-54a2-4909-bd25-e1937d6d1c5e
   ```

   Sign in with your Atlassian account when asked and approve the tools for your site.
4. Add the skill: copy `skills/breach-clock/` into your agent's skills folder (any agent that reads `SKILL.md` skills), or paste the rules from `SKILL.md` into its instructions file.

## Example

> Developer: add a job that sends support transcripts to the summariser in us-east-1.
>
> Agent calls `check-data-transfer` (from "Support transcripts, CRM", to "us-east-1") and gets **NEEDS A TRANSFER MECHANISM** under UAE PDPL, EU GDPR and Saudi PDPL, with fixes: pseudonymise before sending, pin the endpoint to an in-jurisdiction region, or document a transfer mechanism. It suggests the first fix and offers `open-privacy-review` so the privacy team decides.

Engineering aid, not legal advice. Law packs summarise official sources; confirm obligations with qualified counsel.

## Licence

MIT. See [LICENSE](LICENSE).
