# The Forgotten Chapter 0.40: release notes

0.40 is the first TFC release on the current OpenRA engine, **release-20250330**. The previous
release, 0.32, ran on release-20141029. This is a release candidate (`v0.40-rc1`): nobody has
play-tested the whole port yet. Please read "Not yet tested" below.

The mod ID is still `tfc`. The 0.32 version stays available in this repository (branch
`legacy/20141029`, tag `v0.32-final-20141029`).

You need the original Tiberian Dawn game files. The game's content installer ("Manage Content" on the
main menu) can download them.

## What was kept

- **All 0.32 content.** Every actor, weapon, sprite and sound TFC added is in 0.40: the 14 new GDI
  actors, the Nod Mechanic, Elite Cadre, Special Forces trooper, headquarters and supply aircraft,
  all 27 Forgotten units and structures, all 100 weapons, the Forgotten faction in the lobby with its
  start units, the three AI bots for all three factions, the mission "Shot Down" and the map "Dead in
  Motion". (PRs #8, #10, #11, #12, #16, #18)
- **Stock units TFC never changed keep their 2014 values**: 92 stock actors were set back to their
  0.32 cost, health, armour, speed, sight, build time and so on, so they do not take the new engine's
  values. (PR #7)
- 2014 veterancy numbers, the 2014 terrain speeds and the 2014 starting-unit sets are kept. (PRs #5,
  #9, #18)
- The 0.32 Forgotten flag and TFC's main-menu look (Forgotten emblem between the Nod and GDI
  logos and a green "The Forgotten Chapter" title) are back. The lobby faction column is widened so
  "Forgotten" fits. (PR #15)

## What changed on purpose

### Modern replacements for mechanics the new engine no longer has

The 2014 engine had a few Red Alert style traits that no longer exist. Each was replaced with the
engine's current equivalent, so they behave slightly differently from 0.32:

- **Healing** (Medic, Mechanic, Forgotten Salvage) now uses heal and repair weapons. Repair only
  targets damaged friendly units.
- **Combat Engineer capture** of Forgotten buildings: the Combat Engineer walks up, enters the
  building and waits about 375 ticks, and is not used up (0.32: it captured from an adjacent cell
  with a progress bar). Ordinary engineers can only sabotage a Forgotten building, where in 0.32 they
  could capture it. Militia do not capture, as in 0.32. (PR #12)
- **Foxhole** garrisoning uses the engine's garrison attack. In 0.32 it never worked. Forgotten
  infantry can fire from it. (PR #12)
- **Heavy Tank missile jamming** uses the current jamming trait: it deflects neutral and enemy
  missiles, no longer allied ones. (PR #12)
- **Arc tower** charge-up uses the engine's Tesla attack with the 0.32 120-tick reload. (PR #12)
- **Low power** on the Forgotten radar, greenhouse and SAM site now pauses them (overlay) instead of
  switching them off. (PR #12)
- **Power-down**: a power-down button and the X hotkey were added to the sidebar; the HQ buildings,
  Eye and Temple can be powered down. (PRs #9, #15)
- Husks no longer explode. (PR #14)

### Buildings whose written power values now count (PR #21)

In 0.32 the engine ignored the `Power:` values written for these 16 buildings, so they produced and
used nothing. They now count. Positive is power produced, negative is power drawn:

| Building | Power |
|---|---|
| Solar Array | +50 |
| Advanced Solar Array | +100 |
| Forgotten Tiberium Refinery | -30 |
| Tent Barracks | -5 |
| Forgotten Salvage | -15 |
| Slab of Concrete | -10 |
| Arc tower (named "Tesla Coil") | -200 |
| Tiberium Greenhouse | -50 |
| Forgotten SAM Site | -20 |
| Tiberium farm | -20 |
| Advanced Guard Tower | -40 |
| Vulcan Turret | -20 |
| Hand of Nod | -20 |
| Tiberium Silo | -10 |
| Machine Gun Nest | 0 |
| Tiberium Fissure | 0 |

This changes balance for all three factions. Note the arc tower draws twice a Power Plant's output.

- One mission, `gdi09`, started its Nod base in low power after this change (its SAM sites stopped firing
  and its Obelisk went dark). That map now keeps the 0.32 power draw for its Tiberium Silos and Hand of Nod, so
  it plays as before. All other missions were checked in game at mission start and were not affected. (PR #28)

### Weapons that can now hit aircraft (PRs #22, #23)

- **17 weapons** listed aircraft as valid targets in 0.32 but could not actually damage one (16
  Forgotten weapons and the tower missile). They now can. Damage, range and reload are unchanged.
  Only six of the 17 are used by any unit or structure in the shipped content; the rest are defined
  but unused, as in 0.32.
- **Four Forgotten units auto-target aircraft**: the Technical, WarDozer, SMAW Launcher and Combat
  Engineer.

### Art

- **Out-of-place sprites fixed** (PR #17): 27 units and structures whose art did not match the
  Tiberian Dawn look were rescaled or recoloured so team colour shows correctly and the size fits.
  They include the Wolverine, Medic, Combat Engineer, Elite Cadre, Hijacker, Mortar, Scout,
  Technical, Heavy Tank, Forgotten SAM Site and the UH-1 Huey.
- **New WarDozer sprite** (PR #24): a new vehicle sprite with ground shadow, team colour on the hull
  and a new muzzle flash and build icon, drawn to match the stock vehicles.
- **WarDozer guns** (PR #25): both guns now aim (before, only the rear gun turned and the front gun
  fired along the hull, unlike 0.32), the recoil is shorter and the selection box fits the new sprite.

### Other

- Build queues now use the current names (`Support.*` instead of `Defence.*`).
- The maps are the ones that ship with the stock Tiberian Dawn mod of release-20250330 (in place of
  the 2014 set), plus TFC's own two.
- New packaging: Windows installers and portable zips, a macOS disk image and a Linux AppImage are
  built by the repository's workflow.
- **Sound fixes**: the Forgotten rifle sound (`SKS`) plays again; the two Forgotten rifle sound files
  are now named in lower case (`sks.wav`, `sv98.wav`) so they are found on Linux and macOS as well as
  Windows. Weapons that named a sound file that does not exist in the Tiberian Dawn game files (the
  Heal and Repair weapons, Tanya's pistol, the SEAL's P90, the mini Tesla and the Mammoth rockets)
  no longer ask for it. They were silent in 0.32 too, and the game log no longer fills with
  "missing sound" lines.

## Not yet tested

Nobody has played 0.40 through. Checks done so far were automatic (the lint passes with no errors
or warnings on all maps) and short test games of individual units.

An automated play-test on 1 December 2026 (no mouse or keyboard input; scripted and AI-only games)
found no crash and all three factions building and fighting. Click-driven play (sidebar, placement,
selection, cursors, hotkeys), missions beyond their start, sound quality, balance and the
installers remain untested. In one AI-only game the Nod AI lost its base to an early attack by
minute 6, so balance between the AIs has not been tuned.

- **"Shot Down" (`fgtn01`, the Forgotten mission)** has not been played past its start by a person.
  As in 0.32 the script has no win or lose condition.
- **Sound** and **balance** are untested. Balance in particular moves with the engine change and with
  the power and anti-air changes above.
- **AI**: results are one game per setting.
- The Windows installers, macOS disk image and Linux AppImage were built by the workflow, but no
  one has installed or run them. Only the 64-bit Windows portable zip was started, once: with no
  game files it shows the "Install Content" prompt and does not crash. The macOS image is unsigned.

## Known gaps (also present in 0.32 unless said)

- The tower missile (`TowerMissle`) does damage to aircraft but shows no explosion on an air hit.
  (New in 0.40: aircraft could not be hit at all before.)
- The UH-1 Huey (`HUEY`) is not buildable, as in 0.32: the Forgotten helipad's queue never listed it.
- The Forgotten Tiberium Refinery spawns the GDI/Nod harvester, not the Forgotten harvester, as
  in 0.32.
- The arc tower is still named "Tesla Coil" in game.
- The Forgotten interface (sidebar and buttons) is a copy of GDI's; no new interface art was drawn.
