# Troubleshooting log

## Pixel 11 Pro: screen flicks on/off, then restarts (opened 2026-12-25)

**Status:** cause found; no crashes recorded after Apple Music was reinstalled. Watching.

**Cause:** an Android 17 bug. The phone's built-in "System UI" (status bar, lock screen, music controls) crashes when it reads certain album cover pictures. It then restarts and hits the same picture again, so it loops.

**Proof from the bug report**
- 36 System UI crashes on 2026-12-25, 5:38 PM to 6:25 PM, all the same error: `can't create bitmap without a color space`, in the media controls code.
- Android restarted itself trying to fix it (Rescue Party).
- Apple Music was reinstalled at 6:30 PM. No more crashes up to the report at 6:56 PM.
- Other people report the same bug with other music apps: https://github.com/GrapheneOS/os-issue-tracker/issues/9320

**Not proven:** that it was Apple Music, and which song. It is the best fit.

**Ruled out as the crashing app:** Nova Launcher (first guess, wrong), Redfin.

**If it comes back**
1. Go into safe mode.
2. Uninstall Apple Music.
3. Restart normally.
4. Install Apple Music again and skip the song/album that was playing.
5. If a recovery screen appears, choose "Try again". Do NOT choose "Factory data reset" (erases the phone).

**Real fix:** a phone update from Google. Check Settings > System > Software updates.

## Lessons
- No computer was at hand that night, only the phone. (The user does own computers.)
- Get the crash report before guessing at apps.
- Bug reports go through Google Drive. Files over 10 MB need link sharing turned on for a moment, then off.
- Never put a bug report in this repo; it has private info.
