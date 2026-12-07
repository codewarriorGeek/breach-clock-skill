---
name: breach-clock
description: Check privacy law before personal data moves. Use when code or configuration would send personal data to a new service, cloud region, country or AI provider, or when a possible personal-data incident is found. Calls the Amanah Breach Clock MCP tools on the team's Atlassian site.
---

# Breach Clock: privacy checks for coding agents

Amanah Breach Clock is a Jira app that knows where the team's personal data lives (its Data Map: systems, cloud regions, data categories, markets) and which privacy laws follow it: EU GDPR, UK GDPR, Saudi PDPL, UAE PDPL, India DPDP and CCPA/CPRA. Its answers come from a deterministic engine with cited law packs, not from a language model.

Connect the MCP server first (see the repository README). Then follow these rules.

## When to call it

1. **Before you add or change a data flow that may carry personal data** to another service, region, country or AI provider (a new API call, queue, bucket, analytics or logging sink, model endpoint, backup target), call `check-data-transfer`:
   - `from`: the Data Map systems or cloud regions the data comes from (call `get-data-map` if you do not know the names);
   - `to`: the destination cloud region (for example `us-east-1`) or a two-letter country code (for example `US`);
   - `purpose`: a few words on the new flow;
   - `personalData` and `pseudonymised` when you know them.
2. **If the result is not ALLOWED**, do not ship the flow as is. Tell the user the result and the fixes in the order given, and offer to call `open-privacy-review` so the privacy team decides. Prefer the first fix (pseudonymise before sending, or pin the region) when it fits the code.
3. **To explain obligations for a system or region**, call `laws-for-system`.
4. **If you find a possible personal-data incident** (secrets or customer data exposed, a public bucket, data sent to the wrong place), tell the user and offer to call `report-privacy-incident`. Breach Clock then starts the notification clocks in Jira and a person confirms the facts.
5. **To see open breach deadlines**, call `list-breach-clocks`, or `get-breach-clock` with an issue key.

## Rules

- Quote laws, statuses, articles and deadlines exactly as the tools return them. Do not work out legal outcomes yourself and do not round deadlines.
- Never call `open-privacy-review` or `report-privacy-incident` without the user's agreement; they create work items for other people.
- These tools never send anything to a regulator. Drafting and filing notices stays with people in Jira.
- End legal answers with: "Engineering aid, not legal advice."
