# Simple Jacks agent clients

Direct-install distribution, version 1.3.0. Public GitHub mirrors are installation sources; they are not directory listings or client endorsement. Directory submissions remain gated on the P0–2 acceptance work. Review a connector's permissions before enabling it.

## Claude Code

Install the curated marketplace and California workflow plugin:

`claude plugin marketplace add simplejacks-ai/simplejacks-guides`

`claude plugin install simplejacks-ca-workflows@simplejacks-guides`

The workflow plugin includes the guide hub, California connector and four exact owner skills. For discovery only, install `simplejacks-guides@simplejacks-guides` instead. Existing offline installation remains available: unpack clients.zip, then use `claude plugin marketplace add ./claude`.

Maintainers can validate locally, on demand, with `node simplejacks-site-distribution/validate.mjs` from the source repository. From a cloned marketplace, use `claude plugin validate .` and validate each plugin directory. No validation hook, scheduled job or push workflow is installed. [Claude marketplace documentation](https://code.claude.com/docs/en/plugins/create-marketplace).

## Gemini CLI

`gemini extensions install https://github.com/simplejacks-ai/simplejacks-guides-gemini`

The extension includes both public connectors and four workflow skills under skills/. Restart the CLI session after installation; inspect with `gemini extensions list` and `/skills list`. Updates are explicit: `gemini extensions update simplejacks-ca-workflows`. The older hub-only manifest remains available separately. [Gemini extension reference](https://geminicli.com/docs/extensions/reference/).

## Codex

`codex mcp add simplejacks-hub --url https://simplejacks.ai/api/mcp`

`codex mcp add plain-statute-ca --url https://app.ca-software-tax.guides.simplejacks.ai/api/mcp`

Both endpoints use public HTTPS. Adding a server does not install the four workflow skills; use the downloadable skill folders where your client supports them. [Codex MCP documentation](https://developers.openai.com/codex/mcp).

## ChatGPT

Open **Plugins**, select **+ → Add custom MCP server**, enter one endpoint below, select no authentication for these public tools, acknowledge the warning and create the plugin. Add the second endpoint separately. Account/workspace permissions apply; creating a private connection is separate from directory publication. [Current OpenAI instructions](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

- Guide hub: https://simplejacks.ai/api/mcp
- California tools: https://app.ca-software-tax.guides.simplejacks.ai/api/mcp

## Claude web, Desktop and Excel

In Claude or Claude Desktop, open **Customize → Connectors → Add custom connector** and add the required endpoint with **No sign in**. Enable it in your conversation. Custom connections are brokered through your Claude account. Upload the four skill ZIPs through **Customize → Skills** and enable them; code execution and administrator policy affect availability. You can also upload the California plugin ZIP where the client offers custom plugin upload. [Remote connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp), [custom skills](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

Claude for Excel uses connectors and enabled skills from the same Claude account, subject to add-in support and workspace policy. Enable them in Claude first, then select the relevant skill or describe the task in the Excel sidebar. This installer does not itself install Microsoft's add-in or guarantee workbook/file handling in every host. [Claude for Excel](https://claude.com/docs/office-agents/excel), [connectors and skills](https://claude.com/docs/office-agents/connectors-and-skills).

## Perplexity

Under **Account settings → Connectors**, add a custom connector, choose **Remote**, enter the HTTPS MCP URL and select open/no authentication. Add the hub and California endpoints separately as needed. Perplexity's Pro, Max and Enterprise availability and administrator policy apply. These are remote URLs, not a Perplexity server to install locally. [Perplexity's own setup guidance](https://www.perplexity.ai/hub/workshops/perplexity-computer-for-buyside-professionals), [custom connector availability](https://www.perplexity.ai/changelog/what-we-shipped---march-13-2026).

## Cursor and VS Code

Merge workflows/cursor/.cursor into a project for Cursor, or workflows/vscode/.vscode and workflows/vscode/.github for VS Code. Preserve existing files. Both connectors and the four skill folders are supplied; a JSON connector file alone does not install skills.

## Verify a connection

These read-only JSON-RPC initialize requests check the endpoint, not every tool, file export or host UI:

```sh
curl -fsS 'https://simplejacks.ai/api/mcp' -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"simplejacks-setup-check","version":"1"}}}'
curl -fsS 'https://app.ca-software-tax.guides.simplejacks.ai/api/mcp' -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"simplejacks-setup-check","version":"1"}}}'
```

For guide arithmetic, discover the schema with get_guide, then call **run_guide_scenario({guide_id, operation?, arguments})**. The four older arithmetic names are retained only for legacy callers. Use explicit facts in exact USD cents; unknown inputs remain unknown. Workbook generation and private domain operations have their own limits and consent requirements. Public discovery is not a private ledger connection or professional tax qualification.

## Provenance and status

Four SB 122 skills are exact bytes from **hopperlabs-ai-domain-apps-tax/hopper-domain-app-ca-software-tax** at **6d4c83908daad8d6958706e92360d34859275df3**. skills.lock.json identifies source paths and SHA-256 hashes. They preserve exclusions, rule versions and educational limitations; an installer is not a second rule engine. Source and direct-install publication, actual client installation, host-specific acceptance and directory submission are separate states. No npm registry or third-party directory acceptance is claimed.
