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

## Profile
Fabrication has a daunting number of options. For this reason, they're split up
into sections, and there are a series of *profiles* that enable different
sections by default.

All current profiles:
* <img src="https://unascribed.com/fabrication-icons/green.png" width="20" height="20"/> **Green** - Enables nothing. Build your own config.
* <img src="https://unascribed.com/fabrication-icons/blonde.png" width="20" height="20"/> **Blonde** - Enables Fixes and Utility. Just the bare minimum. You like vanilla.
* <img src="https://unascribed.com/fabrication-icons/light.png" width="20" height="20"/> **Light** - Blonde + Tweaks. Lightly opinionated and minor gameplay tweaks. Recommended.
* <img src="https://unascribed.com/fabrication-icons/medium.png" width="20" height="20"/> **Medium** - Light + Minor Mechanics. Minor additions to vanilla mechanics.
* <img src="https://unascribed.com/fabrication-icons/dark.png" width="20" height="20"/> **Dark** - Medium + Mechanics. Completely new mechanics.
* <img src="https://unascribed.com/fabrication-icons/vienna.png" width="20" height="20"/> **Vienna** - Dark + Balance + Weird Tweaks. Spicy balance changes and opinionated tweaks. You agree with all of Una's opinions.
* <img src="https://unascribed.com/fabrication-icons/burnt.png" width="20" height="20"/> **Burnt** - Enables *everything* that doesn't conflict, including ones Una doesn't use that are excluded from Vienna.

<font size="2"><i>Bean icons by <a href="https://icons8.com">Icons8</a></i></font>

# Fixes
All options in this section

## Sync Attacker Yaw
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

## Furnace Minecart Pushing

# WIP, just testing markup.