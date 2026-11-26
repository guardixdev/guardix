# Guardix

Guardix runs AI security audits on Solidity smart-contract repositories and reports each finding with its severity, location, and evidence.

This repository is where you connect an AI agent to [Guardix](https://guardix.io). Website: [guardix.io](https://guardix.io). Docs: [Connect an AI agent](https://guardix.io/docs/guides/connect-an-ai-agent/). The [smart contract scanner](https://guardix.io/smart-contract-scanner/) page compares Guardix with Slither, Mythril, and SolidityScan.

## Connect an agent

Guardix has one remote MCP server:

```text
https://guardix.io/mcp
```

Add this URL to your agent. You sign in to Guardix in the browser and approve the connection. There is no key to copy and nothing to install.

Pick one of three ways. The first is enough for most agents.

### 1. Any MCP client: add the URL

**Claude Code.** Run this in your shell:

```bash
claude mcp add --transport http guardix https://guardix.io/mcp
```

Then run `/mcp` in Claude Code, select `guardix`, and sign in in the browser.

**Claude (web and desktop).** Open **Customize > Connectors**. Click **+ Add**, then **Add custom connector**. Enter the name `Guardix` and the URL `https://guardix.io/mcp`, then follow the steps and sign in. On Team and Enterprise plans, an owner adds the connector in **Organization settings > Connectors** and each member clicks **Connect**.

**Cursor.** Add the server to `~/.cursor/mcp.json`, or to `.cursor/mcp.json` in one project:

```json
{
  "mcpServers": {
    "guardix": {
      "url": "https://guardix.io/mcp"
    }
  }
}
```

Cursor signs in with OAuth. Approve the connection in the browser.

**Other clients.** Any client that supports remote MCP servers over HTTP with OAuth can use the same URL.

**CI and scripts.** A job with no browser can send a Guardix API key as a bearer token:

```bash
claude mcp add --transport http guardix https://guardix.io/mcp \
  --header "Authorization: Bearer $GUARDIX_API_KEY"
```

This command stores the key value in the Claude Code configuration of that machine. Use a key that you made for this job only, and revoke it in **Settings > API keys** when the job no longer needs it. An API key has the same access as your sign-in.

### 2. The Claude Code plugin: MCP server and skills in one install

Run these two commands in Claude Code:

```text
/plugin marketplace add guardixdev/guardix
/plugin install guardix-cli@guardix
```

The plugin connects the same MCP server and adds three skills. Run `/mcp`, select the Guardix server, and sign in. The plugin does not need the CLI.

- `guardix` reads audit results and reviews findings.
- `running-audits` connects a repository, starts an audit and follows it.
- `cross-audit-triage` compares findings from several auditors, such as Guardix, an audit firm's report, and Slither output. It checks each finding against the code on disk.

The skills use the MCP tools first. They use the CLI only when the tools are not available.

### 3. Optional: the `guardix` CLI for a local machine

The CLI is for terminals and CI. An agent with the MCP server does not need it. Release Audits are available in the CLI and in the app, not in the MCP server.

On macOS and Linux, run the installer:

```bash
curl -fsSL https://github.com/guardixdev/guardix/releases/latest/download/install.sh | sh
```

The installer picks the binary for your OS and architecture and checks it against `checksums.txt`. On Windows, download the zip for your architecture from the [Releases](https://github.com/guardixdev/guardix/releases) page and put `guardix.exe` on your `PATH`.

```bash
guardix init                  # sign in and connect the repository of this checkout
guardix audit start --wait    # start an audit of the current branch and follow it
guardix status                # the latest audit and the open-finding count
guardix agent setup           # install the plugin or the skills into detected agents
```

`guardix --help` lists every command. `guardix manifest` prints every command and flag as one JSON document. The [CLI guide](https://guardix.io/docs/guides/cli-and-agent-skills/) has the details.

## What an agent can do

With the MCP server, an agent can:

- Show who is signed in, the teams, the price of an audit and how many free audits remain.
- List connected repositories and their branches. Connect a public repository by URL or a private one through the Guardix GitHub App. Disconnect a repository.
- Show what an audit of a ref can cover: the commit, the contract files and the documentation folders.
- Start an audit with a ref, a contract scope and documentation (URLs or text). Cancel an audit. Retry a failed audit.
- Read the status and progress of an audit. Answer a question that a running audit asks about the project.
- Read findings: counts by severity, a filtered list, and one finding with its narrative, source, proof and comments.
- Read the analysis of a completed audit: system map, invariants, assumptions, decisions and open questions.
- Review a finding: set its status or severity, and add or delete a comment. Set the verdict of an audit.
- Get a link to the PDF report. Create or revoke a public share link.

An agent cannot change account, team or billing settings, manage API keys, or run a Release Audit through the MCP server.

A full audit runs for hours. The agent starts the audit and gets an audit ID. It reads the status later, also from a new session.

## Payment

The agent never sees card data and cannot pay.

- If you have free audits, the audit starts with no payment.
- If payment is necessary, the agent gets a link to a Guardix page. You open the link, sign in and pay there. The audit starts after the payment.

## Sign-in and what you approve

The first connection opens a Guardix page in your browser. You sign in with GitHub or Google and see what the agent asks for:

- Read your repositories, audits, findings and analysis.
- Connect repositories, start audits, and review or comment on findings.
- Use your free audits and open checkout links.

The agent gets access only after you approve. It acts as you, with your access to teams and repositories.

## Disconnect

- **Claude Code.** Run `claude mcp logout guardix`, then `claude mcp remove guardix`. For the plugin, use **Clear authentication** in the `/mcp` menu, or uninstall the plugin with `claude plugin uninstall guardix-cli@guardix`.
- **Claude.** Open **Customize > Connectors** and remove the Guardix connector.
- **Cursor.** Remove the `guardix` entry from `mcp.json`.

Removing the server from a client does not always end the access at Guardix. A sign-in that is not used expires after 30 days, and each connection ends 90 days after you approved it. Guardix does not yet have a page that lists connected agents. If you think an agent has access that it must not have, contact support.

## Results on EVMBench

EVMBench is an open benchmark from OpenAI and Paradigm with 117 known high-severity bugs from 40 audits. In the September 2026 run, the Guardix audit pipeline detected 104 of the 117 bugs, or 88.9%. The method, the full table, and other tools' published results are on the [EVMBench results page](https://guardix.io/benchmarks/evmbench/).

## How Guardix handles your code

Guardix clones your code to run the audit and does not train models on your code. The [security page](https://guardix.io/security/) lists what Guardix reads, what it keeps, and how to get your data deleted.

## Contact

Email [guardix@dome.net](mailto:guardix@dome.net), or start an audit at [guardix.io](https://guardix.io).

## License

The contents of this repository are under the [MIT License](LICENSE).
