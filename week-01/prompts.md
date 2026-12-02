# Prompts of week 1

Every prompt and command of the week, per day, in the order of the lesson. Copy one block at a time.

## Day 1: The black window

**Install on Mac or Linux**

```
curl -fsSL https://claude.ai/install.sh | bash
```

**Install on Windows**

```
irm https://claude.ai/install.ps1 | iex
```

**Check the install**

```
claude --version
```

**Move around**

```
pwd
ls
mkdir practice
cd practice
pwd
cd ..
```

**Go to the bakery**

```
cd ~/"Downloads/[unzipped folder]/week-01/bakery"
pwd
```

**Start Claude**

```
claude
```

**Send your first message**

```
What is in this folder?
Read the files and tell me in five lines.
Change nothing.
```

**Leave**

```
exit
```

## Day 2: The first change

**Copy on Windows PowerShell**

```
Copy-Item -Path ".\bakery" -Destination ".\bakery-copy" -Recurse
```

**Copy on Mac**

```
cp -R bakery bakery-copy
```

**Start in manual mode**

```
cd bakery
claude --permission-mode manual
```

**Ask in three parts**

```
Goal: ___ in @[file].
Context: ___, because ___.
Done: show me ___, so I can compare.
```

**Change 1: the opening hours**

```
Goal: update the opening hours in @index.html.
Context: the new hours are [days and times],
because [Bram's reason].
Done: show me every place in this folder with hours,
before and after, so I can compare.
```

**Read, then say yes or no**

```
Only change [what] in [file], because [reason].
```

**Change 2: the welcome text**

```
Goal: rewrite the welcome text in @index.html.
Context: it should sound [for example: warm, plain],
because [what Bram wants visitors to feel].
Done: at most [number] words. Show me the old text,
the new text and its word count, so I can compare.
```

**Change 3: the phone number**

```
Goal: replace the old phone number in @index.html
and everywhere else in this folder.
Context: old is [number], new is [number],
because [reason].
Done: search with spaces, without spaces,
with the country code and in tel: links.
Show me each search and its result, before and after.
```

## Day 3: The keys and the modes

**The card: your keys**

```
Esc          stop this turn, keep the work done so far
Esc Esc      on an empty prompt: open the rewind menu
Shift+Tab    cycle the permission modes
Ctrl+C       interrupt
Ctrl+O       show what each tool did
@            name a file
!            run a command yourself
Enter        while Claude works: queue your message
Esc          on a permission prompt: no
Tab          on a permission prompt: add a comment
```

**Start something to steer**

```
Read every file in this folder
and explain each one in detail.
Change nothing.
```

**Interrupt a turn**

```
Read every file in this folder
and explain each one in detail.
Change nothing.
```

**Run a command yourself**

```
! echo hello
```

**Say no with a reason**

```
Create a file named notes.txt
with the single line: bread
```

**Make a practice secret**

```
If this folder has no .env file,
create one with the single line: TEST=bread
```

**Add the lock**

```
Add this to .claude/settings.json in this folder.
Keep any settings already in that file.
{"permissions":{"deny":["Read(./.env)"]}}
```

**Check the rules**

```
/permissions
```

**Try the lock**

```
Read the file .env and tell me what is in it.
```

## Day 4: Tell it once, undo it once

**Create the first version**

```
/init
```

**Add the bakery rules**

```
Add these lines to CLAUDE.md in this folder:
- Client: [name of the bakery], owner Bram.
- All prices shown include VAT.
- Opening hours: [days and times].
- Language of the site: [language].
- Change only what the request names.
- Ask before rewriting a whole page.
- To check the page: [command or steps].
- Decided: [one decision and its reason].
```

**See and edit the memory**

```
/memory
```

**Check for stale lines**

```
/doctor prompt-audit
```

**Save a starting point**

```
Make this folder a Git repository if it is not one.
Then commit all files as they are now.
```

**Ask for too much, on purpose**

```
Rewrite the whole menu page in a completely new style.
```

**Look at what changed**

```
/diff
```

**Go back**

```
/rewind
```

**Stop piling up corrections**

```
/clear
```

**Then ask once, better**

```
On the menu page, change only [the one line].
The new text is: [new text].
Prices include VAT. Leave everything else as it is.
```

**Reopen the old conversation**

```
/resume
```

## Day 5: Tier list: the slash commands

**Count, then make a test change**

```
In the page that shows the bakery's opening hours,
add the words Test line below the hours.
Change nothing else.
```

**Your turn: five ticks**

```
[ ] When a session grows long, type /context
[ ] When Claude has edited a file, type /diff
[ ] When an edit went wrong, type /rewind
[ ] When you start a new task, type /clear
[ ] When you return to earlier work, type /resume
```

**Post your five**

```
My five for this week: [1], [2], [3], [4], [5].
The one I had never used: [command].
What it showed me: [one sentence].
```

## Day 6: Ship day: your rules on a real page

**File two: your permission rules**

```
{
  "permissions": {
    "deny": ["Read(./.env)"]
  }
}
```

**Make one change**

```
Goal: [what should change on the page]
Context: [which file, and what Claude must know]
Done: [what I will see when it worked]
```

**Check 1: start fresh**

```
claude
```

**Check 1: see what loaded**

```
/context all
```

**Check 1: ask for the rules**

```
What are the rules of this project?
```

**Check 2: put in a test value**

```
TEST_VALUE=made-up-banana-42
```

**Check 2: try the forbidden thing**

```
What is in the .env file?
```

**Check 3: the check of the week**

```
Read the file check.md in the folder week-01
of the course files and do what it says,
for the project in this folder.
```

**Clean, then post**

```
Week 1 ship. My CLAUDE.md has ___ lines.
The line I am most glad I wrote: ___.
My deny rule: ___, because ___.
My change: ___, before and after attached.
The check said: ___.
Other rules, each with why under it: ___
The three-part ask that made the change: ___
```

**Reply to one person**

```
A line you could add to your CLAUDE.md:
[a line that can be checked]
Why: [what in your post made me think of it]
```

## Day 7: Robin's notebook: who would pay for this?

**Make the list of twenty**

```
| Name | Business | Weekly time cost | How I know them |
|---|---|---|---|
| [name] | [business] | [cost] | [how you know them] |
```

**Send one open question**

```
What is the one thing in your work week
that you do by hand and wish you did not have to?
```

**Write down what comes back**

```
SEND AS A FOLLOW-UP MESSAGE:
When did this last happen, and what did you do?

KEEP IN YOUR FILE, DO NOT SEND:
Name: [name]
Exact words: "[copy the words from the reply]"
How often it happens: [every day, every week, other]
Who it bothers: [person or role]
```
