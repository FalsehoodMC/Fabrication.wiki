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

## What are the random low quality images in the feature list?
Demonstration videos. Click on them.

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
**Key:** `fixes.furnace_minecart_pushing`  
**Server Only**  

Right-clicking a furnace minecart with a non-fuel while it's out of
fuel gives it a little bit of fuel, allowing you to "push" it.

Removed some time after 17w46a (1.13 pre releases)

<i><b>Note:</b> All furnace minecart tweaks enable a mixin that overwrites
multiple methods in the furnace minecart entity. If you have another
mod that changes furnace minecarts (wow!) then you'll need to disable
this.</i>

<a href="https://pool.jortage.com/sleepingtown/media_attachments/files/003/501/405/original/d68bb9b4f7dbe58a.mp4">
<img title="Demonstration video" src="https://pool.jortage.com/sleepingtown/media_attachments/files/003/501/405/small/d68bb9b4f7dbe58a.png"/>
</a>

## Use Player List Name In Tag
**Key:** `fixes.use_player_list_name_in_tag`  
**Client Only**  

Changes player name tags to match names in the player list. Good in
combination with nickname mods like Drogtor.

<img title="This one's just a screenshot." src="https://blob.jortage.com/blobs/3/f3d/3f3dd9dc5c84c8cb3da7086c96e0398943a64592d3850f065d7222d66db3489e7d185a08aec1e8c99ba748a69d05926337e7d8626cfe4a16d6ad2cfbdbe3e926"/>

# Minor Mechanics

## Feather Falling V
**Key:** `minor_mechanics.feather_falling_five`  
**Server Only**  

Makes Feather Falling V a valid enchant that completely negates fall damage.
Optionally does damage to the boots.

If present on the client, makes the enchantment available in the Creative menu.

<a href="https://pool.jortage.com/sleepingtown/media_attachments/files/003/508/407/original/963bd80217d76884.mp4">
<img title="Demonstration video" src="https://pool.jortage.com/sleepingtown/media_attachments/files/003/508/407/small/963bd80217d76884.png"/>
</a>

## Furnace Minecart Accepts Any Fuel
**Key:** `minor_mechanics.furnace_minecart_any_fuel`  
**Server Only**  

Allows furnace minecarts to accept any furnace fuel, rather than just
coal and charcoal.

<i><b>Note:</b> All furnace minecart tweaks enable a mixin that overwrites
multiple methods in the furnace minecart entity. If you have another
mod that changes furnace minecarts (wow!) then you'll need to disable
this.</i>

## InfiBows
**Key:** `minor_mechanics.infibows`  
**Server Only**  

Makes Infinity bows not require an arrow in your inventory to fire.

If not present on client, firing bows with no arrows is a bit janky.

<a href="https://pool.jortage.com/sleepingtown/media_attachments/files/003/508/417/original/1f9a0b1a5806d530.mp4">
<img title="Demonstration video" src="https://pool.jortage.com/sleepingtown/media_attachments/files/003/508/417/small/1f9a0b1a5806d530.png"/>
</a>

## Note Blocks Play On Landing
**Key:** `minor_mechanics.note_blocks_play_on_landing`  
**Server Only**  

Makes note blocks play when landed on. The higher the entity fell, the louder the note will be.
Also triggers Observers.

<a href="https://pool.jortage.com/sleepingtown/media_attachments/files/003/508/422/original/b8a12995a027fb99.mp4">
<img title="Demonstration video" src="https://pool.jortage.com/sleepingtown/media_attachments/files/003/508/422/small/b8a12995a027fb99.png"/>
</a>

# WIP, just testing markup.