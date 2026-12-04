# README

How a repository's README reads and what it holds. A README is the front door. The reader has just found the repository and decides in a few seconds whether it is for them. If it is, they want to install it and run it. A contributor comes back later for the build.

A README is short, and it states things. It shows what the project does and how to start, and leaves the explaining to a docs site or to the tool's own help. A docs page gives every rule its reason and walks through every output. A README does neither.

## Length

A README grows with what a reader needs to choose the project, install it and use it, not with what has been built. It has a ceiling of about 1,000 words where the project has a docs site, and about 2,000 where the README is the only documentation. These are ceilings, not targets. A small tool's README can be 400 words.

Run this from the repository root to count the README. It counts the words outside code blocks and badge lines, because the prose and the tables are what a reader has to read. Pass 1000 for a project with a docs site and 2000 for one without:

```bash
#!/usr/bin/env bash
set -euo pipefail

die() { printf '[!] %s\n' "$*" >&2; exit 1; }

limit=${1:?usage: readme-length.sh <limit>}

# Words outside code blocks, not counting badge lines
# shellcheck disable=SC2016
words=$(sed -e '/^```/,/^```/d' -e '/^!\[/d' -e '/^\[!\[/d' README.md |
  awk '{ n += NF } END { print n + 0 }')

(( words <= limit )) || die "README.md is ${words} words, over ${limit}"
printf '[*] README.md is %s words, within %s\n' "${words}" "${limit}"
```

An agent runs it whenever it writes or changes a README. Past the ceiling, something in the README belongs somewhere else:

- Every command, flag, default and exit code: the tool's `--help`.
- A reference table longer than a screen, a specification, or a list of design rules: the docs site. A project without one leaves them out of the README.
- Contributor rules, conventions and the release procedure: CONTRIBUTING.
- Status history and what changed: the changelog.
- Work still to do: issues.
- Notes for AI agents: the agent instructions file.
- Counts, measurements and how a result was verified: a research page or the test suite.

## The tagline

The first line of prose, under the heading and the badges, is the repository's description from its GitHub metadata, word for word. GitHub shows that sentence on the repository page, in search results and in a portfolio of projects, so the project introduces itself the same way everywhere. When one changes, change the other with it.

A tagline is one sentence of about 110 to 160 characters, so taglines across a set of repositories sit at a similar length. It is plain text with no markdown and no full stop, because GitHub renders the description as a label. It says what the project is, what it does, and what sets it apart: "A backup tool for PostgreSQL that copies only the pages changed since the last run, so a nightly backup of a large database finishes in minutes". A short phrase of personality may open it, as long as the rest of the sentence says plainly what the project does. Like the rest of the README, it describes the project as it is designed to work.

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

The check reads from GitHub and changes nothing, and an agent runs it whenever it changes a README. In GitHub Actions, set `GH_TOKEN: ${{ github.token }}` on the step so `gh` can log in.

To change the tagline, edit it in the README first, so the change is reviewed in a commit. Then copy it to GitHub with `gh repo edit --description "<tagline>"`. That needs admin rights and is public straight away, so an agent asks before it runs it. If the description changed on GitHub first, copy it into the README instead.

## Overview

The Overview says what the tagline had no room for, in two short paragraphs of about 120 words between them. Every README has one.

The first paragraph says what problem the project solves, and how. Where an obvious tool exists and falls short, one sentence says why, because that is the reader's first question: "Why not just use `rsync`?"

The second paragraph gives the status and the scope, once. It says whether there is a release yet, what the project was tested on, and what it is not for: "No release yet. Tested on Ubuntu 24.04 and macOS 15. Windows is not supported."

The reader already works in the project's field, so the Overview does not define the field's terms. Someone looking for a PostgreSQL backup tool knows what a page is. A word the project coined is defined in a few words where it first appears, which is usually in Usage.

## The finished project

A README describes the project as it is designed to work, including the parts not built yet, so it does not need rewriting as each one lands. The status sentence in the Overview is the one place that says the project is unfinished. It does not list which parts work today. That list goes stale with every commit, and the plan and the issues already hold it.

## The sections after it

The sections after the Overview come in this order, and a section appears when the project has something to put in it. The names stay the same in every repository, so a reader who knows one README can find their way around the next.

| Section | Holds |
|---|---|
| Installation | Requirements, then each way to install: release binaries, installer scripts, package managers, building from source |
| Quick start | The shortest path to a working result, on a README that links to a docs site |
| Usage | The tasks most readers come for, on a README with no docs site |
| Using the library | For a project that is both a command-line tool and a library: how to add the library to a build, and a short example |
| Configuration | One example config file, and where it lives |
| Documentation | The link to the docs site or API reference |
| Development | `make help`, `make ci`, and what a contributor needs to run the tests |
| Credits | What the project borrows or forks, and what it adds |
| Disclaimer | For a project that works with another company's product: see below |

A README has either Quick start or Usage, not both. A project that is both a command-line tool and a library gives the two their own sections: Quick start or Usage for the command line, then Using the library. A project that is only a library uses Quick start or Usage for the library.

With a docs site, the README is a landing page: Overview, Installation, Quick start, Using the library where there is one, Documentation, then Development, Credits and Disclaimer. Quick start and Using the library show the shortest working example, then link to their page on the site. A public library always has a docs site or an API reference site, so its README is a landing page too.

A simple command-line tool has no docs site. Its README is the only prose documentation, and its `--help` is the reference. The README does not list the commands, flags, defaults or exit codes, because the help prints them already and two copies drift apart. An exit code the project defines for itself, beyond success and failure, gets one sentence.

Badges sit between the heading and the tagline. The badge conventions and the language's badge row set which badges, in what order, and which are updated by hand.

## Usage

Usage holds the few tasks that most readers come for, and each one is short:

1. One sentence that says when to use it: "Use this to restore one table without touching the rest of the database."
2. The command.
3. Its real output, where the output is the point.
4. At most one sentence after it, for what the output does not make obvious.

Smaller tasks share one code block, with a comment line above each command. The example passage at the end of this fragment shows both.

A README does not walk through output line by line, explain how the tool works inside, or state its design rules. A docs site does that, and a simple tool leaves it to the help and the code.

Where there is more than one way to do something, say which to choose before the reader has to ask. A short list does it, pairing every option with the situation it suits: "For a one-off copy, run `export`. For a nightly job, run `sync`."

A claim needs its example. A README that says a tool composes with other commands shows the pipe that does it. A claim without its example reads as marketing.

Output that a script parses, such as JSON, is shown by one example run. The example stands in for a table of its fields.

When one thing commonly goes wrong, give its exact error text, its cause and its fix. A list of errors belongs on a docs site.

## Configuration

Configuration shows one example file, and says where the file lives and how to create it. The example uses realistic values, so a reader can copy it and change the names. It covers the keys most readers set, and a key whose purpose the example does not make clear gets a sentence after it. The rest are left to `--help` or a docs site.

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

The names inside the Disclaimer are the ones the rest of the README uses. A Disclaimer names the company and its products. It does not name the company's internal tools or formats unless the reader needs them to know what the project works with.

## Sentences and tone

A sentence carries one fact or one step. Most need two commas or fewer. A semicolon, or a colon in the middle of a sentence, usually joins two sentences that read better apart, so end the first with a full stop. Keep the colon for introducing a list, an example or a block of code.

The reader is "you" wherever they act, and the project is the subject of its own behaviour: "The tool skips a file it has already copied." A README speaks for the project, not its author, so it leaves out "I". The tone is plain and direct, with no exclamations. Humour appears at most once, in the tagline, and is about something other than whether the project works.

## Rewriting a README

Before rewriting, list where the README breaks the rules above. Then fix that list and keep the rest. The faults that come up most are:

- A length over the ceiling.
- An Overview past two short paragraphs.
- Commands, flags or exit codes that `--help` already lists.
- Examples that walk through their output.
- Install steps that appear twice, or a section copied from a sibling repository that still names it.
- A number edited by hand that has gone stale.

Keep what the old README did well. A rewrite that cuts the length but drops the example proving the tool's main claim has made the README worse. Every fact in the old README is kept, moved to where it belongs (say where), or dropped (say why). Run every command for a part that is built, and check every link.

## An example passage

The top of a README for a backup tool with no docs site, from the tagline to the end of Usage, leaving out Installation:

````markdown
A backup tool for PostgreSQL that copies only the pages changed since the last run, so a nightly backup of a large database finishes in minutes

## Overview

`pg_dump` exports every row on every run, so a nightly backup of a 200 GB database copies 200 GB, however little changed. pgslice copies only the pages PostgreSQL has marked as changed since the last backup. It runs without prompts and exits non-zero when a backup fails, so a cron job can act on the result.

pgslice is in development, and has no release yet. It is tested on PostgreSQL 15 and 16, on Ubuntu 24.04 and macOS 15. It does not back up a replica.

## Usage

Start with a full backup, because every incremental backup builds on one:

```console
$ pgslice full --target /mnt/backups
[*] Full backup: 25,600,000 pages, 195.3 GB, 41m 12s
```

Then run an incremental backup every night:

```console
$ pgslice incremental --target /mnt/backups
[*] Incremental backup: 1,204 pages changed, 9.4 MB, 38s
```

A sudden jump in the page count means a large write since the last run, such as a bulk import.

The other everyday tasks are one command each:

```sh
# Check that the last backup can be restored, without restoring it
pgslice verify --target /mnt/backups

# Restore one table into a scratch database
pgslice restore --target /mnt/backups --table orders --into scratch

# List the backups and their sizes
pgslice ls --target /mnt/backups
```

Run `pgslice --help` for every command and flag.
````
