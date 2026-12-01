# Rewriting documentation

How existing docs get rewritten in this voice without losing what they say. A new page goes through the same check before it is handed back, so the last two sections apply to every page, new or rewritten.

## List the faults first

Before rewriting a page, list where it falls short of the voice, and which of the faults in its theme fragment it has. The rewrite then fixes that list and keeps everything else. A rewrite made without the list changes everything, including what was good, and the reader of the diff cannot tell a fix from a whim.

Add what the reader is missing, and stop there. The voice asks for a reason, an example, a walk-through of output and a hand-off, and a rewrite that supplies all four everywhere can double a page. When a page grows by more than about half, read the additions again. An example that repeats the rule it follows, or a walk-through of output the reader can already read, makes the page longer without making it clearer. Readers scan, and a longer page is scanned less closely.

## Terms, then structure, then sentences

For more than a page or two, fix the words and the structure before the sentences. Polishing sentences while the names and the page shapes are still undecided means doing it twice.

1. Glossary. Collect every name the docs use for a thing, pick one, and record the rest as replaced names (see the terms fragment).
2. Structure. Write the plan the theme fragment asks for, such as the briefs for a docs site, or the question and the findings for a research article. Review it with the user before rewriting anything, because this is the cheapest point to change the shape.
3. Pilot. Rewrite a few pages, one of each kind. The user reads them rendered, not as a diff. Fix the glossary, the plan and these fragments from what they find.
4. The rest, in reading order and in one sitting, so that a page can build on the one before it.
5. A final read of the whole set from start to finish, looking for repetition and for missing hand-offs between pages.

## Facts survive a rewrite

A rewrite changes how something is said, and keeps what is claimed. Docs that were checked against the code stay checked as long as every claim comes through.

Check the diff of a page claim by claim. Every fact in the old text is in the new text, or it moved (say where), or it was dropped (say why). Where the old text was wrong, fix it as a separate, named change, so the user can review the correction on its own. Run every command shown and compare its output with the page. Check every link and anchor, and run the docs build with its checks.

## Read the draft back

Read the finished page against this list:

- It opens with why the reader is here. A docs page or a research article ends with where to go next.
- Every term matches the glossary, and every abbreviation is spelled out at its first use on the page.
- A sentence carries one idea, and names its actor precisely.
- Every version number says what it versions.
- A link stands as its own sentence: "See [Page](link)."
- Counts and provenance notes appear where the theme fragment puts them, and nowhere else.
- The person matches the theme fragment and the page type.
- Every command was run, and its output is real.
- Spelling, characters and markdown follow the core and markdown fragments.

Then count the habits that most often separate a draft from the voice. Run this on the page:

```bash
#!/usr/bin/env bash
set -euo pipefail

page=${1:?usage: voice-check.sh <page.md>}

# Prose only: drop front matter, code blocks, tables and headings, keep link
# text, and turn inline code into one word
# shellcheck disable=SC2016
prose=$(awk 'NR == 1 && /^---$/ { fm = 1; next }
  fm && /^---$/ { fm = 0; next }
  !fm' "${page}" |
  sed -e '/^```/,/^```/d' -e '/^|/d' -e '/^#/d' |
  sed -E -e 's/\]\([^)]*\)/]/g' -e 's/`[^`]*`/CODE/g')
words=$(wc -w <<< "${prose}")
sentences=$(tr '\n' ' ' <<< "${prose}" |
  grep -o -E '[^.!?]+[.!?]( |$)' | awk 'NF >= 3' || true)
n_sentences=$(grep -c . <<< "${sentences}" || true)
n_packed=$(awk -F, 'NF > 3' <<< "${sentences}" | grep -c . || true)
n_bold=$(grep -c -E '^[[:space:]]*([-*]|[0-9]+\.) \*\*' "${page}" || true)

# Pass -i as a second argument for a case-insensitive count
count() { grep -o -E ${2:+"$2"} "$1" <<< "${prose}" | wc -l || true; }
row() {
  awk -v label="$1" -v n="$2" -v w="${words}" -v target="$3" 'BEGIN {
    printf "%-26s %6.1f   %s\n", label, (w ? 1000 * n / w : 0), target
  }'
}

printf '%s: %d words, %d sentences\n\n' "${page}" "${words}" "${n_sentences}"
printf '%-26s %6s   %s\n' 'Habit' 'per 1k' 'Target'
row 'Semicolons' "$(count ';')" '1 or fewer'
row 'Colons mid-sentence' "$(count ': [a-z]')" '2 or fewer'
row '"rather than"' "$(count '\brather than\b' -i)" 'about 0'
row '"each", "never", "only"' "$(count '\b(each|never|only)\b' -i)" '5 or fewer'
row '"you" and "your"' "$(count '\byour?\b' -i)" \
  '8 or more where the reader acts'
row '"for example"' "$(count '\bfor example\b' -i)" '1 or more'
awk -v a="${n_packed}" -v b="${n_sentences}" 'BEGIN {
  printf "%-26s %5.0f%%   %s\n", "Sentences with 3+ commas",
    (b ? 100 * a / b : 0), "5% or fewer"
}'
printf '%-26s %6d   %s\n' 'Bullets with a bold label' "${n_bold}" \
  'at most one per section'
```

The targets are what the voice looks like on a page, not limits. A count past its target means reading those sentences again, and the habits have their usual fixes:

- Semicolons and mid-sentence colons usually join two sentences. Split them with a full stop.
- "Rather than" defines a thing by what it is not. Say what it is, then give the contrast its own sentence if it matters.
- "Each", "never" and "only" are claims. Keep the ones something enforces, and say what enforces it.
- Few "you"s on a tutorial or task page means the reader has gone missing. Make them the subject wherever they act.
- No "for example" means the page states rules without showing them. Add a concrete case after the most general one.
- Sentences with three or more commas usually carry two or three ideas. Split them.
- A bold label on every bullet means none stands out. Keep at most one bold lead-in per section.

A reference page made mostly of tables, or a page under about 200 words of prose, gives counts too small to mean much. Read those by eye.
