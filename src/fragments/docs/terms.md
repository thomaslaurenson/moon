# Documentation terms

How a project keeps its words consistent. It keeps one glossary and one name per thing, names the actor in every sentence, and gives version numbers that say what they are.

## Keep a glossary

Every project with docs keeps one glossary page. It is the source of truth for names, and pages follow it, not the other way round.

- An entry gives the name to use and what it means, in a sentence or two. The project's own notes (not the public page) also list the names it replaces, so a rewrite knows what to look for.
- Read the glossary before writing or rewriting a page. When a page needs a term the glossary lacks, add the term first, then write the page.
- An entry states its scope: what was tested, what is assumed, and what the name does not cover. Where the project coined the name, the entry says so, so a reader does not search for it elsewhere.
- Each chapter page links to the glossary.

## One name for each thing

A reader treats two names as two things. Three names for one program ("the original", "the old tool", "the reference implementation") is three programs to someone new.

- Pick one name and use it everywhere. Record the others in the glossary as replaced names.
- Split a word that means two things. Keep it for the thing the project handles most, and give the other its own name: "build" for the compiled program and "release" for what ships, not "build" for both.
- In prose, name a thing by what it does, and put the code constant after it where the exact value matters: "a full backup (`FULL`)".
- A name the reader needs on a single page is defined there, and need not be in the glossary.

## Name the actor

The subject of a sentence is the thing that acts, named precisely, such as the program, the specific version of it, or the file.

- State the project's rule and its reason in the project's own terms. Another program's name is not a reason. "As the reference tool does" and "the reference tool requires" tell the reader nothing they can check, and a reader new to the project has no reason to know what that tool is.
- Where the only reason for a rule is compatibility, say so once, with the other program doing something specific: "This matches the vendor's importer, which rejects an empty file."
- Where a reader does not need a third-party program's product name, use a descriptive name ("the vendor's installer"), defined in the glossary. Keep the product name for pages about that program, and for places the reader sees it, such as a file name.

## Versions say what they version

A bare version number is ambiguous as soon as a project touches more than one product.

- Every version number carries its kind: "server 2.4.1", "plugin 1.3", "tool 0.4.0", "schema version 4".
- Name a build of another program by its own version, not by the release it shipped with. Add the release where it helps the reader find it: "plugin 1.3, shipped with server 2.4".
- A range of releases names both ends with their kind: "the server 2.3 to 2.4 upgrade".

## Scope

- Say what something was tested on, and claim no more. "Tested on Linux" is accurate when other systems are unchecked. "A Linux tool" is a claim about every other system.
- Where the scope is unknown, the glossary says so once. Pages do not repeat the caveat in every paragraph.
