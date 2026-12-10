# Server Engrasamelaland - Fabric 1.21.1 en Hostinger (mods del servidor)

Destino actual: **Hostinger** (Game Panel, Server Type = Fabric, Minecraft 1.21.1, Java 21, `online-mode=false`).
Paquete listo para subir: `server-hostinger/` + `Engrasamelaland-hostinger.zip` (guia en `server-hostinger/LEEME-hostinger.md`).
Lista oficial en formato maquina: `server/mods-servidor.json` (el chequeo `scripts/chequear-server.mjs` la compara con `modpack/config.json`).

## Mods del servidor (slugs de Modrinth)

- `fabric-api`
- `owo-lib`
- `lavender`
- `handcrafted`
- `comforts`
- `farmers-delight-refabricated`
- `displaycase`
- `travelersbackpack`
- `waystones`
- `lootr`
- `friends-and-foes`
- `naturalist`
- `simple-voice-chat`
- `carry-on`
- `variants-and-ventures`
- `ancient-structures`
- `forest-ruins`
- `emotecraft`
- `better-combat`
- `promenade`
- `supplementaries`
- `artifacts`
- `towns-and-towers`
- `terralith`
- `nullscape`
- `incendium`
- `dungeons-and-taverns`
- `explorify`
- `mob-heads`
- `camerapture`
- `essential-commands`
- `veinminer`
- `tab-was-taken`
- `styled-chat`
- `styled-nicknames`
- `fallingtree`
- `fabrictailor`
- `lithium`
- `ferrite-core`
- `servercore`
- `when-dungeons-arise`
- `morefoodmod`
- `player-revive`
- `traveler-tool-belt`
- `moving-elevators`
- `spartanshieldsunofficial`
- `terrablender`
- `corgilib`
- `oh-the-trees-youll-grow`
- `geckolib`
- `farmhouse-decorations`
- `block-pack`
- `lets-do-furniture`
- `immersive-furniture`
- `amendments`
- `dusty-decorations`
- `macaws-doors`
- `waterframes`
- `immersive-paintings`

## Fuera de Modrinth (CurseForge/GitHub, van como jars en `mods/`)

- Alex's Mobs (Fabric) 1.21.1-1.4.0
- Citadel (Fabric) 1.2.0
- Player Corpse Detailed (Fabric) 1.6.0
- Spartan Weaponry (Unofficial Port) 3.2.1.3 (Fabric 1.21.1)
- SecurityCraft (Fabric) 0.7
- Curios Fabric 9.7.1
- GeminiLib 1.0.6
- Oh The Biomes We've Gone 2.6.4
- BiblioCraft Legacy (Expanded) 1.2.0 (Fabric)
- StageBox 1.1.1 (Fabric 1.21.1, CurseForge)
- Touch'n Motion 1.0.5 (Fabric 1.21.1, CurseForge)

## Solo cliente (van en el pack del launcher, no en el server)

- `watermedia-binaries`

- Animacion de jugador: EMF (`entity-model-features`), ETF (`entitytexturefeatures`) y EMF Compat: Core (`emf-compat-core`) son solo cliente; **Touch'n Motion** va en cliente y en servidor (jar en `mods/`).
- El pack de animacion de jugador activo en el cliente es **FA Player Extension** (resource pack), no Fresh Moves.

## Notas

- Los datapacks de mundo van como mods en el server (la lista de arriba ya es la del servidor).
- `world/datapacks/` del paquete trae domino (`Engrasamelaland-domino`) + Sleep.
- La IP:puerto exacta la asigna Hostinger; con ese dato se actualiza `launcher-info.json` (`server.address`).
