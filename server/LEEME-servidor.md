# Engrasamelaland — archivos para el server (Aternos)

Estos archivos NO van en el launcher: van en el **server** (`Engrasamelaland.aternos.me`, Fabric 26.3).
En Aternos: pestaña **Archivos** → sube cada archivo a la ruta que dice arriba, luego reinicia el server.

## 1. TAB — cabecera/pie al pulsar TAB

- `config/tab/config.yml`
- `config/tab/animations.yml`

Ojo: `config.yml` trae **solo** las secciones `header-footer` y `bossbar`.
Si en Aternos ya existe `config/tab/config.yml` (lo genera TAB solo la primera vez que arranca),
**no lo reemplaces entero**: abre el que ya existe y copia dentro estas dos secciones con el mismo nombre.
Si tu versión de TAB usa el formato viejo (`header:` y `footer:` directos, sin `designs:`),
usa las mismas líneas de la sección `default` así:

```yaml
header-footer:
  enabled: true
  header:
    - "<#CE1126>&m                </#CE1126><#FFFFFF>&m                </#FFFFFF><#2F6FBE>&m                </#2F6FBE>"
    - "<#FFFFFF>&lENGRA<#FF6B6B>&lSAMELA<#6FB1FF>&lND"
    - "%animation:saludo% &f&l%player%"
    - "&r&7Jugadores en linea: &f%online% &8/ &f%maxplayers%"
    - "&r&7Cambia tu skin pulsando &fK&7 en el juego"
    - ""
  footer:
    - "%animation:time%"
    - "&r&7Ping: &f%ping% ms &8| &7Mundo: &f%world%"
    - "&b&lEngrasamelaland.aternos.me"
    - "<#CE1126>&m                </#CE1126><#FFFFFF>&m                </#FFFFFF><#2F6FBE>&m                </#2F6FBE>"
```

`animations.yml` sí se puede reemplazar entero: trae las animaciones por defecto de TAB
más la `saludo` que usa la cabecera.

La bossbar viene apagada (`enabled: false`). Para prenderla: pon `enabled: true` en la sección
`bossbar` del `config.yml` y reinicia.

## 2. Styled Chat — formato del chat y mensajes de entrada/salida

- `config/styledchat/config.json` (se puede reemplazar entero)

Qué cambia respecto al chat normal:

- Cada mensaje lleva la marca `[RD]` en rojo/azul: `[RD] Nombre » mensaje`.
- Al entrar: `[+] Nombre entró a Engrasamelaland` (verde).
- Primera vez: mensaje amarillo de bienvenida + «¡Diganle hola en el chat!».
- Al salir: `[-] Nombre salió del servidor`.
- Mensajes privados con `[MP →]` / `[MP ←]`, y `/say` con la marca `[Evento]`.
- Emoticons nuevos en el chat: `:rd:` y `:viva:`.

Si Styled Chat reescribe el archivo al arrancar con otra versión de config
(`CONFIG_VERSION_DONT_TOUCH_THIS` distinta de 3), copia solo el bloque
`"default"` → `"message_formats"`, `"link_style"` y los emoticons `rd`/`viva`
dentro del archivo que haya generado.

## 3. Mensaje de bienvenida al entrar (Essential Commands, MOTD propio)

Esto es **un fragmento**: no reemplaces el `EssentialCommands.properties` entero.
En Aternos abre `config/EssentialCommands.properties` y cambia estas dos claves:

```properties
enable_motd=true
motd=<aqua><bold>¡Bienvenido a Engrasamelaland, %player:displayname%!</bold></aqua>\n<gray>Pulsa TAB para ver la info del evento y <white>K</white> para cambiar tu skin. ¡Que viva RD!</gray>
```

Con eso, al entrar el jugador recibe ese mensaje solo él, y `/motd` lo vuelve a mostrar.
(Fragmento guardado también en `motd-essentialcommands.txt` de esta carpeta.)

## 4. MOTD del server en la lista de servidores

En Aternos (ajustes del server / `server.properties`), pon este MOTD
(`§` = símbolo de sección, así tal cual):

```
§f§lENGRASAMELAND §7» §bEvento con sabor dominicano §7» §f¡Que viva RD!
```

No tocar `online-mode=false` (el evento es sin cuenta, con nombre nada más).

## 5. Mods nuevos del pack 1.1.0 (instalar también en Aternos)

Estos mods ya entraron en el pack del launcher (v1.1.0) y hay que instalarlos
**también en el server** (misma versión de Fabric 26.3, desde la página de Mods
de Aternos) antes de que los jugadores entren con ellos — si no, el juego los
saca al conectar por mods faltantes:

- **Waystones** — teletransporte entre waystones descubiertos.
- **Lootr** — botín individual por jugador (cofres de estructuras sin pelear).
- **Friends & Foes** — criaturas nuevas (ilusionista, abejas de hielo…).
- **Naturalist** — más animales y vida silvestre.
- **Simple Voice Chat** — voz por proximidad. Ojo: en Aternos el puerto de voz
  puede requerir configuración extra (UDP); si el chat de voz no conecta,
  revisar la config del mod (`config/voicechat/`) en el server.

**Traveler's Backpack** ya estaba en ambos lados.

En la tanda siguiente (pack v1.3.0) entraron además: Carry On, Variants & Ventures, Ancient Structures, Forest Ruins, Emotecraft, Better Combat y Promenade (también van en el server), más World Explorer. Solo-cliente (no van en Aternos): Advancement Plaques, Item Highlighter, LambDynamicLights, Boat Item View y Shoulder Surfing Reloaded. JEI también es solo cliente.

Pendientes porque aún no tienen versión Fabric para 26.3 en Modrinth
(reintentar cuando salgan y agregarlos a `modpack/config.json`):
Supplementaries, Artifacts, Alex's Mobs y When Dungeons Arise.

## Paleta usada

Patria exacta: azul `#002D62`, rojo `#CE1126`, blanco `#FFFFFF`.
En textos del juego esos dos tonos quedan muy oscuros sobre fondos negros,
así que el texto usa versiones claras de la misma familia
(celeste `#6FB1FF` y coral `#FF6B6B`); las barras tricolor sí llevan el rojo exacto.

## Al terminar

Reinicia el server en Aternos y entra con el launcher:

1. Chat: escribe algo → debe verse `[RD] TuNombre » mensaje`.
2. Pulsa TAB → cabecera tricolor con tu saludo rotando y pie con la IP.
3. Sal y vuelve a entrar → mensaje de entrada verde + bienvenida del MOTD.

Comando útil si algo no carga: mira el log de Aternos buscando el nombre del mod
(`TAB`, `Styled Chat`). Si TAB reescribió el `config.yml`, compara la sección
`header-footer` con la tuya antes de volver a subir nada.
