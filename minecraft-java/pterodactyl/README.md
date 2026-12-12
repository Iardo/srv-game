# Minecraft Java

[Site](https://www.minecraft.net/)

Minecraft is a game about placing blocks and going on adventures.

It's set in infinitely-generated worlds of wide open terrain - icy mountains, swampy bayous, vast pastures and much more - filled with secrets, wonders and peril!

## Server Ports

Ports required to run the server.

| Port    | default |
|---------|---------|
| Game    | 25565   |

> The server requires a single port for access, but plugins or mods may require extra ports to be enabled for the server.

## Vanilla Based

### Cuberite

[Site](https://cuberite.org/) \
[GitHub](https://github.com/cuberite/cuberite)

A lightweight, fast and extensible game server for Minecraft.

Egg: [egg-cuberite.json](cuberite/egg-cuberite.json)

| Port     | default |
|----------|---------|
| Game     | 25565   |
| WebAdmin | 8080    |

### Feather

[GitHub](https://github.com/feather-rs/feather)

An experimental Minecraft server implementation written in Rust.

Egg: [egg-feather.json](feather/egg-feather.json)

### Glowstone

[Site](https://glowstone.net/)

Glowstone is an open-source replacement for CraftBukkit, Spigot, and Paper. Similar to CraftBukkit and its derivatives, it only requires a single port.

Egg: [egg-glowstone.json](glowstone/egg-glowstone.json)

### Krypton

[GitHub](https://github.com/KryptonMC/Krypton)

A fast, lightweight Minecraft server written in Kotlin.

Egg: [egg-krypton.json](krypton/egg-krypton.json)

> The server will not function correctly unless a pre-generated world is provided.

### Limbo

[GitHub](https://github.com/LOOHP/Limbo)

Standalone server program Limbo.

Egg: [egg-limbo.json](limbo/egg-limbo.json)

### NanoLimbo

[GitHub](https://github.com/Nan1t/NanoLimbo)

A lightweight minecraft limbo server, written on Java with Netty. The main goal of the project is maximum simplicity with a minimum number of sent and processed packets. This limbo is empty, there is no ability to set schematic building since this is not necessary. You can send useful information in chat or BossBar.

No plugins, no logs. The server is fully clear. It is only able to keep a lot of players while the main server is down.

Egg: [egg-nanolimbo.json](nanolimbo/egg-nanolimbo.json)

### VanillaCord

[GitHub](https://github.com/ME1312/VanillaCord)

A patch for vanilla servers to work with BungeeCord's ip_forward setting. It uses ME1312's fork of VanillaCord, which has been updated for modern Minecraft.

If you've set up Spigot, Paper or some other server with BungeeCord's IP forwarding you might know that you have to set online-mode to false. Due to the way that VanillaCord works this is not necessary with this egg, you can (and should) leave online-mode as true.

Egg: [egg-vanillacord.json](vanillacord/egg-vanillacord.json)

## Fabric Based

### Fabric

[Site](https://fabricmc.net/)

Fabric is a lightweight, experimental modding toolchain for Minecraft.

Egg: [egg-fabric.json](fabric/egg-fabric.json)

### Quilt

[Site](https://quiltmc.org/) \
[Documentation](https://quiltmc.org/en/install/server/)

The Quilt project is an open-source, community-driven modding toolchain designed primarily for Minecraft. By focusing on speed, ease of use and modularity, Quilt aims to provide a sleek and modern modding toolchain with an open ecosystem.

Egg: [egg-quilt.json](quilt/egg-quilt.json)

#### Minimum RAM warning

Minimum required memory to run the server.
2GB is recommended. 5GB+ is preferred

#### Minimum Storage warning

Minimum required storage to run the server.
300MB is recommended. 10GB+ is preferred

> Network: 3 Mbit/s minimum, 7 Mbit/s recommended. The game is not required to run the server.

## Forge Based

### Forge

[Site](https://files.minecraftforge.net/)

A direct fork of the default forge service, generic egg for the forge standalone server. It downloads the latest jar for a specific forge version.

- Has a version detection fix for "latest"
- Has a fix for the broken 1.7.10 and 1.8.9 versions forge has

Egg: [egg-forge.json](forge/egg-forge.json)

### NeoForge

[Site](https://neoforged.net/)

A fork of Minecraft Forge that supports Minecraft versions 1.20.1 and newer. The install script is based on the official Forge install script.

The egg supports downloading NeoForge for the latest or a specified Minecraft version, as well as downloading a specific NeoForge version.

Egg: [egg-neoforge.json](neoforge/egg-neoforge.json)

### Magma

[Site](https://magmafoundation.org/)

Magma is the most powerful Forge server providing you with Forge mods and Bukkit Plugins using Spigot and Paper for Performance Optimization and Stability.

Egg: [egg-magma.json](magma/egg-magma.json)

> Providing a Minecraft version of `latest` or an empty value will default to 1.18.2 as this is the latest version that Magma supports at this time. There is no API to query to find the true latest supported version.

### Mohist

[Site](https://mohistmc.com/) \
[GitHub](https://github.com/Mohist-Community/Mohist)

Mohist is a minecraft forge server software that implements the Paper/Spigot/Bukkit API.

Egg: [egg-mohist.json](mohist/egg-mohist.json)

Supported versions:

- 1.16.4 series build 132+
- 1.12.x series
- 1.7.x series (discontinued) build 13+

Requires changing the Minecraft_Version variable on each new Minecraft version release.

### SpongeForge

[Site](https://www.spongepowered.org/)

SpongeForge is the implementation of the Sponge API on the Minecraft Forge platform.

Egg: [egg-spongeforge.json](spongeforge/egg-spongeforge.json)

## Spigot Based

A collection of spigot and forked spigot eggs.

### Paper

[Site](https://papermc.io/) \
[GitHub](https://github.com/PaperMC/Paper)

Paper is the next generation of Minecraft server, compatible with Spigot plugins and offering uncompromising performance. High performance Spigot fork that aims to fix gameplay and mechanics inconsistencies.

Currently the default on pterodactyl for many reasons. First being that you don't need to build the jar.

Egg: [egg-paper.json](paper/egg-paper.json)

### Folia

[Site](https://papermc.io/) \
[GitHub](https://github.com/PaperMC/Folia)

High performance fork of Paper which adds regionised multithreading to the dedicated server, designed for many players.

Spigot plugins are not compatible with this fork, unless they are optimised for Folia.

Egg: [egg-folia.json](folia/egg-folia.json)

### Purpur

[Site](https://purpurmc.org/) \
[GitHub](https://github.com/PurpurMC/Purpur)

Purpur is a drop-in replacement for Paper servers designed for configurability, and new fun and exciting gameplay features.

Egg: [egg-purpur.json](purpur/egg-purpur.json)

### Spigot

[Site](https://www.spigotmc.org/)

A high performance Minecraft server implementation. This is a direct fork of the default spigot service with the added benefit of being able to build the spigot jar.

Spigot was hit with a DMCA and now requires that it be built by the user. This egg will build spigot for you (building the jar is intensive and time consuming). You can also supply a download link to a server jar if you want.

Egg: [egg-spigot.json](spigot/egg-spigot.json)

## Sponge Based

### SpongeVanilla

[Site](https://www.spongepowered.org/)

A community-driven open source Minecraft: Java Edition modding platform.

Egg: [egg-spongevanilla.json](spongevanilla/egg-spongevanilla.json)

## Modpacks

### CurseForge Generic

[Site](https://www.curseforge.com/) \
[Documentation](https://support.curseforge.com/en/support/solutions/articles/9000208346-about-the-curseforge-api-and-how-to-apply-for-a-key)

A generic egg for CurseForge modpacks.

Egg: [egg-curseforge.json](curseforge/egg-curseforge.json)

You will need to give it a modpack project ID. The project ID for [All the Mods 8 - ATM8](https://www.curseforge.com/minecraft/modpacks/all-the-mods-8) is `520914` for example.
This can be found on the modpack page in the `About Project` section in the right sidebar.

You can also optionally specify a file ID. If you do not specify a file ID, the latest version will be used.
The file ID for the server pack for ATM8 version `1.0.17` is `4504876` for example.
This can be found on the modpack page by clicking the wanted file and copying the id at the end of the URL (the number after `/files/`).

The script will automatically setup Forge, Fabric, or Quilt depending on the modpack.

You *must* specify a CurseForge API key. The Documentation link above explains how to get one.

### Modrinth Generic

[Site](https://modrinth.com/)

A generic egg for Modrinth modpacks. Discover, play, and share Minecraft content through an open-source platform built for the community.

Egg: [egg-modrinth.json](modrinth/egg-modrinth.json)

You will need to give it a modpack project ID. The project ID for [Extreme Optimization!](https://modrinth.com/modpack/extreme-optimization!) is `1oIpaoJo` for example.
This can be found on the modpack page in the `Technical information` section in the left sidebar.

You can also optionally specify a version ID. If you do not specify a version ID, the latest version will be used. The version ID for Extreme Optimization! version 1.12.2For2.0 is `SyMW2FDv` for example. This can be found on the modpack page by clicking the version number in the `Versions` section.

The script will automatically setup Forge, Fabric, or Quilt depending on the modpack.

### FTB Modpacks

[Site](https://api.modpacks.ch/)

A generic service to pull FTB modpacks from api.modpacks.ch.

Egg: [egg-ftb.json](ftb/egg-ftb.json) \
Outdated eggs: [egg-f-t-b-revelation.json](ftb/outdated/egg-f-t-b-revelation.json), [egg-feed-the-beast.json](ftb/outdated/egg-feed-the-beast.json)

There are 2 ways to install a server through this service.
The first method only requires you to know the modpack name and version.
The second method requires you to know the id for both the modpack and version in the api.

#### Method 1 (Recommended)

- `FTB_SEARCH_TERM`: the modpack name to query for, must be at least 4 characters long.
  EX: for FTB: Interactions you would do "interactions".
- `FTB_VERSION_STRING`: the string version that you want to install.
  EX: for FTB: Interactions 2.0.2, you would put "2.0.2".

#### Method 2

- `FTB_MODPACK_ID`: the id that directs to the modpack in the api.
  EX: for FTB: Interactions the id would be "5". `https://api.modpacks.ch/public/modpack/5`
- `FTB_MODPACK_VERSION_ID`: the version id in the api.
  EX: for FTB: Interactions 2.0.2 the id is "86". `https://api.modpacks.ch/public/modpack/5/86`

> Not all FTB packs come with a server.properties file, due to this the server.properties file may not get updated with the correct ip address and port at first launch. Please restart the server after first launch to fix this.

> If you have trouble using a NeoForge pack, make sure to select the latest java.

### Technic Packs

[Site](https://www.technicpack.net/)

#### Attack of the B-Team

A very good modpack!

Egg: [egg-attack-of-the-b--team.json](technic/attack-of-the-bteam/egg-attack-of-the-b--team.json)

#### Blightfall

[Site](https://www.technicpack.net/modpack/blightfall)

Blightfall is a combination modpack and adventure map about surviving on an alien planet.

Egg: [egg-blightfall.json](technic/blightfall/egg-blightfall.json)

#### Hexxit

[Site](https://www.technicpack.net/modpack/hexxit)

Gear up and set forth on a campaign worthy of legend, for Hexxit has been unearthed!

Egg: [egg-hexxit.json](technic/hexxit/egg-hexxit.json)

#### Tekkit

Egg: [egg-tekkit.json](technic/Tekkit/egg-tekkit.json)

#### Tekkit 2

Egg: [egg-tekkit-2.json](technic/Tekkit-2/egg-tekkit-2.json)

#### Tekkit Classic

[Site](https://www.technicpack.net/modpack/tekkit.552560)

The official Tekkit Classic modpack. Build factories, automate crafting!

Egg: [egg-tekkit-classic.json](technic/tekkit-classic/egg-tekkit-classic.json)

#### Tekkit Legends

[Site](https://www.technicpack.net/modpack/tekkit-legends)

The ancient power of Tekkits past return in this legendary pack!

Egg: [egg-tekkit-legends.json](technic/tekkit-legends/egg-tekkit-legends.json)

#### The 1.7.10 Pack

[Site](https://www.technicpack.net/modpack/the-1710-pack.453902)

A very good modpack!

Egg: [egg-the1-7-10-pack.json](technic/the-1-7-10-pack/egg-the1-7-10-pack.json)

#### The 1.12.2 Pack

[Site](https://www.technicpack.net/modpack/the-1122-pack.1406454)

Egg is based on the "1.7.10 Pack" egg.

Egg: [egg-the1-12-2-pack.json](technic/the-1-12-2-pack/egg-the1-12-2-pack.json)
