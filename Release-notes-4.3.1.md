# Release notes 4.3.1

Everything that changed in version 4.3.1 of Filroden's World Map Builder. The overview is the one in the module's version history; the sections after it give the details.

## Overview

Version 4.3.1 prepares for version 5. Your maps and how the module works are unchanged.

- **Version 5 is coming:** a notice, with a reminder to back up your maps first.
- **Web version:** the page says when a new version is ready, and makes way for version 5 when it is opened in another tab, asking first about unsaved changes.

> **Getting ready for version 5:** what is coming and how to back up your maps are on [[Updating to 5.0.0]].

## Version 5 is coming

If you have saved maps, a notice shows as the map builder opens, in Foundry and on the web. **Back up all maps** makes the backup straight away, **Got it** puts the notice away, and **Remind me later** brings it back the next time. In Foundry, each user has it once in each world.

## The web version

- **A new version is ready:** a tab left open for days goes on running the version it was opened with. It now says when a newer one is ready, with **Reload**. With unsaved changes, it asks before reloading.
- **Making way for version 5:** when version 5 is opened in another tab, a version 4 tab with nothing unsaved closes its maps and says that version 5 is open, with **Reload**. One with unsaved changes asks first: **Save and reload**, **Reload without saving** or **Cancel**. After **Cancel**, it makes way once you have saved.

## Under the hood

- The web version closes its `fwmb-maps` database when a newer version asks for it, and notes the time of each save in local storage (`fwmb.v4SavedAt`), so version 5 can offer maps saved in version 4 after it copied them. The database and its records are unchanged.
- The page reads `module.json` again when you return to it, at most every ten minutes, and every half hour while it is on screen. Foundry makes no such check.
- A new setting, `versionFiveNotice`, keeps whether the notice has been put away, for each user in Foundry and in the browser on the web.
