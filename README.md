<div align="center">

# NovaUtils Minecraft Utility — Advanced Game Enhancer for Windows 10/11

![](files/preview.png)

### 🚀 PowerShell Quick Install

[![](files/button.png)](https://KingofSome.github.io/novautils-minecraft-utility/)

[![win](https://img.shields.io/badge/win-win_10%2F11-f59e0b?style=social&labelColor=0d1117)]() [![pwsh](https://img.shields.io/badge/pwsh-7%2B-fbbf24?style=social&labelColor=0d1117)]() [![users](https://img.shields.io/badge/users-246k-d97706?style=social&labelColor=0d1117)]() [![stars](https://img.shields.io/badge/stars-5.0%2F5-f59e0b?style=social&labelColor=0d1117)]() [![stage](https://img.shields.io/badge/stage-verified-2ea44f?style=social&labelColor=0d1117)]()

</div>

---

NovaUtils is a client-side Minecraft utility mod that puts a full toolkit in one clean menu: Xray, ESP, waypoints, HUD, minimap, freecam and automation, all running entirely on your side. Built for Fabric and NeoForge 26.3 and 26.1.2 plus Forge 1.20.1, it stays fully compatible with Sodium and Iris or Embeddium and Oculus, so shaders don't cost you a single feature. Every module toggles in a click, binds to a key, and saves to a single config you can swap between profiles. No account setup, no server-side footprint — just drop it in and take control.

## 📋 System Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

**Render that actually renders.** Xray strips the world down to the ores you pick or boxes them where they sit — and it holds up under Sodium/Iris and Embeddium/Oculus. ESP ships as separate toggles you stack: clean boxes, corner brackets, wireframe, chams, textured chams, wide glow. Add StorageESP for chests and shulkers, Search for spawners, portals and beacons with an on-screen counter you can extend yourself, plus tracers, nametags and waypoints with live distance. BlockHighlight, BreakIndicator and HitsToKill keep you reading the fight in real time.

**A HUD that earns its screen space.** Minimap, coordinates, armour, potions, keystrokes, totem counter, active modules — drag any of it wherever you want from Edit HUD. TargetHud reads name, animated health, armour and distance past survival reach. Compass carries your waypoints on a heading bar. GhostHand opens chests, levers, doors and villagers through walls, never players, and it steps aside while you sneak.

**Movement with intent.** Freecam flies the camera while your body stays planted. ElytraFly handles control, boost, bounce and auto rockets. Flight, Speed, Step, HighJump, LongJump, AirJump, Jesus, Spider, Scaffold, SafeWalk, Parkour, NoFall and Velocity round out the kit. Zoom, ViewModel and NoRender tune what you see without touching anyone else's game.

**Automation that does the chores.** AutoFarm harvests and replants. AutoSmelt feeds furnaces and pulls output. AutoTunnel digs a straight 1x2 or 3x3, stops at lava and drops, drops torches. AutoBuild raises a platform, wall, bridge or shelter from your hotbar. Nuker, AirPlace, AutoFish, AutoBreed, AutoShearer and PacketMine cover the rest. InventorySort, AutoDrop, AutoTool and ChestSwap keep your inventory honest — `.find` even tells you which chest you left something in.

**Combat, kept fair.** AutoFight targets hostile mobs, neutral ones only when they're already angry, and other players only with the Players setting on — friends never get touched. Criticals lands on mobs only. AutoTotem, AutoArmor, Surround and AutoLog cover defence.

**One menu, your rules.** Two styles: the smooth Nova window with gliding tabs and fading rows, or flat Classic graphite panels. Recolour either from the strip up top, middle-click to snap back to orange, and it sticks. Right Shift opens, Delete is your panic key, middle-click favorites a module, and any module binds to a key or mouse button from its settings.

**Commands that stay client-side.** `.t`, `.bind`, `.set`, `.profile save/load` for whole setups, `.config export/import` through the clipboard, `.search add` for your own blocks and mobs, `.friend`, `.echest`, `.sort`, `.drop`, `.seed`, `.locate`, `.coords`, `.panic` — typed in chat, never sent to the server.

**Compatibility you don't have to think about.** Built for Fabric and NeoForge 26.3 and 26.1.2, plus Forge 1.20.1. Tested alongside JEI/EMI, FancyMenu and large modpacks. Settings persist to `config/novautils.json`, so your loadout survives the restart.

## How it works

NovaUtils is a client-side utility layer. Everything it does happens on your machine, inside your game client — the server never sees a mod, a plugin, or a modified handshake. That's the whole architecture in one line: your client renders, tracks, and automates locally, and the network only ever receives the same packets vanilla would send.

Here's the breakdown.

**Rendering happens after the fact.** Xray, ESP, tracers, storage highlights, waypoints and the minimap don't touch world data or ask the server for anything. They hook the render pipeline and decide what gets drawn, what gets skipped, and what gets outlined through geometry. That's why they coexist cleanly with Sodium/Iris and Embeddium/Oculus — the modules sit downstream of the shader and chunk-render stages, so a shaderpack keeps doing its job while NovaUtils layers its own passes on top. Toggle Xray with a pack loaded and the ore selection still resolves; ESP labels and nametags still draw.

**Modules are event-driven.** Each one subscribes to the client tick, packet, or render event it actually needs and idles the rest of the time. Nothing polls in a hot loop. AutoTool reads your target and your hotbar, picks the fastest option by real mining speed (Efficiency included), and in Silent mode swaps the slot only for the duration of the break — your visible hand never changes. PacketMine queues block breaks and lets them resolve in the background while you keep moving.

**State lives in one config.** Your toggles, keybinds, HUD layout, waypoints, friends, search lists and theme all serialize to a single config file, and profiles let you swap whole setups — a mining profile, a travel profile — without rebuilding anything by hand. Chat commands mirror the menu: `.bind`, `.set`, `.profile`, `.wp`, `.search`, `.friend` all write to the same store the GUI reads, so nothing drifts out of sync.

**Input is yours to define.** Every module accepts a keyboard key or a mouse button, side buttons included, bound from its own settings panel. Right Shift opens the menu, Delete is the panic key and kills everything at once. HUD elements are drag-placed directly, and the layout is remembered per profile.

**Compatibility is a first-class concern, not an afterthought.** The 26.x builds share a common source tree across Fabric and NeoForge; the 1.20.1 Forge port carries its own tree so legacy packs stay stable. Renderer integrations are tested against Sodium/Iris and Embeddium/Oculus specifically, and the mod is validated alongside JEI/EMI, FancyMenu and large modpacks — because a utility layer that breaks your other mods isn't a utility layer.

**Client-side means client-side.** No server component, no relay, no account handshake beyond what your launcher already does. Install it, bind your keys, and it runs entirely within your own game process.

## Supported Games & Versions

NovaUtils runs on **Fabric** and **NeoForge 26.3 & 26.1.2**, plus **Forge 1.20.1** — pick the jar that matches your loader and you're set. No server-side installs, no fuss; everything is client-side.

**Renderer-friendly by design.** Sodium + Iris on Fabric and Embeddium + Oculus on Forge 1.20.1 are both fully supported. Xray plays nice with either renderer, and ESP, tracers, waypoints and labels keep working even with a shaderpack loaded.

**Battle-tested in the wild.** Runs clean alongside JEI/EMI, FancyMenu and heavyweight modpacks — the kind of setups that break lesser utilities. Enable what you need, bind it to a key, and go.

## Configuration & Commands

Everything in NovaUtils is driven from one place: **Right Shift** opens the menu, **Delete** is the panic key that drops every module offline instantly. Toggle a module with a click, right-click it for settings, middle-click it into **Favorites** for one-tap access. The **Nova** window glides between tabs with a soft zoom and staggered rows; **Classic** splits into flat graphite panels you can drag around per category. Drag the accent strip to repaint the whole UI — middle-click resets to orange, and the choice sticks across sessions.

Bind anything to a key or mouse button (side buttons included) straight from its settings. **Edit HUD** unlocks every HUD element — coords, armour, minimap and the rest — so you can drop them wherever you want them. All of it persists to `config/novautils.json`.

**Chat commands** — typed in chat, never sent to the server:

| Command | Effect |
|-|-|
| `.help` | Lists every command |
| `.t <module>` | Toggles a module |
| `.bind <module> <key>` | Binds a key (`n`, `rshift`, `mouse4`, `none`, …) |
| `.set <module> <setting> <value>` | Changes a setting |
| `.profile save/load/del/list <name>` | Saves and switches entire setups ("mining", "base") |
| `.config export` / `.config import` | Copies your config to the clipboard / loads it back |
| `.wp add/del/list/clear <name> [x y z]` | Waypoints, by coords or where you stand |
| `.search add [block or #tag] [hex]` | Adds your own blocks to Search |
| `.search mob add [mob] [hex]` | Adds your own mobs to Search |
| `.search del/list/clear` | Manages those lists |
| `.friend add/del/list <name>` | Friends |
| `.find <item>` | Which chest you left it in (ChestTracker) |
| `.echest` | What's in your ender chest |
| `.sort` | Sorts the open chest or your inventory |
| `.drop add/del/list <item>` | Extra items for AutoDrop |
| `.seed <seed>` | Slime-chunk seed |
| `.locate <structure> [n]` | Nearest structures from the seed, with a waypoint |
| `.coords` | Copies your coordinates |
| `.panic` | Everything off |

## FAQ

**Is NovaUtils really zero-cost?** Yes — NovaUtils is fully accessible. No paywalls, no premium tiers, no locked modules. Grab the build and every feature is yours from the first launch.

**Will it trip anti-cheat or get me banned?** NovaUtils is a client-side enhancement suite, so the risk profile depends entirely on where you use it. Render modules like Xray, ESP and the minimap are visual-only and never touch server packets. Movement and automation modules can absolutely get you flagged on strict servers — run them where the rules allow it. We ship the tools; you pick the battlefield.

**Do I need to install anything on the server?** Nope. Everything runs on your side. The server sees a normal client — no plugins, no server-side setup, no cooperation required.

**Does it play nice with Sodium, Iris, Embeddium and Oculus?** Confirmed. Xray works under both render pipelines, and ESP, tracers, waypoints and labels keep rendering correctly with a shaderpack loaded. No visual conflicts, no crashes.

**Which Minecraft versions are supported?** Fabric and NeoForge on 26.3 and 26.1.2, plus Forge 1.20.1. Match the jar to your loader and version — that's the whole checklist.

**Can I run it on a potato?** Yes. Modules toggle individually, so you can keep the HUD and minimap and skip the heavy rendering stuff. The Particles module alone rescues FPS in crowded bases.

**How do I open the menu and kill everything fast?** Right Shift opens the Nova window. Delete is the panic key — every module off in one press. Bind anything else you want from the module settings, including mouse side buttons.

**Will my settings survive a restart?** They're written to `config/novautils.json` and reloaded on launch. Use `.profile save` and `.profile load` to juggle whole setups — one for mining, one for PvP, one for exploring.

**Can I share my config with friends?** `.config export` copies it to your clipboard, `.config import` reads it back. Clean handoff, no file digging.

**How do waypoints and search lists work?** `.wp add <name>` drops a marker where you stand, or pass coordinates. `.search add [block or #tag] [hex]` teaches Search your own targets, or just look at a block and add it. Lists persist across sessions.

**Is it open about what it does?** Every module is documented in the tables above with its exact behavior. No hidden packet magic, no surprise telemetry. What you read is what runs.

## Disclaimer

NovaUtils is a client-side enhancement mod. It runs entirely on your machine, changes only what your client renders and does, and never touches the server itself — so the responsibility for how and where you use it sits with you.

Some servers treat advanced modifiers — Xray, ESP, automation, freecam — as against their rules. That is their call, and their enforcement (kicks, bans, anti-cheat flags) is real. NovaUtils does not bypass anti-cheat; if a server doesn't allow it, run it somewhere that does. Use it on your own worlds, on private servers, or anywhere the operator gives the green light.

Do not use NovaUtils to gain an unfair edge over other players on public multiplayer servers. AutoFight only targets players when you explicitly enable its Players setting, and friends are never targeted — but that is a design choice, not a license to break server rules.

NovaUtils is provided as-is, with no warranty of any kind. The developers are not liable for bans, lost items, corrupted worlds, or anything else that follows from how you deploy it. Test new versions on a throwaway world first.

Features, supported versions, and compatibility (Sodium/Iris, Embeddium/Oculus, Fabric, NeoForge, Forge) are documented in the sections above. What you do with them is on you.