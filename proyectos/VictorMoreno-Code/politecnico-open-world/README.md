# Politécnico Open World

<p align="center"><a href="docs/img/01_sirena_policia.jpg"><img src="docs/img/01_sirena_policia.jpg" width="720" alt="Especial de la policía con el subtítulo de la sirena" loading="lazy"></a></p>

**Equipo:** [@TheMike54](https://github.com/TheMike54) · [@VictorMoreno-Code](https://github.com/VictorMoreno-Code) · [@IanRey692](https://github.com/IanRey692)
**Tecnología:** Kotlin Multiplatform · Android
**Origen:** [gabrielhuav/PolitecnicoOpenWorld](https://github.com/gabrielhuav/PolitecnicoOpenWorld). PR integrados: [#145](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/145) ([`7b23b74`](https://github.com/gabrielhuav/PolitecnicoOpenWorld/commit/7b23b74)), [#154](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/154) ([`3dc9666`](https://github.com/gabrielhuav/PolitecnicoOpenWorld/commit/3dc9666)) y [#146](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/146) ([`e1e3494`](https://github.com/gabrielhuav/PolitecnicoOpenWorld/commit/e1e3494))

## Español

### El juego y nuestra parte

*Politécnico Open World* (POW) es un juego de exploración 2D del curso, dirigido por Gabriel Hurtado Avilés. Cada integrante aportó un cambio a **Titulación por Combate**, su modo de peleas.

| Integrante | Aportación | PR |
|---|---|---|
| @TheMike54 | Sonido propio (sirena e impacto) para el especial de la policía CDMX, el Granadero y la Granadera, que antes usaban el genérico, con subtítulo «Sirena» / «Siren» según el idioma | [#145](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/145) |
| @VictorMoreno-Code | Voz de reacción cuando un ataque especial conecta sin ser bloqueado, con espera de 3 segundos entre reacciones y pruebas unitarias | [#154](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/154) |
| @IanRey692 | Escenario Planetario IPN con tres variantes: día, noche y noche 2 | [#146](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/146) |

### Pruebas y revisión

- **PR #145:** [matriz de 7 casos](https://github.com/TheMike54/appsmoviles/blob/main/AppMoviles_Examen1_PR/docs/pruebas.md) en el emulador Pixel 8 (API 35), todos aprobados. @VictorMoreno-Code lo [revisó](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/145#issuecomment-5920967885) en un Samsung Galaxy S25 Ultra.
- **PR #154:** probado en un Samsung Galaxy S25 Ultra, con 7 pruebas unitarias. La [revisión de @TheMike54](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/154#pullrequestreview-5374139314) encontró que la reacción dejaba de sonar después de la primera pelea; se corrigió en [`23690ab`](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/154/commits/23690ab) antes de integrar el PR.
- **PR #146:** probado en emulador. La [revisión de @TheMike54](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/146#pullrequestreview-5387322094) aprobó 5 casos: el selector, las tres variantes y el bloqueo sin Modo Desarrollador.
- **Límites:** al revisar el PR #146, el Planetario solo se podía elegir con el Modo Desarrollador activado. No se probó en iOS.

### Cómo compilar y ejecutar

1. `git clone https://github.com/gabrielhuav/PolitecnicoOpenWorld.git`
2. Abre en Android Studio la carpeta interna `PolitecnicoOpenWorld/`.
3. Crea `secrets.properties` con `MAPS_API_KEY=DEFAULT_API_KEY`, el valor de ejemplo del proyecto.
4. Ejecuta la versión debug en un emulador o teléfono y entra a **Titulación por Combate**.

### Uso de IA de @TheMike54

Usó Claude Code (Anthropic) para entender el código del juego y para generar el audio de la sirena con un script de Python y NumPy, sin muestras de terceros. El volumen se normalizó con ffmpeg.

## English

**Politécnico Open World** is the course's 2D exploration game, directed by Gabriel Hurtado Avilés. Each member contributed one merged pull request to **Titulación por Combate**, its fighting mode. No game source is copied here.

- **@TheMike54, [PR #145](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/145):** siren sound for the special move of three police fighters that used the generic one, with a subtitle in the device language. Tested with a [7-case matrix](https://github.com/TheMike54/appsmoviles/blob/main/AppMoviles_Examen1_PR/docs/pruebas.md) on a Pixel 8 emulator (API 35). Also reviewed [#154](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/154#pullrequestreview-5374139314) and [#146](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/146#pullrequestreview-5387322094); the first review found a bug that was fixed before the merge.
- **@VictorMoreno-Code, [PR #154](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/154):** reaction voice when a special attack connects unblocked, with a 3-second cooldown and 7 unit tests. Tested on a Galaxy S25 Ultra. Also [reviewed #145](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/145#issuecomment-5920967885).
- **@IanRey692, [PR #146](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/146):** Planetario IPN stage with day, night and night 2 variants. Tested on an emulator.
- **Run:** clone the repository, open the inner `PolitecnicoOpenWorld/` folder in Android Studio, create `secrets.properties` with `MAPS_API_KEY=DEFAULT_API_KEY` and run the debug build.
- **Limits:** when PR #146 was reviewed, the Planetario stage could only be selected in Developer Mode. Not tested on iOS.
- **AI use by @TheMike54:** Claude Code (Anthropic), to understand the game's code and to generate the siren audio with a Python and NumPy script, without third-party samples. The volume was normalized with ffmpeg.

## Evidencias / Evidence

La captura de arriba muestra el especial de la policía con el subtítulo `SIREN` (PR #145).

<p align="center"><a href="docs/img/02_reaccion_especial.jpg"><img src="docs/img/02_reaccion_especial.jpg" width="720" alt="Un especial conecta en una pelea" loading="lazy"></a></p>

Un especial conecta durante la revisión del PR #154; en ese momento suena la voz de reacción.

<p align="center"><a href="docs/img/03_planetario_dia.jpg"><img src="docs/img/03_planetario_dia.jpg" width="720" alt="Pelea en el escenario Planetario IPN" loading="lazy"></a></p>

Pelea en la variante de día del Planetario IPN (PR #146).
