# Stealth_Overhaul_Reworked_v5.45

Complete stealth overhaul for **STALKER Anomaly** (GAMMA-compatible).
Based on the classic addon **«Stealth 2.0.1»** (by xcvb), extended with a full package of new stealth mechanics: view range and fog, footstep noise, a new stealth HUD, silent takedowns and a redesigned detection formula.

## Features

### Core (from Stealth 2.0.1)
- Reworked NPC vision: luminosity, distance, movement velocity, carried weight, outfit/camouflage, crouching and stance all affect how well NPCs see you. The player's own factors (stance, weight, outfit, gunshots) only apply when the player is the target, so NPC-vs-NPC perception is untouched.
- Per-NPC detection meter (shown by the stealth HUD below) and a debug readout for the NPC under the crosshair (`debugx`).
- Weight-based stealth: the heavier you are, the easier you are to see.
- Camouflage values (`npc_blindness_koeff`) per outfit.
- Full MCM integration with per-option tuning.

### New mechanics (this package)
- **View range, fog and experience** (`visual_memory_manager.script`)
  - Ordinary NPCs cannot spot you beyond `view_range` (default 80 m; detection fades out between 68 and 80 m).
  - **Snipers on their post** (`camper` scheme with `sniper = true`) and NPCs carrying a **scoped weapon** (`long_sight_scoped`) keep the full 160 m. Snipers on post also detect 1.3x faster.
  - NPCs already engaged with you (fighting you, alarmed by a squadmate, or who saw you in the last minute) are not limited.
  - **Fog** follows the live weather's `fog_distance`: `1 − (d / fog_distance)^1.5` (MCM `fog`). In thick fog (150 m) a target keeps 86% at 40 m, 61% at 80 m and 28% at 120 m; on a clear day almost nothing changes. No effect underground.
  - **Rain** hides you from stalkers and mutants, whatever you wear: nothing within 10 m, up to 30% less detection from 50 m on in the heaviest rain. It only applies when they look at you, so NPC-vs-NPC perception does not change. No effect underground.
  - **Rank** (`rank_perception`): novice 0.85x, trainee 0.9x, experienced 0.95x, professional 1.0x, veteran 1.05x, expert 1.1x, master 1.15x, legend 1.2x.
  - Fog and rank apply to every stalker observer, so NPCs also lose each other in fog.
- **Footstep noise system** (`stealth_noise.script`)
  - Realistic noise radius: crouch **3 m**, walk **10 m**, run **20 m**, sprint **30 m**.
  - Noise scales with total weight, outfit `noise_k` stat, breathing (wounded / low stamina / bleeding), and is reduced by rain.
  - Artifacts alter your noise signature (e.g. `af_gravi` ×1.2, `af_fireball` ×1.3, `af_compass` ×0.75).
  - NPCs investigate noise (threat_danger logic / danger system) — subtle sounds make them curious, loud ones alert them.
  - By default **only hostile factions** investigate your noise, raise alarms and appear on the HUD — neutral and friendly NPCs ignore footsteps, item drops and gunshot noise unless attacked and made hostile.
  - Dropping items makes noise (10 m) when they actually land on the ground.
  - Stalkers controlled by a quest or another script, or told by their quest not to fight you, ignore noises and mutant alarms, so scripted scenes are not interrupted.
  - With AlifeTactics installed (`noise_handoff`, default ON), hostile footstep alerts are left to AT and the noise meter shows AT's own radius (5 m per step, sprint ×1.6, crouched movement silent, surface and rain factors).
- **Squad alarm propagation** (`visual_memory_manager.script`)
  - When an NPC spots you, nearby squad members (within 200 m) get an alarm boost (×1.6 detection, MCM `squad_alarm` and `squad_alert_dur`).
  - Hostile monsters that see you alarm the hostile stalkers around them within 150 m who see the monster or are within 30 m of it (MCM `monster_alarm` and `monster_alarm_dur`).
- **NPC muzzle flashes** (ported from *NPC's can't see through foliage 1.8.2*)
  - NPCs that fire a non-silenced weapon become highly visible for 0.2 s (×7 detection) — you can spot shooters in the dark.
  - Hitting an NPC who has not seen you reveals you to him and his whole squad for 10 s. With a silenced shot, only to the one you hit.
- **Terrain-dependent camouflage** (ported from *NPC's can't see through foliage 1.8.2*)
  - Ghillie outfits only grant their camo bonus on natural terrain (earth, dirt, grass, bush), tracked via the `actor_on_footstep` callback. Camouflage works while you stand still, 30 m or more away; it hides you better at night.
- **Dynamic campfire lighting** (`visual_memory_manager.script`, ported from *NPC's can't see through foliage 1.8.2*)
  - NPCs/monsters standing within 7 m of a burning campfire get +0.4 luminosity — targets near fires are easier to spot (no longer a static constant).
- **Stealth HUD** (`stealth_hud.script`, fed by the detection model in `stealth_ui.script`)
  - **Threat indicators:** an arc on a ring around the crosshair for every hostile NPC or monster that is noticing you, pointing towards them. The arc fills from its centre outwards as their detection rises — white (noticing) → amber (searching: alarm, investigating a noise, or after you without seeing you) → red (they see you, with a pulse when it happens). Detection below `hud_notice_min` and enemies busy fighting someone else are not shown until they see you. Up to 8 at once, most urgent first; closer threats draw stronger.
  - **Stealth panel:** status line (HIDDEN / SUSPICIOUS / SEARCHING / COMPROMISED, with hysteresis so it never flickers), a segmented **visibility** meter (how lit you are; amber while your headlamp, flashlight or weapon light is on) and a segmented **noise** meter that pulses with every footstep.
  - **Hearing marker:** a small marker under the noise meter sits at the distance of the nearest hostile. When your noise reaches it, that NPC hears you (meter turns amber; red when you are close enough for a high alert, never while crouched) — the same thresholds the noise system uses.
  - The meter follows the real detection: it adds up while an enemy has a line of sight to you and empties about half a second after it breaks, because the enemy starts again from zero. While a stalker only looks to the side it holds for up to 5 seconds: he picks up where he left off. Companions and friendly squads never appear.
  - MCM: panel on/off (`icon`), indicators on/off (`hud_indicators`), exact or rough direction (`hud_exact`), no indicators in combat (`hud_combat_hide`), detection instead of light in the upper meter (`hud_detection`), size (`hud_scale`), opacity (`hud_opacity`), threat indicator size and opacity on their own (`hud_ind_scale`, `hud_ind_opacity`), worn or clean textures (`hud_worn`), auto-hide when calm (`hud_autohide`), position (`icon_x` / `icon_y`). The noise meter can be hidden (`noise_bar`) or toggled in-game with `noise_bar_key` (default F8).
  - Correct proportions on 4:3, 16:9 and 21:9 (sizes are aspect-corrected at runtime).
- **NPC NVG system** (`stealth_nvg.script`, ported from *Stealth 2.31*)
  - Higher-rank stalkers may own NVGs (experienced/professional 20%, veteran/expert 50%, master 85%, legend 100%) — at night they show a **visible red dot** at the eye and **turn off their headlamp**.
  - NPCs that own NVGs see better at night (`nvg_sight` multiplier). Turning `npc_nvg` off also removes the dots and gives them their headlamps back.
- **Night vision & light interactions**
  - NPC night adaptation: in dark zones, NPCs coming from bright areas take a moment to adjust (×0.6 detection).
  - Your own flashlight pointed at the face of an NPC within 25 m blinds them (×0.55) and marks them as suspicious.
- **Scent system** — mutated animals track you by blood: the more you bleed, the farther they smell you (up to ~60 m).
  - **Blood trail** (`stealth_scent.script`, MCM `scent_trail`): while you bleed you leave a scent trail. A hostile mutant that comes across it follows it toward you, even after you stop bleeding: it runs on a fresh trail, walks on an old one and creeps when it gets close. Each point of the trail keeps its scent for `scent_trail_time` seconds (90 by default), less in the rain. Mutants that other scripts control (story mutants, companions, squads on the move) never follow it, and as soon as a mutant spots you the normal combat AI (and AlifeTactics, if installed) takes over.
    - **Noses by species:** dogs, pseudodogs and bloodsuckers smell the trail from 1.5× further and stay on it up to 3 minutes (1.8× at night); boars, fleshes, cats, chimeras, lurkers and giants 1× for 2 minutes; snorks, zombies, burers, controllers, karliks and fractures only 0.6× for 1 minute. Rats and tushkanos ignore it.
    - **Packs:** the squad mates within 30 m of the mutant that picks the trail up follow it, spread out behind it. At most 2 packs (or lone mutants) and 8 mutants follow it at once. When the leader finds you, the whole pack attacks.
    - **Search:** when the scent runs out (end of the trail, faded scent, water), the mutant sniffs around the last point for 8–15 s before giving up. Fresher scent puts it back on the trail.
    - **The trail changes:** deep water (0.3 m or more) washes the blood away and cuts the trail; once you stop bleeding (bandage, medkit, the wound closes), the trail already left smells 40% less. A hungry mutant may leave the trail for a corpse that died less than 5 minutes ago and eat for a while (not snorks, zombies, burers or controllers, and not when you are close).
    - **Warning:** a short message when something picks up your trail (MCM `scent_trail_warn`, at most once a minute) and the mutant growls (MCM `scent_trail_sound`).
    - The trail is kept in the save game (same level only).
  - **Visible blood** (`stealth_blood.script`, MCM `blood_decals`, Modded Exes): standing still while bleeding, a pool of blood grows under you; stepping in blood (your pool or a fresh corpse's) leaves bloody footprints for a few steps, the last ones fainter. The footprints also leave a faint scent, so walking through blood gives you away even when you are not bleeding. The decals last as long as the scent. Without the Modded Exes nothing is drawn and the scent trail works the same.
  - Works alongside visual blood mods such as *Dynamic Player Blood Trail*: the trail comes from how much you bleed, not from the decals on the ground, and the drops are left to that mod (they are not drawn twice).
- **Community perception** — factions perceive you differently: Military 1.3, Mercenaries / Monolith / Sin 1.2, Duty / Freedom 1.1, loners 1.0, Bandits 0.95, Renegades 0.9, Ecologists 0.85.
- **Silent takedowns** (`stealth_takedown.script`)
  - Crouch, knife equipped, sneak behind an NPC who hasn't noticed you → the next knife swing is a silent kill. If it fails because he may see you or is on alert, a message tells you.
  - Kills fire the same callbacks as *Stealth Kill Detection Fix* (`npc_on_death_callback` with the weapon as killer so NPCs don't aggro, plus `npc_on_silent_kill_callback` and the `silent_kills` statistic) — quests, loot and stats see your silent kills. Safe `pcall` guards make this a no-op if the fix isn't installed.
  - Hide bodies: crouch next to a body, face it and **hold the hide key** (MCM `hide_corpse_key`, default F6) for 3 s; the progress shows at the bottom of the screen and a hostile stalker that sees you interrupts it. The body stays where it is and can still be looted: drag it somewhere dark first with the use key. NPCs ignore a hidden body until one walks right up to it (3 m) or lights it with a torch (15 m), or until the body is moved from where it was hidden. The hidden state and the hiding spot survive save/load.
- **Hostile squads and truces** (`stealth_blame.script`)
  - **Blamed for a body:** a neutral stalker who is investigating the body of someone from his own faction and sees you, the killer, turns his whole squad hostile. Hide the body or stay out of sight to avoid it. Traders, quest characters and companions never turn.
  - **Attacking a neutral:** as in vanilla, shooting a neutral (or someone of your own faction) turns every squad of his faction in that camp hostile. It is no longer always permanent.
  - **Truce:** put your weapon away and stay out of a squad's sight, and your previous relations with each member come back:
    - Squads that blamed you for a body or only witnessed the attack: 30 s.
    - A squad with someone wounded by you or a companion: 90 s. Every new hit starts the time again.
    - A squad that has lost someone to you or a companion: never.
    - Each squad forgives you only once.
  - Enemy factions and hostility from quests are not affected. It works the same with AlifeTactics.
- **Whole-camp weapon warnings** (`stealth_meet.script`, MCM `squad_weapon_warn`)
  - In vanilla only squad leaders tell you to put your weapon away. With this option every neutral NPC near you does, with one voice per campfire, and up close they keep aiming at you instead of turning away. Turn it off for the vanilla behaviour.
- **Compatibility check** (`stealth_compat.script`)
  - A few seconds after a save loads, it checks that every script and text of the mod is its own and that the original Stealth Overhaul is not active. Problems are shown on screen with the fix and logged.
- **Danger system refinement** (`xr_danger.script`)
  - Dangers caused by the player have their own reaction distances and durations.
  - Hidden corpses no longer trigger danger events.

## Requirements

- STALKER Anomaly 1.5.2 or 1.5.3 (works with GAMMA)
- **[Modded Exes](https://github.com/themrdemonized/xray-monolith)** (required: the `mod_*.ltx` DLTX patches and the `game_object_on_net_spawn/destroy` callbacks need them)
- **[MCM](https://www.moddb.com/mods/stalker-anomaly/addons/mod-configuration-menu)** (optional but recommended — without it the defaults in `stealth_mcm.script` are used)
- Optional, detected automatically: **AlifeTactics 1.3.0** and **xlibs 1.10.1** (see [Compatibility](#compatibility))

## Installation

1. **With Mod Organizer 2 (recommended):** install the archive. The installer asks three questions:

   | Question | What it changes |
   |---|---|
   | Anomaly or GAMMA | How far away stalkers react to gunshots, fights and bodies. With GAMMA, its own distances are used, and those of gunshots and fights shrink in the rain. |
   | Weather mod: Atmospherics 2.69, Melancholy Weathers or another | How much rain counts as heavy rain. Rain is lighter on average in Melancholy Weathers, so with its option it counts about 40% more, up to the same maximum. |
   | Alife mods by Damian Sirbu | A message in the game tells you if AlifeTactics or xlibs is not running. The mod works with them whatever you answer: it detects them on its own. |

   When you update, choose **Replace** and answer again: MO2 does not remember the answers. Install the mod again too if you change your weather mod.

   **Without MO2:** copy the `gamedata` folder into your Anomaly root directory (overwrite when asked). Then copy the `gamedata` folder of each option you need on top: `options/gamma`, `options/atmospherics` or `options/melancholy`, and `options/alifetactics` or `options/alife_without_tactics`.
2. If you use GAMMA: **disable the original "Stealth Overhaul - xcvb" (Stealth 2.0.1) in MO2**: this mod replaces it, and GAMMA ships it enabled. Its light gem would draw on top of the new HUD, and its full copies of `m_stalker.ltx`, `m_stalker_zombied.ltx` and `xr_danger.ltx` are superseded by this mod's DLTX patches.
3. Check the [incompatible mods and load order](#incompatible-mods-and-load-order) below. In MO2's mod list, the mod **lower** in the list has the **higher** priority and wins; Stealth Overhaul Reworked must win over every mod listed there.
4. Launch the game — the mod is configured by default with all new mechanics **enabled**.

> A few seconds after loading a save, the mod checks its own files. If another mod replaces one of its scripts or texts, the original Stealth Overhaul is still active, or a mod you chose in the installer is not running, a message on screen names the problem and how to fix it (also written to `stealth_overhaul.log` if `Logging` is on). No message means everything is in place.

## Configuration (MCM)

`Options → Mod Configuration Menu → Stealth`

| Option | Default | Description |
|---|---|---|
| `balance` | Normal | Balance preset: Easy, Normal or Hard (values below) |
| `custom_balance` | OFF | On: the balance sliders are shown and decide instead of the preset |
| `long_sight_scoped` | ON | NPCs carrying a scoped weapon see as far as snipers |
| `fog` | ON | Weather fog limits NPC vision, following the live fog distance |
| `rank_perception` | ON | Experienced NPCs notice you sooner (novice 0.85x … legend 1.2x) |
| `icon` | ON | Show the stealth panel (status, visibility and noise meters) |
| `hud_indicators` | ON | Directional threat indicators around the crosshair |
| `hud_exact` | ON | One arc per enemy, with a triangle that marks exactly where he is. Off: one wide arc per direction, so you only know roughly where the threat is |
| `hud_combat_hide` | OFF | Fade the threat indicators out 3 s after you are COMPROMISED, while an enemy still sees you |
| `hud_detection` | OFF | The upper meter of the panel shows the strongest detection instead of how lit you are |
| `hud_notice_min` | 15 % | Weakest detection the HUD shows, for the white arc and SUSPICIOUS (5–90 %). Display only |
| `hud_scale` | 1.0 | HUD size (0.6–1.6) |
| `hud_opacity` | 0.9 | HUD opacity (0.3–1) |
| `hud_ind_scale` | 0.8 | Threat indicator size, on top of `hud_scale` (0.5–1.5); smaller also brings them closer to the crosshair |
| `hud_ind_opacity` | 0.7 | Threat indicator opacity, on top of `hud_opacity` (0.2–1) |
| `hud_worn` | ON | Worn, scratched HUD textures; off for clean shapes |
| `hud_autohide` | OFF | Fade the panel out while you are hidden and no hostile is within 60 m |
| `icon_x` | 840 | Panel X position (left edge, 0–1000) |
| `icon_y` | 650 | Panel Y position (top edge, 0–768) |
| `npc_flash` | OFF | NPCs that see another NPC's active flashlight from afar get a brief vision boost. Adds immersion; off by default due to potential FPS impact on dense maps |
| `michiko_patch` | OFF | Alternative (harsher) night-time luminosity curve |
| `debugx` | OFF | Debug printing for the target NPC under your crosshair |
| `logging` | OFF | Write the dedicated log file (`logs/stealth_overhaul.log`). Turn it on when you report a problem |
| `log_stats` | OFF | Periodic STATS telemetry block in the log (see *Diagnostic log* below) |
| `log_stats_interval` | 60 | Seconds between two STATS blocks (30–600) |
| `noise` | ON | Enable the footstep noise system |
| `noise_bar` | ON | Show the blue noise-level bar under the HUD icon (hide it without disabling the noise system) |
| `noise_bar_key` | F8 | Hotkey to toggle the noise bar in-game (0 = unbound, set in MCM) |
| `noise_handoff` | ON | Delegate hostile footstep alerts to AlifeTactics when installed (no double alerting); the noise meter then shows AT's radius |
| `scent` | ON | Mutants smell your blood |
| `scent_trail` | ON | Hostile mutants follow your blood trail (needs `scent`) |
| `scent_trail_warn` | ON | Message when a mutant or a pack picks up your blood trail (at most once a minute) |
| `scent_trail_sound` | ON | The mutant that picks up your trail growls |
| `blood_decals` | ON | Blood pools and bloody footprints (needs the Modded Exes) |
| `glare` | ON | Flashlight blindness / backlight glare |
| `adaptation` | ON | NPC eyes adapt between light and dark zones |
| `community` | ON | Faction-specific perception |
| `npc_nvg` | ON | Some higher-rank stalkers own NVGs: they see better at night, switch their headlamp off and show a dot at the eyes. Off: none of the three |
| `takedown` | ON | Enable silent knife takedowns |
| `hide_corpse` | ON | Enable body hiding (crouch, face the body, hold the hide key 3 s). Turned off, hidden bodies count as normal ones again; turned back on, they are hidden again |
| `hide_corpse_key` | F6 | Key to hold to hide a body (0 = unbound, set in MCM) |
| `squad_weapon_warn` | ON | Every neutral squad member near you tells you to put your weapon away, not only the leader (vanilla). One voice per campfire, whatever their squad; up close they keep aiming at you instead of turning away |
| `squad_alarm` | ON | When a stalker spots you, squadmates within 200 m notice you faster for a few seconds |
| `monster_alarm` | ON | Hostile mutants that spot you alarm the stalkers within 150 m who see them or are within 30 m of them |
| `at_disclosure_gate` | ON | When AlifeTactics is installed: squadmates only learn your position after an attack if they see you or are already fighting you (no "magic" squad-wide reveal) |

**Balance values.** The preset decides them; to change one, turn on `custom_balance`. The sight, memory, night-vision and alarm values apply only when you are the target, so they do not change how NPCs detect each other.

| Slider | Easy | Normal | Hard | Description |
|---|---|---|---|---|
| `notice_time_free` | 1.5 | 1.0 | 0.7 | Time unaware stalkers need to notice you (0.25–4; 2 = twice as long) |
| `notice_time_alert` | 1.5 | 1.0 | 0.7 | Time alerted stalkers need to notice you (0.25–4). At the same value they are always faster than unaware ones |
| `notice_time_mutant` | 1.5 | 1.0 | 0.7 | Time mutants need to notice you by sight (0.25–4) |
| `memory` | 0.5 | 1.0 | 2.0 | How long NPCs remember you after losing sight (0.1–3) |
| `view_range` | 60 | 80 | 110 | Metres: beyond this only snipers on post and scoped weapons can spot you (40–160) |
| `night_light` | 2.25 | 2.25 | 2.25 | How well NPCs and mutants see you at night (1–4; lower = darker nights for them). Without NVGs, the same light is never brighter for them than by day. No effect with `michiko_patch` |
| `nvg_sight` | 1.1 | 1.3 | 1.6 | Night-vision multiplier for NPCs that own NVGs (1–3; needs `npc_nvg`) |
| `movement` | 1.0 | 1.0 | 1.0 | How much your speed gives you away (0–3; 0 = moving makes no difference) |
| `weight` | 0.8 | 1.0 | 1.25 | How much worn armour and carried weight give you away, up close (0.1–3) |
| `crouch` | 0.4 | 0.4 | 0.4 | Detection multiplier while crouched (lower = hides you better) |
| `low_crouch` | 0.25 | 0.25 | 0.25 | Detection multiplier while crouched + slow movement |
| `noise_scale` | 0.75 | 1.0 | 1.3 | Global noise radius multiplier (0.5–3). No effect on footsteps while AlifeTactics handles them |
| `scent_trail_time` | 60 s | 90 s | 150 s | How long each point of the blood trail keeps its scent (30–300, shorter in the rain) |
| `squad_alert_dur` | 2 s | 3 s | 6 s | Duration of the squad alarm (0.5–10 s; needs `squad_alarm`) |
| `monster_alarm_dur` | 2 s | 4 s | 8 s | Duration of the mutant alarm (0.5–10 s; needs `monster_alarm`) |
| `mutant_sound_dist` | 30 m | 30 m | 30 m | NPCs go on alert when they hear a hostile mutant within this distance (0 = never, 70 = no extra limit) |
| `mutant_sound_time` | 20 s | 20 s | 20 s | How long they stay on alert after its last sound (5–75, 75 = no extra limit) |

## Files

```
gamedata/scripts/
├── stealth_log.script           Dedicated log file (logs/stealth_overhaul.log)
├── stealth_noise.script          Noise system, NPC registry, suspicion, squad/monster alerts
├── stealth_ui.script             Detection model for the HUD (stalker + monster threats, status), monster alert
├── stealth_hud.script            HUD: threat indicators + stealth panel
├── stealth_takedown.script       Silent kills, corpse hiding
├── stealth_blame.script          Squads that turn on you (a body, an attack on a neutral), and their truce
├── stealth_meet.script           Optional: whole neutral squads react to a drawn weapon (wraps xr_meet.init_meet)
├── stealth_nvg.script            NPC NVG system (rank-gated, eye dot particle, headlamp off)
├── stealth_scent.script          Blood trail: records where you bled, hostile mutants (and their packs) follow it
├── stealth_blood.script          Visible blood: pools where you stand bleeding, bloody footprints
├── stealth_compat.script         Load-time check: replaced scripts/texts, original addon still active
├── camp_lum.script               Safety stub: keeps older visual_memory_manager copies (Atmospherics, Stealth Crash Fix) from crashing
├── visual_memory_manager.script  Core detection formula (overrides Stealth 2.0.1), campfire lighting
├── trans_outfit.script           Empty stub for `timer_trans` (bind_stalker compatibility)
├── xr_danger.script              Danger system, actor-related dangers
├── xr_combat_ignore.script       Peaceful NPC protection, early distance optimization
├── stealth_util.script           Shared helpers (safe alive check, hostility check, how hard it rains)
├── stealth_setup_weather.script  Weather mod chosen in the installer
├── stealth_setup_alife.script    Alife mods chosen in the installer
└── stealth_mcm.script            MCM options

gamedata/configs/
├── ai_tweaks/mod_xr_danger_stealth.ltx          DLTX patch for danger inertion/ignore values
├── mod_system_stalker_stealth.ltx               DLTX system patch for stalker vision parameters
├── mod_system_stalker_zombied_stealth.ltx       DLTX system patch for zombied vision parameters
├── mod_system_stealth_blood.ltx                 Decal sections for blood pools and footprints
├── ui/ui_stealth_hud.xml                        HUD element templates (sizes/positions set by script)
└── text/eng+rus+spa/ui_st_stealth.xml           Localized strings

gamedata/particles/stealth_nvg/
├── nvg_dot_green.pe   NVG eye dot — allies (green)
├── nvg_dot_yellow.pe  NVG eye dot — neutrals (yellow)
└── nvg_dot_red.pe     NVG eye dot — enemies (red)
gamedata/textures/ui/stealth_hud/               HUD textures (threat arc atlas, panel, meters, icons)
gamedata/textures/wm/wm_blood_stealth_*.dds     Blood pool and bloody footprint decals (from xcvb's *Blood pools with trails and steps*)
```

## Compatibility

### Incompatible mods and load order

The mod checks this at load time and warns you on screen (see Installation), but it is better to set it up first.

**Disable these:**

| Mod | Why |
|---|---|
| **Stealth Overhaul – xcvb** (Stealth 2.0.1 / 2.31; GAMMA's *45- Stealth Overhaul - xcvb*, enabled by default) | This mod replaces it. Its light gem draws on top of the new HUD and its scripts fight this mod's. |
| **G.A.M.M.A. Stealth Crash Fix** | A fix for the original addon's `visual_memory_manager.script`, not needed here: it would replace this mod's vision. |
| **RE:DONE Combat AI v3.0** and any other mod that **requires "Stealth 2.31"** | Built on the old Stealth: replaces `visual_memory_manager`, `stealth_mcm`, `stealth_nvg`, `xr_danger`, `xr_combat_ignore` and the `ui_st_stealth.xml` texts. |

**Keep these, but below them in the MO2 list (Stealth Overhaul Reworked must have the higher priority):**

| Mod | Shared file | If it wins |
|---|---|---|
| *290- Atmospherics Shaders Weathers and Reshade* (Hippobot, GAMMA) | `visual_memory_manager.script` | This mod's whole vision system is replaced by an old one. Before v5.37, with the original addon disabled, loading a save crashed with `visual_memory_manager.script:54: attempt to index global 'camp_lum' (a nil value)`. |
| *NPC's can't see through foliage 1.8.2 DLTX* | `visual_memory_manager.script` | Same. The foliage blocking itself works through DLTX configs and keeps working. |
| *G.A.M.M.A. AI Rework* | `xr_danger.script` | Hidden corpses, noise investigations and AT integration stop working. |
| *Anti-Lag for GAMMA*, older versions only (v0.37 shipped this file; v0.58 no longer does) | `xr_combat_ignore.script` | Peaceful-NPC protection is lost (its optimization is already built in here). |
| Translation packs: *228- Russian Localization*, *287- G.A.M.M.A. Massive Text Overhaul*, *343- G.A.M.M.A. Traducción Española* | `ui_st_stealth.xml` | The newer MCM options show raw names (`ui_mcm_stealth_...`). |

Compatible with the GAMMA Alife pack (updated for **AlifeTactics 1.3.0** and **xlibs 1.10.1**). Note that this mod overrides four vanilla scripts (`xr_danger`, `xr_combat_ignore`, `visual_memory_manager`, `trans_outfit`); other mods shipping those files conflict in MO2 (see the tables above).

- **xlibs 1.10.1** — the squad disclosure gate wraps `xcombat.show_enemy` (xlibs 1.10+) and, on older xlibs, `xcombat.disclose_enemy`. Takedowns also use `xcreature.is_companion` / `xcreature.is_unscriptable` when xlibs is present.
- **AlifeTactics 1.3.0** — AT replaces `xr_danger`'s functions at runtime, so with AT the danger scheme is AT's; this mod's footstep/monster/item-drop investigations stamp AT's graded dangers (`faint` = standing look, `solid` = walk over and investigate) instead of forcing `state_mgr` states, and `mod_xr_danger_stealth.ltx` uses the same danger-row mapping as AT's `mod_xr_danger_at.ltx`. `is_enemy()` runs `on_enemy_eval` before the actor's night/rain range limit, so AT's sound-memory window keeps working. AT 1.3.0 no longer ships `at_disclosure`; the gate below is kept for xlibs callers.
- **AlifePlus 1.8.9** — no interaction (NPC lifecycle management; this mod's ID-based registry and periodic 15 s memory purge tolerate its spawn/despawn churn).
- **AlifeBalance 1.1.5** — no interaction (smart/squad balance only).
- **AlifeGuard 1.4.0** — no interaction (NPC guarding/sanitizer).
- **AlifeTactics, details:**
  - **Hidden corpses** never trigger danger until an NPC finds them, even under AT: the suppression lives in a global `npc_on_eval_danger` subscriber (`stealth_takedown.script`) that fires under vanilla, this mod's, or AT's danger evaluator.
  - **Blamed for a body** (`stealth_blame.script`): AT has its own copy of the vanilla accusation, with the same flaw. This mod checks first, so the squad turns hostile and can calm down under AT too.
  - **Footstep noise**: when AT's movement-noise is enabled (MCM `noise_handoff`, default ON), stalker footstep alerting is delegated to AT (`at_sound.script`), avoiding duplicate stamping; this mod keeps its HUD noise bar (showing AT's footstep radius), item-drop noise and monster alarms.
  - **Squad disclosure gate** (`stealth_noise.script`, MCM `at_disclosure_gate`, default ON): actor disclosures through xlibs only go through when the NPC can actually see the actor or is already fighting him. NPC-vs-NPC disclosures pass through untouched.
  - AT's knife-miss alert and this mod's takedown coexist: a takedown kills the target, so AT finds no living target to alert.
- **Useful Idiots** (GAMMA's *450- Useful Idiots*) — replaces `xr_combat_ignore.is_enemy` at runtime. Its unlocalizer (`unlocalizer_idiots.ltx`) also makes some of `xr_danger`'s local functions public, and it then replaces `is_danger` and `get_danger_time`.
  - Combat range and enemy memory therefore follow Useful Idiots' rules (`mod_xr_combat_ignore_z_idiots.ltx`: 108 m against stalkers, 84 m against monsters, shorter at night and in rain; unseen enemies are forgotten after 90 s or beyond 160 m).
  - Two rules of this mod live in the function it replaces, so they do not apply with it: the 30 m limit of companions in stealth mode and the 100 m around an emission shelter. The other stealth rules are unaffected. Hidden corpses, service NPCs and safe zones are checked in this mod's danger evaluator before `is_danger` is called, and Useful Idiots does not touch that evaluator. When you are seen is still decided by this mod's vision system.
- **EFT Health System** — it keeps the player's bleeding in its own system. This mod reads it from there: a light bleeding counts as 0.3, two or more as 0.6 and a heavy one as 1.
- **Universal Tactical Light Framework** — its weapon lights count as your flashlight.
- **GAMMA Anti-Stutter** (third-party) — replaces `stealth_log.log`, `info`, `debug` and `warn` with empty functions. Since v5.41 this mod puts them back (see the log section). Its other fixes do not affect this mod.
- **Anti-Lag for GAMMA**
  - **v0.58:** compatible in any load order. It ships none of this mod's files.
    - Its optimized copies of other GAMMA scripts were checked: sniper posts, companions, campfires, night mutants, emission shelters and some NPC logic. None of them affects the stealth systems.
    - Night-mutant packs can follow the blood trail like any other pack.
  - **Older versions (v0.37):** shipped their own `xr_combat_ignore.script`. Its early distance exit is already built into this mod's copy (since v5.19), so place **Stealth Overhaul Reworked** below (higher priority than) **Anti-Lag for GAMMA**.

## Diagnostic log (`appdata/logs/stealth_overhaul.log`)

Every line carries the real date/time, the seconds since the session started and the in-game time:

```
[2026-12-08 22:33:44] + 585.3 [g 16:31] [VISION  ] Player spotted by Vityukha Major (ID 38152, bandit, novice) at 42.2 m after 0.2 s of rising meter | light 12.31, velocity 3.19, dist 0.76, ..., rank novice 0.85, fog 0.98, ..., sight in range, memory 0.0, marked no, rate 1.65 | step 7.70/threshold 20
```

In a "Player spotted" line, `sight` is the view-range rule that applied (`in range`, `normal`, `sniper`, `scope` or `engaged`), `rank` and `fog` are those multipliers, `marked yes (hit unseen)` means the NPC was hit by you unseen (it then finds you at once, hence steps around 100000), and `rate` is the frame-rate correction.

- **Session header:** mod, Anomaly, Modded Exes build, MCM, xlibs and AlifeTactics versions; level, renderer, weather, outfit; every MCM option value.
- **Events:** compatibility check result, first sighting of the player (with every detection factor and how long the meter rose), squad/monster alarms, unseen hits, takedowns (and **why a swing was refused**: `sees_actor`, `in_combat`, `facing_actor`, `bad_aim`, `protected`, `not_crouched`...), hidden corpses, eye state changes, MCM changes.
- **STATS block** (every `log_stats_interval` s): FPS (average, worst second, longest frame), player state (time crouched/moving/sprinting, average light, noise radius), vision-hook telemetry (calls per second, sampled cost in µs, `time_delta` and `time_delta/time_quant`, average/max step, detection-meter peak) and every event counter.
- **Session end:** totals for the whole session when the actor is destroyed (quit, load, level change).
- **Errors:** a Lua error in a stealth callback is written with its traceback (also mirrored to the engine log) and no longer breaks the callback chain.
- The file is moved to `stealth_overhaul.old.log` when it grows past 4 MB. With `debugx` on, per-NPC footstep alerts, script-danger stamps and NVG rolls are also logged.
- If another mod replaces the logging functions with empty ones (*GAMMA Anti-Stutter* does), they are put back after loading and the log says so once (`COMPAT`).

The log and the STATS block are off by default. When reporting a problem, turn on `Logging` and the STATS option in MCM, reproduce the problem, and attach `stealth_overhaul.log` together with the engine log (`xray_<user>.log`).

## Balance tuning tips

- **Too hard to sneak?** Choose the Easy preset, or disable `npc_nvg` / `community` in MCM. For finer control turn on `custom_balance`, then raise the "Time to notice" options or lower `night_light`, `noise_scale` or the `crouch` values.
- **Too easy?** Choose the Hard preset, or turn on `custom_balance`, lower the "Time to notice" options, set `noise_scale` to 1.5–2 or raise the `crouch` values.
- Outfit noise stats are read from the `noise_k` line in the outfit section (add it to any outfit to make it quieter/louder).

## Changelog

### 2026-12-30 — v5.45: Patch Notes

This update adds three display options to the stealth HUD, makes bleeding count with EFT Health System, and rewards silenced weapons.

#### HUD & Interface
- Added "Show detection instead of light". The upper meter of the stealth panel then shows how far the enemy who notices you most has detected you, instead of how lit you are. Off by default.
- Added "Exact direction of threats". Turn it off to see one wide arc per direction instead of one arc per enemy, so you only know roughly where the threat is. On by default.
- Added "Hide threat indicators in combat". The arcs fade out 3 seconds after you are COMPROMISED while an enemy still sees you, and return as soon as the status changes. Off by default.
- Fixed a delay of about one second before a more dangerous enemy replaced another one on a full HUD (more than 8 enemies). The change now takes about 0.1 seconds.
- Fixed the stealth panel being off for new players on GAMMA. **If you already had this mod on GAMMA and the panel is hidden, turn on "Stealth panel" in MCM.**
- Added a message when a silent takedown fails and you can do something about it: strike from behind and unseen, or wait because the target is on alert.
- Increased the time the messages about hostile squads stay on screen, so you can read how to earn a truce: from 10 to 16 seconds after an attack, and from 8 to 12 seconds when you are blamed for a body.

#### Gameplay
- Fixed bleeding having no effect with *EFT Health System*. Mutants now smell your blood and follow your trail, you leave blood pools, and your breathing makes more noise. Previously, none of this happened with that mod, so bleeding is now more dangerous.
  - One light bleeding: mutants smell you within 32 m and your footsteps carry 30% farther.
  - Two or more light bleedings: 44 m and 60% farther.
  - A heavy bleeding: 60 m and twice as far.
  - AlifeTactics keeps its own footstep noise: with it, bleeding does not make your footsteps louder.
- Silenced shots no longer give you away to the whole squad. If you hit a stalker who has not seen you, only he finds you at once; the others have to notice you or find the body. Previously, his whole squad found you at once, as they still do with unsilenced shots and explosives.
- The weapon lights of *Universal Tactical Light Framework* now count as your flashlight: they make you easier to see, can dazzle a stalker who faces you within 25 m, and turn the visibility meter amber. Previously, only the headlamp and the handheld flashlight did.

#### Settings
- Changed the default key to hide a body from K to F6. In GAMMA, K also opens the skills window when you release it.
  - If you were using K for both, your key changes to F6. Any other key you had chosen stays the same.

#### Compatibility
- Fixed AlifeTactics not being recognised when another mod, such as *Arena Reforged*, extends its danger reactions. Quiet noises now make stalkers look towards the sound, as they should. Previously, both mods gave them orders at the same time.

#### Diagnostics
- Fixed the diagnostic log growing without limit. When it exceeds 4 MB, it now moves to a backup file at the start of the session. Previously, it never did.

#### Credits
- Special thanks to Expand for the AlifeTactics and diagnostic log fixes.

### 2026-12-24 — v5.44: Patch Notes

This update adds an installer and difficulty presets, makes nights darker for your enemies, gives the bodies you leave behind real consequences, and fixes camouflage and the detection meter.

#### Installation
- Added an installer for Mod Organizer 2. It asks about your game, your weather mod and your Alife mods. Choose again each time you update: MO2 does not remember your answers.
  - **Anomaly or GAMMA:** with GAMMA, stalkers now react to gunshots, fights and bodies at GAMMA's own distances, and those of gunshots and fights shrink in the rain. For example, enemies react to your gunshots from up to 75 m, 50 m in the rain and 30 m in heavy rain. Previously, it was 200 m (94 m with AlifeTactics) in any weather. With Anomaly, nothing changes.
  - **Weather mod:** Atmospherics 2.69, Melancholy Weathers or another. Rain is lighter on average in Melancholy Weathers, so there it now counts about 40% more, up to the same maximum, when it hides you, covers your footsteps and washes away your scent. AlifeTactics keeps its own rain rules for footsteps.
  - **Alife mods by Damian Sirbu:** if you use AlifeTactics or xlibs, a message in the game tells you when they are not running.

#### Gameplay
- Reduced how well NPCs and mutants see you at night (21:00 to 4:00). Night brightness is now 2.25 instead of 3.5, so they usually need two to three times longer to notice you at night. Daytime detection is unchanged.
- Fixed an issue where the same light made you easier to see at night than by day.
- Rain now makes you harder to see for stalkers and mutants, whatever you wear: up to 30% less detection from 50 m on in the heaviest rain, and no effect within 10 m. Previously, rain only affected your noise, your scent and your camouflage.
- Fixed camouflage hiding you worse at night instead of better. Rain no longer affects it.
- Fixed the ghillie suit camouflaging you on any surface. It now works only on natural ground: earth, grass and bushes.
- Fixed asphalt counting as quiet ground. Your footsteps on it now carry 1.5 times farther, the same as on concrete. AlifeTactics keeps its own surface rules.

#### HUD & Interface
- Changed the detection meter to match the real detection. It fills steadily while an enemy has a line of sight to you and empties about half a second after you break it. If a stalker only looks to the side, it holds for up to 5 seconds. Previously, it faded while the enemy was still noticing you, so you could be spotted before it was full.
- Fixed older saves undoing your last choice with the noise meter hotkey. With MCM, the meter now stays on or off as you left it.
- Added Spanish and Russian translations for the "Silent takedown" message.

#### AI
- Fixed neutral squads almost never reacting when they caught the killer. If a stalker investigating the body of someone from his own faction sees you and you killed him, his squad now turns hostile. Previously, they stayed neutral in nearly every case. Traders, quest characters and companions never turn.
- Added truces with neutral squads you have turned against you, and with squads of your own faction. Put your weapon away and stay out of their sight, and your previous relations return. Previously, attacking a neutral made every squad of his faction in that camp hostile permanently.
  - Squads that caught you after finding a body, or only witnessed the attack: 30 seconds.
  - Squads with someone wounded by you or a companion: 90 seconds. Every new hit starts the time again.
  - Squads that have lost someone to you or a companion never forgive you.
  - Each squad forgives you only once.
  - Hostility from enemy factions or quests does not change.
- Added on-screen messages when squads turn hostile, when they calm down (and how long the rest still need), when being seen starts the wait again and when a squad will not forgive you.
- Fixed noises and mutant alarms pulling stalkers away from quest scenes. Those controlled by a quest or another script, or told not to fight you, now ignore them.
- Fixed stalkers ignoring dropped items, mutant alarms and footsteps close to them when AlifeTactics is not installed. They now move and aim at where it came from for about 8 seconds. Previously, in most cases only the HUD showed the alert. Crouched steps never alert them, and those on sniper and lookout posts keep watching from there.
- Fixed stalkers sheltering from an emission ignoring you beyond 25 m from their shelter. They now attack you up to 100 m from it. Useful Idiots, included in GAMMA, keeps its own distances.
- Fixed companions in stealth mode fighting the wrong enemies. They now fight enemies within 30 m and ignore farther ones, unless those are already fighting you, and enemies treat them the same way. Previously, it was the other way around. Use the "Ignore Combat" order if you do not want them to shoot. Useful Idiots, included in GAMMA, keeps its own rules here too.
- Fixed "NPC night vision" not turning off completely. Switching it off now also removes the dots at the eyes and gives those stalkers their headlamps back.
- Limited "Memory", "Strength of NPC night vision" and the alarm durations to how enemies detect you. They no longer affect fights between NPCs.

#### Settings
- Added balance presets: Easy, Normal and Hard. Normal is the default.
  - Easy: enemies need 1.5 times longer to notice you, normal sight range drops from 80 to 60 m, your footsteps carry 25% less far, and alarms and blood trails fade sooner.
  - Hard: enemies notice you about 1.4 times faster, normal sight range rises from 80 to 110 m, your footsteps carry 30% farther, and alarms and blood trails last longer.
  - Footstep noise does not change while AlifeTactics handles it.
- Added "Custom balance", which shows the balance sliders and uses them instead of the preset.
- **If you had customized the balance sliders, turn on "Custom balance" to use your values again.** A night brightness left at the old default of 3.5 changes to 2.25.
- Changed "Normal NPC sight range" to go from 40 to 160 m. The old value 0 (no limit) becomes 160.
- Replaced the fog strength slider and the alarm ranges with on/off switches: "Fog hides you", "Squad alarm" and "Mutant alarm". The ranges are fixed at 200 m for squads and 150 m for mutants. If you had turned any of them off, it stays off.
- Removed the three armour visibility sliders. Armour keeps its default values, and "Armour and weight" now controls the overall effect.

#### Credits
- Special thanks to Expand for designing the presets, the darker nights and the fixes to camouflage, the detection meter and NPC night vision.

### 2026-12-22 — v5.43.1: Patch Notes

This update rebalances how quickly enemies notice you, giving you time to react before you are detected, and replaces three overlapping settings with clearer ones.

#### Gameplay
- Increased the time unaware stalkers need to notice you by 3.8 times.
- Increased the time alerted stalkers need to notice you by 1.5 times. They remain considerably faster than unaware stalkers.
- Reduced the time alerted stalkers keep seeing their target after losing line of sight from 1.5 to 0.5 seconds.
- Reduced the visibility penalty of medium armour and science suits from 2x to 1.5x, and of heavy armour from 4.5x to 2.5x.
- Improved the sight of NPCs with night vision devices: their night multiplier is now 1.3 instead of 1.

#### Settings
- Added "Time to notice" settings for unaware stalkers, alerted stalkers and mutants.
- Added the "Movement" setting, which controls how much your speed gives you away.
- Added the "Night brightness for NPCs" setting, which controls how well NPCs and mutants see you at night. The default keeps the previous balance.
- Added visibility settings for light, medium and heavy armour.
- Removed the "Luminosity", "Distance" and "Velocity" settings, which all had the same effect. Values saved for them no longer apply.
- Changed "Night visibility" to start at its new default. Adjust it again if you had customized it.
- Corrected the description of the "Memory" setting: the bonus is practically gone after 15–20 seconds, not 100.

#### Credits
- Special thanks to Expand for designing the new detection balance and settings.

### 2026-12-22 — v5.43: Patch Notes

This update makes the stealth HUD easier to read and reduces unnecessary NPC alerts caused by nearby mutants.

#### HUD & Interface
- Changed the red threat indicator to appear only while an enemy can see you. Enemies pursuing you without visual contact are now shown in amber.
- Enemies engaged with other targets are no longer displayed until they see you.
- Added the "Detection shown from (%)" setting, which hides weak detection. Default: 15%. Previously, indicators appeared at 3% and the SUSPICIOUS status at 12%.

#### AI
- Reduced the distance at which mutant sounds alert NPCs to 30 m, and the resulting alert to 20 seconds. Both values can be adjusted in MCM. Alerts caused by hits or gunfire are unchanged.
- Changed mutant alarms so that only hostile mutants trigger them. Stalkers now respond only if they can see the mutant or are within 30 m of it.
- Fixed an issue where NPCs could be alerted by fights between neutral parties when playing without AlifeTactics and Useful Idiots.

#### Settings
- Logging and STATS telemetry are now disabled by default. Existing saved settings are not affected. Enable both in MCM before reporting an issue.

#### Credits
- Special thanks to Expand for developing the HUD and AI changes in this update.

### 2026-12-21 — v5.42: bug fixes from a code review and gameplay adjustments

- **Flashlight glare needs the NPC's face** (`visual_memory_manager.script`).
  - Aiming your light toward an NPC blinded them and made them suspicious at any distance, even from behind. Now the NPC must be within 25 m and facing you.
- **SEARCHING (amber) is about you** (`stealth_ui.script`).
  - Any danger noticed by a hostile (a grenade, a corpse, a fight between other NPCs) used to light it. Now the danger has to come from you. The alerts of AlifeTactics are told apart by who caused them. A danger of unknown origin still counts.
- **An alarm duration of 0 turns that alarm off** (`monster_alarm_dur`, `squad_alert_dur`).
- **Monsters no longer repeat their alarm every time they lose sight of you for a moment** (`stealth_ui.script`): each monster waits 10 s between alarms.
- **An expired blood trail no longer comes back when you load a save** (`stealth_scent.script`).
  - The game keeps the saved data of the mods in one table for the whole session. When there was no trail, this mod did not write its entry, so a later save kept the trail of an earlier one. Loading it brought back a trail that had already faded, and mutants could follow it.
- **After a bandage, standing still no longer keeps your old blood fresh** (`stealth_scent.script`).
  - With bloody boots, standing on the spot where you had been bleeding renewed that trail point at full strength for as long as you stayed there, and undid the 40% weaker scent of a bandaged trail. Now only real bleeding makes the blood pool.
- **Turning body hiding off no longer leaves bodies hidden forever** (`stealth_takedown.script`).
  - With `hide_corpse` off in MCM, the hidden bodies were never checked again, but NPCs still ignored them. Now they count as normal bodies while the option is off; turning it back on hides them again.
- **The detection meter calms down at the right speed** (`stealth_ui.script`).
  - When an NPC lost sight of you, the meter could lose the same seconds twice (about 24% extra for a 1 s gap), so it dropped faster than the 2.5 s half-life. It now drops a little slower than in v5.41, as intended.
- **The diagnostic log keeps the lines written while the game loads** (`stealth_log.script`).
  - *GAMMA Anti-Stutter* silences the log functions before the mods start. They were only put back on the first update, so the first lines of each session were lost. Now they are put back at start.

### 2026-12-12 — v5.41: mutants follow blood trails, body hiding redone

- **Body hiding redone** (`stealth_takedown.script`, new MCM key `hide_corpse_key`, default K).
  - Before, the hiding never worked as described: the calls that should make the body disappear and unlootable do not exist in the engine and failed silently, so the body stayed in plain sight and NPCs simply ignored it forever. It also started on its own when you crouched to loot a body for 1.5 s, and it worked in front of enemies.
  - Now you crouch next to the body, face it and hold the hide key for 3 s, with the progress at the bottom of the screen. A hostile stalker that sees you interrupts it (2 s before you can try again).
  - The body stays in the world and can be looted. NPCs ignore a hidden body until one walks right up to it (3 m) or lights it with a torch (15 m), or until it is moved more than 3 m from where it was hidden: drag it somewhere dark first with the use key, then hide it.
  - Messages in English, Spanish and Russian ("Body hidden", "You are seen: hiding interrupted", "Someone found a hidden body"...).
- **New: mutants follow your blood trail** (MCM `scent_trail`, default ON, `scent_trail_time`, default 90 s, `scent_trail_warn` and `scent_trail_sound`), suggested by a player.
  - While you bleed, a scent trail is recorded every 3 m. A hostile mutant that comes close to a fresh part of it follows it toward the newest part, even after you stop bleeding: it runs on a fresh trail, walks on an old one and creeps in the last 20 m.
  - The scent carries 6 m (light bleeding) to 25 m (heavy bleeding) from each point and fades with time; rain washes it out up to 60% faster. A mutant on the trail detects you 1.5× faster.
  - Each species has its own nose: dogs, pseudodogs and bloodsuckers smell it from 1.5× further and stay on it for up to 3 minutes (even better at night); snorks, zombies, burers and controllers only from 0.6× and for 1 minute; rats and tushkanos ignore it.
  - Packs: the squad mates within 30 m follow the mutant that picked the trail up, spread out behind it, and all attack when it finds you. At most 2 packs (or lone mutants) and 8 mutants at once. Then a mutant ignores the trail for a minute; one that cannot get closer (blocked path) gives up.
  - When the scent runs out, the mutant sniffs around the last point for 8–15 s before giving up, and goes on if it smells fresher blood.
  - Deep water cuts the trail; once you stop bleeding, the trail already left smells 40% less. A hungry mutant may stop to eat a fresh corpse on the way.
  - A short message and a growl warn you when something picks up your trail (each can be turned off). The trail is kept in the save game.
  - Only mutants nobody else controls follow it: no story mutants, companions, mutants under a scripted scheme or squads on the move. When the mutant spots you or anything else to fight, the normal combat AI takes over, AlifeTactics' mutant combat included.
  - Independent of visual blood mods, and compatible with *Dynamic Player Blood Trail*.
- **New: visible blood** (`stealth_blood.script`, MCM `blood_decals`, default ON, needs the Modded Exes).
  - Standing still while bleeding, a pool of blood grows under you. Stepping in blood (your pool or a fresh corpse's) leaves bloody footprints for a few steps; they carry a faint scent that mutants can follow.
  - Pool and boot-print textures from *Blood pools with trails and steps* by xcvb, used with credit (only the unrotated ones: this mod rotates the decals itself). Drops are left to *Dynamic Player Blood Trail*.
- **Fixes by Expand** (a player who patched v5.40; thanks!):
  - **Blood scent distance:** a mutant smells a bleeding player within 20–60 m depending on the bleeding. Before, the check used the mutant's sight range instead of how far you were, so the boost did not depend on your distance at all.
  - **NPCs alerted by a noise look where it came from** (footsteps, dropped items, a monster's alarm). Before, the alert carried your id and the danger action turned them toward your real position, through walls.
  - **The stealth HUD no longer disappears for good** when another mod cancels your death (*Revival System*, the *Seraphim* artefact). It already hides itself while you are dead.
  - **NPC night vision:** `nvg_val` below 1 counts as 1, so NPCs with NVGs never see worse than those without; 0 still turns the system off, and turning it back on works without reloading.
  - **Removed the option `noise_hostile_only`** ("Hostile-only footsteps"): nothing read it. Footsteps alert only hostile NPCs, as before.
- **The diagnostic log works again with *GAMMA Anti-Stutter*** (`stealth_log.script`).
  - That mod replaces `stealth_log.log`, `info`, `debug` and `warn` with empty functions to avoid disk writes in combat, so `stealth_overhaul.log` stopped recording events.
  - This log already writes in batches every 0.25 s. The original functions are now put back after loading and checked again every 0.25 s, and the log says so once (`COMPAT`). To silence the log, turn off `Logging` in MCM.
- **Documentation:** *Anti-Lag for GAMMA* v0.58 is compatible in any load order. It no longer ships `xr_combat_ignore.script`, which only older versions (v0.37) did.
- **Compatibility with *Useful Idiots* reviewed** (GAMMA's *450-*): it replaces some combat and danger functions at runtime, but the stealth rules are not affected. See Compatibility.

### 2026-12-09 — v5.40: danger crash fix

- **Fixed a crash to desktop: `xr_danger.script:319: attempt to compare boolean with number` in `eval_danger`.**
  - Cause: AlifeTactics replaces `xr_danger.get_danger_time` with its own version, which returns the engine's danger time as is. The engine can give `false` there, and this mod compared the value with a number. Every version since v5.19 could crash this way with AlifeTactics.
  - The danger time is now always read through one helper that converts it to a number, whichever mod installed `get_danger_time`, and the stored inertia is converted the same way.
- **Same kind of crash prevented elsewhere** (review of every script):
  - MCM values are now converted to the type of their default. A stored value of the wrong type (an option that changed type between versions, a hand-edited `axr_options.ltx`) can no longer reach a comparison such as the NVG check.
  - The danger timers and stages kept in the NPC's danger storage, which AlifeTactics' danger action shares, are converted to numbers before every comparison.

### 2026-12-09 — v5.39: base guards fight mutants again, subtler threat indicators

- **Fixed: the guards of the scientists' bunker on Jupiter, near Yanov, let mutants attack and kill them.** Reported by players using this mod with AlifeTactics and xlibs.
  - Cause: v5.19 turned on the "no-assault" safe zones of `xr_combat_ignore.script` (Skadovsk, the Jupiter bunker and Yanov). Vanilla Anomaly and the original Stealth ship them turned off.
  - Once a guard inside the bunker zone noticed one hostile stalker, its squad was marked "in a safe zone" with no expiry. From then on AlifeTactics' and this mod's danger checks ignored every danger for those guards, mutant attacks included.
  - The safe zones are off again, as in vanilla. Combat in and around those bases now works exactly as in vanilla GAMMA.
- **Threat indicators have their own size and opacity** (MCM `hud_ind_scale`, default 0.8, and `hud_ind_opacity`, default 0.7), suggested by a player. Both apply on top of the HUD size and opacity, so the stealth panel is unchanged. At the defaults the arcs are 20% smaller, sit closer to the crosshair and are 30% more transparent.
- **Worn look** (MCM `hud_worn`, default ON): the arcs, the panel background and the meter segments use worn textures with uneven grain, small chipped nicks and fine scratches. Turn it off for the clean shapes. The red flash when an NPC spots you stays clean so it remains readable.

### 2026-12-08 — v5.38: the log explains instant detections

- **New `marked` field in the log's "Player spotted" line.** It says `yes (hit unseen)` when the NPC was hit by the player without seeing them. That adds 50000 to the step so the NPC finds the player at once, which is why such lines show steps like 100048 against a threshold of 20. Before, nothing in the line explained the huge value.

### 2026-12-08 — v5.37: no more `camp_lum` crash with a wrong load order

- **Fixed a crash on loading a save:**
  `visual_memory_manager.script:54: attempt to index global 'camp_lum' (a nil value)`.
  - Several mods still ship the original addon's `visual_memory_manager.script`, which reads `camp_lum.luminocity_inc` on every vision check. GAMMA's *290- Atmospherics Shaders Weathers and Reshade* is one, *G.A.M.M.A. Stealth Crash Fix* another.
  - `camp_lum.script` only existed in the original Stealth Overhaul. When a player disabled that addon, as the installation steps say, while Atmospherics kept a higher MO2 priority than this mod, the old copy ran and crashed.
- **New `camp_lum.script` safety stub** (`luminocity_inc = 0`). The old copy no longer crashes, and the compatibility check then tells the player on screen that `visual_memory_manager.script` is replaced and how to fix the load order. Reproduced with Atmospherics' own script: it crashes without the stub and returns a normal value with it.
- **The original addon is now detected** by `light_gem_mcm.script`, or by a `camp_lum` that lacks this mod's marker.

### 2026-12-08 — v5.36: compatibility check

- **New `stealth_compat.script`.** A few seconds after a save loads, it checks three things:
  - that every script of the mod is really this mod's own. Each one now carries a `STEALTH_REWORKED` marker, so one that is missing it was replaced by another mod with a higher MO2 priority;
  - that the original Stealth Overhaul (xcvb) is not active. It looks for `light_gem_mcm.script` and `camp_lum.script`, which only that addon ships;
  - that this mod's texts are loaded, not a translation pack's older `ui_st_stealth.xml`.
- **Each problem is shown on screen and logged.** The message names the file and the fix, in English, Spanish or Russian, falling back to English when the texts themselves are the ones replaced. When everything is in place, the log gets a single confirmation line.
- **Removed the empty `light_gem.script` and `light_gem_mcm.script` stubs.** They only masked the old files silently; the check now tells the player instead.
- **README:** new "Incompatible mods and load order" section. It lists the mods to disable and the mods this one must win over in MO2, found by comparing file names with every GAMMA mod.

### 2026-12-08 — v5.35: fog and experience

- **Fog hides you** (MCM `fog_vision`, default 1.0).
  - What the engine already did: it shrinks a stalker's view range only by `1 / (1 + 0.25 × fog_density)`. With GAMMA's weathers the density is about 1 in every preset, so that is a constant 20%, the same on a clear day as in thick fog.
  - What changes between presets is `fog_distance`, where the fog becomes opaque: about 150–250 m in fog, 300–500 m in rain and 600–900 m on clear days.
  - The new multiplier is `1 − strength × (d / fog_distance)^1.5`. It is read once per second from the live, blended weather (`weather.get_value_numric`), not from the preset files.
  - Results: in thick fog (150 m) a target keeps 86% at 40 m, 61% at 80 m and 28% at 120 m. On a clear day (700 m) it keeps 96% at 80 m. No effect underground.
  - It applies to every stalker observer, so NPCs also lose each other in the fog.
- **Experience affects perception** (MCM `rank_perception`, default ON).
  - Multipliers: novice 0.85x, trainee 0.9x, experienced 0.95x, professional 1.0x, veteran 1.05x, expert 1.1x, master 1.15x, legend 1.2x. It stacks with the faction multiplier.
- The "Player spotted" log line now includes the rank and fog factors.

### 2026-12-08 — v5.34: only snipers and scopes see far

Every stalker has the same 160 m view range (`eye_range` in `mod_system_stalker_stealth.ltx`), so a novice bandit could spot you from 80–120 m if you stayed in view long enough. The engine's scope range bonus only applies while an NPC aims or fires, and snipers had no advantage.

- **Normal NPCs can no longer spot you beyond `view_range`** (MCM, default 80 m). Detection fades out over the last 15% of that range, so between 68 and 80 m.
- **Long-sight NPCs keep the full range:**
  - snipers on their post: the `camper` scheme with `sniper = true`, which is how Anomaly's smart terrains create sniper jobs;
  - NPCs carrying a weapon with a scope, attached or built in (MCM `long_sight_scoped`, default ON).
- **Engaged NPCs are not limited.** This covers NPCs fighting you, alarmed by a squadmate, or who saw you in the last minute. The limit is about the first sighting, not about losing track of you.
- **Snipers on their post detect 1.3x faster.** This replaces `scheme_mult`, whose scheme names (guard, sniper, search, threat_danger, raid) are not Anomaly schemes and never matched.
- The "Player spotted" log line now shows the sight rule that applied: `in range`, `normal`, `sniper`, `scope` or `engaged`.

### 2026-12-08 — v5.33: vision and hearing review

A review of hostile NPC vision (`visual_memory_manager.script`) and hearing (`stealth_noise.script`), checked against the engine source (`visual_memory_manager.cpp`, `memory_manager.cpp`) and AlifeTactics 1.3.0.

- **The player's own factors no longer change how NPCs see each other.** The vision hook runs for every observer/target pair, NPC fights included, but crouch, carried weight, outfit type, outfit camo and the player's gunshots were applied to all of them.
  - Effect of the bug: crouching made every NPC fight nearby slower to spot, heavy armour (4.5x) made NPCs spot each other 4.5x faster, and each of your gunshots lit up every NPC for every other NPC.
  - Vanilla's formula has no player factors at all. These factors now apply only when the player is the one being looked at.
- **Memory after losing sight counts from the last sighting.** It used `npc:memory_time()`, which the engine also moves on every sound and hit the NPC registers.
  - Effect of the bug: an NPC that had seen you once, even minutes earlier, re-detected you instantly as soon as it heard a footstep, ignoring darkness, crouch and distance.
  - Memory now uses the mod's own sighting time and stops after 60 s. Re-acquiring you right after losing sight in a fight is unchanged.
- **Faction perception fixed for mercenaries and Freedom.** The table used `mercenary`, `svoboda` and `military`, which are not Anomaly community ids, so mercenaries and Freedom always got 1.0. Now `killer` gets 1.2 and `freedom` 1.1, as intended.
- **With AlifeTactics, the noise meter shows the radius AT really uses.** With `noise_handoff` on, AT alone alerts hostiles to your footsteps, with its own model, but the HUD showed this mod's radii (walk 10 m, run 20 m, sprint 30 m, crouch 3 m).
  - AT's model: 5 m per step, sprint x1.6, crouched movement silent, material and rain factors, its `danger_noise_mult` and the stalker hearing scale, read from AT's own config.
  - The meter and the "they can hear you" marker showed up to 4x more than AT used. They now mirror AT's model.

### 2026-12-08 — v5.32: whole-squad weapon warnings on by default

- `squad_weapon_warn` is now **on by default** after in-game testing (v5.27–v5.31): every neutral NPC near you reacts to a raised weapon, one voice per campfire, and they keep aiming at you up close. Existing MCM settings are kept; turn it off in MCM for the vanilla behaviour (only squad leaders warn).

### 2026-12-08 — v5.31: the weapon-warning voice follows the player

- **`squad_weapon_warn` (`stealth_meet.script`)**, reported in game with v5.30: at a second campfire nobody spoke. The log showed a single voice for the whole session: the first speaker stayed "live" because the NPCs at the second fire, less than 30 m away, kept its encounter going and muted themselves.
  - A voice now ends as soon as the player is more than 10 m from the speaker. NPCs only warn within 5 m, so the player has moved on.
  - It covers the NPCs within 15 m of the speaker (one campfire and its neighbours), down from 30 m.
  - Each new voice is logged with the player's distance.

### 2026-12-08 — v5.30: one voice per camp, not per squad

- **`squad_weapon_warn` (`stealth_meet.script`)**, reported in game: several NPCs at the same campfire still spoke at once with v5.29.
  - Cause: the voice was shared per squad, but a camp usually holds several small squads (Rookie Village often has 2–4 at one fire). Each squad got its own voice; in vanilla each squad leader warns on his own too.
  - The voice is now shared by distance: the first NPC to warn you speaks for every NPC within 30 m of it, whatever their squad. The encounter ends after 10 s without any warning around the speaker, or when the speaker dies or goes offline. A camp further away gets its own voice.
  - Each new voice is logged ("Weapon warning: <name> speaks for the NPCs within 30 m"), and `squad_weapon_warn` in STATS counts them.

### 2026-12-08 — v5.29: one voice per squad and encounter

- **`squad_weapon_warn` (`stealth_meet.script`)**, reported in game: the 6 s speaking turn rotated, so every member ended up speaking, and the leader spoke on top of them.
  - The first NPC of the squad to warn you, leader included, is now the squad's only voice for the whole encounter. The others keep the threat pose in silence.
  - The encounter ends when no squad member has had the warning in force for 10 s, or when the speaker dies or goes offline.
  - The leader's own lines are muted only while another NPC has the voice: `{=stealth_weapon_voice_muted} nil` is inserted before the weapon line of `far_snd` and `close_snd_hello`, in a copy of the condlist.

### 2026-12-08 — v5.28: NPCs no longer turn away while you point a weapon at them

- **Close range for `squad_weapon_warn` (`stealth_meet.script`)**, reported in game: walking up to an NPC who was aiming at you made them turn their back. Two vanilla meet rules caused it, for the squad leader too:
  - Within 3 m with a raised weapon the close-range pose is `nil` (`{!actor_is_safemode =actor_has_weapon} nil`), so the NPC kept whatever pose and heading it had, or the plain `idle` it gets when the meet starts.
  - Standing within ~1.2 m of an NPC for 4 s makes them step 5 m backwards ("gtfo" in `evaluator_contact`). The timer is never reset, so after an earlier close contact it fired at once.
- While the warning applies (option on, weapon raised, not friends, not met yet), NPCs now keep the `threat_na` pose facing you within 3 m and do not step aside. `xr_meet.evaluator_contact.evaluate` is wrapped in a chain, so other mods' wrappers (GAMMA's Perk-Based Artefacts) keep working. Lower or holster your weapon and the vanilla behaviour returns.

### 2026-12-08 — v5.27: whole squads react to a drawn weapon (optional)

- **New MCM option `squad_weapon_warn` (off by default, `stealth_meet.script`)**:
  - In vanilla only the squad commander (or an NPC without a squad) tells you to put your weapon away. Every default meet condlist starts with `{!is_squad_commander} nil`, so in a camp most NPCs ignore a drawn weapon.
  - With the option on, a neutral squad member near you follows the commander's own weapon branch: threat pose and "put it away" warning at 5 m, stop at 3 m. It applies while you hold a weapon that is not lowered, to NPCs who are not friends and you have not talked to yet.
  - Only one member per squad speaks at a time (6 s hold), so a camp does not shout in chorus.
  - Unchanged: friends, enemies, wounded and story NPCs, `use` (members still send you to their leader) and per-section meet settings from the configs.
  - How it works: `xr_meet.init_meet` is wrapped. The `{!is_squad_commander}` entries get one extra condition, in a copy of the condlist, because xr_logic shares parsed condlists between NPCs. With the option off the condition is always false, so behaviour is exactly vanilla; the option can be toggled mid-game.

### 2026-12-08 — v5.26: threat indicators for monsters

- **Hostile monsters now get threat indicators (`stealth_ui.script`)**:
  - The vision hook already fills a detection meter for every hostile observer, monsters included, but the HUD model only listed stalkers. A dog or boar could spot the player with no arc on screen.
  - Hostile monsters now appear like hostile stalkers: arc, colour, "compromised" status and nearest-hostile distance.
  - The monster alarm (a monster that spots you alerts hostile stalkers within `monster_alarm_radius`) is unchanged. It reuses the same line-of-sight check, still fires once per sighting, and still works for monsters beyond the 150 m indicator range or not hostile to the player.

### 2026-12-08 — v5.25: monsters no longer detect twice as fast

- **Fixed the v5.24 detection-rate factor for monsters (`visual_memory_manager.script`)**:
  - v5.24 scaled each vision step by `(time_delta/time_quant) / 2.6`. `time_quant` is a per-species setting (0.0005–0.014 s in the configs) that this mod's formula deliberately ignores.
  - Measured in game: monsters report `time_delta/time_quant` around 91 (53–136), against 2.6 for stalkers, so they always hit the 2x cap and detected the player twice as fast as in v5.23.
  - The step is now scaled by `time_delta / 0.13 s` only, the average stalker update interval measured in game, still clamped to 0.5–2. Stalkers behave exactly as in v5.24; every species gets the same detection speed per second at any update rate.

### 2026-12-08 — v5.24: frame-rate independent detection, accurate item-drop noise

Tuned from the first in-game telemetry (GAMMA, AlifeTactics 1.3.0, xlibs 1.10.1, 58 fps).

- **Detection speed no longer depends on how often the engine updates an NPC's vision (`visual_memory_manager.script`)**:
  - The engine calls the vision hook once per NPC update and adds the returned step to the NPC's meter. The update interval (`time_delta`) changes with frame rate, NPC count and distance.
  - Measured in game: `time_delta/time_quant` 2.34 / 2.64 / 3.46 (min/avg/max). With a fixed per-call step, the same situation was detected up to ~30 % faster or slower, and more slowly at low frame rates.
  - The step is now scaled by `(time_delta/time_quant) / 2.6`, clamped to 0.5–2, as vanilla does. At the measured average the balance is unchanged; the clamp stops a frame hitch from filling a meter in one call.
  - The STATS line reports the average rate factor, and each "Player spotted" line reports the factor used.
- **Dropping items only makes noise when something actually hits the ground (`stealth_noise.script`)**:
  - `actor_on_item_drop` also fires when money or empty ammo boxes are deleted, when items go into a stash, a corpse or a trader, during new-game loadout setup, and for every item when the level unloads. Each of these alerted nearby hostiles.
  - Drops are now checked 200 ms later: only items that still exist with no owner make noise, and items dropped together make one noise event.
  - Drops in the first 3 s of a session and during level unload are ignored.

### 2026-12-07 — v5.23: crash fix on game load

- **Fixed a crash to desktop while loading a save (`stealth_log.script`)**:
  - Every log line printed the in-game clock with `level.get_time_hours()`.
  - The first line is written in `on_game_start`, before the level's game-time manager exists, so the engine dereferenced a null pointer.
  - That native access violation cannot be caught by `pcall`.
  - The clock is now read only inside an active session (after the actor's first update) and while `level.present()` is true; otherwise the line shows `--:--`.
- **New `light_gem_mcm.script` stub**: if the original Stealth 2.0.1 (xcvb) addon is left enabled at a lower priority in MO2, its light gem no longer draws next to the new HUD. Disabling that addon is still recommended (see Installation).

### 2026-12-07 — v5.22: New stealth HUD
- **HUD rebuilt from scratch** (`stealth_hud.script`, new textures in `textures/ui/stealth_hud`): the detection eye, light gem and vertical noise bar are replaced by directional **threat indicators** around the crosshair and a compact **stealth panel** (status line, segmented visibility and noise meters, hearing marker for the nearest hostile). Everything animates with frame-rate independent smoothing.
- **`stealth_ui.script` is now a detection model**: it publishes per-NPC threats (meter, seen, combat, searching, distance), the global status with hysteresis and the nearest hostile distance. The meter decay and the monster alarm are unchanged.
- **MCM:** `icon_type` removed; new `hud_indicators`, `hud_scale`, `hud_opacity`, `hud_autohide`. Texts in English, Spanish and Russian.
- `light_gem.script` is kept as an empty stub so installing over an older version cannot leave the old HUD running.
- `stealth_noise` publishes `last_step` / `last_noise_event` (noise meter pulse). The log records HUD status changes (`hud_*` counters).

### 2026-12-07 — v5.21: Diagnostic log overhaul
- **`stealth_log.script` rewritten:** timestamps with session and in-game time; session header with versions (Modded Exes detected through `get_modded_exes_version`, like xlibs/AT), world state and every MCM option; periodic STATS telemetry (new MCM options `log_stats`, `log_stats_interval`); session summary; log rotation at 4 MB; bounded buffer if the disk fails; settings cached instead of read from MCM every frame.
- **Vision hook telemetry:** call rate, sampled cost (`profile_timer`, 1 call in 64), `time_delta` and `time_delta/time_quant` distribution, step and meter peak. The "Player spotted" line now lists every detection factor and the time the meter took to fill.
- **Takedown diagnostics:** the trigger (`weapon_fired` / `hud_mark`) is logged, and a refused swing logs the closest NPC in reach and the reason. A failing `kill()` is now reported instead of silently ignored.
- **Error guard:** update, footstep, item-drop, weapon-fired and HUD-mark callbacks are wrapped; errors are logged with a traceback (first 3 per callback, then only counted).
- **Event counters** for spotted, squad/monster alarms, footstep alerts by level, item-drop noise, unseen hits, takedowns, hidden corpses, eye states, script dangers and NVG owners.

### 2026-12-06 — v5.20: Bug-fix pass & AlifeTactics 1.3.0 / xlibs 1.10.1 compatibility
- **Takedowns (`stealth_takedown.script`):** no longer re-send `npc_on_death_callback` (the engine already fires it for `kill()`; the duplicate doubled loot/stats/task progress and passed the weapon as the killer). Companions, story/unscriptable, invulnerable and service NPCs can no longer be taken down. Fixed the victim squad id read (`squad.id` is a field; `squad:id()` raised, so "nervous squads" never triggered).
- **Hidden corpses survive save/load for real:** `load_state` runs before level objects exist, so every entry used to be dropped. Entries are now kept and re-hidden on `actor_on_first_update` and whenever a corpse comes online.
- **Nervous squads (`visual_memory_manager.script`):** saved as remaining time instead of `time_global()` timestamps (which restart with every game launch); squad lookup fixed (see above).
- **Vision hook hardening:** nil `who` guard, point-blank divisions guarded, memory term clamped (no `inf`), `vision_memory` keeps sightings of other objects, expires after 60 s and is purged; unseen-hit mark only boosts detection of the actor; `actor_marked` no longer leaks as a global; footstep material nil-guard; debug mode ignores non-creature targets and shows the "Spotted" tip once per sighting.
- **NPC muzzle flashes** enabled on Anomaly 1.5.3 (were limited to 1.5.2).
- **NPC NVG (`stealth_nvg.script`):** the rank roll is made once per NPC and saved (offline trips no longer re-roll); the delayed roll re-resolves the server object by id instead of holding a possibly released one; stale entries pruned every 60 s.
- **`is_peaceful_npc` (`xr_combat_ignore.script`):** campfire jobs (`job_type_id == 1`) are no longer treated as traders; the always-present `st.trade`/`no_combat_job` checks and the condlist evaluations (which can run logic effects) were removed; uses trader/mechanic job types and service section names, cached for 5 s.
- **`is_enemy`:** the actor night/rain 100 m limit now runs after `on_enemy_eval` and never for NPCs the actor attacked (they can fight back); NPC-vs-NPC early exits unchanged. Fixed `surge_started` missing call, nil storage guards, `ignored_zone` duplicated on every load.
- **`xr_danger`:** danger-type table no longer maps three types to the hit/sound/visual rows (enum collision); `mod_xr_danger_stealth.ltx` remapped to keep the v5.19 in-game values; corpse action no longer switches to the last squad member, stage-6 cover move and nil storage fixed.
- **Noise (`stealth_noise.script`):** high-alert stamps re-armed at most every 2 s per NPC; AT graded stamps (see Compatibility); disclosure gate updated for xlibs 1.10 (`show_enemy`).
- Spanish string table saved in the Windows-1252 encoding it declares (accents were garbled); MCM text for the disclosure gate updated (EN/ES/RU); ModDB hotkey corrected to F8.
- **Checked against the vanilla 1.5.3 gamedata:** companions are exempt from `is_enemy`'s early range limits again (as in vanilla); takedowns also trigger on the knife's HUD fire states (`actor_on_hud_animation_mark`), not only `actor_on_weapon_fired`; the debug breakdown prints `time_delta/time_quant`.
- **Performance & code:** the vision hook computes ids/types once per call and creates no closures; the duplicated `alive`/hostility helpers live in the new `stealth_util.script`.

### 2026-09-02 — v5.19: Anti-Lag Compatibility & Combat Evaluation Optimization
- **Early-Exit Combat Distance Optimization (`xr_combat_ignore.script`):** Reordered `is_enemy()` evaluation to check native distance constraints (stalker vs military in Cordon, night/rain 100 m limit vs actor, vertical > 30 m and 70 m limit vs monsters, and distant stalker vs stalker thresholds) at the very top of the function. Discarding out-of-range targets immediately skips expensive callbacks (`on_enemy_eval`), bribe checks (`xr_bribe`), memory queries, and safe-zone polygon evaluations across frames, saving CPU cycles in heavily populated scenes.
- **Anti-Lag for GAMMA Compatibility & Fixes (`xr_combat_ignore.script`):** Integrated the performance optimizations from *Anti-Lag for GAMMA v0.37* directly while maintaining full compatibility:
  - Preserved `is_peaceful_npc(npc)` ensuring traders, barmen, mechanics, and medics remain fully protected from false danger reactions and combat panics.
  - Preserved `ignored_zone_list` in `on_game_load` so safe zones (Skadovsk, Yanov) correctly suppress combat.
  - Fixed an upstream typo from Anti-Lag in the Cordon faction check (`comm == "stalker" and comm == "army"` → `comm == "stalker" and ene_comm == "army"`).
  - Retained comprehensive nil-pointer guards on `who` in `npc_on_hit_callback`.
- **Noise Bar Hotkey State Persistence (`light_gem.script`):** Fixed an issue where toggling off the footstep noise bar via hotkey (default F8) was forgotten upon level transitions or reloading a save game. The keybind toggle now directly updates MCM configuration (`ui_mcm.set`), persists across save games via `save_state`/`load_state`, and no longer gets reset to enabled by `actor_on_first_update` when switching maps.

### 2026-08-22 — v5.18: Luabind Member Access Fix & Non-Creature Entity Hardening
- **Luabind Member Access Fix (`stealth_takedown.script`):** Fixed engine error spam (`! [LUA] CSciptEntity [physic_object/lights_hanging_lamp]: cannot access class member Alive!`) occurring when crouching near hanging lamps, lights, or physics props. Reordered spatial corpse evaluation in `process_corpse` to check `IsStalker(npc)` (which queries `clsid()` safely on all `CGameObject` instances) before checking `alive()`, discarding non-character objects returned by `level.iterate_nearest` without triggering unexposed Luabind class member lookups.
- **Defensive Entity Guards Across All Modules (`stealth_takedown.script`, `stealth_ui.script`, `stealth_noise.script`, `visual_memory_manager.script`):** Hardened all local `alive(obj)` helpers and vision evaluator checks with explicit `if not (IsStalker(obj) or IsMonster(obj)) then return false end` guards and closure-wrapped `pcall(function() return obj:alive() end)`, guaranteeing complete crash and warning immunity when interacting with arbitrary level entities or physics objects.

### 2026-08-18 — v5.17: Hostility-Gated Detection, Peaceful NPC & Trader Alert Fixes
- **Hostility-Gated Vision & Sound Detection (`visual_memory_manager.script`, `stealth_noise.script`, `stealth_ui.script`):** Gated all stealth vision accumulation (`get_visible_value`), footstep/movement/item noise investigation (`investigate`, `noise_at`, `alarm_nearby`), and HUD stealth eye calculation strictly to hostile enemies (`npc:relation(db.actor) == game_object.enemy`). Neutral and allied stalkers never accumulate visual stealth detection, never investigate player movement noise, and never trigger suspicion HUD states unless damaged and turned hostile.
- **Trader & Peaceful NPC Protection (`xr_combat_ignore.script`):** Added centralized `is_peaceful_npc(npc)` helper checking engine CLSIDs (`clsid.trader`, `clsid.script_trader`), `"trader"` community, smart terrain non-combat jobs (trader, mechanic, medic, barman, guide), and logic overrides (`no_combat_job`, `combat_ignore`), permanently preserving their trading/dialogue stances when gunshots occur or the player moves near them.
- **Gunshot Hearing Danger Refinement (`xr_danger.script`):** Refined `npc_on_hear_callback` so hearing weapon discharges (`WPN_hit`) only alerts stalkers if the shooter is an enemy (`npc:relation(who) >= 2`), eliminating false combat panics among friendly and neutral base inhabitants when shooting nearby. Direct damage hits (`npc_on_hit_callback`) still trigger immediate hostility and combat response.

### 2026-08-17 — v5.16: Engine Hardening, Nil-Guard Safety & Performance Optimization
- **Nil-Pointer Safety & CTD Prevention (`xr_combat_ignore.script` & `xr_danger.script`):** Fixed critical engine crash vectors where `npc_on_hit_callback` and `npc_on_death_callback` attempted to read `who:id()` or `who:position()` when `who` was nil (e.g. non-entity environmental damage, anomalies, fall damage, or script-inflicted deaths).
- **Luminosity Vector Cache & CPU Optimization (`visual_memory_manager.script`):** Optimized `lights_lum()` with tick-level memoization (`time_global`), caching the weather vector query result across all NPC evaluations during the same frame. In crowded areas with dozens of NPCs, this eliminates repetitive engine weather table lookups and reduces CPU overhead.
- **Model Bone Safety & Particle Robustness (`stealth_nvg.script`):** Added a multi-tier fallback for NPC eye particles (`"eyelid_1"` → `"bip01_head"` → position offset + 1.6m), preventing script errors on custom/HD stalker models lacking facial eyelid bones. Guaranteed particle object destruction on level transit (`actor_on_net_destroy` / `on_game_end`).
- **Strict Rear-Arc Silent Takedown Check (`stealth_takedown.script`):** Added a rear half-plane dot-product check (`npc_dir:dotproduct(dir) > -0.2`) to ensure silent knife takedowns strictly require approaching from the victim's back or stealth flanks, preventing unintended frontal takedowns in deep darkness.
- **RGB Color Clamping (`light_gem.script`):** Clamped all color channel values to `0..255` before integer floor conversion and passing to `GetARGB`, preventing integer overflow or invalid color masks.

### 2026-08-17 — v5.15: Global DLTX System Injection & Vision Formula Hardening
- **Global DLTX System Injection (`mod_system_stalker_*.ltx`):** Relocated creature vision DLTX patches from `gamedata/configs/creatures/` to `gamedata/configs/mod_system_stalker_stealth.ltx` and `mod_system_stalker_zombied_stealth.ltx`. This guarantees reliable global injection directly into the master `system.ltx` database (`pSettings`), resolving sub-include DLTX evaluation failures in G.A.M.M.A where vanilla parameters were silently retained.
- **Vision Formula Hardening & Engine Decoupling (`visual_memory_manager.script`):** Fully decoupled `danger_mult` from the engine-passed `time_quant` variable (`danger_mult = 1.0`), preventing visual accumulation rate collapse (which previously plummeted to `0.002` on vanilla/GAMMA engine baselines). Stalkers now acquire visual targets with crisp, consistent responsiveness across all modpacks and engine versions.

### 2026-08-16 — v5.14: AlifeTactics 1.2.0 Full Integration, Point-Blank Vision Fix & Math Hardening
- **Zero-Interference AlifeTactics 1.2.0 Integration (`stealth_noise.script`):** When `noise_handoff` is enabled (default ON) and AlifeTactics is detected, `stealth_noise.script` now cleanly skips all footstep `investigate()` calls, giving AlifeTactics (`at_noise.script` & `at_danger.script`) 100% exclusive authority over stalker footstep alerting and tactical search behavior without duplicate alert stamping or AI state conflicts. The HUD noise bar and item-drop sounds remain fully active.
- **Vision Engine Responsiveness Calibration (`mod_m_stalker_stealth.ltx` & `mod_m_stalker_zombied_stealth.ltx`):**
  - Calibrated `time_quant = 0.05` (was `0.5 - 1.0` which caused a 10x-20x artificial visual accumulation delay where NPCs would stare at the player point-blank for 15-30s without confirming visual contact).
  - Re-tuned `visibility_threshold = 25.0` (free) and `20.0` (danger) for crisp, responsive visual target acquisition (0.5s - 1.5s at close range, 4s - 8s at distance).
  - Restored `always_visible_distance = 0.15` (free) and `0.20` (danger) with `transparency_threshold = 0.85 / 0.75` for natural foliage and bush concealment.
- **Close-Range Proximity Awareness & Luminosity Tuning (`visual_memory_manager.script`):**
  - Added a dynamic proximity multiplier (`prox_boost = 1 + (6 - object_distance) * 0.75`) so enemies within 6 meters acquire direct line-of-sight targets exponentially faster, preventing visual blindness at point-blank range.
  - Normalized `lumin_r2` (`/ 2.35`) and night curves for realistic lighting gradients across day/night cycles.
  - Pre-populated `cfg` defaults and added safe guards to `lights_lum()` and `db.actor` queries against `nil` references.
  - Added explicit `math.max(0, ...)` bounds to `eq_dist`, `lum_dist`, and `step_incr` to prevent distance falloff formulas from subtracting detection.
- **Hidden Corpse Persistence Bug Fix (`stealth_takedown.script`):** Fixed a bug in the 30-second periodic corpse registry pruning where entries were checked against `stealth_noise.online_npcs[id]` (which only contains living NPCs), causing hidden corpses to lose their hidden status after 30 seconds. Pruning now checks `alife():object(id)`, ensuring corpses remain permanently hidden until deleted by the engine.
- **Logging Module Robustness (`stealth_log.script`):** Corrected the module initialization and function export (`stealth_log = stealth_log or {}` and `function log(msg)`), ensuring that `stealth_overhaul.log` is reliably created and updated in `appdata/logs/`.

### 2026-08-15 — v5.13: DLTX Architecture, Memory Leak Prevention & Lifecycle Hardening
- **Bug fix — `stealth_noise.script`:** The "BusyHands" error caused by the `compute_radius()` function was fixed; this function was attempting to read belt artifacts using:
```lua
for i = 8, 19 do
local item = a:item_in_slot(i)
```
In the X-Ray / Anomaly engine, actor slots only range from 1 to 13 (knife, weapons, suit, helmet, PDA, detector, flashlight, backpack, etc.).
Slots 14 through 19 do not exist in `item_in_slot`.
Calling `db.actor:item_in_slot(14)` or a higher index causes a failure in the engine's C++ function due to an out-of-range index. The "BusyHandsDebug" handler in the Modded Exes intercepted the exception and forced a crash_save`.
- **Full DLTX Modernization (`mod_*.ltx`):** Converted monolithic file replacements (`m_stalker.ltx`, `m_stalker_zombied.ltx`, `xr_danger.ltx`) into modular DLTX patches (`mod_m_stalker_stealth.ltx`, `mod_m_stalker_zombied_stealth.ltx`, `mod_xr_danger_stealth.ltx`). This ensures 100% plug-and-play compatibility with any other AI, creature or HD model mod, producing **zero file conflicts** in Mod Organizer 2.
- **Memory Leak & Stale Data Prevention (`visual_memory_manager.script`):** Added a dedicated `purge_stale_memory` routine (running every 15 s) that cleans up tracking tables (`marked`, `alarm_boost`, `muzzle_t`, `vis_acc`, `vis_decay`, `vis_last`) for NPCs that are dead or have despawned, preventing memory bloat in long playthroughs.
- **Corpse Hiding & Performance (`stealth_takedown.script`):** Switched corpse detection to the engine-native C++ spatial iterator `level.iterate_nearest` within a 3.0 m radius (with fallback to `db.storage`), greatly boosting search efficiency and eliminating missed dead bodies. Added periodic 30 s pruning of released corpse IDs so `m_data.stealth_corpses` never accumulates orphaned data in save files.
- **Particle Lifecycle Hardening (`stealth_nvg.script`):** Added `game_object_on_net_destroy`, `actor_on_net_destroy`, and `on_game_end` handlers to guarantee that all eye-dot particles in `particles_t` are explicitly stopped and cleared from memory when NPCs despawn, switch levels, or exit the game.
- **HUD Lifecycle Cleanup (`light_gem.script`):** Added explicit `deactivate_hud()` invocation in `on_game_end` to guarantee clean UI detachment on game exit.
- **Localization Completeness (`ui_st_stealth.xml`):** Added missing descriptions for `ui_mcm_stealth_icon_x_desc` and `ui_mcm_stealth_icon_y_desc` across all three languages (English, Spanish, and native CP1251 Russian).

### 2026-08-15 — v5.12: Code Quality & Bug Fixes

Internal quality pass — no gameplay changes, no save compatibility breaks.

- **Bug fix — `stealth_noise.script`:** `compute_radius()` was defined **twice** in the same file; Lua silently used the second (uncached) definition, leaving the optimised cached version (outfit / artifact slots) completely dead. Removed the duplicate. The active version now correctly caches the outfit multiplier and belt-artifact multipliers, avoiding an `iterate_inventory` call on every 250 ms update.
- **Performance — `stealth_noise.script`:** `purge_stale()` was calling `level.object_by_id()` in a loop on every 250 ms tick. The engine-driven `on_net_destroy` callback already removes objects immediately; `purge_stale` is now throttled to run at most **once per second** as a safety fallback — reducing hot-path cost with no correctness impact.
- **API — `stealth_noise.script`:** Added public `remove_from_registry(id)` function so other modules (`stealth_ui`) no longer reach into the `online_npcs` table directly.
- **Cleanup — `stealth_ui.script`:** Now calls `stealth_noise.remove_from_registry()` instead of writing to `online_npcs` externally.
- **Bug fix — `stealth_mcm.script`:** Four separator items all shared the same `id = "divider"` in the MCM tree. They are now uniquely named `divider_a / b / c / d`.
- **New MCM option — `npc_flash`** (default OFF): NPCs that observe another NPC with an active flashlight get a brief vision boost. Previously this was hardcoded to `false` with a comment saying "change this if FPS tanks". It is now a proper MCM checkbox, exposed in all three localisations (EN / RU / ES). Default remains OFF to avoid FPS impact on dense maps.
- **Cleanup — `stealth_takedown.script`:** Corpse-registry pruning replaced the unreliable `tg % 30000 < 200` check (which fired only if the update landed within a 200 ms window of the 30 s mark) with a proper `corpse_cleanup_timer` variable — cleanup now runs deterministically every 30 seconds.
- **Cleanup — `stealth_nvg.script`:** Translated all Spanish-language code comments to English for consistency.
- **Cleanup — `xr_danger.script`:** Removed three permanently-disabled `--[[ ... --]]` blocks (warning-shot behaviour and a smart-terrain alarm call that were commented out).

### 2026-08-14 — v5.11: Bug Fixes, Balance & New Features
- **Crash Fix (`stealth_nvg.script`):** Fixed a fatal error (`FATAL ERROR... item not found, id`) that occurred when an NPC without a valid character profile spawned.
- **Balance - NPC Vision & Accuracy (`m_stalker.ltx`):** Tuned vision parameters (FOV, detection time, etc.) and weapon dispersion to create more fair and tactical combat.
- **Balance - Immunity Progression (`m_stalker.ltx`, `m_stalker_zombied.ltx`):** Reworked immunities for stalker ranks and zombified for a clearer difficulty curve and fixed an invulnerability bug.
- **Optimization - Noise Calculation (`stealth_noise.script`):** Optimized the footstep noise calculation by caching outfit and artifact multipliers, reducing CPU load.
- **New Feature - Color-Coded NVG (`stealth_nvg.script`):** The NVG light dot on NPCs' eyes now changes color based on their relation to the player (Green: Ally, Yellow: Neutral, Red: Enemy), providing immediate visual feedback.

### 2026-08-12 — v5.10: script optimization
- **Removed redundant script** (`camp_lum.script`): its campfire lighting detection is duplicated — and better implemented — in `visual_memory_manager.script` (throttled to 1 Hz). The `luminocity_inc` variable it defined was not used by any other script.
- **Logging optimization** (`stealth_log.script`): the `log` function now caches the log folder path (`log_path`) after locating it the first time — no more repeated filesystem probes on every write.
- **HUD optimization** (`light_gem.script`, `stealth_ui.script`): MCM settings are now cached in a local `cfg` table, read once at game start and refreshed only when an MCM option changes — values are no longer fetched every frame in the UI `Update` loops.
- **Detection formula optimization** (`visual_memory_manager.script`): the hot-path `get_visible_value` function now uses the cached `cfg.debugx` value instead of calling `stealth_mcm.get_config("debugx")` on every evaluation.

### 2026-08-11 — v5.9: neutral NPCs no longer react to footsteps
- **Neutral NPCs ignore your footsteps** (`stealth_noise.script`, `stealth_mcm.script`): players reported that neutral NPCs kept going on alert (`threat_danger`) whenever the player walked, ran or sprinted near them. Root cause: the noise system only excluded FRIENDS (goodwill >= 1000) from investigating, so neutrals (goodwill 0) were treated like hostiles within the footstep radius (walk 10 m / run 20 m / sprint 30 m) every 250 ms.
- **New MCM option `noise_hostile_only`** (default ON) + localized strings (EN/RU/ES): only stalkers whose engine relation to the actor is ENEMY (`relation == game_object.enemy`, matching the `game_relations.ltx` attitude thresholds) now investigate footstep noise. Neutrals and friends no longer go on alert when you walk or run near them. Disable the option to restore the old behaviour (everyone reacts to footsteps).
- Item-drop noise (`noise_at`) and monster alarms (`alarm_nearby`) are unchanged — they still alert neutrals, which keeps realistic reactions to loud events.

### 2026-08-09 — v5.8: noise-bar hotkey, hidden corpses survive saves, cheaper HUD
- **Noise bar hotkey** (`stealth_mcm.script`, `light_gem.script`): new MCM option `noise_bar_key` (default F8, 0 = unbound). Pressing the key toggles the noise bar in-game without opening the menu. Registered via the `on_key_press` callback with menu/dialog guards (blocked in menus, trade and conversations — guide pattern), localized ON/OFF tips (EN/RU/ES), and the override resets whenever any MCM option changes.
- **Hidden corpses persist across saves** (`stealth_takedown.script`): the hidden-corpse registry is saved/loaded through the `save_state`/`load_state` callbacks. After a reload, corpse objects that still exist are re-hidden (`set_visible(false)` + `set_corpse_ready(false)`, both `pcall`-guarded) and keep suppressing NPC danger reactions — no more "reappearing" hidden corpses after loading.
- **Performance** (`stealth_ui.script`): the expensive line-of-sight checks (`see()`) in the detection-eye and monster passes now run at most every 200 ms (down from every 100 ms tick), while the meter/decay math still updates at 10 Hz. Halves the `see()` load (~400 → ~200 calls/s); the red/amber state refreshes at 5 Hz, imperceptible visually.
- **Smarter drop noise** (`stealth_noise.script`): dropping an item now alerts NPCs within `max(10 m, current noise radius)` instead of a fixed 10 m — a dropped can while sprinting is heard farther.
- **Crash fix** (`xr_danger.script`): `danger:time()` can return `false`, which made `eval_danger` do arithmetic on a boolean → fatal Lua error (`lua_pcall_failed`) on modded exes. `get_danger_time` and the line-318 check already coerce via `tonumber(...) or 0`; now the stored evaluator state (`self.a.danger_time`) and the public `set_script_danger` input are coerced the same way, so even a save created by a pre-fix build or a third-party mod calling `set_script_danger` with `false` can no longer trigger the crash.

### 2026-08-09 — v5.7: companions excluded from the detection meter + independent noise-bar toggle
- **Companions never light the detection eye** (`stealth_ui.script`): `is_ally_of_actor` now also treats any NPC traveling in the actor's squad (escorts/companions) as an ally — they no longer turn the eye red/amber or contribute to the meter, even when their goodwill to the actor is below FRIENDS. Squad detection is checked via `get_squad()` with `pcall` guards (no squad → falls back to the goodwill check).
- **New MCM option `noise_bar`** (default ON) + localized strings (EN/RU/ES): the blue noise-level bar under the HUD icon can now be hidden independently (`light_gem.script`) while the footstep noise system keeps working.

### 2026-08-08 — v5.6: no magic squad knowledge (AlifeTactics hit-disclosure gate)
- **New MCM option `at_disclosure_gate`** (default ON) + localized strings (EN/RU/ES). When AlifeTactics is installed, AT's `at_disclosure` force-injects the shooter into the whole squad's memory on the first faction-enemy hit, even when nobody saw or heard the attack. This mod wraps `xcombat.disclose_enemy` (AT's only disclosure call site, resolved live at call time — covers hit, redisclose and inherit paths) so actor-initiated disclosures only reach squad members who can actually see the actor or are already fighting him. NPC-vs-NPC disclosures and all non-actor callers pass through unchanged; the return value is only used for counting in AT, so suppression is side-effect free. Verified: no other mod in the GAMMA pack calls `disclose_enemy`, `pcall` guards on `see()`/`best_enemy()` prevent dead-object crashes.

### 2026-08-08 — v5.5: configurable alarm radii
- **New MCM options** (`stealth_mcm.script`): `monster_alarm_radius` (0–300 m, default 150), `monster_alarm_dur` (0–10 s, default 4 s), `squad_alert_range` (0–500 m, default 200), `squad_alert_dur` (0–10 s, default 3 s). The monster alarm (`stealth_ui.script`) and the squad alert (`visual_memory_manager.script`) now read them live every tick — no restart needed; setting a radius to 0 disables the respective system entirely.

### 2026-08-08 — v5.4: full compatibility with the GAMMA Alife pack
- **Hidden-corpse danger suppression is now universal** (`stealth_takedown.script`): moved into a global `npc_on_eval_danger` subscriber. It fires no matter which `xr_danger` wins the VFS — vanilla, this mod's copy, or the AlifeTactics runtime patch — so a hidden corpse never makes NPCs react. The internal check in `xr_danger` stays as reinforcement.
- **Footstep noise cooperates with AlifeTactics** (`stealth_noise.script`): auto-detects AT at runtime (`at_mcm` + `danger_move_noise`). When AT's movement-noise is active, hostile stalkers inside this mod's noise radius are skipped (AT stamps them with its own radii) — no double `set_script_danger`. Item drops, monster alarms, HUD noise bar and neutral-NPC investigation remain this mod's own. New MCM option `noise_handoff` (default ON) forces this mod's full system when disabled.
- **New MCM option `noise_handoff`** + localized strings (EN/RU/ES).
- Verified against xlibs 1.8.4, AlifePlus 1.8.6, AlifeBalance 1.1.3, AlifeGuard 1.3.1, AlifeTactics 1.1.6: no shared files, no callback collisions, AT probes (`actid`, `DangerIgnoreActor`, entry points) satisfied by this mod's `xr_danger`.

### 2026-08-08 — v5.3: stability fixes (verified on MT-TEST build 10039)
- **Fatal dead-NPC crash fixed** (`visual_memory_manager.script`): `npc_on_before_hit` now guards `npc:alive()` and only reads the pending-hit record when it exists, before calling `npc:see(db.actor)` — an NPC that dies and hits the actor on the same tick (e.g. a bloodsucker's death attack) no longer crashes the engine with `cannot check visibility of dead object` / `GetAttitude`.
- **Dedicated log made resilient** (`stealth_log.script`): the log path is now resolved through three candidates (`$logs$` virtual path → `appdata/logs` → `fs_root/appdata/logs`) with `get_log_path()` as a last resort; a `nil` config value counts as **enabled** (only `false` disables); if the path or `io.open` fails, a one-time `!StealthOverhaul:` diagnostic is printed into `xray_*.log` instead of failing silently.
- **MCM robustness** (`stealth_mcm.script`): `get_config` falls back to the built-in defaults when `ui_mcm.get` returns `nil` (option not registered / bad path) — no more nil-index errors on startup.
- Verified live: all stealth scripts load with zero errors and `logs/stealth_overhaul.log` is created and written.

### 2026-08-07 — v5.2: allies no longer detect the player
- **Allied NPCs are excluded from the stealth system** (`stealth_ui.script`, `visual_memory_manager.script`, `stealth_noise.script`): a stalker whose goodwill to the actor is `>= game_relations.FRIENDS` no longer contributes detection to the eye icon, never accumulates `vis_acc` in the detection formula, and won't investigate the player's noise or get alarmed by monsters spotting him. Only enemies, neutrals and hostile mutants still detect you.
- Detection icon now only reacts to non-allied NPCs; allied squads nearby no longer trigger amber/red states.

### 2026-08-07 — v5.1: fix — NPCs in alert when standing still
- **Fixed** (`stealth_noise.script`): when the player was standing still, `compute_radius()` fell through to the `run` branch (20 m), so NPCs within 20 m of the player were put into alert (`threat_danger`) every 250 ms — most visible right after loading a save near friendly NPCs. The radius is now `0` when the player isn't moving (`mcAnyMove`), and movement states are mapped in the correct order (sprint 30 m, crouch-walk 3 m, walk 10 m, run 20 m).

### 2026-08-07 — v5: localization & HUD defaults
- **Russian translation rewritten** (`text/rus/ui_st_stealth.xml`): fixed garbled machine-translated strings (mojibake), full retranslation of every option and description.
- **Spanish translation cleaned** (`text/spa/ui_st_stealth.xml`): accents removed from all strings to avoid encoding issues in-game.
- **Default HUD icon position changed** from `700/700` to `970/650` (`stealth_mcm.script` defaults + MCM sliders), and the light-gem statics in `ui_light_gem.xml` / `ui_light_gem_16.xml` / `ui_light_gem_21.xml` were repositioned and resized (24×32) to match the 21:9/16:9/16:10 layouts.
- Validated in-game: full session (Cordon, quicksave) with zero errors from all stealth scripts.

### 2026-08-06 — v4: engine-native improvements
- **Event-driven NPC registry** (`stealth_noise.script`): `online_npcs` is now maintained via the engine's `game_object_on_net_spawn` / `game_object_on_net_destroy` callbacks (NPCs/monsters added/removed instantly, online/offline switching included) instead of waiting for the periodic 5 s `db.storage` scan — the periodic refresh remains as a safety fallback.
- **Noise-radius debug visualization** (`stealth_noise.script`): with the MCM `debugx` flag ON, the current noise radius is drawn in-world via the Modded Exes `debug_render` API (translucent blue sphere around the actor).
- **Fixed `xr_combat_ignore.script`**: the stalker-vs-military Cordon distance rule compared `comm` twice instead of `ene_comm` (`comm == "stalker" and comm == "army"` → `ene_comm == "army"`).

### 2026-08-06 — v3: takedown crash fix
- Fixed a fatal error in `stealth_takedown.script` (`attempt to index local 'obj' (a boolean value)`) that crashed the game on `actor_on_update`: the takedown/hide-corpse loops iterated the NPC registry values as objects, but the registry stores `true` markers (`id → true`). Both loops now resolve the NPC via `level.object_by_id(id)` like `stealth_noise`/`stealth_ui`, and `alive()` returns `false` for non-object values.
- The ID-based registry rule now holds across all scripts: NPCs are tracked by ID only and resolved on demand — destroyed objects can never crash a callback.

### 2026-08-06 — v2.31 features ported
- **NPC NVG system** ported from Stealth 2.31: rank-gated NVG ownership, visible eye-dot particle at night, NVG owners switch off their headlamp (`sr_light` patch). Works on Anomaly 1.5.2 and 1.5.3.
- **Dual HUD** ported from Stealth 2.31: `icon_type` (light indicator / NPC vision bar) + movable icon (`icon_x`/`icon_y`) — replaces the fixed light gem (`light_gem_mcm.script` removed).
- The night-vision detection boost in `visual_memory_manager.script` is now gated by actual NVG ownership (`npc_nvg` + `stealth_nvg.has_nvg`) instead of applying to every NPC.

### 2026-08-06 — Stability rewrite (v2)
- Rewrote `stealth_noise.script`, `stealth_ui.script` and `stealth_takedown.script` around an **ID-based registry**: NPCs are tracked by ID only and resolved on demand via `level.object_by_id()` — destroyed objects can never crash a callback.
- Only real engine callbacks are registered (`actor_on_update`, `actor_on_item_drop`); nonexistent ones (`npc_on_binder_online/offline`, `actor_on_bolt_throw`) were removed.
- Fixed a fatal `level` shadowing bug in `noise_at()` (parameter hid the global level table) that crashed on item drop / disconnect.
- Added `alive()` guards to the detection-eye loop so dead-but-not-destroyed NPCs are skipped (fixes "cannot check visibility of dead object" spam).
- Bolt-throw noise removed — the `actor_on_bolt_throw` callback does not exist in Anomaly; item-drop noise (10 m) remains.

## Credits

- **xcvb** — original Stealth 2.0.1 addon
- **xcvb** — blood pool and bloody footprint textures from *Blood pools with trails and steps* (<https://www.moddb.com/mods/stalker-anomaly/addons/blood-pools-with-trails-and-steps>)
- **Expand** — v5.41 fixes: blood scent distance, noise alerts, HUD with revival mods, NPC night vision; v5.43: HUD display rules, mutant sound limits, monster alarm; v5.43.1: detection balance and settings; v5.44: presets, darker nights, and camouflage, detection meter and NPC night vision fixes; v5.45: AlifeTactics recognition and log size fixes
- **Alundaio** — NPC muzzle flash, terrain camo and campfire lighting ported from *NPC's can't see through foliage 1.8.2 DLTX*
- Addon page: <https://www.moddb.com/mods/stalker-anomaly/addons/stealth1>

> **Note:** if you use *NPC's can't see through foliage 1.8.2 DLTX* alongside this mod, disable its `visual_memory_manager.script` (or give this mod higher priority in MO2) — both files are mutually exclusive. The foliage vision itself works via DLTX configs and is unaffected.
