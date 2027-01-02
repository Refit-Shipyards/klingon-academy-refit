# Please test this

You don't need to know any code to help. Pick something, try it, and say what happened. "It worked fine" is useful too!

**How to report**
- For something in the list below, comment on [issue 1](https://github.com/Refit-Shipyards/klingon-academy-refit/issues/1).
- For a new problem, use the bug form under **Issues → New issue**.
- Say which version you played, and add a screenshot or video if you can.

## Now, in the original game

These come from reading the mission scripts, so most of them still need someone to see them happen. Save before you start.

| Mission | Try this | What might go wrong | Seen in the game? |
|---|---|---|---|
| 4 | After the distress call, clear Bernard and go straight to Schroeder | The mission never ends | Yes, in an automatic test |
| 4 | Hail Poktarl's fleet in Bernard before the distress call, hail again after it, then leave for Halsey with the convoy alive | "Patrol & Clear Bernard" fails | Yes, in an automatic test |
| 4 | In Halsey, destroy one of the ships attacking the tIHoy | Torlek says the tIHoy is destroyed while it's still there | Not yet |
| 4 | Take your time and reach Halsey late | You're told there's only wreckage, but the ships are there | Not yet |
| 2 | In Thaxius, let another ship be destroyed after the Federation ship is gone | The passed objective changes to failed | Not yet |
| 3 | Hail the Altair Star twice before it's damaged | It sends its distress call anyway | Not yet |
| 3 | Visit Bradley before Patton | The Patton ships have no hails or cargo | Not yet |
| 5 | Press Space during "We are surrounded!" | The ambush scene never finishes | Not yet |
| 5 | Get detected, then be back at Gareth Nar within about 20 seconds | Two of the three ambush ships leave | Not yet |

**Optional extra:** the [mission tester](https://github.com/NateJ45/klingon-academy-mission-tester) has a debug mode for the original game. It runs in a separate copy, shows the game's log while you play, and turns on the developer menu Interplay left in the game. Press Ctrl+F12 when something goes wrong and you get a picture and a report to paste into the bug form. It takes some setting up, so only try it if you're comfortable with that kind of thing.

## When the demo is out

**Installing**
- [ ] It installs over a clean copy of the original game
- [ ] It warns you and changes nothing if your game version isn't supported
- [ ] Uninstalling puts the original game back
- [ ] Your antivirus leaves it alone (if not, say which one you have)

**Playing**
- [ ] The main menu and simulator open, and every button works
- [ ] A Quick Battle starts, plays and ends
- [ ] Ships, weapons, shields and explosions look right up close and far away
- [ ] A mission can be played from the briefing to the debriefing
- [ ] Saving and loading works
- [ ] It runs smoothly in a big battle (say which graphics card and screen size you have)
- [ ] It still works after switching to another window and back
