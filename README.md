# RepoGates: check it before you or your AI agent installs it

RepoGates checks a repository, package, editor extension, MCP server or agent skill **before you install it**, and answers PASS, REVIEW or BLOCK with the reasons. It is made for developers and small teams who work with AI coding agents.

There are 146 published checks across nine sources: GitHub, GitLab, Hugging Face, the VS Code Marketplace, Open VSX, Docker Desktop extensions, npm and PyPI, the official MCP registry, and agent skills and Claude Code plugins. [Every check has its own page](https://github.com/RepoGates/repogates-checks).

**[Check a public repository](https://repogates.com/)** without signing in · **[Install](https://repogates.com/docs/install.html)** · **[Documentation](https://repogates.com/docs/)** · **[Pricing](https://repogates.com/pricing.html)**

## Which part do I need?

| You want to check | Use | What happens on a BLOCK | Plan |
|---|---|---|---|
| A download from GitHub, GitLab or Hugging Face | Browser extension for Chrome and Edge | The download is cancelled before it reaches your downloads folder | Free or paid |
| What Claude Code is about to clone or install | Claude Code plugin | The command is refused before it runs | Paid; on Free, known malware only |
| What another agent is about to install (Cursor, Copilot, Codex, Gemini) | MCP server | The agent is told; it has to ask first | Paid |
| A command you type yourself | `repogates check` | You get the answer before you run it | Paid |
| The files inside a public repository | Deep scan | A report with what to fix first | Premium or a scan pack |

Every new account starts with 14 days of everything, with no card. After that the Free plan includes 25 checks a month.

## Check packages an AI coding agent wants to install

In Claude Code, the plugin reads each command line before the Bash tool runs it. It refuses a clone or install that names a blocked repository, and asks you when a check warns.

```
/plugin marketplace add https://repogates.com/plugin/marketplace.json
/plugin install repogates@repogates
```

Then sign in and save a token: [setup steps](https://repogates.com/docs/plugin.html).

Other agents can connect to the MCP server at `https://mcp.repogates.com/mcp`. It is advisory: an agent that never calls it is not stopped. [Connect your agent](https://repogates.com/docs/agents.html)

## Check npm and PyPI packages before installation

`npm install express` and `pip install flask` are checked against the package's own registry record and the repository it declares. Direct dependencies named on the command line only; transitive dependencies and lockfiles are not resolved.

To check a line yourself before you run it ([set up the terminal tool](https://repogates.com/docs/checkup.html#terminal)):

```
repogates check -- npm install express
```

Without any tool: [a checklist before installing an npm package or a VS Code extension](https://repogates.com/pre-install-checklist.html).

## Check whether a VS Code, Cursor or Windsurf extension is trustworthy

Seventeen checks each for the VS Code Marketplace and Open VSX, the registry that Cursor, Windsurf and VSCodium use. They read the listing and the package's file list, not its code. [How to check an extension yourself](https://repogates.com/is-this-vs-code-extension-safe.html)

## Hold risky downloads in the browser

The extension shows a 0 to 100 trust score on GitHub, GitLab and Hugging Face pages, and on VS Code Marketplace and Open VSX listings. A download that fails your policy is held and cancelled. It also tells you when an AI assistant or an MCP directory led you to the page. [How the download gate works](https://repogates.com/github-download-blocker.html)

## Scan the files for supply-chain risks

A deep scan reads a public repository's files with OpenGrep, Gitleaks, Trivy and ClamAV in an isolated sandbox. The report lists what to fix first, as text you can hand to your own coding agent. RepoGates reads the code and never runs it, and never changes your code. A list with nothing left on it is not an audit, and private repositories are not scanned. [Deep scans](https://repogates.com/docs/deep-scans.html)

## What RepoGates does not do

- **The browser extension** does not see `git clone`, package managers or `curl` — outside Claude Code with the RepoGates plugin, whose hook refuses a clone or install that names a blocked repository on the command line, before it runs.
- **The Claude Code plugin** sees Bash commands in Claude Code. It does not see a slash command such as `/plugin install`, a command you type in your own terminal, or another agent's commands. Edit and Write are read for one thing only — an API key about to be saved — checked on the machine and never sent; that guard asks, it never denies.
- **Auto mode:** In Claude Code's auto mode a RepoGates ask does not reach you: auto mode decides it without a prompt, and a refusal still holds.
- **A PASS is not a promise.** It means that every check that could run did run, and none fired.
- **It is one layer.** Use it beside dependency scanning, not in its place.

## How well does it work?

We publish the measurements, including the poor ones.

- **False alarms:** [every source's false-positive run, side by side](https://repogates.com/intel/false-positive-rates.html).
- **Misses:** we replayed 140 malicious npm releases as they looked before anyone reported them. None were blocked and 23 (16%) were warned about at install. [The full replay](https://repogates.com/intel/trapdoor-miasma-replay.html)
- **Campaigns:** [FakeGit](https://repogates.com/intel/fakegit.html), the fake repositories that RepoGates was built after, and [malicious agent skills](https://repogates.com/intel/malicious-skills.html).

Used it? Tell us what it got wrong: support@repogates.com

## How does it compare?

Each page says where the other tool is ahead: [Socket](https://repogates.com/repogates-vs-socket.html) · [Snyk Agent Scan](https://repogates.com/repogates-vs-snyk-agent-scan.html) · [Aikido Safe Chain](https://repogates.com/repogates-vs-aikido-safe-chain.html) · [Endor Labs](https://repogates.com/repogates-vs-endor-labs.html) · [OpenSSF Scorecard](https://repogates.com/repogates-vs-openssf-scorecard.html)

## What does it send?

The browser extension sends the repository's name (`owner/repo`) and, when an AI site led you there, that site's name. It never sends page contents or browsing history. The Claude Code plugin and the terminal tool send the command line they check. [Privacy policy](https://repogates.com/privacy.html)

## This account's own score

RepoGates scores this repository BLOCK, because the GitHub account behind it was created on 20 October 2026. An owner account under 90 days old is blocked for everyone, and we make no exception for ourselves. Only time changes it.

---

This account holds no source code. Everything installs from [repogates.com](https://repogates.com), the Chrome Web Store or Edge Add-ons. RepoGates is built by Shuky Bendek through CISO Consultants Pty Ltd, Australia.
