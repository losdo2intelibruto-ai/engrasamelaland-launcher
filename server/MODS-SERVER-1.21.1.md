# Server Engrasamelaland — Fabric 1.21.1 (lo que hay instalado en Aternos)

Hecho por Claude el 8 dic 2026, noche. Mundo nuevo (el de 26.3 se borró al reinstalar, con permiso de Berny).
Ajustes: Cracked activado (online-mode=false), MOTD tricolor, Fabric 1.21.1 (loader 0.20.1, Java 21).

**Para OpenChamber / el launcher:** todo mod marcado "cliente + server" tiene que estar también en
`modpack/config.json` y en una versión compatible con la del server, o el jugador no podrá entrar.

## Cliente + server (obligatorios en el modpack)
| Mod | Versión en el server | Slug de Modrinth |
|---|---|---|
| Fabric API | 0.116.19+1.21.1 | fabric-api |
| Traveler's Backpack | 1.21.1-10.1.40 | travelersbackpack |
| Waystones (+ Balm) | 21.1.48 | waystones |
| Lootr | 1.21.1-1.11.38.127 | lootr |
| Friends & Foes (+ Resourceful Lib) | 5.0.6 | friends-and-foes |
| Naturalist | 2.0.7 | naturalist |
| Simple Voice Chat | 1.21.1-2.6.27 | simple-voice-chat |
| Carry On | 2.2.6 | carry-on |
| Variants & Ventures | 1.0.30 | variants-and-ventures |
| Ancient Structures (+ Fusion, Dawn of Time, Armor of the Ages) | 0.1.2 | ancient-structures |
| Forest Ruins | 1.0.0 | forest-ruins |
| Emotecraft | 2.4.12 | emotecraft |
| Better Combat (+ playerAnimator, Cloth Config) | 2.4.0 | better-combat |
| Promenade | 6.0.1 | promenade |
| **Supplementaries** (+ Moonlight Lib) — NUEVO | 1.21.1-4.1.4 | supplementaries |
| **Artifacts** — NUEVO | Fabric 13.2.4 | artifacts |
| **Alex's Mobs** (+ Citadel) — NUEVO | Fabric 1.21.1 v1.4.0 | alexs-mobs-continued (verificar que sea el mismo jar) |
| Towns and Towers (mod, + Cristel Lib) | 1.13.11 | towns-and-towers (versión **mod**, no datapack) |
| Terralith (mod, + Lithostitched) | 2.6.2 Fabric Mod | terralith |
| Nullscape (mod) | 1.2.14 | nullscape |
| Incendium (mod) | 5.4.4 | incendium |
| Dungeons and Taverns | 4.4.4 (mod) | dungeons-and-taverns |
| Explorify (mod) | 1.6.6 | explorify |
| Jodek's Mob Heads (mod) | 5.0.0+mc1.21.1 | jodeks-mob-heads |

## Solo server (no hacen falta en el modpack)
Essential Commands, Universal Graves (+ Polymer), VeinMiner (+ Fabric Language Kotlin), TAB, Styled Chat,
Styled Nicknames, FallingTree, FabricTailor, Lithium, FerriteCore, ServerCore, **When Dungeons Arise** (NUEVO, solo server).

## Notas
- Los datapacks de mundo (Terralith, T&T, D&T, Incendium, Nullscape, Explorify, Mob Heads) ahora van como **mods**
  en el server. En el cliente pueden seguir como datapacks globales o como mods, pero si se dejan como mods el server
  y el cliente comparten la misma versión.
- Los configs de estética (`server/config/tab`, `server/config/styledchat`) hay que revisarlos para las versiones
  de 1.21.1: TAB 5.5.1 y Styled Chat 2.6.1 (en 26.3 eran TAB 6 y Styled Chat 2.14). El config de Styled Chat 2.6
  usa el mismo formato general; TAB 5.x usa el formato viejo descrito en `server/LEEME-servidor.md`.
