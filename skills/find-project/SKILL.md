---
name: find-project
description: Find a recorded piece of work the user cannot name - ask a little about it, then list and briefly describe the existing projects that may match, searching the PROJECTS.md entries and the project_<name>.md notes, archived ones included, and changing nothing. Works in any project. Use when the user types "/find-project", or says "find project", "find the project about <something>", "which project was <something>", "is there a project for <something>" or "I can't remember what the project was called". An optional argument is the description to search for. To narrow the list by a word in the name use list-projects; for the detail of one project use describe-project.
---

# Find a project

Read-only. This skill changes no file, runs no build, test, restart or
deploy, and does not need a fresh session. It reports what the records say;
it does not check them against version control and does not correct them.

It is for when the user remembers what a piece of work was about but not
what it is called. It matches on meaning, not only on the words of the name.

## Where the records live

- `PROJECTS.md` in the project root (the directory the session was started
  in): one entry per piece of work, from its bold title line down to the
  line before the next bold title or `#` heading.
- `project_<name>.md` notes in the `Projects/` directory in the project
  root, and the archived ones in `Projects/archive/`.
- If the project's own instructions name different places, use those.

If there is no `PROJECTS.md` and there are no notes, say the project has no
recorded projects and stop.

## Steps

1. **Ask a little about the project.** If the user already described it,
   in the argument or in the request, use that and ask nothing. Otherwise
   ask, in ordinary text and in one message, for whatever they remember:
   - what the work was about (the feature, screen, bug, customer, document
     or area);
   - anything else that would tell it apart: a file, table or screen name,
     a person or company involved, roughly when it was worked on, whether
     it may have been archived.

   One answer of a few words is enough. Do not ask a second round of
   questions before searching; search with what was given.

2. **Search the records.** From the description, list the words to look
   for: the user's own words, and the other words the same thing may have
   been written down under (synonyms, abbreviations, the names of the
   screens, files or tables involved).
   - Read the title lines of `PROJECTS.md`:
     ```
     grep -n '^#\|^\*\*' PROJECTS.md
     ```
     and pick the entries whose title or note name could fit.
   - Search the whole of the entries and the notes for the words, ignoring
     case:
     ```
     grep -n -i -E "<word>|<word>|<word>" PROJECTS.md
     grep -l -i -E "<word>|<word>|<word>" Projects/project_*.md Projects/archive/project_*.md
     ```
   - For each candidate, read its `PROJECTS.md` entry and the opening of its
     note (about the first 40 lines), enough to tell what the work is and
     whether it fits. Do not read plans or other documents a note names.
   - If the user gave a time, compare it with the dates written in the
     entry and note.

   Judge each candidate by what the work is, not by how many words matched.
   Drop the ones that only mention the words in passing.

3. **List the projects that may match**, the most likely first, at most
   seven. For each one:
   ```
   <name> — <title>
     <one or two lines: what the work is, and where it stands>
     <why it may match, in a few words>
   ```
   The name is the note name without `project_` and `.md`; for an entry
   that names no note, use its title. Mark an archived project `(archived)`
   after its name, and a note with no `PROJECTS.md` entry `(no entry)`.
   "Where it stands" is the entry's `Next:` line or its count of outstanding
   items, as written.

   If more than seven fit, show the seven most likely and say how many more
   there are. If one is clearly the project meant, say so in one line.

4. **If nothing matches**, say so, say which words were searched for, and
   ask for one more detail or suggest `/list-projects`. Search again when
   the user gives more; do not guess.

5. **Stop there.** End with one line naming what to run next:
   `/describe-project <name>` for the detail, `/resume-project <name>` to
   work on it, `/unarchive-project <name>` for an archived one. Add no
   recommendations, and do not start, resume or change any project.
