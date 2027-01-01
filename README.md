# The 4R Audit: Read, Run, Reality, Report

**Find out if your ICM folder system actually works, not just if the folders look right.**

Most audits read your files and tell you what the files say.

The 4R audit does that, then has a fresh AI with no memory do 1 real job in a copy of your
workspace.

Then the 4R audit plants real mistakes to see if your guards catch them.

Then you get a plain English report with **every** fix it found, not just a few. Each fix is
measured (who it hits, how much, how bad) and ranked by importance, with the file and the
line. The most important ones are named at the top.

Then, when you say go, the 4R audit fixes every item in that order, proves each fix, and runs
itself again so you see before and after.

Your workspace is never changed. Not 1 byte. Everything runs in a throwaway copy.

---

## The 4 layers

1. **Read.** 9 questions about the structure. Do your routes go anywhere? Is every folder
   on the map? Is anything unsaved, or behind its online copy? Are there keys sitting in files?
   Is the workspace growing? 7 of the 9 are answered by a script, not an opinion.
2. **Run.** A fresh AI that has never seen your workspace does 1 real job, cold. The AI
   reports every place it got stuck, with the file and line that caused it.
3. **Reality.** Every promise your workspace makes gets tested. The audit plants a mistake
   each guard should catch and a clean case each guard should pass, up to 4 tests for each
   promise. Those tests get saved, and every later audit replays the same ones and plants
   nothing new. Then the audit checks every line that says "done" or "live" against the
   thing each 1 describes.
4. **Report.** The verdict in 1 sentence, the most important fixes, the counts, then every
   fix measured and ranked, and what the audit could not see. 1 run shows everything it
   found. Nothing is held back for the next run.
5. **Fix, when you say go.** Every fix gets made in rank order, each 1 proven with the same
   test that found it. Anything that spends money, deletes something or needs your call gets
   asked as 1 plain question first. Then the 4R audit runs again.

No made up score out of 100. Only numbers that were counted.

---

## Install the 4R audit

1. Download **rymac-4r-icm-audit.zip** here: https://filesnfolders.com/downloads/rymac-4r-icm-audit.zip
2. Unzip the zip into your Claude Code skills folder:
   - Mac or Linux: `~/.claude/skills/`
   - Windows: `C:\Users\YOUR-NAME\.claude\skills\`
   You should end up with a folder called `rymac-4r-icm-audit` inside `skills`.
3. Restart Claude Code.
   The first run copies 3 small helper files from the audit's `agents` folder into your
   `.claude/agents` folder. Each helper has its model written in, so the audit's grunt work
   never runs on your biggest model.
4. Open Claude Code in the folder you want audited and type:

**"am I crazy?"**

That's the trigger. **"4R audit"** and **"audit my ICM"** work too.

**If the audit doesn't start:** check that the folder sits directly inside `skills`, not in a
second folder inside `skills`.

## What you need

- Claude Code
- bash, which Mac and Linux already have. On Windows, bash comes with Git for Windows.
- git and python make 2 of the checks sharper. The audit still runs without them.

## Check the audit itself first

The 4R audit tests your guards, so the audit tests its own scripts too. Run this once after
you install:

**"bash ~/.claude/skills/rymac-4r-icm-audit/scripts/selftest.sh"**

The self-test builds a workspace full of planted mistakes and a clean workspace, then checks
that every script catches the mistakes and stays quiet on the clean 1. You want to see
every line held (`142 of 142 held` on this version).

---

## What changed in v1.6.2

- **A copy with files missing can't pass.** The audit works on a copy of your folder, and a check says if
  the copy is good. That check used to pass an empty folder. It also missed a file that got lost or cut short
  on the way over. Now every file in the copy has to match your original. If 1 doesn't, the check fails and
  names the file.
- **A project inside your project gets checked too.** The files in there came along in the copy, but they had
  no fingerprint, so nobody could prove them. Every one of them gets a fingerprint now.
- **A link gets named.** A link is a shortcut that points to another place. The snapshot list marks it LINK.
- Self test: 142 of 142.

## What changed in v1.6.1

- **The key search holds on a Mac.** 1 line in `scripts/secrets.sh` used a form that a Mac refuses. That
  line tells a real key apart from the letters inside a picture. It is written the plain way now, and the
  self test fails if that form ever comes back.
- **The word check uses your rules, not mine.** The audit was checking your files for words I don't use in
  my own business. Now it reads the word rules in your workspace. If you don't have any, it skips that check
  and says so.
- **The key search is faster on a big folder.** It finds the files that hold a key shape first, then reads
  only those.
- **Saves on a branch nobody has open get caught.** A finished piece of work can sit there and never reach
  your online copy.
- **A toolkit update can't wipe its own marker.** The marker that says "this code is borrowed" can sit 1
  folder up now.
- The first 2 came from putting my audit beside another builder's version of it.
- Self test: 130 of 130.

## What changed in v1.6.0

1 change, and it is the big 1: **the audit can no longer grow every time you run it.**

- **What went wrong.** The rule said to plant new mistakes "only where something changed".
  The fix pass changes your guards. So the next audit saw a changed guard, planted more
  mistakes, found more holes, and the next fix pass changed the guard again. 1 owner's 3rd
  audit planted 955 mistakes. His guard file grew on every pass, and his AI started asking
  him to approve every step.
- **The new law.** Your first audit plants up to 4 tests for each promise, 40 at the most.
  **Every audit after that plants 0 new tests.** It replays the same saved tests, so before
  and after always compare the same thing. A guard that changed never earns new tests.
- **The only 2 ways a later audit plants anything:** a promise that has no saved test yet,
  or a hole YOU name in your own words. The report prints your words back to you.
- **A script holds the law, not a sentence.** `scripts/plant-limit.sh` sets the number before
  any mistake is planted and checks the number before the report. Over the number, no report
  gets written. A saved test that got rewritten or removed fails the run too.
- **The audit tells you when to stop.** When every saved test holds and the stranger got
  stuck 0 times, the report says: stop here, running it again finds nothing new.
- **A fix no longer adds a new guard for everyday work.** A fix repairs the line that was
  blind. A new guard line is only for a step you can't pull back: a send, a delete, a
  payment, a publish. The record shows the size of each guard file before and after.
- **Already ran an older version?** Your saved tests stay. The first run on this version
  lists them, replays them, and plants nothing new.
- Self test: 129 of 129.

## What changed in v1.5.6

1 change, from a customer's follow up question.

- **A left out file your map names gets flagged first, and usually comes along.** The copy
  skips files over 1 MB. But "not in the audit's copy" is not the same as "does not exist". If
  your map (CLAUDE.md, AGENTS.md or CONTEXT.md at the top) points your AI at a file and that
  file got left out, the stranger gets sent to a file the stranger never had, and reports the
  file missing. So the copy step now checks every left out file against your map. A named file
  up to 5 MB comes along anyway, marked `NEEDED  brought along` and marked in the snapshot
  list. A named file over 5 MB stays out and prints `NEEDED  NOT IN THE COPY` at the top,
  before the stranger starts, and the report puts that line in its most important block.
  A big file your map never names is left out the same as before.
- Self test: 93 of 93.

## What changed in v1.5.5

6 changes, every 1 from a question somebody in the community asked.

- **The snapshot list.** The copy step now writes 1 list of every file the audit had and
  every file the audit did not have. Each file carries a fingerprint (SHA-256, a code built
  from the file's exact bytes, so 1 changed letter changes the code). Each file left out
  carries its reason: over the size limit, or the ignore rule that matched. An ignore rule
  gets 1 line with a count, never 1 line per file.
- **Anybody can check the list.** `bash scripts/verify-snapshot.sh <folder> <the snapshot list>`
  builds every fingerprint again on your own machine and prints which files match, which
  changed and which are missing. So you never have to trust the report's totals.
- **The examined list.** A file being in the copy and a file being opened by the auditor are
  2 different claims. The stranger now lists every file the stranger opened, and the report
  gives both counts apart. A file the stranger went looking for that the copy left out gets
  named, so a miss caused by the copy never gets blamed on your folder.
- **Every skip rule gets tested.** A check that skips "finished" work can hide the exact
  mistake the skip was meant to save time on. Layer 3 now plants 1 case inside every skip.
- **"Caught 6 of 6 planted shapes", never "proven".** A planted mistake proves a check catches
  that shape. Nothing more. The report says the count and names the shapes. And every claim
  the audit checks now names where the answer was read from: the live page, the online copy,
  the file.
- **The helpers run on smaller models.** The audit has 1 boss (your main chat, on whatever
  model you picked) and 3 helpers. Each helper is a file in `agents/` with its model written
  in: the script runner on Haiku, the stranger and the test runner on Sonnet. A run on the
  biggest model used to put every helper on the biggest model too, and 1 audit could eat most
  of a week's usage. A stranger on a mid size model is also the better test: a map only the
  biggest model can follow is a map that does not work.
- Self test: 83 of 83.

## What changed in v1.5.4

1 fix a customer asked for.

- **The files left out for size get named, not just counted.** The throwaway copy skips any
  file over 1 MB, so a folder of videos doesn't fill your disk. The report used to say only
  how many got skipped. Now every skipped file is printed by name, the full list sits in
  `<scratch>-left-out.txt` beside the copy, and the report names every 1. So if a big file
  your AI depends on got skipped, you know which 1 the stranger never saw.
- Self test: 54 of 54.

## What changed in v1.5.3

3 fixes that 3 real audits found in October and November. Each 1 made a working workspace
look worse than it was.

- **The audit's own saved tests are not your checks.** The saved tests live in your results
  home (`4r-audits/4r-tests/`), and the guard count used to count them as checks you wrote.
  Every run looked like it had grown more guards than it had. Anything under `4r-audits/` is
  left out of the guard count now.
- **A borrowed toolkit is set aside, not counted as yours.** A toolkit somebody else wrote,
  installed as a skill, counted as 39,246 lines of your own checks on 1 run, and a quiet 2
  weeks read as +38%. Put an empty file named `.4r-borrowed` inside any folder you installed
  as is, and the size count sets that folder aside (the way it already sets aside `vendor/`
  and `dist/`).
- **New files come along on the copy.** The throwaway copy took only files git had already
  saved. A file made after the last save was missing from the copy, so the stranger walked
  twice on a re-audit. The copy now carries every file git does not ignore, saved or not.
- Self test: 49 of 49.

## What changed in v1.5.2

A Mac user ran the self test, got 47 of 49, and sent the fix.

- **The "behind its online copy" check works on a Mac now.** The check asked the online copy
  with `timeout 20`, and macOS doesn't ship a `timeout` command. The call failed quietly, so a
  Mac never saw BEHIND, even when the copy really was behind. The script uses `timeout` only
  where it exists now.
- Self test: 49 of 49 on a Mac (it was 47 of 49).

## What changed in v1.5.1

A member ran the audit and caught it breaking 2 of its own promises. Both are fixed.

- **The audit never writes into your folder now, not even git's own cache.** Checking a code
  folder for unsaved work ran `git status`, which quietly rewrites `.git/index` and can leave an
  empty `index.lock` behind that stops git working there. Every git call in every script is read
  only now (`GIT_OPTIONAL_LOCKS=0`).
- **"Couldn't see" instead of "0 hooks".** Run from a cloud sandbox (Cowork, a web session), the
  audit cannot see the hooks on your own computer. It used to report 0, which tells you that you
  have no guards when you might. It now prints a `BLIND` line and the report says "couldn't see".
- Self test: 49 of 49 (the 2 new checks are these 2 bugs).

## What changed in v1.5.0

Owners running the audit kept getting a fresh list of "new" problems every run, even when
nothing in their workspace had changed. The cause was the audit, not the workspace: each run
made up harder tests and scored them against the easier tests from the run before. A guard
that worked looked broken.

- **Every planted test is saved** in your results home (`4r-tests/`) and **replayed first on
  every run, unchanged.** Before and after now compare the SAME tests.
- **New tests get planted only for a promise with no tests yet, or a hole you name.** (This
  version also let a changed guard earn new tests. v1.6.0 took that out, because every fix
  changes a guard.)
- **New tests are counted on their own line**, never mixed into "since last time".
- The key scan no longer calls a picture packed into a web page a saved key, and still reports
  every long real token.
- Self test: 47 of 47.

## What changed in v1.4.0

A builder in the Skool asked the right question: are your fixes only added, or deleted too? His
own routine audits grew his setup from about 15,000 lines to 95,000 in a few weeks. So the 4R
audit now counts size.

- **Question 9, "Is the workspace growing?"** `scripts/size.sh` counts the lines in your rules,
  your skills and your checks, lists the 10 biggest files, sets machine built and borrowed code
  aside, and compares against your last audit.
- **The fix pass looks for a line to delete or combine before it adds 1**, and records the lines
  each fix added and removed. The re-audit shows size before and after.
- **The saved work check now asks the online copy**, so a laptop copy that fell behind its online
  copy gets flagged, not called fine.
- Self test: 47 of 47.

## What changed in v1.3.1

The key scan now finds 2 more kinds: a phone app token (Twilio), and any value saved under a name
that ends in `_TOKEN`, `_SECRET`, `_API_KEY` or `_PASSWORD`, wherever the value sits, a settings file
included. A value that names itself a test fake is counted, not listed. Self test: 39 of 39.

## What changed in v1.3.0

Earlier versions showed only the top 3 fixes. That meant running the audit again and again
to find what the first run already saw. v1.3.0 shows every finding in 1 report, measures each
1, ranks them by importance, tests every guard and every "done" line instead of 3, carries
any open fix from the last audit forward, and fixes everything on your go.

---

## Where the results go

Every audit writes a record, so the next audit can show you what changed.

- If your `CLAUDE.md` or `CONTEXT.md` names a home for 4R audits, the record goes there.
- If not, the record goes in a folder called `4r-audits` next to your workspace, never
  inside your workspace.

Run the 4R audit every week and the report tells you if you're getting better or drifting.

---

## Credit

ICM, Interpretable Context Methodology, is Jake Van Clief and David McDermott's method:
https://arxiv.org/abs/2603.16021

The 4R audit is RyMac's own instrument. 2 ideas in the Read layer come from Jake's own ICM
audit, written fresh here: a rule that lives only in a sentence, and an example that breaks
the rule printed beside the example.

Built by RyMac, USMC Veteran, at [filesnfolders.com](https://filesnfolders.com).
Come say hello in my community: https://www.skool.com/buildmarketclose/about

MIT license: free to use, share and change.
