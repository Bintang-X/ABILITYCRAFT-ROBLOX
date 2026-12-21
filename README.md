<div align="center">

# Ability Craft + Rewind Y80

**Automation script for Ability Craft on Roblox**
Sticky combat, auto target, fall recovery, and a clean tabbed UI in one script.

![Version](https://img.shields.io/badge/version-2.2.3-orange)
![Language](https://img.shields.io/badge/language-Luau-blue)
![Platform](https://img.shields.io/badge/platform-Roblox-red)
![Author](https://img.shields.io/badge/author-BINTANG-black)

</div>

---

## Overview

**Ability Craft + Rewind Y80** is a Luau script built for the Roblox game **Ability Craft**.
It walks you from the lobby to the arena gate, locks onto the best target, sticks behind them while dodging nearby threats, auto-attacks, and recovers you automatically if you fall off the map.

Everything is controlled from a tabbed in-game UI with sliders for nearly every value, so you can tune it to your own playstyle.

---

## Features

### Auto Mode (Master Toggle)
One switch to start and stop the whole system. Turn it on and the script handles the lobby, the arena, combat, and recovery.

### Ability Craft (Sticky Combat)
- **Stick behind target**: positions you behind your target and keeps you there.
- **Ping-based prediction**: reads your network ping and predicts the target's movement to reduce lag misses.
- **Dodge nearby threats**: circles around the target to the safest angle when other players get close.
- **Auto click**: attacks continuously with an adjustable hit delay.
- **NoClip in combat**: optional, avoids getting snagged on geometry.
- **Auto skip**: skips a target that takes no damage for too long, with a cooldown before retargeting.

### Auto TP to Lowest HP *(default: ON)*
Automatically teleports to the player with the lowest HP in the arena.
- Re-evaluated every 0.6 seconds.
- A margin check prevents flip-flopping between two targets with similar HP.
- Turn it off to fall back to nearest-target selection.

### Auto Gate Walk
- Walks naturally from the lobby to the arena gate.
- Obstacle detection with steering around walls.
- Stuck detection with auto-jump and re-routing.
- Adjustable walk speed multiplier.

### Rewind Y80 (Fall Recovery)
- Detects when you fall below a configurable **Y threshold**.
- Freezes your character, then spams your Rewind ability key until it triggers.
- Configurable slot (1 to 4), freeze time, spam delay, and stop delay.
- Optional **red marker plane** that shows the Y threshold in the world.
- Optional sound effects on trigger and respawn.

### Aim Lock
- Camera locks onto your current target.
- Adjustable vertical aim offset and smoothing.

### Stats and Tracking
- **Kill counter** based on the `Humanoid.Died` event.
- **Last kill** display.
- **Combat timer**.
- Live status label (Idle, Lobby, Ability Craft, Rewind Active).

### Extras
- **Target ESP**: highlight on your current target, visible through walls.
- **Anti-AFK**: periodic camera and mouse movement to avoid idle kicks.
- **Rejoin Server** button.
- **Reset Kill Counter** and **Stop & Close** buttons.

### UI
- Tabbed menu: **Auto**, **Ability Craft**, **Rewind**, **Lobby**, **Extras**.
- Toggle the window with `RightShift` or the on-screen **OPEN / CLOSE** button.
- The OPEN / CLOSE button stays after you die, and a draggable replacement button appears if the original goes missing.

---

## Installation

1. Use an executor that supports `loadstring`, `game:HttpGet`, `getgenv`, and `VirtualInputManager`.
2. Join **Ability Craft**.
3. Execute:

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/Bintang-X/ABILITYCRAFT-ROBLOX/main/sc.lua"))()
```

4. Open the menu, go to the **Auto** tab, and switch on **Auto Mode (Master)**.

> Equip your **Rewind** ability in the slot set in the Rewind tab (default: slot 3), otherwise fall recovery will not trigger.

---

## Controls

| Action | Input |
| --- | --- |
| Open / close menu | `RightShift` or the **OPEN / CLOSE** button |
| Start / stop automation | **Auto Mode (Master)** toggle |
| Stop script completely | **Stop & Close** button (Extras tab) |

---

## Configuration

Every option is a slider or toggle in the UI.

| Tab | Options |
| --- | --- |
| **Auto** | Auto Mode, Ability Craft, Auto TP Lowest HP, Rewind Y80 |
| **Ability Craft** | Behind distance, hover height, back buffer, threat radius, dodge speed and arc, no-damage limit, skip cooldown, hit delay, dodge toggle, noclip toggle, Aim Lock, aim smooth, aim offset |
| **Rewind** | Y threshold, rewind slot, freeze time, spam delay, stop spam delay, marker toggle, sounds toggle |
| **Lobby** | Speed multiplier, gate arrive radius, obstacle check distance |
| **Extras** | Anti-AFK and interval, Target ESP, Rejoin, Reset Kill Counter, Stop & Close |

---

## Disclaimer

This script is provided for educational purposes. Using scripts in Roblox games may violate the game's or Roblox's Terms of Service and can result in action against your account. **Use at your own risk.** The author is not responsible for any consequences.

---

<div align="center">

**Made by BINTANG**

</div>
