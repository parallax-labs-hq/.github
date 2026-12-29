# Parallax Labs: lab-wide rules

These rules apply to **every repo** in `parallax-labs-hq`. Each repo's
`CLAUDE.md` points here and adds its own product-specific rules. Where a repo's
rules are stricter, the stricter rule wins.

Owner: Parallax Labs. Decisions on pedagogy, policy and naming are made by the
lab owner (parallax). Claude drafts, researches and keeps docs consistent.

## 1. Independence and accounts

- Parallax Labs is an independent project, outside school control.
- **Personal accounts only.** Lab work uses the personal GitHub account
  `p4r4114x`, the `parallax-labs-hq` org, and personal hosting/domains. Never
  a school account, school device, or school-side GitHub account.
- Built on personal time and devices.
- Classes adopt lab tools like any outside tool (download from the public
  repo). Lessons that *use* the tools live on the school side, not here.

## 2. License and attribution

- **Parallax Labs keeps ownership.** Every repo carries the Parallax Labs terms
  of use as its `LICENSE` file, `Copyright (c) 2026 Parallax Labs. All rights
  reserved.` The work is free to use for teaching and learning; copying,
  changing, selling or republishing beyond that needs permission. (parallax,
  2026-12-29; replaces the MIT License. New repos copy `LICENSE` from `.github`.)
- Third-party parts keep their own licenses and notices. Before adding one,
  check that its license does not require our work to be open source.
- Public naming: **"Parallax Labs · an independent project"**. Always use a
  qualifier. Several unrelated companies use "Parallax Labs" or "Parallax"
  (including Parallax Inc. and Sanctum Security's "Parallax" cyber range);
  never imitate them.
- Work drafted with Claude says so: a credits line in the README ("Drafted with
  Claude (Anthropic) as an AI assistant") and a `Co-Authored-By` trailer on
  each commit.
- No DC / Green Lantern references or imagery.

## 3. Collaboration

- **Names: Claude picks, parallax can veto** (parallax, 2026-12-13; replaces
  "propose and wait"). Claude picks a name and proceeds, logging every new
  name in the repo's names list (Vela: `docs/names-to-confirm.md`) so
  parallax can veto it or rename everything in one pass later.
- **Ask before changing any recorded decision.**
- Small, reviewable changes, one topic per commit.
- Explain every git command used (see section 7).
- Use they/them for parallax unless told otherwise.

## 4. Naming conventions

| Where | Convention | Example |
|---|---|---|
| GitHub | `parallax-labs-hq/<repo>` | `parallax-labs-hq/vela` |
| Website | `<product>.parallax-labs.org` | `vela.parallax-labs.org` |
| Containers | `<product>-<component>` | `vela-sensor`, `vela-ui` |
| Env vars | `<PRODUCT>_UPPER_SNAKE` | `VELA_MODE=LIVE` |
| Modes / teams | uppercase keywords | TEST, LIVE, RED, BLUE, PURPLE |
| Scenarios | `NNN-kebab-name.yaml` | `001-snapgram-port-scan.yaml` |
| Decision records | `docs/decisions/NNNN-title.md` | `0001-hardware-topology.md` |
| Handoffs | `handoffs/phase-<id>.md` | `handoffs/phase-0b.md` |
| Files and folders | lowercase kebab-case | `classroom-use.md` |

Exceptions by convention: `README.md`, `SPEC.md`, `CLAUDE.md`, `LICENSE`,
and GitHub's own names (`SECURITY.md`, `CONTRIBUTING.md`, `.github`).

## 5. Data rule (all repos)

**No real data in any repo:** no packet captures, logs, IP/MAC addresses,
hostnames or SSIDs from real networks, and no student names, usernames,
rosters, grades or photos. No secrets (`.env`, keys, tokens, passwords).

- Each repo's `.gitignore` blocks these. Do not weaken it without approval.
- Examples use documentation-only values: IPv4 `192.0.2.0/24`,
  `198.51.100.0/24`, `203.0.113.0/24` (RFC 5737); IPv6 `2001:db8::/32`
  (RFC 3849); MACs `00:00:5E:00:53:xx` (RFC 7042); domains under `.example`
  (RFC 2606).
  Exception (approved by parallax 2026-12-12): a guide's addressing plan for
  a closed lab may use a private RFC 1918 range (Vela uses `192.168.88.0/24`).
  Addresses from any real network still never go in a repo.
- Check `git diff --staged` before every commit.
- If real data is ever committed, stop and tell parallax. Deleting it in a new
  commit does not remove it from history.

## 6. Authorized use

Lab tools that monitor or attack networks are for **authorized educational
networks only**. Users must have permission to monitor. Classroom use needs
admin sign-off where monitoring is involved. Product repos state their own
hard rules (e.g. `vela/SPEC.md`).

## 7. Git and commits

- **Commit straight to `main` for now.** Pull requests start later (proposed:
  once a repo has real code). In `parallax-labs.org`, every push to `main`
  deploys the site.
- Message format (proposed): `<area>: <imperative summary>`, 72 characters or
  less, e.g. `docs: add brand guide`.
- Commits made with Claude end with a `Co-Authored-By: Claude ...` trailer.
- Commit identity, set **per repo** (no `--global`), so school repos keep
  their own:

```bash
git config user.name "p4r4114x"
git config user.email "367645209+p4r4114x@users.noreply.github.com"
```

### Git cheat sheet (Git Bash on Windows)

```bash
git clone https://p4r4114x@github.com/parallax-labs-hq/<repo>.git
                                  # download a repo, signing in as p4r4114x
git pull                          # get the latest before you start
git status                        # see what changed
git diff                          # see exact line changes
git add <file>                    # stage a file for the next commit
git diff --staged                 # review what will be committed
git commit -m "docs: ..."         # save a snapshot with a message
git push                          # upload your commits to GitHub
git restore <file>                # throw away uncommitted edits to a file
git restore --staged <file>       # un-stage a file (keeps your edits)
git log --oneline -10             # see the last 10 commits
```

Never `git push --force` to `main` without asking first.

## 8. Phases and handoffs

- One project thread per phase or workstream (agreed 2026-12-10; replaces
  "one chat per phase"). Each phase ends by answering the next phase's open
  questions, updating docs, and writing `handoffs/phase-<next>.md`.
- Lasting decisions get an ADR in `docs/decisions/`.

## 9. Brand (summary)

Palette: Cyan `#22d3ee` → Purple `#a78bfa` → Magenta `#f472d0` on Night
`#0f1020`; the gradient always runs cyan → purple → magenta. Fonts: Space
Grotesk (headings), Atkinson Hyperlegible (body), JetBrains Mono (code).
Never use color alone to carry meaning. Full guide: `vela/docs/brand.md`.
