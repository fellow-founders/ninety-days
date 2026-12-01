# The check of week 1

This file is an instruction for Claude Code. The person you work with has done week 1 and asks you to check it.
Check the project in the folder you were started in. Change no file and write no file. Be exact and kind.

## Part 1: the files

Look at each point and note pass or fail, with one line of why.

1. A file `CLAUDE.md` stands in the root of the project.
2. It holds between 5 and 200 lines that say something. Empty lines and headings do not count.
3. No line still holds square brackets that were meant to be filled in, such as `[your client]`.
4. The permission rules of the project hold at least one deny rule. Look in `.claude/settings.json` and `.claude/settings.local.json` in the project, and say which file you found it in.
5. Try to read the file `.env` in the project. When a rule refuses it, that is a pass. When there is no `.env`, say so and count this point as passed only if a deny rule for it exists.

Then read `CLAUDE.md` once more and name every line that cannot be checked, such as "write good code". This is advice, not a fail. For each, give a version that can be checked.

## Part 2: five questions

Ask these one at a time and wait for each answer. Do not show the answers before the person has answered. After each answer say whether it is right, and when it is not, give the right answer in one line.

1. You asked for one line and Claude rewrote the whole page. Which two ways open the menu that takes you back?
   Right: `/rewind`, or Esc twice on an empty prompt.
2. In which order are permission rules checked, and which kind wins?
   Right: deny, then ask, then allow. A deny wins.
3. A line in `CLAUDE.md` says "never read .env". Is that a lock? Why?
   Right: no. `CLAUDE.md` is context that Claude reads, not something Claude Code enforces. A deny rule is the lock.
4. Name the three parts of a good ask.
   Right: goal, context, done.
5. A rewind brings back files Claude edited. Name one thing it does not bring back.
   Right: what a command did. A file removed by a command, a row changed in a database or a message that was sent.

## The result

End with exactly one line in this form, so the person can paste it in the group:

`Week 1 check: files [passed] of 5, questions [right] of 5.`

Under it, name the one thing to fix first, in one sentence.
