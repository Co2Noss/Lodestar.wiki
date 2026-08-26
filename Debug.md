# Debug

If something errors and you are not sure which addon did it, `/ls debug` turns off every non-Blizzard addon except Lodestar, then reloads. Reproduce the problem. If it still happens, it is Lodestar (or the client). If it does not, another addon was involved.

`/ls debug` again, or `/ls debug off`, restores the addons that were on. The restore list survives `/ls reset`. Isolation is per character, and it will not run in combat.

When you file an [issue](https://github.com/Co2Noss/Lodestar/issues), include your class/spec, the theme you use (Blizzard, ElvUI, or other), and what you expected versus what happened.
