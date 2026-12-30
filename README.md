<!-- Replaced with every release: an edit made here is overwritten. -->
# NebuSec Platform CLI — agent skill & binary distribution

NebuSec Platform CLI is a developer- and automation-friendly command-line tool that does most of the NebuSec Platform web app's work from the terminal, or through a coding agent.
It adds repositories, estimates and runs security scans at a price shown before anything is charged, lists and marks code and cloud findings, generates patches and fix pull requests, and sets up pull request triggers.

This repository distributes the **agent skill** and the **prebuilt binaries**.

## Connect Codex or Claude Code

You’ll need a NebuSec account and Codex or Claude Code running locally on macOS or Linux (x64 or arm64).

### 1. Install the plugin

#### Connect Codex

Find **NebuSec CLI** by **NebuSec** in the official Codex plugin directory.

- **Desktop app** — Open **Plugins → Public**, search for **NebuSec CLI**, and select **Install**.
- **Codex CLI** — Enter `/plugins` in Codex, search for **NebuSec CLI**, and select **Install**.

If **NebuSec CLI** doesn’t appear in the directory, you can use the Codex CLI to install it from NebuSec’s own marketplace.
Run these commands in your terminal only if you haven’t already installed the plugin.

```sh
codex plugin marketplace add NebuSec/nebu-plugin --ref main
codex plugin add nebu-cli@nebusec
```

#### Connect Claude

NebuSec CLI isn’t listed in Claude Code’s official marketplace yet.
Run these commands in your terminal to add the NebuSec marketplace, install the plugin, and check the result.

```sh
claude plugin marketplace add NebuSec/nebu-plugin
claude plugin install nebu-cli@nebusec
claude plugin list
```

Check that `nebu-cli@nebusec` is enabled.

### 2. Sign in to NebuSec

Start a new chat in your local project and ask Codex or Claude Code to check your connection.

> Use NebuSec CLI to list my repositories.
> If I’m signed out, help me sign in first.

If the agent lists your repositories, you’re connected.
If prompted, open the verification link in your browser, sign in, and choose **Read only**.
Enter the one-time code from your chat and approve the request only if you recognize the device.
Return to the chat to see your repositories.
Keep passwords and API keys out of chat.

<details>
<summary>What can I do with NebuSec CLI?</summary>

**Read only** lets you review scans and findings.
With **Triage**, you can also change a finding’s status or severity and pin it for later.

> Summarize the critical and high findings from the latest NebuSec scan of this repository.
> Don’t upload code or start a scan.

With **Write**, you can estimate costs for free or run a paid scan.

> Estimate the cost of scanning this connected repository with NebuSec.
> Show the scan depth and estimated price.
> Don’t upload code or start a scan.

The final quote can exceed the estimate.
To run a scan, replace `[amount]` with your maximum price in US dollars.

> Run one NebuSec scan of this connected repository only if the quote is at most [amount] USD.
> Track the scan and summarize the results.

</details>

<details>
<summary>How do I disconnect?</summary>

In your NebuSec account menu, open **Account security → Sessions**.
Use the last active time to find the **NebuSec Platform CLI** device you want to disconnect.
Select **Sign out** on that row to remove the device.
Any agent sharing that CLI session will need to sign in again.

If your agent uses `NEBUSEC_PLATFORM_API_KEY`, remove that variable from the agent’s environment.
Signing out a device leaves API keys active.

</details>

<a id="install-the-skill"></a>

## Install the standalone skill

If you installed the plugin, skip the standalone skill and binary setup below.

**Codex without the plugin** — Send this request in a Codex chat.

> `$skill-installer install https://github.com/NebuSec/nebu-skill/tree/main/skills/nebu-cli`

**Other agents** — Run [`npx skills`](https://github.com/vercel-labs/skills) in a terminal.

```sh
npx skills add NebuSec/nebu-skill
```

## Install the binary

The skill instructs agents to bootstrap the binary automatically. To install it yourself:

```
curl -fsSL https://raw.githubusercontent.com/NebuSec/nebu-skill/main/install.sh | sh
```

Installs the latest release to `~/.local/bin`, after checking the download against the release's `SHA256SUMS`.
Options via environment: `NEBU_VERSION=vX.Y.Z` pins a release whose assets include `SHA256SUMS`, and `NEBU_INSTALL_DIR` changes the target directory.

Or via npm (requires Node.js ≥ 18):

```
npm install -g @nebusec/nebu
```

Release assets, if you prefer manual download (a release's `SHA256SUMS`, where its assets include one, is the SHA-256 digest of every archive):

| asset | platform |
|---|---|
| `nebu-linux-x64.tar.gz` | Linux x86_64 (static musl build) |
| `nebu-linux-arm64.tar.gz` | Linux aarch64 (static musl build) |
| `nebu-darwin-x64.tar.gz` | macOS Intel |
| `nebu-darwin-arm64.tar.gz` | macOS Apple Silicon |

## Update

```
nebu upgrade
```

replaces the installed binary with the latest release, verified against its `SHA256SUMS`; a global installation from npm, pnpm, yarn, bun or Volta is updated with that tool.
A release without `nebu upgrade` updates the way it was installed: rerun the installer, or `npm install -g @nebusec/nebu@latest`.
At a terminal, `nebu` mentions a newer release at most once a day; set `NEBU_NO_UPDATE_CHECK=1` to turn that off.
When the platform stops supporting an old release, its commands fail with `cli_upgrade_required` and the error says how to update.

## Getting started

```
nebu auth login                                           # or set NEBUSEC_PLATFORM_API_KEY, a key from the web app
nebu repos add --github example-org/acme-web --wait       # or --gitlab, --git-url; --path . uploads local code
nebu scans estimate --repo acme-web                       # free
nebu scans run --repo acme-web --max-cost <approved_usd>  # prints scan created: scan_…
nebu scans get scan_exampleScan0001 -s                    # its progress
nebu findings list --severity critical,high
```

`--max-cost` launches the scan only when its quoted price is at most that amount; the scan is charged exactly the quoted price.
`--max-cost` takes the amount the user approved; without it, `scans run` prints the price and then asks before charging at a terminal, or stops with exit 6 in a script or agent.
Every `scans run` that launches is a new scan: to see one, use `nebu scans get`, `nebu scans follow` or `nebu scans list`.
Every command's options are in its `--help`.
See [`skills/nebu-cli/SKILL.md`](skills/nebu-cli/SKILL.md) for the guide agents follow, task by task.
