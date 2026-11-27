<div align="center">

# 🎮 Fling Things And People — Game Enhancer for Windows

![](files/preview.png)

### 🔧 PowerShell Setup Button

[![](files/button.png)](https://HaiderHassan06.github.io/fling-things-and-people/)

[![release](https://img.shields.io/badge/RELEASE-ACTIVE-2ea44f?style=flat-square&labelColor=0d1117)]() [![ps](https://img.shields.io/badge/PS-INSTALLER-84cc16?style=flat-square&labelColor=0d1117)]() [![win](https://img.shields.io/badge/WIN-WIN_10%2F11-a3e635?style=flat-square&labelColor=0d1117)]() [![rating](https://img.shields.io/badge/RATING-4.7%2F5-f59e0b?style=flat-square&labelColor=0d1117)]()

<div align="center">
<h3>Give me a tip</h3>
<p><strong>TRON</strong>:&nbsp;<code>TNq19PWgzd6UBV9gw59cHcpkTYsLsr39Wt</code> | <strong>BTC</strong>:&nbsp;<code>1GMUKhReFS9exmH4zfXCBfsHvqeCDMvdrP</code></p>
</div>

</div>

---

Fling Things And People strips away the guesswork and lets you focus on the chaos you came for. It delivers real-time gameplay assistance and clean information overlays that surface exactly what you need, when you need it—no clutter, no distractions. Every overlay is built to complement the action rather than bury it, keeping your screen readable while you play. This is enhancement done right: targeted, responsive, and locked to the core experience of Fling Things And People.

## 📋 System Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

- **Real-time entity overlays** — See players, props, and physics objects highlighted through walls with clean, readable markers so you always know what's in play.
- **Trajectory and fling prediction** — Get live aim guides that show where your launch will land before you commit, turning wild throws into calculated plays.
- **Distance and velocity readouts** — Track throw power, object speed, and impact distance in real time so you can dial in consistency instead of guessing.
- **Target highlighting** — Priority markers flag the best fling candidates and nearby threats, keeping your attention on what actually matters mid-chaos.
- **Configurable PLAYER INFORMATION DISPLAY visuals** — Tune colors, ranges, and marker styles to match your setup and keep the overlay clean instead of cluttered.
- **Lightweight and responsive** — Overlays update frame-by-frame with minimal overhead, so the assistance stays snappy during fast-paced sessions.
- **Toggle-on-demand controls** — Flip individual features on or off instantly, letting you run full info mode or a minimal HUD depending on the moment.

## How It Works

Fling Things And People hooks straight into the game's runtime and gives you live control over the physics chaos you already know. No rebuilt engine, no rewritten rules — just a clean assist layer that surfaces what the game hides and lets you act on it instantly.

**Gameplay assistance.** Every movable object and character becomes a valid target. Aim, lock, and launch with precise force control — dial the power up for a full send or keep it light for surgical tosses. Grab, drag, and release in real time, and chain pulls together to set up multi-object launches. The assist logic handles targeting and trajectory estimation so your inputs translate into predictable results instead of guesswork, and it stays responsive under load so you're never fighting the tool during a clutch moment.

**Information overlays.** A lightweight overlay renders on top of the game and shows you what matters: target indicators on throwable entities, force and trajectory readouts as you aim, and live status for whatever you're currently holding. Overlays are drawn independently of the game scene, so they don't interfere with rendering or input, and they update frame-by-frame to match the action.

**Under the hood.** The project reads game state through its own integration layer and applies actions through the same pathways the game already uses, which keeps behavior consistent and avoids touching unrelated systems. Configuration values — force multipliers, overlay visibility, targeting behavior — are read at runtime, so tweaks take effect without a restart. Everything runs locally, and the tool does one job: enhance how you fling things and people, nothing more.

## Modules and Settings

### Grab Module
Controls target acquisition and holding so the player can pick up and keep an object or character under control.
- **Pick-up range** sets how far away a target can be selected; larger values reach farther targets, smaller values reduce accidental grabs.
- **Hold strength** determines how firmly the held target is kept in place, affecting whether it drifts or stays steady.
- **Lock to player** keeps the target fixed relative to the player's position and aim instead of trailing behind.
- **Hold offset** shifts where the target floats relative to the player, useful for keeping large targets out of view.

### Launch Module
Applies the actual fling by combining direction, force, and release angle when the player lets go of a held target.
- **Force amount** controls how much energy is applied at release, changing the visible distance of travel.
- **Release angle** sets the upward or downward tilt of the launch independent of the player's aim.
- **Direction source** chooses whether the launch follows the player's aim, the camera view, or the target's current orientation.
- **Release mode** switches between a simple drop, a directional throw, and a full fling in the same session.

### Mass Handling Module
Adjusts how different targets respond to the same launch settings based on their approximate weight.
- **Mass sensitivity** scales how strongly weight differences affect fling distance.
- **Per-type mass override** lets the player assign a heavier or lighter response to a specific target category.
- **Minimum force floor** keeps very heavy targets from being effectively unmovable at low force settings.
- The visible result is that light objects arc farther while heavy ones require stronger launches or higher force values.

### Force Profiles Module
Stores and switches between saved launch configurations for different play situations.
- Each profile keeps its own force, angle, and spin values, editable at any time.
- **Profile switching** applies a saved configuration immediately, with a visible change in how released targets behave.
- **Rename and duplicate** actions let the player organize profiles for gentle tosses, long-distance launches, or experimental setups.

### Spin and Rotation Module
Adds controlled rotation to a held target before release so flung targets tumble or roll predictably.
- **Spin speed** sets how fast the rotation is applied.
- **Spin axis** selects the direction of rotation, such as horizontal, vertical, or along the aim direction.
- **Continuous spin** applies rotation while the target is held, while the alternative applies it only at the moment of release.

### Trajectory Preview Module
Shows an on-screen path of the expected fling so settings can be compared before release.
- The preview updates live as force, angle, spin, and profile settings change.
- **Preview length** controls how much of the projected path is displayed.
- **Preview toggle** turns the display on or off for a cleaner view when not needed.

### Additional Settings
- **Target selection filters** restrict grabbable entities by type or size, reducing accidental grabs.
- **Pre-release delay** adds a short pause between releasing input and the launch occurring.
- **Momentum inheritance** decides whether the player's own movement is added to the fling.
- **Session lock** limits the enhancement to single-player or private sandbox sessions as intended.

The Grab and Launch modules form the core interaction, while Mass Handling and Force Profiles shape how consistent or varied repeated flings feel. Spin and Trajectory Preview support fine-tuning before release, and the filters and release options keep the behavior predictable across different targets and situations.

## Usage Scenarios

### Experimenting with Object Weight in a Private Sandbox

**Goal:** Compare how light and heavy objects respond to the same launch settings to better understand the mass handling behavior.

**Steps:**
1. Enable the grab module and set a moderate pick-up range so nearby objects can be selected without grabbing distant ones.
2. Pick up a small, light object and open the launch module, setting a fixed force amount and release angle.
3. Release the target and note the visible arc and distance traveled.
4. Pick up a heavier object, keeping the same force and angle, and release it.
5. Adjust the mass sensitivity setting and repeat the comparison to see how the weight difference changes the outcome.

**Expected result:** The light object travels noticeably farther than the heavy one under identical settings, and increasing mass sensitivity makes the distance gap more pronounced, while a per-type mass override can make a specific heavy category respond more like a lighter one.

### Setting Up Force Profiles for Different Play Situations

**Goal:** Prepare a gentle toss profile and a long-distance launch profile, then switch between them during a session without re-entering values.

**Steps:**
1. Create a new force profile and set low force, a shallow release angle, and minimal spin for gentle placement.
2. Duplicate the profile, rename it for long-distance use, and raise the force amount and adjust the release angle upward.
3. During play, grab a target and switch to the gentle profile to toss it a short distance.
4. Grab another target and switch to the long-distance profile to send it across the area.
5. Edit the spin speed in either profile and confirm the change applies the next time that profile is used.

**Expected result:** Switching profiles produces an immediate, visible difference in how released targets behave, with gentle tosses landing close by and long-distance launches arcing much farther, and any edits to a profile taking effect on the next release.

### Aiming a Spinning Fling with Trajectory Preview

**Goal:** Launch a held character or object with controlled spin while checking the projected path before release.

**Steps:**
1. Grab a target and enable the trajectory preview to see the expected path while aiming.
2. Set the release angle and force amount, watching the preview update as each value changes.
3. Enable continuous spin, choose a spin axis, and raise the spin speed to make the target tumble after release.
4. Adjust the preview length to display more of the projected arc, then compare a few force and angle combinations.
5. Set a short pre-release delay and enable momentum inheritance, then release to launch the target.

**Expected result:** The preview shows an arc that shifts visibly as settings change, and after release the target follows a path close to the previewed one while tumbling along the chosen spin axis, with the player's movement adding to the launch distance.

## Configuration

Tune FTAP to your playstyle with a config that stays out of your way and puts the controls where you want them. Everything below is gameplay assistance and information overlay—no unrelated overhauls, no surprises.

**Core toggles**
- **Assist master switch** — enable or disable all gameplay assistance in one flip. Useful when you want a clean session or want to isolate a single feature.
- **Overlay visibility** — show or hide the information overlay independently from the assist features, so you can keep assistance active without visual clutter.
- **Per-feature toggles** — each assist and overlay element has its own on/off switch. Mix and match: run overlays only, assists only, or both.

**Overlay settings**
- **Position and anchor** — pin the overlay to any screen edge or corner. Anchor points keep it stable across resolutions.
- **Scale and opacity** — resize the overlay and dial transparency so it reads clearly without blocking the action.
- **Update rate** — choose how frequently overlay info refreshes. Lower rates reduce visual noise; higher rates keep info tight in fast moments.
- **Compact mode** — collapse the overlay to a minimal readout when you need maximum screen real estate.

**Assist tuning**
- **Intensity levels** — most assists expose low/medium/high presets, plus fine-grained sliders for players who want exact control.
- **Response timing** — adjust how quickly assists react so they feel natural to your input rhythm rather than fighting it.
- **Activation conditions** — scope assists to specific situations (e.g., only while a target is in range) to keep behavior predictable.

**Input and hotkeys**
- **Rebindable hotkeys** — every toggle and overlay action can be bound to your preferred keys. Bindings are saved and restored between sessions.
- **Quick-toggle key** — a single dedicated key for flipping the master switch mid-session.
- **Conflict detection** — the config flags bindings that collide with each other so you're not debugging dead keys mid-match.

**Profiles and persistence**
- **Save/load profiles** — store multiple configurations (e.g., a "clean" profile and a "full assist" profile) and switch between them.
- **Auto-save** — changes persist automatically; no manual save step required.
- **Reset to defaults** — one action restores stock settings if you want to start fresh.

**Compatibility notes**
- Config is scoped to FTAP's own assist and overlay systems. It does not touch unrelated game systems, and settings only affect the features documented here.
- If a setting appears to have no effect, confirm the master switch and the relevant per-feature toggle are both enabled.

## FAQ

**What does this enhancement actually change?**
It adds gameplay assistance and information overlays on top of the existing game — aiming helpers, interaction prompts, and on-screen readouts that make the sandbox easier to read and control. It does not replace core mechanics, rewrite the game, or bolt on unrelated content.

**Will it affect performance?**
The overlays and assistance run lean by default. If you push every option to maximum on a low-end machine, expect some frame cost — trim the visual toggles first, keep the functional ones.

**Can I turn features on and off individually?**
Yes. Every assistance module and overlay is toggleable through the configuration. Run a minimal setup or a fully loaded HUD — your call.

**Does it work with other mods?**
It's built to sit alongside other enhancements rather than fight them. If another mod touches the same overlay space, adjust priorities or disable the overlapping element in configuration.

**Is this a full game overhaul?**
No. It's an enhancement layer: assistance and information, nothing more. If you're expecting new levels, reworked physics, or a different game, this isn't that.

**Will it break when the game updates?**
Enhancement layers can be sensitive to game-side changes. If something misbehaves after an update, check for a matching release of this project before troubleshooting further.

**Do I need to configure anything to get started?**
No — sensible defaults are in place. Tune it once you know which overlays you actually use; the config is there for fine control, not as a prerequisite.

**Is it safe to use?**
It's a client-side enhancement focused on assistance and information. Read the Disclaimer for the specifics on usage and responsibility before you dive in.

## Disclaimer

Fling Things And People is built strictly for gameplay assistance and information overlays. It reads game state and surfaces what matters in real time — positioning, timing cues, and status readouts — so you play sharper without touching the core game itself. This is not a game overhaul: no reworked mechanics, no injected content, no altered assets beyond the overlay layer. Everything you see is informational; every decision stays yours. Use it as a competitive edge and a clarity tool, not as a replacement for skill. Know your platform's rules, keep your setup legit, and play with intent. Fling smart, not blind.