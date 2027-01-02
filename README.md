# Admin Menu & Anti Cheat

Manage your ICARUS prospect in-game. Review player activity, set mod rules and help players without leaving the session.

**v0.8.7 · Week 265 · ICARUS 3.1.3.161830 · Dedicated servers and player-hosted co-op**

[Download the Week 265 ZIP with instructions](https://github.com/VariantCreator/Admin-Menu-and-Anti-Cheat/releases/download/v0.8.7/Admin-Menu-and-Anti-Cheat-0.8.7-Week-265.zip) · [Download the PAK](https://github.com/VariantCreator/Admin-Menu-and-Anti-Cheat/releases/latest/download/Anticheat_P.pak)

## 📦 Joining a game

**Every player and the host need the same `Anticheat_P.pak`.** A new policy requires only this file. Your host can choose to require other mods.

1. Close ICARUS. In Steam, open **Manage → Browse local files** for ICARUS.
2. Extract the ZIP and place the PAK at the path below. Create the `mods` folder if needed.
3. Replace any previous copy, even if it also says v0.8.7. Keep the PAK separate from gameplay merges.
4. Start ICARUS and join. Regular players can skip the admin setup.

```text
Icarus\Content\Paks\mods\Anticheat_P.pak
```

## Trouble joining?

Your PC has up to **120 seconds** to send the first PAK report. The check ends as soon as the server accepts your reply. Confirmed violations still trigger an immediate kick request. Rechecks after a policy change allow **60 seconds**.

With the updated PAK on both ends, the ICARUS popup can show the AntiCheat code and reason even when file details arrive too late.

| Code | What to do |
| --- | --- |
| AC-101 | The server didn't receive the first report in time. Try joining again. |
| AC-201 or AC-202 | A required file is missing or a PAK's size differs. Get the host's copy. |
| AC-203 | Check for unlisted PAKs and numbered downloads like `Anticheat_P (2).pak`. Keep one copy named `Anticheat_P.pak`. |
| AC-204 or AC-205 | The server blocks a mod or detected known Rada Cheat Menu assets. Remove the blocked mod and restart ICARUS. |

The ZIP guide lists all the codes. If you received extra details, check the time in `%LOCALAPPDATA%\Icarus\Saved\Logs\Anticheat-LastKick.txt`. A regular connection error can have other causes. Give the host your player name and disconnect time so they can check **Live log**.

## 🧭 Travel by chat

Type **`/tp`** in chat to list public destinations on this prospect. Use **`/tp Hub`** or **`/tp North Ridge`** to travel. Anyone can use a published stop. Names ignore capitalization.

Dismount and stand on the ground. Allow up to 12 seconds for terrain to load. Move 6 metres to cancel. A successful trip starts a shared cooldown across all stops, normally 30 seconds per player.

**To add a stop**, stand at the destination and open **F8 → Waypoints**. Enter a name, choose **Save here**, then **Publish to chat** and confirm. Up to 12 private waypoints last for your session. Up to 24 public stops are saved on the prospect until an admin chooses **Unpublish**. Change **Chat cooldown** and choose **Apply cooldown** to set a new wait immediately. Set it to 0 to disable the wait.

## 🔑 Hosting and admin access

Stop the server or co-op session before updating. Install the same PAK on the host at the path above. Leave ICARUS checksum checks enabled. Your saved PAK policy and admin registrations carry over.

When the prospect opens, the host creates the **Admins** folder. Add one empty file there per admin. Replace the example number with their 17-digit Steam64 ID and make sure the filename ends in `.admin`.

| Host | Where to register an admin |
| --- | --- |
| Dedicated server | `Saved\Anticheat\Admins\76561198000000000.admin` |
| GPORTAL file manager | **Home → Icarus → Config → Saved → Anticheat → Admins** |
| Windows co-op host | `%LOCALAPPDATA%\Icarus\Saved\Anticheat\Admins` |

Press **F8** or **Ctrl + Shift + Home** on the prospect. The second shortcut works even when a controls pack leaves the menu unbound. If F8 controls your aircraft, use the alternate shortcut or choose a free key under **Settings → Controls → Admin Menu & Anti Cheat**.

- **Dedicated server** — Enter the server admin password and choose **Admin login**. Already signed in through ICARUS? Choose **Refresh**.
- **Co-op host** — Register yourself and open the menu to sign in automatically. No password needed.
- **Co-op guest admin** — Choose **Refresh** and send the code privately to your host. Within five minutes, the host enters the code under **Server → Co-op admin access** and chooses **Review grant**. Check the name and Steam64 ID before choosing **Grant access**. Choose **Refresh** again. Approval ends when you disconnect or the host revokes it.

### Optional roles

Keep the `.admin` file. For either role, add a second empty file in the same folder with the same Steam64 ID.

- **`.owner`** adds ban and unban controls. The registered co-op host gets owner access automatically. Dedicated server owners need both files. Use **Refresh** and check for the **OWNER** badge.
- **`.moderator`** limits access to the roster, logs, notes and kicks, with no admin bypass. It takes priority over `.owner`.

These roles only apply to this mod. ICARUS and other mods have their own permissions.

## 🛡️ PAK policy

Use **Required** for mods everyone needs, **Allowed** for optional mods and **Banned** for mods you block. A new policy lists other installed server mods as optional and bans the Rada Cheat Menu by default. If you already have a saved policy, check that `rada-cheatmenu_p.pak` is on **Banned** to enable checks for known Rada assets. For a client-only mod, use **Client-only PAK** and enter the exact file size in bytes. Select **Review changes**, then **Apply policy** to recheck everyone connected.

**Server → My admin bypass** starts **ON** for recognized full admins and owners. It allows that account to join with missing, extra or banned gameplay mods. Turn it off to follow the normal rules at the next check. Exceptions are logged. Everyone still needs the matching anti-cheat PAK.

## 🏗️ Mission structures

Open **World → Mission structures → Scan sites**. An **Old site** can remain after you reset a mission and its completion record is gone. The scan shows recognized mission sites only.

**Before cleanup, pick up benches and empty containers.** Removing a mission floor can also destroy your equipment. Stop the host and back up the prospect JSON and any separate mod saves, including Dova Locks, before continuing.

| What you want to do | Choose |
| --- | --- |
| Keep progress and remove one site | **Clean selected** |
| Keep progress and remove sites with a completed mission record | **Clean completed** |
| Keep progress and include old sites | **Clean all listed** |
| Replay the current mission and clear its listed sites | **Restart current + clean** |
| End the active mission, clear replay history and Great Hunt choices, and remove all listed sites | **Reset all + clean** |

Finish any active mission before using the first three options. The original mission reset buttons still work without requesting site cleanup. Review the list before confirming and scan again to see what's left.

**Automatic cleanup** applies to future missions on this prospect. Turn it on before starting a mission. Use the scan for buildings already on the map.

### Restoring a backup

To roll back, stop the host. Save a copy of the current JSON somewhere safe. Replace it with your earlier JSON for the same prospect and restore any matching mod saves. Keep the original filename. Restart and check the world. **Everyone loses changes made after the backup.**

Manual cleanup saves an additional snapshot under `Saved\Anticheat\AC_*.irs`. **Create .irs snapshot** saves one on demand. Turning on automatic cleanup creates one when you enable it, with no new snapshot for each later removal. The action log records the filename. These files require conversion. Keep a separate JSON backup. Renaming an `.irs` to `.json` won't work.

## 🛠️ In the menu

- **Players** — Visit a player, bring them to you, inspect their inventory, give items, spectate or help recover a tame.
- **Map** — Dismount, turn off noclip, then right-click and choose **TP here**. **Players → Undo last teleport** returns the last character you moved.
- **Admin tools** — Toggle flight, noclip, god mode or Inspect. Hold **Shift** for triple flight speed. Save item kits, drop up to 100 items at a time, spawn wildlife and customize mounts. Use **Inspect** to repair a structure or service a parked aircraft.
- **World** — Manage weather, time and deposits. Restart the current mission or review and confirm a reset of mission history and Great Hunt choices on this prospect.
- **Server** — Save the prospect or send an announcement. Only a co-op host can approve or revoke guest admins.
- **Live log** — Pause the view, search by player, item or action and expand **Details**. Review joins, PAK decisions and disconnects. Older entries are in `Saved\Logs\Anticheat-Actions-*.log` on the host.

With the menu closed, hold **Ctrl + Shift** and press **F1** for flight, **F2** for noclip or **F3** for god mode. With **Inspect** on, use **F4** to repair or **F5** to refuel. Review the target, then repeat the shortcut within 12 seconds.

PAK checks use client reports. The log shows activity the server can see. The mod can't tell which programs someone has open on their PC.
