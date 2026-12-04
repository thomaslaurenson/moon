# Documentation voice

How a docs site reads. Its user pages and its research articles each have a theme fragment, which sets their shape and person. This one holds what the two have in common, from the order of ideas and the size of a sentence to how to address the reader. A README is not a docs page. It has its own fragment, which keeps it short and leaves the explaining to the docs.

The voice is plain and direct. It sounds like one person explaining something to another. The writer has done the work, wants the reader to succeed, and has nothing to prove.

## The writer's own samples come first

Where the user has given you samples of their own writing, read them before writing anything, and match them over the example passages in these fragments. A real passage carries a voice far better than any description of it, and two or three passages are enough. Match how the samples sound: how a sentence is built, how the reader is addressed, how an example is introduced, and how a section hands on to the next. Leave their topics and their wording alone, and keep only the habits these fragments ask for. Samples written for a blog are looser than docs, so their asides and exclamations stay in the blog.

## Why, then how

Start a page or a section with why the reader is here, such as the problem it solves or the question it answers. Then give the detail. A reader who knows why a section matters reads it with a purpose. A reader who does not is reading a list of facts.

Give a rule with its reason. "Run the backup while the database is idle, because a write during the copy can leave it inconsistent" is a rule the reader can apply to a case the docs do not mention. Without the reason, all they can do is obey it.

Put the quick answer first and the explanation after it. The reader who wants the command gets it straight away. The reader who wants to understand it reads on, and a sentence such as "The rest of this page explains what the steps do" tells them the explanation is there.

## One idea per sentence

A sentence carries one fact or one step. A rule, its exception, its reason and a cross-reference make four sentences.

Before:

> For incremental backups, the manifest must match the previous backup's file count, then its total size, in the legacy tool's order, and a mismatch aborts the job before anything is copied.

After:

> An incremental backup only works on top of the backup it was made from, so the tool checks that backup before it copies anything. It compares the file count with the manifest first, then the total size. If either differs, the job stops and nothing is copied.

Length is not the measure. A 25-word sentence that says one thing reads easily, and a 15-word sentence that packs in three does not. The sign of a packed sentence is its punctuation. Most sentences need two commas or fewer. A semicolon, or a colon in the middle of a sentence, usually joins two sentences that read better apart, so end the first with a full stop. Keep the colon for introducing a list, an example or a block of code.

Use the number of items the content has. Lists of three in running prose ("fast, simple and reliable") read as rhythm, not information, and a reader soon learns to skip them.

Say what a thing is. If the contrast matters, say what it is not in a sentence of its own: "The delta is stored uncompressed. It does not use bzip2." Both facts then get their own weight, which "stored uncompressed rather than with bzip2" does not give it.

## Talk to the reader

Address the reader as "you" wherever they act: "You can restore one table without stopping the server." Give steps as plain instructions: "Install the package", "Run `tool status`", "Check that the file exists". A guide without "you" in it reads like a specification, and the reader has to work out for themselves which sentences are about them.

"We" means the writer and the reader working through something together, as in a tutorial: "With the server running, we can add the backup job." It does not mean the project or an organisation. The theme fragments say where "we" and "I" belong.

## Show, then explain

Show the command, then its real output, then what to look for in it. Introduce the explanation with a full sentence that ends in a colon, such as "The output has three columns:", then walk through them in a numbered list. A reader can run a command without help. Reading what it printed is where they need it.

After a long block of code or configuration, or a large table, add a short summary of what it does: "In short, this configuration keeps seven daily backups and deletes anything older." Leave it out where the block already says as much.

## Give an example

After a general statement, give a concrete case. "A full backup copies every page. For example, a 40 GB database makes a 40 GB backup, however little changed since yesterday." The statement gives the reader the rule, and the example shows them it applies to their own case. Where a page or a guide needs several examples, carry one scenario through all of them, so the reader learns it once and can follow the new steps in it.

## Define a term where it first appears

The first time a term appears on a page, say what it is in plain words, in the same sentence or the next. The glossary holds the full entry, and the page holds enough to keep reading. Where an idea is unfamiliar, an everyday comparison helps: "A checksum works like the total on a receipt. If any line changes, the total no longer matches." Use one, briefly, and move on.

Introduce a technique by its name, then say how it works: "Write-ahead logging protects a database from a crash mid-write. It works by recording a change in a log before applying it, so a restart can replay or discard it."

Define the claim words too. If the docs call something complete, compatible or tested, say what that means and how it was checked.

## Answer the next question

Where there is more than one way to do something, the reader's next question is which to choose. Answer it where it arises, with a short list that pairs every option with the situation it suits. A question also works as a heading or a lead-in, as long as it is the one the reader would ask: "Why does it reject my file?"

## Explain what the reader needs, and stop there

The habits above are for where the reader needs them, not for every paragraph. A page that gives every rule a reason, an example, a walk-through of output and a hand-off can double in length without becoming clearer. An example that repeats the rule it follows is one the reader did not need. So is a walk-through of output they can already read. Readers scan, and a longer page is scanned less closely.

## Signposts

At the start of a section in a long page, say what the reader has done so far, and what comes next. "The server is now installed. Next, we create the first user." One sentence is enough.

A link names its destination and stands as its own sentence: "See [Configuration](./configuration.md)." A sentence that ends ": [Configuration](./configuration.md) explains." makes the reader get past the colon to learn that the rest is a link.

## Say what is known

State what is known plainly. State what is not known once, where it matters: "This has not been tested on macOS." When every paragraph has a "may" or a "possibly", the reader cannot tell which doubts matter.

"Never", "always", "only" and "each" are claims. Use one where something enforces it, and say what enforces it. A page full of them reads as a list of laws, and the reader stops noticing the ones that matter.

Mark a guess as a guess, and say what would settle it.

## Paragraphs, lists and emphasis

Explanation is prose. A list is for steps, options, fields and anything else the reader scans or follows in order. A section written entirely as bullets loses the "because" and the "so" that connect its points, so write it as paragraphs and keep the list for what is truly a list. Keep paragraphs to one point, which is usually one to three sentences.

Bold marks the one thing a reader must take from a section, at most once in it. A bold label on every bullet makes them all shout, and the reader cannot tell which matters.

A callout, a blockquote with a bold label such as `> **Note:**`, holds a warning or a takeaway. Keep callouts rare, so that they are read.

## Tone

Warm and direct, without chatter. The writer explains, and leaves out anecdotes, exclamations and a trailing "...". An aside goes in parentheses, which keeps the main sentence whole (and lets the reader skip it).
