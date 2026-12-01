# Research articles

How a research page reads. It reports an investigation into how another system behaves, or into how one of the project's results was established. It reads like a good technical blog post, with a question, the hunt and what was found. It differs from a blog post in one way. The answer comes first. A blog reader came for the story, but a docs reader came for the answer, and reads the story only if they need to trust it or repeat it.

## The reader

Two kinds of reader arrive here. The first met a rule on a user page, such as "This matches the vendor's importer, which rejects an empty file", and wants to know how that was established. The second is writing their own implementation, or checking this one, and needs the method in enough detail to repeat it. Both want the answer first. The second also wants every assumption and every gap.

## The shape of a page

1. A title that names the subject or asks the question: "How the sync client detects a changed file".
2. An opening paragraph with the question, why it matters to the project, and the short answer. "The uploader must send the same files the client would. That depends on one question: how does the client decide a file has changed? It compares the size and the modification time."
3. On a page with several findings, a short summary of them near the top, with a link to the section for every finding.
4. A short list of what was examined, with the versions, files, tools and date. Then the assumptions and the exclusions, also as a list, before any analysis.
5. How it was found, told in order. Say what was tried, what worked, and which dead ends are worth knowing about.
6. The findings. A finding has four parts, in this order. Say what was found, give the evidence for it, say what follows for the project, and say what is still unknown. The evidence opens with a sentence on how it was established, because most readers skip the method and still need to judge the finding. A heading that answers a sub-question works well: "Every build checks the size first".
7. How the result was checked, against something independent of the method that found it.
8. What is still open, and the next page.

A research chapter opens with a summary page. It says what was found across the chapter, what follows from it, and what is still open. The pages after it are one investigation apiece.

When the method is long (a tool built for the purpose, pages of code, a data set gathered over weeks), give it a page of its own. The findings page then summarises the method in a sentence and links to it, and the method page links back.

## Evidence

Say what a figure, table or output shows, then show it, then say what it means and point at the line that matters. A reader shown a table with no word on what to look for has been handed the analysis to do themselves.

Give every number its sample and its method: "in 4,200 log files from 12 servers", not "in every log". Check the arithmetic. A count that appears twice on a page has the same value both times, and a total adds up to its parts. One wrong number costs a research page more trust than a typo costs any other page.

Date every observation, or give its version: "as of sync client 4.3.1", not "the current client". "Current" and "latest" go stale without warning, and a dated observation stays true.

Keep what was observed apart from what it might mean. A guess is labelled as one, with what would settle it: "A likely cause, not yet checked, is the checksum cache. Clearing it and repeating the test would settle it." Mark a gap where it appears, such as "Unknown" in a table cell, so the reader can tell a gap from an oversight.

Provenance notes ("checked against client 4.3.1 and the parser's tests") belong on research pages, and other pages link to them.

## Credit

Credit other people's work where it is used, not in a list at the end. Name the person or the project, link the original, and trace the idea back to its first source where you can. When code or data is reused, note its licence.

## Explaining a mechanism

Start with why the mechanism exists at all, because the reason makes the details predictable. "The client keeps a database of file sizes and times, so that it can tell what changed without reading every file again." Then say what it is and where it lives, then give one concrete example and break it down part by part ("The row has three fields that matter:"), then the general rule and its edge cases. Code or a disassembly comes last, for the reader who wants to check.

## Person and tone

"I" tells the investigation. It covers the question I started with, what I tried, what I assumed, and what I got wrong. A corrected belief is worth stating plainly ("I assumed the client hashed each file. It does not."), because a reader probably holds the same belief. "We" walks the reader through a calculation or a dump together. The findings take the system as their subject: "Every build checks the size first."

Curiosity shows, and the page can say what was surprising. Leave out fillers and catchphrases, sign-offs, invitations to comment, and remarks on how long the work took. The reader cares what was found.

## What does not belong on a research page

- Setup steps for the tools used. Link to their own docs, or to a task page.
- Instructions for using the project. They belong on the docs site's user pages, which link here for the evidence.
- "Current", "latest" or "recently" without a date or a version.
- A guess placed beside a finding without a label.

## Faults to look for in an existing page

- The page opens with what it covers ("This page describes...") instead of the question and the answer.
- The answer is only at the end.
- A finding has no evidence, or evidence with no word on what it shows.
- A number has no sample or method, or disagrees with itself elsewhere on the page.
- An observation has no date or version.
- A source is credited at the end, or not at all.
- A guess reads as a finding.
- The page ends on a footer instead of the open questions and the next page.

## An example passage

The top of a research page about a third-party sync client:

````markdown
# How the sync client detects a changed file

The uploader must send the same files as the vendor's sync client, and that depends on one question: _how does the client decide that a file has changed?_ It compares the size and the modification time, and never reads the contents. A file rewritten without changing either is not synced.

## What was examined

- Sync client 4.2.0 and 4.3.1, on Windows 11, in March 2026
- The client's local database, `sync.db`, before and after each test
- 300 test files, from 0 bytes to 2 GB

## How it was found

I started by assuming the client hashed each file, because its settings mention "integrity checks". That turned out to be wrong. Watching file access with Process Monitor showed the client opening a file only to upload it, never to scan it, so the decision had to come from metadata.

The client's database has one row per file. This is the row for `report.pdf`:

```text
path=report.pdf  size=48213  mtime=133540128000000000  uploaded=1
```

The row has three fields that matter:

1. `size`, the file's size in bytes.
2. `mtime`, the modification time, as a Windows FILETIME.
3. `uploaded`, set to 1 once the server holds the file.

Changing the size or the time marked the file for upload within a second. Rewriting the contents and putting the time back left it untouched, in all 300 files.

Version 5 has not been examined. Its database has a different layout, so this result may not carry over.
````

The opening gives the question and the answer before any method. "I" tells the investigation and owns the wrong first guess, while the findings take the client as their subject. The output is shown, then broken down field by field. The sample size is stated, and the one known gap is stated once, at the end of the section.
