# Documentation site

How a docs site for a library or a command-line tool hangs together. It covers who reads the site, the brief behind every page, the reading path, the page types, and where evidence lives. Research pages on the site have their own fragment, in the research bundle.

## The reader

A docs site reader has already decided to use the project. They arrived from the README, a search or a link in an error message. They want to get started, to do a specific task, or to understand why the tool behaved as it did. A page serves one of those, and says which in its first lines.

## Write the brief first

Before a page is written or rewritten, it gets a brief of three lines:

1. Who reads it, and what they are trying to do.
2. The question it answers.
3. What it assumes the reader has already read.

Briefs live beside the plan, not on the site. A page that cannot be briefed in three lines is two pages.

## The reading path

Pages written one at a time, each with its own idea of the reader, read as if different people wrote them. Cohesion comes from structure as much as from sentences.

The sidebar order is the reading path. A page assumes what the pages before it covered, and links to anything else it needs. A guide carries one running example from start to finish, with the same files and the same commands, and a page picks up where the one before it left off. Every page opens with why the reader is here and ends by pointing to the next page. A page that a reader may reach out of order says in its first lines what it builds on, with links.

## Page types

A page is one type, and the type sets its shape and its person. A command page that drifts into research is split, with the research moved to its own page.

| Type | Shape | Person | Example |
|---|---|---|---|
| Tutorial | A guided first run: steps in order, real output after every step, a working result at the end | "You" and "we", working through it together | "Now we add the first user to the configuration file." |
| Task | One job, such as a command or a recipe: what it does, an example of each form, real output, what can go wrong | "You", and instructions | "Run `tool status` to see the current settings." |
| Reference | Complete and terse, usually a table: every field, option or error. Readers scan it, so it has no narrative | None: the thing described is the subject | "The configuration file has three sections." |
| Explanation | How and why something works. It starts with the idea, then explains a mechanism in four moves: what happens, what that means, a concrete example, and why it exists | The software is the subject, and "you" where the reader acts | "The tool checks the previous backup before it copies anything." |
| Research | Findings about another system, or how a result was established | See the research fragment | - |

"I" belongs in a research article where the writer's choices matter, and nowhere else on the site.

## Evidence in its place

A number on a user page is one the reader uses, such as a size limit, an exit code or a version. Counts, measurements and provenance ("checked against...") belong on research pages, and other pages state the result and link to the evidence. Every claim of fact is checked against its source, which is the code, a test or a measurement, and the research page says how.

## One home for each list

The error list, the option list and the glossary have one page each. Other pages link there instead of repeating them, so the copies cannot drift apart. Link a page once in a section that needs it, not in every paragraph.

## Real output

Every command shown on the site is run, and the output shown is what it printed. A placeholder is marked as one (`<file>`), and is not shown as output. Output trimmed for length says so, with `...` where lines were removed.

## What does not belong on a docs page

- How the project is built and tested goes on its own page, such as Building or Contributing, and not inside a user page.
- Status history, and what changed between versions, goes in the changelog.
- Plans and work still to do go in issues.
- A list that has a home on another page is linked, not copied.

## Faults to look for in an existing page

List these before rewriting, so the rewrite fixes what is wrong and keeps the rest.

- The page opens with what it contains, not why the reader would be here.
- Another program's name stands in as the reason for a rule.
- One sentence carries a rule, its exception, its reason and a link.
- A link ends a sentence after a colon.
- A term is used before it is defined, or differs from the glossary.
- Counts or provenance notes sit on a user page.
- A command has no output, or its output is not explained.
- The page ends on a footer or a table, with no pointer to the next page.

## An example passage

A section of an explanation page, for a backup tool:

> ## How an incremental backup works
>
> An incremental backup copies only what changed since the last backup, so a nightly run on a large database takes minutes instead of hours. This section explains how the tool finds the changes, and what it checks before it trusts them.
>
> The tool tracks changes by page. A page is a fixed 8 KB block of the database file, and the database marks a page as changed whenever a row in it is written. At backup time, the tool reads that list and copies those pages.
>
> For example, say you take a full backup on Monday and update 200 rows on Tuesday. If those rows sit in 12 pages, Tuesday's backup is 96 KB, however large the database is.
>
> An incremental backup is useless without the backup it builds on, so the tool checks that one first. It compares the page count in the manifest, then the checksum of each page. If either differs, the tool stops and writes nothing, and you need a new full backup:
>
> ```bash
> backup full --target /mnt/backups
> ```
>
> Restoring puts the pages back in the order they were taken. See [Restoring a backup](./restore.md).

The passage opens with why the mechanism matters, defines "page" at its first use, follows the rule with an example in numbers, and gives the check its reason before its steps. It ends by handing the reader to the next page.
