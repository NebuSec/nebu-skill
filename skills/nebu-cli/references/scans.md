# Scan it

The money rule in [SKILL.md](../SKILL.md) applies to every command here.
An estimate is free: it launches and charges nothing (without `--repo` it first uploads: the upload rule in [SKILL.md](../SKILL.md)); it is for comparing depths or repositories, not the amount to approve.
The price to get approved is the `quoted price:` of `scans run`, which can be higher than `estimated price:`.

```
nebu scans estimate --repo <repo>
nebu scans run --repo <repo>                            # prints the quote, exit 6
nebu scans run --repo <repo> --max-cost <approved_usd>
```

```
depth: deep (the default; --depth chooses another)
commit: 0123456789abcdef0123456789abcdef01234567 (the repository's current snapshot; --ref <branch> scans a branch's latest commit)
estimated price: $10.00 (p10 $5.00 – p90 $20.00), 100 files
quoted price: $20.00
This is the final amount charged for this scan. It will not change after launch.
scan created: scan_exampleScan0001
```

- `depth:` is the depth priced: deep for a full scan, quick for a pull request or diff; `--depth quick|standard|deep` chooses another, and depth changes the price.
  Without `--depth`, a full scan uses standard when the repository's plan does not include deep, saying so here; otherwise the server's price or refusal answers.
- `commit:` is the code the repository last fetched; `--ref <branch|tag|sha>` scans another commit (a branch's or tag's latest, or a full 40-character SHA).
- `quoted price:` is what is charged; some accounts see `scope: <n> files` instead of an estimated price.
- The scan audits the platform's default selection of files; keep that unless the user asks otherwise.
- A quote that cannot launch now prints why and, if there is one, a `Next:` line, exit 1: relay it.

## Follow it

`scans run` returns at `scan created: <id>`; the scan goes on without it.
Poll it with `nebu scans get <scan_id> -s`: it is done at `completed`, `failed` or `cancelled`; `paused` waits for the user (the detail's `pause_reason` says why).
`nebu scans list --repo <repo>` finds one you lost.
`--wait`, `--follow` and `nebu scans follow <scan_id>` return only when the scan ends, which a paused one does not: only for a shell without a time limit.

```
nebu scans get <scan_id> -s                            # one line, cheap to poll
# scan_exampleScan0001 running 49% "…" findings=8 price=$20.00
nebu scans list [--repo <repo> | --project <project>] [--limit N]
nebu scans get <scan_id>                               # detail: price, failure_reason, pause_reason, what a pull request scan reviewed
```

A finished scan's findings: [findings.md](findings.md).

## Other forms

Each takes `--depth`, `--max-cost` and `--patches`; `scans estimate` takes `--ref`, `--pr` and `--diff` too.

```
nebu scans run --repo <repo> --ref release/2.0 --max-cost <approved_usd>   # a whole scan of one branch's latest commit
nebu scans run --repo <repo> --pr 128 --max-cost <approved_usd>     # one pull request (nebu repos prs <repo> lists them)
nebu scans run --repo <repo> --diff main...feature/login --max-cost <approved_usd>   # only what the branch added since it left main
nebu scans run --repo <repo> --diff v1.2.0..v1.3.0 --max-cost <approved_usd>       # everything that differs between the two
```

`--diff` reads the range as git does: three dots for what the head added since it left the base (compare a feature branch with the branch it will merge into this way, as a pull request is read), two for everything that differs; each end is a branch, a tag or a full commit SHA.
The server reads commits from the repository's remote, so a commit not pushed yet cannot be scanned this way.

Patches during the scan: `--patches <off|all|critical|high|medium|low>` patches findings from that severity up, or none; without it the repository's setting applies.

## Control a scan

```
nebu scans pause|resume|cancel|retry <scan_id>         # prints "scan_… <new state>"; retry is for a failed scan
nebu scans delete <scan_id>                            # a finished scan, its findings and artifacts
```

Cancel ends the scan for good.
A scan paused for an insufficient balance is the user's to fix in the web app; a retry that charges again is refused with its amount: relay both.
