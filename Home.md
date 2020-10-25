Welcome to Fabrication, which is what happens when you let Una play a version of Minecraft that doesn't have Quark.

It's specifically designed to work if it's only on the server or only on the client.

Here is an exhaustive list of features:

# FAQ

## Forge port?
No.

## Can you add X?
Probably! Open an [issue](https://github.com/unascribed/Fabrication/issues).

## Why the name Fabrication?
Naming mods is hard.

# General

## /fabrication command
Fabrication adds the cleverly named /fabrication command, with the following subcommands:

### config
Allows you to modify the fabrication.ini without restarting the game. If runtime_checks is enabled, you can even toggle *any* feature on and off at will.

Examples:
```
/fabrication config get fixes.sync_attacker_yaw
/fabrication config set tweaks.creepers_explode_when_on_fire true
/fabrication config reload
```

### tag
Allows you to assign or unassign various "tags" from players.

Current valid tags:
* **invisible_to_mobs** - The player cannot be targeted by mobs at all.
* **no_hunger** - The player never loses food, and when they eat food it instead heals them directly.
* **fireproof** - The player cannot take fire damage.
* **can_breathe_water** - The player does not lose air while underwater.
* **permanent_dolphins_grace** - The player always has Dolphin's Grace.
* **permanent_conduit_power** - The player always has Conduit Power.

Examples:
```
/fabrication tag add fireproof
/fabrication tag add invisible_to_mobs Bob
/fabrication tag remove permanent_dolphins_grace NotADolphin
/fabrication tag clear @a
/fabrication tag get
```

# Fixes

## Sync Attacker Yaw ![Server & Client (Client Optional)](https://img.shields.io/badge/-Server%20&%20Client%20(Client%20Optional)-yellow)
**Key:** `fixes.sync_attacker_yaw`  
**Client & Server** (Client Optional)  

Makes the last attacker yaw field sync properly when the player is
damaged, instead of always being zero. Causes the camera shake
animation when being hurt to tilt away from the source of damage.

Fixes [MC-26678](https://bugs.mojang.com/browse/MC-26678), which is closed as Won't Fix.

Needed on both client and server, but doesn't break vanilla clients.

<a href="https://pool.jortage.com/sleepingtown/media_attachments/files/003/501/364/original/cdc0d71d90a497b4.mp4">
<img title="Demonstration video" src="https://pool.jortage.com/sleepingtown/media_attachments/files/003/501/364/small/cdc0d71d90a497b4.png"/>
</a>

## Furnace Minecart Pushing ![Server Only](https://img.shields.io/badge/-Server%20Only-blue)

## ![Client Only](https://img.shields.io/badge/-Client%20Only-brightgreen)

## ![Server & Client](https://img.shields.io/badge/-Server%20&%20Client-orange)
