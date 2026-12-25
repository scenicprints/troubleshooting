# Troubleshooting log

## Pixel 11 Pro: screen flicks on/off, then shuts down (opened 2026-12-25)

**Status:** open, cause not confirmed

**What we know**
- Happens in normal mode. Stops in safe mode. Came back after returning to normal mode.
- Apps used just before: Nova Launcher, Redfin, Apple Music.

**Best guess:** an installed app. Nova Launcher is first suspect because it runs all the time as the home screen.

**To try (record the result of each)**
1. [ ] In safe mode: switch home app to Pixel Launcher, uninstall Nova, restart
2. [x] Uninstall Redfin - done by user; result not reported yet
3. [x] Uninstall and reinstall Apple Music - done by user; result not reported yet (app is back on the phone, so not ruled out)
4. [ ] Remove other recently added or updated apps, one at a time
5. [ ] Update the phone and apps

**Next:** get the phone's own crash records (bug report, or USB to a computer).
Bug reports hold private info: never commit one to this repo.

**Don't do yet:** factory reset (erases the phone; last resort)
