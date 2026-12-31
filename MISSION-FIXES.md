# Mission fixes

**Found, fixed and tested by [NateJ45](https://github.com/NateJ45). Thank you!**

Fixes for bugs in Interplay's original mission scripts. Each one was **seen in the original game (1.0.2) by an automatic test**, before and after the fix.

File names and line numbers refer to the official scripting package, from [KlingonAcademy.com, Modding Tools](https://www.klingonacademy.com/downloads/showcat.php?id=11).

| Mission | What the player does | Before | After |
|---|---|---|---|
| 4 | Skips Halsey after the distress call and goes straight to Schroeder | The mission never ends | It ends as failed |
| 4 | Hails Poktarl's fleet before the distress call, then again after it | "Patrol & Clear Bernard" and the mission fail | The mission can be passed |
| 6 | Goes to Resten before the story leads there | No ship can leave, so the mission never ends | The player can leave again |
| 14 | Takes the freighters to Qitlh VaS while enemies are left at Korrok | The mission never ends | It ends as failed |
| 22 | Captures Melkor's last ship at Quwotlh instead of destroying it | It doesn't count, and the story stops there | It counts, and the story goes on |

## What to change

### Mission 4: skipping Halsey

- **Where:** `k04Sys6.ssi`, `System06_OnMissionEvaluateObjectives` (line 409).
- **Cause:** `obj05` is only decided in Halsey, so the last check neither passes nor fails the mission.
- **Fix:** if `obj05` is still undecided there, set it to failed before the mission is judged.

### Mission 4: hailing the fleet early

- **Where:** `k04Sys4.ssi`, `System04_OnExit` (lines 163 and 175), and the call to `DialogueD21_01` (line 583).
- **Cause:** the exit check wants a full pass on `obj08`. An early hail lowers the best result to a partial pass.
- **Fix:** add a true or false value that is set when the fleet is called after the distress call. Let both lines in `System04_OnExit` check that instead of `obj08`.

### Mission 6: stuck at Resten

- **Where:** `k06Sys5.ssi`, `System05_OnShipPreWarp` (line 279).
- **Cause:** it always answers no. That's right for the last battle, but the player can get there before it, when Resten is empty.
- **Fix:** answer yes as long as `System04_PlayerReceivedInterceptMessage` is false.

### Mission 14: enemies left at Korrok

- **Where:** `k14.ssl`, `Mission_EvaluateObjectives` (line 2350), and `k14Sys5.ssi`, `System05_OnMissionEvaluateObjectives` (line 475).
- **Cause:** the check for a failed mission looks at `obj08` twice. The second one was surely meant to be `obj09`, the enemies at Korrok. Nothing sets `obj09` to failed either.
- **Fix:** change the second `obj08` to `obj09`. If `obj09` is still undecided when the freighters arrive, set it to failed first.

### Mission 22: capturing the last ship

- **Where:** `k22Sys4.ssi`, `System4_OnShipCaptured` (line 250).
- **Cause:** a captured ship gets a new number before this code runs, so it's no longer recognised as one of Melkor's.
- **Fix:** before that check, see if any ship with Melkor's number is left. If not, and objective 3 is undecided, pass it and start `System4_GorkonHails`, the same as when the last ship is destroyed.

## Get the changed files

The [mission tester](https://github.com/NateJ45/klingon-academy-mission-tester) can write these changes into a copy of your own script files. Your originals are only read:

```powershell
node tools\fixes.js <your Scripts folder> k14 <an empty folder>
```

It has the tests too, so you can check a fix again after changing something:

```powershell
powershell -ExecutionPolicy Bypass -File harness\test-mission.ps1 -Mission k14 -Test korrok-left-early -Fixed
```

## Good to know

- The tests destroy ships and warp by script. They check the mission's logic, not how a fight feels.
- Tested on one PC, in the original game and not in the Refit.
- A capture may go unnoticed in missions 2, 11 and 15 too, for the same reason as in mission 22. Nobody has tried those yet.
