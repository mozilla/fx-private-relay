---
name: privacy-services-gcp
description: Reach and work in the GCP environments for Privacy Services apps (Relay, Monitor, Guardian/VPN). Use to set up kubectl contexts, find pods or logs, find roles or PAM entitlements, query the Postgres DB, or work with ArgoCD for relay, monitor, or vpn.
---

# Privacy Services GCP access

## 1. Check for the Mozilla Runlayer connector

This skill reads its instructions from Confluence through Mozilla's Runlayer connector. Check that you have it before you do anything else.

- **Claude Code:** an MCP server named `mozilla-claude-cowork-connector` is connected, and its Atlassian tools are available.
- **ChatGPT or Codex:** the "Mozilla Runlayer" plugin is enabled, and its Atlassian tools are available.

If the connector is missing, stop. Send the user to the setup page for their client:

- [Setting Up Claude Code and the Runlayer Plugin](https://mozilla-hub.atlassian.net/wiki/spaces/SD/pages/3220799509/Setting+Up+Claude+Code+and+the+Runlayer+Plugin)
- [Setting Up ChatGPT/Codex and the Runlayer Plugin](https://mozilla-hub.atlassian.net/wiki/spaces/SD/pages/3080880187/Setting+Up+ChatGPT+Codex+and+the+Runlayer+Plugin)

If the connector is present but the Atlassian tools are missing or fail on auth, have the user connect Atlassian at https://sso.mozilla.com/runlayer, as both pages describe.

## 2. Follow the wiki page

Use the Runlayer Atlassian tools to read the Confluence page [Privacy Services GCP Access & Tools](https://mozilla-hub.atlassian.net/wiki/spaces/PXI/pages/3372155068/Privacy+Services+GCP+Access+Tools). Read it in full each time. Don't work from memory or a cached copy. Follow it, and the MozCloud pages it links to, for every task: finding projects and resources, setup, access and PAM, the database, ArgoCD, logs, and the access check. Look up current state with the sources and commands it gives. Don't guess names, roles, or entitlements. Ask the user before any write, restart, sync, rollback, or delete in prod. Don't request PAM grants for the user. If the page is wrong or missing a step, tell the user so they can fix the page.
