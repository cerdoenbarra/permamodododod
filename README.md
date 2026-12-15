# Last Breath (NeoForge 1.21.1)

Animacion de muerte de 3 s: calavera pixel-art que se quiebra, con el nombre del jugador
y su mensaje de muerte. Cliente + servidor (todos los jugadores la ven cuando alguien muere).

## Compilar
- GitHub: sube el proyecto y mira la pestana Actions -> artifact `lastbreath-jar`.
- Local: JDK 21 + Gradle -> `gradle build` -> `build/libs/lastbreath-0.1.0.jar`
  (opcional: `gradle wrapper` para generar ./gradlew)

## Probar
En el juego: `/lastbreath test` (OP) dispara la animacion sin morir.

## Instalar
Copiar el .jar en `mods/` del servidor y de cada jugador.

## Anuncios (calavera riendose)
`/lastbreath announce <color> <mensaje>` (OP)

Ejemplo: `/lastbreath announce red La dificultad subio a DIFICIL`

Colores: black, dark_blue, dark_green, dark_aqua, dark_red, dark_purple, gold, gray,
dark_gray, blue, green, aqua, red, light_purple, yellow, white.
La calavera se rie 3 s (ojos y fondo del color elegido) y despues el mensaje sale en el chat para todos.

## Cambios de dificultad (comandos, sin recompilar)
Todo se guarda en el mundo y se aplica en el servidor.

- `/lastbreath change list` - lista los cambios y si estan activos
- `/lastbreath change enable <id>` - activa al instante
- `/lastbreath change enable <id> <color> <mensaje>` - calavera + anuncio; el cambio se activa cuando sale el mensaje
- `/lastbreath change disable <id>`
- `/lastbreath mobdamage set minecraft:zombie 2.5` - dano x2.5 de ese mob contra jugadores
- `/lastbreath mobdamage all 1.5` - dano x1.5 de cualquier otro mob
- `/lastbreath mobdamage reset <entidad>` / `clear` / `list`

Cambios disponibles: `no_regen` (sin regeneracion natural), `no_sleep` (no se puede dormir).
Para crear mas: añadir una entrada en `Change.java` y su logica en `ChangeEvents.java`.
