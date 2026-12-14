---
title: Custom campaigns
description: Play the community's Cry of Fear campaigns in ReCoF, how a campaign is put together today, and what's planned for campaign makers.
---

Cry of Fear plays campaigns made by its community, and ReCoF plays them the same way: **every campaign that works in Cry of Fear works in ReCoF**, installed the same way, with nothing to convert.

## Installing a campaign

1. Download the campaign, for example from ModDB or GameBanana, and read its readme first.
2. Extract it into the **`cryoffear` folder of your ReCoF game folder**, the copy the launcher made (for example `D:\Games\ReCoF\cryoffear`), never into the Steam folder. If the zip has a `cryoffear` folder at its top, extract it into the game folder itself instead, so its files land in the same place.
3. Start ReCoF, choose **Custom Campaign** in the main menu, then the campaign and the difficulty.

> [!TIP]
> Some campaigns replace files of the main game, such as models or sounds. The readme usually says so. Keep the zip, so you know which files are the campaign's when you want to remove it.

To remove a campaign, delete its files. Deleting its `.custom` file from `cryoffear\maps` takes it off the list.

## Co-op and achievements

- The [Co-op lobby](/docs/multiplayer/) lists custom campaigns for story co-op. Every player needs the campaign installed.
- [Achievements](https://github.com/caixax/ReCoF/blob/main/docs/achievements.md), in the 0.2.6 beta for now, only count in the main story, the Doctor's Story, the co-op campaign and Manhunt, never in a custom campaign.

## How a campaign is put together

A campaign is its maps and files in the `cryoffear` folder, plus one small text file in `cryoffear\maps` whose name ends in `.custom`. For example, `thestairway.custom`:

```
"firstmap" "c_the_stairway1"
"description" "The Stairway"
"author" "IamBulletProof"
```

| Key | What it is |
|---|---|
| `firstmap` | the map the campaign starts on, without `.bsp` |
| `description` | the name shown in the Custom Campaign list (up to 64 characters) |
| `author` | who made it |

The game lists every `.custom` file it finds in `cryoffear\maps`. Choosing one asks for the difficulty and loads `firstmap`; from there the maps lead to each other with their own level changes, as the main story does.

Maps are made with Hammer or J.A.C.K. and the usual GoldSrc compilers, using Cry of Fear's entities through a community FGD. Team Psykskallar's SDK 1.2 added custom weapon models, a custom `materials.txt`, `hints.txt`, objectives and developer commentary.

When you make one:

- **Give your files names of your own**, for example with a prefix, so they don't replace the main game's files or another campaign's. If you do replace a game file, say which in the readme.
- **Test it from New Game** in a clean copy of the game, with only your campaign added.
- **Ship it as a zip laid out like the `cryoffear` folder**, so players extract it in one step.

## What's planned for campaign makers

ReCoF plans a campaign kit. None of it is released yet, and only the campaign folders and save slots are being built now; there are no dates. It's here so you know where things are going. Campaigns made the way described above will keep working unchanged.

- **More keys in the `.custom` file**, such as a version, the ReCoF version a campaign needs and how many co-op players it takes. Cry of Fear ignores keys it doesn't know, so a campaign that uses them still shows up there.
- **A folder of its own for each campaign, old ones included**: `cryoffear\custom\<name>`. You'll extract a campaign's zip there as it is, and ReCoF uses that folder only while the campaign runs, so campaigns stop overwriting the game's files and each other's, and removing one means deleting its folder.
- **Save slots for each campaign**, so a campaign's saves no longer take the story's slots, with a Load button beside each campaign that has saves.
- **A complete FGD** generated from ReCoF's source, with every entity and setting documented, a **template campaign** to start from, and a console command that lists missing and conflicting files.
- **Campaign scripts in AngelScript**, the language Sven Co-op uses on the same engine: puzzles, events and game logic written as scripts that ship with the campaign. They'd be sandboxed, with no files outside the campaign, no network and no native code, and would work the same in single player, co-op and on servers.
- **Campaign achievements** that a campaign's author defines, kept apart from ReCoF's own.
- **A Campaigns page in the ReCoF Launcher** that lists your campaigns, installs one from its zip and removes one.

Ideas and requests from campaign makers are welcome on the [Discord](https://discord.gg/m63drEUJ4v).
