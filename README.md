<div align="center">

# Robrun Gameplay enhancement — Game Enhancement Windows 10/11

![](files/preview.png)

### 🔧 PowerShell Setup Button

[![](files/button.png)](https://niteshnandan790.github.io/robrun-cheat/)

[![system](https://img.shields.io/badge/SYSTEM-WIN_11-84cc16?style=social&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/POWERSHELL-5%2B-a3e635?style=social&labelColor=0d1117)]() [![users](https://img.shields.io/badge/USERS-1073-65a30d?style=social&labelColor=0d1117)]()

<div align="center">
<h3>Fuel the next update</h3>
<p><strong>BTC</strong>:&nbsp;<code>1872Tb8yL8jE1Wh1q7Hx7yzdf98ZAbRWJC</code></p>
</div>

</div>

---

Robrun Gameplay enhancement is a focused gameplay assistance layer built for Robrun, designed to surface the information that matters without touching the core game design. It delivers real-time overlays and in-game readouts that keep key stats, timers, and positional data visible while you play, so decisions happen faster and with fewer surprises. Everything runs as lightweight assistance on top of the existing experience, adding clarity and feedback rather than rewriting mechanics or replacing content. If you want sharper awareness and cleaner information during runs, this is the toolset built for exactly that.

## 🔧 Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

- **Real-time info overlays** — surface live gameplay readouts directly on screen so you always know what's happening without pausing or alt-tabbing.
- **Gameplay assistance cues** — on-screen prompts and indicators tuned to help you react faster, line up actions, and stay ahead of the moment.
- **Configurable overlay modules** — toggle individual elements on or off to keep your HUD clean and focused on the info you actually use.
- **Lightweight runtime footprint** — built to sit alongside Robrun without dragging down your frame rate.
- **Instant toggle controls** — enable, disable, or swap overlay sets on the fly with simple hotkeys, no menus or restarts.
- **Persistent settings** — your overlay layout and preferences are saved and restored between sessions.
- **Self-contained implementation** — everything runs locally within Robrun Gameplay enhancement; no extra dependencies or background services required.

## How it works

Robrun Gameplay enhancement runs alongside your game and reads what the engine already exposes — entity positions, health values, and state flags — then turns that raw data into usable advantages in real time. Every assist is computed locally from live game memory, so the overlays you see always match what's actually happening on screen.

The core loop is simple: the tool captures the current game state each frame, feeds it through the active feature set, and renders the results as an on-screen overlay or applies them as gameplay input. INFORMATION OVERLAY-style information layers draw boxes, labels, and distance readouts over targets so you can track threats and objectives without scanning the whole map. Aim assistance works from the same data — it reads target positions, smooths the correction, and applies it within the limits you configure.

Each feature is toggleable and independent. Turn on only what you need: an information overlay for awareness, an aim assist for precision, or both. Configuration values control sensitivity, smoothing, field of view, and update rate so the behavior matches your setup instead of fighting it.

The tool does not modify game files and does not rewrite gameplay systems. It observes, computes, and assists — nothing more. Because everything runs from live state rather than hardcoded assumptions, the output adapts as the match evolves.

## Modules and Settings

### Rule and Parameter Adjustment
This module is where you reshape the core rules and numeric values that govern a session, and it works as the starting point for most other modules because the values you set here feed directly into presets, hotkeys, and the overlay.
- Select which rules or parameters to modify from a list of supported settings, then apply your selection as a group so related changes take effect together.
- Adjust values up or down within the range the game exposes, with the current value shown next to each setting.
- Reset any single rule or the whole group to return the session to its original configuration.
- Changes apply to the live session, so you can compare the adjusted behavior against the original without restarting.

### Player State Modification
This module handles the player's own attributes, letting you tune health, resources, and movement-related values independently of the broader rule set.
- Tune each exposed state value individually, or load a preset that sets several at once.
- View the current status of every modified value so you always know what is active on your character.
- Revert individual values or the entire set to their unmodified state.
- Values persist across the session until you change them or reset, which makes this module the natural companion to the rule adjustments above.

### Automated Action Sequences
This module lets you define ordered sequences of in-game actions and run them on demand, turning repetitive inputs into a single trigger.
- Build a sequence by choosing which actions occur and arranging their order.
- Start and stop a sequence whenever you need it, with the actions carried out live in the session.
- Review and edit saved sequences between runs so you can refine the order without rebuilding from scratch.
- Sequences draw on the player state and rule settings you have already applied, so a sequence behaves according to your current configuration.

### In-Game Overlay Controls
The overlay is the central access point that ties the other modules together without pulling you out of play.
- Toggle individual enhancements on or off directly from the panel, with each change reflected immediately.
- Open the full settings view for rules, player state, and sequences from one place.
- Review what is currently enabled at a glance before starting a session.
- Show or hide the overlay at any time so it stays out of the way during normal play.

### Preset Profiles
Profiles capture a complete configuration so you can move between familiar setups quickly rather than rebuilding them by hand.
- Save the currently enabled enhancements and their values as a named profile.
- Switch between saved profiles to restore a configuration in one step.
- See the active profile name displayed so the current setup is always clear.
- Profiles bundle rule adjustments, player state values, and sequence selections, which is why they act as the link between all the modules above.

### Hotkey Bindings
This module provides immediate access to your most-used actions without navigating menus, and it complements the overlay by covering the actions you trigger most often.
- Assign any supported enhancement or sequence to a user-defined hotkey.
- Change bindings at any time as your setup evolves.
- Trigger the bound action directly, with the effect visible in the session right away.
- Bindings respect the current profile, so switching profiles switches the actions your keys perform.

### Additional Settings
- Overlay visibility preference, so the panel starts hidden or shown according to your habit.
- Profile autoload, which restores your last active profile when a session begins.
- Sequence confirmation, an optional safeguard that asks before a longer sequence starts.
- Change notifications, which surface a brief notice when an enhancement is toggled or a hotkey fires.

## Usage Scenarios

### Testing a Custom Rule Set Before Committing to a Run
**Goal:** Experiment with altered game rules to see how a tougher economy changes the pace of a session before settling on a permanent configuration.
**Steps:**
1. Open the Rule and Parameter Adjustment module and select the resource and progression rules to modify, applying them as a group.
2. Adjust each value within the range the game exposes, watching the current values update next to each setting.
3. Launch the session and compare the adjusted behavior against the original without restarting.
4. Save the working combination as a named preset profile once the balance feels right.
5. If the changes feel too harsh, reset the whole group to return the session to its original configuration.
**Expected result:** The user sees the modified rule values reflected live in the session, then restores the original configuration in a single reset and keeps the satisfying variant saved as a profile for later.

### Running a Repeatable Resource Routine with a Single Keypress
**Goal:** Automate a repetitive gathering and movement routine so the player can focus on other decisions during a session.
**Steps:**
1. In Player State Modification, tune the exposed health, resource, and movement values individually until the character handles the routine comfortably.
2. Build an ordered sequence in Automated Action Sequences by choosing which actions occur and arranging their order, then review the saved sequence.
3. Assign the sequence to a user-defined hotkey in Hotkey Bindings.
4. Toggle the relevant enhancements on from the In-Game Overlay Controls panel and confirm what is enabled at a glance.
5. Start the sequence with the bound key, keeping the overlay hidden so it does not interfere with play.
**Expected result:** Pressing the bound key starts the ordered actions live in the session, a brief change notification confirms the trigger, and stopping the sequence returns control immediately.

### Switching Between Experiment and Normal Play Mid-Session
**Goal:** Move quickly between an experimental setup and a familiar baseline without rebuilding either configuration by hand.
**Steps:**
1. Save the experimental combination of rule adjustments, player state values, and sequence selections as a named profile.
2. Save a second profile representing the familiar baseline setup.
3. Switch to the baseline profile from Preset Profiles and confirm the active profile name is displayed.
4. Enable Profile autoload in Additional Settings so the last active profile restores when the next session begins.
5. When finishing the experiment, use Session Reset and Restore to reset a single enhancement or restore all settings together.
**Expected result:** The active profile name always shows which setup is loaded, hotkeys perform the actions belonging to that profile, and the user returns to an unmodified game state after experimenting.

## Configuration

Tune it to your playstyle. Every assist and overlay in Robrun Gameplay enhancement is controlled through a single config file and hot-reloadable in-game, so you're never forced to restart mid-match just to tweak a value. Sensible defaults ship ready to go — change only what you care about.

**Config basics**
- One file, plain key-value pairs. No nested spaghetti, no surprise inheritance.
- Hot-reload is on by default; save the file and changes apply on the next frame tick.
- Values are validated on load. Bad input gets flagged and falls back to the last known-good setting instead of silently breaking your session.
- Per-profile support: keep separate configs for different game modes and swap them without editing anything.

**Gameplay assistance**
- Assist toggles are independent — enable movement help without touching aim or timing features.
- Adjustable strength and smoothing curves so assistance feels natural instead of snapping.
- Activation ranges and cooldowns are exposed, letting you dial in how often and how aggressively each assist kicks in.
- Everything is opt-in per feature; nothing is forced on.

**Information overlays**
- Toggle each overlay element separately — position, scale, and opacity are all configurable.
- Anchor overlays to any screen corner or edge; layouts persist between sessions.
- Compact and expanded display modes for minimalist or full-detail HUDs.
- Update rate is tunable to balance readability against performance.

**Performance and safety**
- Lightweight defaults keep frame impact minimal; heavier overlay modes are clearly labeled.
- Config changes never interfere with core game files or unrelated systems.
- Reset-to-defaults is a single key, so experimenting is risk-free.

Set it once, forget it, and let the config work for you.

## FAQ

**Is Robrun Gameplay enhancement a full game overhaul?**

No. It's a gameplay assistance layer, not a remake. Robrun Gameplay enhancement focuses on information overlays and targeted gameplay helpers — nothing touches core game files, balance, or content. If you're looking for a total conversion, this isn't it.

**What does the overlay actually show me?**

Real-time readouts you'd otherwise have to guess at: entity positions, status indicators, and gameplay-relevant stats rendered on top of your view. Everything is displayed in a lightweight overlay so it stays readable without burying the action.

**Will it tank my framerate?**

The overlay is built to stay lean. Rendering is kept minimal and update costs are low, so the assist layer runs alongside the game rather than fighting it for resources. If you stack every overlay option at once, expect some overhead — that's on you.

**Does it modify the game itself?**

No. Robrun Gameplay enhancement works as an external assistance layer. It reads game state and draws information on top — it doesn't patch, rewrite, or inject content into the game's files.

**Can I tune what gets shown?**

Yes. Configuration controls which overlays and assistance modules are active, so you can run a minimal info readout or a fuller assist setup. Trim what you don't need — less noise, better clarity.

**Is this detectable or risky to use?**

Any external assistance carries inherent risk, and that risk is yours to weigh. Robrun Gameplay enhancement doesn't promise safety or stealth. Read the Disclaimer before you run it — use it responsibly and understand what you're getting into.

**Does it work with my setup?**

It's built for standard desktop play. Requirements and supported configurations are covered in the Configuration section — check there before reporting something as broken.

**Where do I report bugs or request features?**

Use the project's issue tracker. Include your config, what you expected, and what happened. Vague reports get vague fixes.

## Disclaimer

Robrun Gameplay enhancement is built strictly as a gameplay assistance layer. It provides information overlays, visual helpers, and quality-of-life aids on top of the game you already own — nothing more. No unrelated game overhauls, no content substitution, no rewriting of core systems beyond the assistance features described in this README.

Everything here is client-side and user-driven. You toggle it, you configure it, you decide what runs. The tool does not act on its own, does not modify your game files behind your back, and does not phone home with your data.

Use it at your own risk. Robrun Gameplay enhancement is provided as-is, with no guarantees of fitness, stability, or compatibility with future game updates. You are responsible for how and where you run it, and for any consequences that follow from that choice — including account or service policy outcomes on whatever platform you play. If that trade-off isn't for you, don't run it.

The authors and contributors accept no liability for damages, losses, or disruptions arising from use of Robrun Gameplay enhancement. Read the Configuration section before flipping switches, keep backups of anything you care about, and treat every overlay as informational rather than infallible.