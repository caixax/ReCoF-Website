---
title: Server with LinuxGSM
nav: With LinuxGSM
description: Run ReCoF Server under LinuxGSM as its Half-Life server, the way OpenAG and other GoldSrc mods run on it.
---

[LinuxGSM](https://linuxgsm.com) has no Cry of Fear server of its own, but its **Half-Life server (`hldmserver`)** runs any GoldSrc game folder, which is how OpenAG and other GoldSrc mods run on it. ReCoF Server's Linux package has a script, `linuxgsm-install.sh`, that puts the package into that server and points it at Cry of Fear. You then use LinuxGSM's usual commands: `start`, `stop`, `restart`, `console`, `monitor`, `details`, `backup`.

If you already know LinuxGSM, this is the whole thing:

```
./linuxgsm.sh hldmserver
./hldmserver install
# copy the whole cryoffear folder of your game into serverfiles/
tar xzf ReCoF-Server-<version>-linux.tar.gz
ReCoF-Server-<version>-linux/linuxgsm-install.sh
# edit serverfiles/cryoffear/server.cfg
./hldmserver start
```

## 1. Install LinuxGSM's Half-Life server

As the user that will run the server (LinuxGSM refuses to run as root), follow LinuxGSM's own guide for [Half-Life: Deathmatch](https://linuxgsm.com/servers/hldmserver/):

```
curl -Lo linuxgsm.sh https://linuxgsm.sh && chmod +x linuxgsm.sh && bash linuxgsm.sh hldmserver
./hldmserver install
```

The install checks the 32-bit libraries, installs SteamCMD and downloads Steam's Half-Life server into `serverfiles/`, Steam's server files included.

## 2. Copy the game files

Copy the **whole `cryoffear` folder** of a Cry of Fear install into `serverfiles/`, next to `hlds_run`, with any SFTP program or from the PC's terminal:

```
scp -r "C:\Program Files (x86)\Steam\steamapps\common\Cry of Fear\cryoffear" user@your-vps:serverfiles/
```

> [!WARNING]
> Copy the whole folder. A partial copy loads the maps, but the server stops as soon as a player draws a weapon whose model is missing. `linuxgsm-install.sh` checks for this and refuses to go on.

## 3. Run linuxgsm-install.sh

Download `ReCoF-Server-<version>-linux.tar.gz` from the [releases page](https://github.com/caixax/ReCoF-Server/releases), extract it anywhere and run the script from your LinuxGSM folder:

```
curl -LO https://github.com/caixax/ReCoF-Server/releases/download/v<version>/ReCoF-Server-<version>-linux.tar.gz
tar xzf ReCoF-Server-<version>-linux.tar.gz
ReCoF-Server-<version>-linux/linuxgsm-install.sh
```

It does two things:

- **Copies the package into `serverfiles/`**: ReCoF Server's engine over Valve's, `cryoffear/cl_dlls/hl.so`, the server's `server.cfg` and `mapcycle.txt`, and `cryoffear/addons` with Metamod-R and AMX Mod X. The game's own `server.cfg` and `mapcycle.txt` are kept as `.game` copies.
- **Adds a block to `lgsm/config-lgsm/hldmserver/hldmserver.cfg`**, between two `# ReCoF Server (linuxgsm-install.sh)` lines, that points LinuxGSM at Cry of Fear: the game folder `cryoffear`, its `server.cfg`, Metamod-R, `-insecure`, the co-op campaign `cof_campaign_01` and 4 players.

If LinuxGSM lives in another folder or the instance has another name, give both: `linuxgsm-install.sh /home/lgsm/cof cofserver`.

## 4. Settings and start

Edit `serverfiles/cryoffear/server.cfg` and set at least the server's name. Every setting is explained in [Server settings](/docs/server/config/). Then:

```
./hldmserver start
./hldmserver console     # Ctrl+B, then D, to leave it running
```

Open UDP port 27015 in the firewall (`sudo ufw allow 27015/udp`, and in the VPS provider's panel if it has one). Type `status` in the console: the `public` line is the address players join.

## Changing the map, players or port

- **IP and port** go in `hldmserver.cfg` **above** the ReCoF block, as LinuxGSM's guide says (`ip="..."`, `port="27016"`).
- **Another map or number of players**: copy the block's `defaultmap` or `maxplayers` line, and its `startparameters` line, **below** the block and change them there. `cof_manhunt_campaign` starts the Manhunt campaign. LinuxGSM fills `startparameters` in when it reads the file, which is why that line has to come along.

The block itself is written again every time the script runs, so don't edit inside it.

## Updates

> [!IMPORTANT]
> `./hldmserver update` and `./hldmserver validate` put **Valve's** Half-Life engine back, and Valve's engine can't run Cry of Fear: the server stops with `Couldn't find offset for is_donator!!!`. After either one, run `linuxgsm-install.sh` again.

Running the script again replaces the program files and keeps your `server.cfg`, `mapcycle.txt` and plugin settings. The same goes for a new ReCoF Server release: extract the new package and run its `linuxgsm-install.sh`. The block sets `updateonstart="off"`, so a start never updates by itself.

Don't use LinuxGSM's `mods-install` for Metamod or AMX Mod X. The package has the Cry of Fear builds of both; the generic ones don't know the game. Plugins work as described in [AMX Mod X](/docs/server/amxmodx/).
