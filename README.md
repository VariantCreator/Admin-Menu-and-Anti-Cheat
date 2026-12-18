# Admin Menu & Anti Cheat

Manage your ICARUS prospect in-game. Review player activity, set mod rules and help players without leaving the session.

**v0.8.4 · Week 263 · ICARUS 3.1.1.161784 · Dedicated servers and player-hosted co-op**

[Download the Week 263 ZIP with instructions](https://github.com/VariantCreator/Admin-Menu-and-Anti-Cheat/releases/download/v0.8.4/Admin-Menu-and-Anti-Cheat-0.8.4-Week-263-Nexus.zip) · [Download the PAK](https://github.com/VariantCreator/Admin-Menu-and-Anti-Cheat/releases/latest/download/Anticheat_P.pak)

## 📦 Joining a game

**Every player and the host need the same `Anticheat_P.pak`.** A new policy requires only this file. Your host can choose to require other mods.

1. Close ICARUS. In Steam, open **Manage → Browse local files** for ICARUS.
2. Extract the ZIP and place the PAK at the path below. Create the `mods` folder if needed.
3. Replace the previous copy, including Week 262 copies marked 0.8.4. Keep the PAK separate from gameplay merges.
4. Start ICARUS and join. Regular players can skip the admin setup.

```text
Icarus\Content\Paks\mods\Anticheat_P.pak
```

**Can't join?** Check that you have the same build as your host and move older copies outside `Paks`. Give the host your player name and the time you tried to join so they can check **Live log**.

## 🔑 Hosting and admin access

Stop the server or co-op session before updating. Install the same PAK on the host at the path above. Leave ICARUS checksum checks enabled. Your saved PAK policy and admin registrations carry over.

When the prospect opens, the host creates the **Admins** folder. Add one empty file there per admin. Replace the example number with their 17-digit Steam64 ID and make sure the filename ends in `.admin`.

| Host | Where to register an admin |
| --- | --- |
| Dedicated server | `Saved\Anticheat\Admins\76561198000000000.admin` |
| GPORTAL file manager | **Home → Icarus → Config → Saved → Anticheat → Admins** |
| Windows co-op host | `%LOCALAPPDATA%\Icarus\Saved\Anticheat\Admins` |

Press **F8** on the prospect. You can change this key under **Settings → Controls**.

- **Dedicated server** — Enter the server admin password and choose **Admin login**. Already signed in through ICARUS? Choose **Refresh**.
- **Co-op host** — Register yourself and open the menu to sign in automatically. No password needed.
- **Co-op guest admin** — Choose **Refresh** and send the code privately to your host. Within five minutes, the host enters the code under **Server → Co-op admin access** and chooses **Authorize**. Choose **Refresh** again. Approval ends when you disconnect or the host revokes it.

### Optional roles

Keep the `.admin` file. For either role, add a second empty file in the same folder with the same Steam64 ID.

- **`.owner`** adds ban and unban controls. A registered co-op host already has owner access.
- **`.moderator`** limits access to the roster, logs, notes and kicks, with no admin bypass.

These roles only apply to this mod. ICARUS and other mods have their own permissions.

## 🛡️ PAK policy

Use **Required** for mods everyone needs, **Allowed** for optional mods and **Banned** for mods you block. A new policy lists other installed server mods as optional and bans the Rada Cheat Menu by default. **Apply policy** rechecks everyone connected.

**Server → My admin bypass** starts **ON** for recognized full admins and owners. It allows that account to join with missing, extra or banned gameplay mods. Turn it off to follow the normal rules at the next check. Exceptions are logged. Everyone still needs the matching anti-cheat PAK.

## 🛠️ In the menu

- **Players** — Visit a player, bring them to you, inspect their inventory, give items, spectate or help recover a tame.
- **Map** — Dismount, turn off noclip, then right-click and choose **TP here**. **Players → Undo last teleport** returns the last character you moved.
- **Admin tools** — Toggle flight, noclip, god mode or Inspect. Hold **Shift** for triple flight speed. Spawn items, deployables and named mounts with a chosen level and phenotype.
- **World** — Manage weather, time and deposits. Restart the current mission or review and confirm a reset of mission history and Great Hunt choices on this prospect.
- **Server** — Save the prospect, send an announcement or manage co-op admin access.
- **Live log** — Search by player, item or action. Review joins, PAK decisions and disconnects. Older entries are in `Saved\Logs\Anticheat-Actions-*.log` on the host.

PAK checks use client reports. The log shows activity the server can see. The mod can't tell which programs someone has open on their PC.
