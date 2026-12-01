# README

How a repository's README reads and what it holds. A README is the front door. The reader has just found the repository and decides in a few seconds whether it is for them. If it is, they want to run it. A contributor comes back later for the build.

## The tagline

The first line of prose, under the heading and the badges, is the repository's description from its GitHub metadata, word for word. GitHub shows that sentence on the repository page, in search results and in a portfolio of projects, so the project introduces itself the same way everywhere. When one changes, change the other with it.

A tagline is one sentence of about 110 to 160 characters, so taglines across a set of repositories sit at a similar length. It is plain text with no markdown and no full stop, because GitHub renders the description as a label. It says what the project is, what it does, and what sets it apart: "A backup tool for PostgreSQL that copies only the pages changed since the last run, so a nightly backup of a large database finishes in minutes". A short phrase of personality may open it, as long as the rest of the sentence says plainly what the project does. A tagline describes what the code does today, and leaves out what is planned.

### Checking it matches

Run this from the repository root to check that the README and GitHub agree. It takes the tagline to be the first line that is not blank, a heading or a badge, and compares it with the description:

```bash
#!/usr/bin/env bash
set -euo pipefail

die() { printf '[!] %s\n' "$*" >&2; exit 1; }

# The tagline is the first line that is not blank, a heading or a badge
tagline=$(awk '/^[[:space:]]*$/ || /^#/ || /^!\[/ || /^\[!\[/ { next }
  { print; exit }' README.md)
description=$(gh repo view --json description --jq .description)

if [[ "${tagline}" != "${description}" ]]; then
  printf '[!] README: %s\n[!] GitHub: %s\n' "${tagline}" "${description}" >&2
  die "the README tagline and the GitHub description differ"
fi
(( ${#description} >= 110 && ${#description} <= 160 )) ||
  die "the description is ${#description} characters, outside 110 to 160"
[[ "${description}" != *. ]] || die "the description ends with a full stop"

printf '[*] Tagline matches GitHub: %s characters\n' "${#description}"
```

In short, the check fails when the two differ, when the description is outside 110 to 160 characters, or when it ends with a full stop. It reads from GitHub and changes nothing, so it runs anywhere `gh` is logged in. In GitHub Actions, `gh` takes its token from `GH_TOKEN`, so set `GH_TOKEN: ${{ github.token }}` on the step.

### Updating it

Edit the tagline in the README first, so the change is reviewed in a commit like any other change. Then copy it to GitHub:

```bash
tagline=$(awk '/^[[:space:]]*$/ || /^#/ || /^!\[/ || /^\[!\[/ { next }
  { print; exit }' README.md)
gh repo edit --description "${tagline}"
```

`gh repo edit` needs admin rights on the repository, and GitHub shows the new description publicly straight away. An agent runs the check whenever it changes a README, and asks before it runs the update. If the description changed on GitHub first, the README's tagline line is replaced with the output of `gh repo view --json description --jq .description` instead.

## Overview

The Overview section says what the tagline had no room for. Every README has one, even if it is a single paragraph.

It opens with the problem the project solves. Where an obvious tool exists and falls short, it says why, because that is the reader's first question: "Why not just use `rsync`?" It defines the one or two terms an outsider will not know, in plain words, at their first use. It says what the project is designed for, such as automation or embedding in another program, in one bold sentence. That sentence is the one bold lead-in the README gets.

The Overview then gives the scope and status, once. It says what the project was tested on, what it is not for, and what is unfinished. "Tested on Ubuntu 24.04 and macOS 15. Windows is not supported." A reader who learns the limits here does not learn them from a failed install.

## The sections after it

The sections after the Overview come in this order, and a section appears when the project has something to put in it. The names stay the same in every repository, so a reader who knows one README can find their way around the next.

| Section | Holds |
|---|---|
| Installation | Requirements, then each way to install: release binaries, installer scripts, package managers, building from source |
| Quick start | The shortest path to a working result, on a README whose full usage lives on a docs site |
| Usage | Commands or code with their real output, on a README that is the project's only documentation |
| Using the library | For a project that is both a command-line tool and a library: how to add the library to a build, and a short example |
| Configuration | Each setting, its default, and why to change it |
| Documentation | The link to the docs site or API reference |
| Development | `make help`, `make ci`, and what a contributor needs to run the tests |
| Credits | What the project borrows or forks, and what it adds |
| Disclaimer | For a project that works with another company's product: see below |

A README has either Quick start or Usage, not both. A project that is both a command-line tool and a library gives the two their own sections: Quick start or Usage for the command line, then Using the library. A project that is only a library uses Quick start or Usage for the library.

With a docs site, the README is a landing page: Overview, Installation, Quick start, Using the library where there is one, Documentation, then Development, Credits and Disclaimer. Quick start and Using the library show the shortest working example, then link to their page on the site. A public library always has a docs site or an API reference site, as the language fragment describes, so its README is a landing page too.

Badges sit between the heading and the tagline. The badge conventions and the language's badge row set which badges, in what order, and which are updated by hand.

## Showing it work

Show the command, then its real output, then what to look for in the output. One example covers one task. The sentence before it says when to use it: "Use this to restore one table without touching the rest of the database."

Where there is more than one way to do something, say which to choose before the reader has to ask. A short list does it, pairing every option with the situation it suits: "For a one-off copy, run `export`. For a nightly job, run `sync`."

A claim needs its example. A README that says a tool composes with other commands shows the pipe that does it. A claim without its example reads as marketing.

When something commonly goes wrong, give the exact error text or exit code, its cause and its fix. More than three belong in a table, and the full list belongs on the docs site.

## Disclaimer

A project that reads another company's files, talks to its service, or is built around its product ends with a Disclaimer section. It tells the reader, and the company, that the project is independent and uses the company's names only to say what it works with. A project that touches no one else's product has no Disclaimer.

The section has up to three short paragraphs, in this order, and a project includes the ones that apply:

1. Independence. Every Disclaimer has this one. The project is independent, and the company does not make or endorse it.
2. Trademarks, where the README names the company's products. It says whose trademarks they are.
3. What it ships, where the project works on the product's own files or data. It contains and distributes none of them, the reader supplies their own, and it says what the project is for.

A client for an online service needs only the first. A tool for a game's data files needs all three:

```markdown
## Disclaimer

<project> is an independent project. It is not affiliated with, authorised by or endorsed by <company>.

<product> is a trademark of <company>. All other trademarks are the property of their respective owners.

<project> contains none of <product>'s code, assets or data, and distributes none. It works on files you supply, for <purpose>.
```

The names inside the Disclaimer follow the project's glossary, like every other section. A Disclaimer names the company and its products. It does not name the company's internal tools or formats unless the reader needs them to know what the project works with.

## Person and tone

The reader is "you" wherever they act, and the project is the subject of its own behaviour: "The tool skips a file it has already copied." A README speaks for the project, not its author, so it leaves out "I". Humour appears at most once, in the tagline or the first line of the Overview, and is about something other than whether the project works.

## Length

A README grows with what a reader needs, not with what has been built. Most good READMEs are 300 to 1,000 words. Past about 2,000, something in it belongs somewhere else:

- A reference table longer than a screen, a specification, or a list of design constraints: the docs site.
- Contributor rules, conventions and the release procedure: CONTRIBUTING.
- Status history and what changed: the changelog.
- Work still to do: issues.
- Notes for AI agents: the agent instructions file.
- Counts, measurements and how a result was verified: a research page or the test suite.

## Rewriting a README

Before rewriting, list where the README falls short. The usual faults are:

- The tagline differs from the GitHub description, or claims more than the code does.
- The Overview is missing, or does not say what the project is for or what it was tested on.
- A command has no output, or the output has no word on what to look for.
- A claim has no example to prove it.
- A step does not run as written.
- Install steps appear twice, or a section copied from a sibling repository still names the sibling.
- A TODO section, or a number edited by hand that has gone stale.
- Reference material that belongs on the docs site.

Keep what the old README did well. A rewrite that fixes the typos but drops the example proving the tool's main claim has made the README worse. Run every command in the finished README, and check every link.

## An example passage

The top of a README for a backup tool, from the tagline to the first Quick start step:

````markdown
A backup tool for PostgreSQL that copies only the pages changed since the last run, so a nightly backup of a large database finishes in minutes

## Overview

A full backup of a 200 GB database copies 200 GB every night, even when only a few tables changed. `pg_dump` works this way, because it exports every row on every run. pgslice reads the list of pages PostgreSQL has marked as changed, and copies only those. A page is the fixed 8 KB block that PostgreSQL stores rows in.

**pgslice is designed for unattended nightly backups.** It runs without prompts, logs to stderr, and it exits non-zero when a backup fails, so a cron job can act on the result.

pgslice is tested on PostgreSQL 15 and 16, on Ubuntu 24.04 and macOS 15. It does not back up a replica, and point-in-time recovery is not supported yet.

## Quick start

Start with a full backup, because every incremental backup builds on one:

```bash
$ pgslice full --target /mnt/backups
[*] Full backup: 25,600,000 pages, 195.3 GB, 41m 12s
```

Then run an incremental backup every night:

```bash
$ pgslice incremental --target /mnt/backups
[*] Incremental backup: 1,204 pages changed, 9.4 MB, 38s
```

The page count is the number to watch. A sudden jump means a large write since the last run, such as a bulk import.
````

The Overview answers "why not `pg_dump`?" before the reader asks, defines "page" at its first use, and states the scope once. The Quick start gives every step its reason, shows the output, and says what to look for in it.
