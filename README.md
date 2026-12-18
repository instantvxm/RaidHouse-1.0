<p align="center">
  <img src="assets/blackout-mark.svg" alt="BLACKOUT mark" width="96" height="96">
</p>

<h1 align="center">RAID HOUSE</h1>

<p align="center">
  A 2D side-view browser shooter with ranked play, clans, battle passes, a cosmetic market
  and a lot of custom content. The whole game is one JavaScript file: <code>raid-house.js</code>.
</p>

---

## BLACKOUT — 8v8 tactical mode

`blackout/BLACKOUT.html` is a self-contained build of a new mode for Raid House. Open the file,
or play the hosted preview. It shares the Raid House universe, none of the multiplayer plumbing.

- **8v8, attackers vs defenders.** You plus a squad of bots against a defending team.
- **Two-minute prep.** Defenders spawn beside the site and barricade doors before the assault.
  When the assault clock runs out, defenders win. Intel secured by attackers ends it the other way.
- **Real guns only.** 30 weapons across rifles, SMGs, shotguns, DMRs, snipers, LMGs and pistols,
  including the **M14 EBR**. No ray guns, RPGs, grenade launchers, flamethrowers or oddities.
- **Three hits, centre mass.** Damage is tuned for a 100 HP model, with distance falloff.
- **Darkness you can cut.** Flashlight cones are raycast against geometry and stop dead at walls.
  If you are on the first floor you cannot see the second floor at all.
- **Slow, deliberate movement.** No jump, sprint barely helps, and there is no spam-jump tech.
- **Advanced feedback.** Occluded muzzle bloom, volumetric-ish smoke, hot sparks on metal,
  dust on concrete, glass shards, blood, tracers per weapon, screen kick per calibre.
- **Glass, ladders, rain, lightning.** Windows break and can be boarded. Ladders link floors.
  Rain and thunder are synthesised, quiet enough to keep footsteps readable.
- **10 recon outfits.** NVG on the face, gas masks, wet-weather gear for the flooded map.
- **Loadout every fifth round.** Quick grid, class filters, four slots: primary, secondary,
  melee, throwable.
- **Cosmetics exist, but not here.** Skins, blueprints, tracers, kill effects and the
  AUG Winter Rime / Key series / Shadow Wildcat collection are viewable in the Armory and
  forced **off** inside 8v8.

### Maps

| Map | What it is |
| --- | --- |
| **Sable House** | Rain-soaked two-storey compound. Glass galleries, interior doors to barricade, ladders to the upper floor, yard cover. |
| **Flood Escape** | The whole site under black water. Everyone swims, suits soak through, weapons handle worse, and the name is a lie — nobody escapes. |

### Controls

| Key | Action |
| --- | --- |
| `WASD` | Move (slow, no jump) |
| `Mouse` | Aim / fire, hold right mouse to tighten spread |
| `1` `2` `3` `4` | Primary · secondary · melee · throwable |
| `R` | Reload |
| `F` | Flashlight |
| `G` | Cook throwable (2 s cook blows up in your hand) |
| `V` | Melee swing |
| `E` | Revive, barricade, breach, climb, secure intel |
| `Shift` | Barely faster — no sprint meta |

### Bots

Your squad of three sticks with you or drifts, depending on the doctrine picked on the menu.
Bots path with A*, take cover angles, reload, revive downed teammates and pull toward allies
when they are hurt. Defenders walk their barricade route during prep.

---

## What's new in 2.80

### Cosmetic bundles (Market > Bundles)

- **Grim Reaper Set** — full-body Reaper outfit, hats, charms, two kill effects, three banners
  with kill transitions, wrap, and the Soul Whisper SMG.
- **Thunderstorm** — Stormcaller outfit, Tempest Crown, Storm Orb, Thunderstorm kill effect and
  banner, plus Stormbreaker AWM and Stormfront AK-47 blueprints and a Storm Saber skin for the Katana.
- **Void Walker Pack** — Void Walker outfit, Void Plate, two kill effects, plus Void Rift AK-47 and
  Event Horizon Peacekeeper blueprints and a Voidfang skin for the Karambit.
- Nine more themed bundles. Every bundle has an **Equip all** button.

### Weapons

- **Soul Harvest** blueprints for the AK-47, Peacekeeper and Reaper Scythe, with their own wraps,
  tracers, muzzle flashes and sounds.
- **Soul Whisper SMG** — about 25 shots per second, 24 damage, 30-round magazine, 0.9 s reload.
- **Peacekeeper** — hold right click for 900 RPM full auto (works on the Soul Harvest and Event
  Horizon blueprints too).
- **Scythe dash** — aim steeply up or down and press `X` to dash straight up or down.
- **Inspect animations** — press `T` to inspect any gun, with custom ones for Soul Harvest weapons.
- **Hit effects** — soul, lightning and black-hole effects when a bullet or blade connects.

### Map: Skyfall Towers

A daytime map with two towers high above a sea of clouds. Falling off the edge kills you. Ride the
zipline (press `E` near the cable post) between the rooftops, or fight through the tunnel underneath.
Bots stay on their roofs and use the zipline and tunnel.

### Controls added in 2.80

| Key | Action |
| --- | --- |
| `T` | Inspect weapon |
| `E` (near zipline post) | Grab or drop the zipline |
| Right click (Peacekeeper) | 900 RPM full auto |
| `X` (scythe, aiming up/down) | Vertical dash |

---

## How to run

**Raid House:** fill this in with however you load the game (paste into the console, run as a
userscript, or include it from an HTML page).

**BLACKOUT:** open `blackout/BLACKOUT.html` directly in a browser — no build step, no server,
no network calls. The hosted preview runs the same file.

## Versions

Version numbers live in Git tags and GitHub releases, not in the file name.

## License

Add a `LICENSE` file (MIT is a common choice) or state "all rights reserved".
