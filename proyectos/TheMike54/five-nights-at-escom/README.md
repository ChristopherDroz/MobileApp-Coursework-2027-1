# Five Nights at ESCOM

<a href="docs/img/03_palanca_laser_activo.jpg"><img src="docs/img/03_palanca_laser_activo.jpg" alt="Oficina de noche con la palanca y el láser activo" loading="lazy"></a>

**Equipo:** [@TheMike54](https://github.com/TheMike54) · [@VictorMoreno-Code](https://github.com/VictorMoreno-Code) · [@IanRey692](https://github.com/IanRey692)
**Tecnología:** GameMaker LTS (GML) · Windows y Android
**Google Play:** [Five Nights at ESCOM](https://play.google.com/store/apps/details?id=ovh.gabrielhuav.fivenightsatescom)
**Origen:** [gabrielhuav/Five-Nights-at-ESCOM](https://github.com/gabrielhuav/Five-Nights-at-ESCOM), repositorio del curso. Mis PR integrados: [#6](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/6) ([`ae1037c`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/ae1037c)), [#12](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/12) ([`015dedd`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/015dedd)) y [#11](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/11) ([`5f0afd3`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/5f0afd3))
**Video:** [https://youtu.be/iS61FBB8YsU](https://youtu.be/iS61FBB8YsU)
**Documentación de IA:** [README for IAS](docs/README-for-IAS.md)

## Español

### Propósito

*Five Nights at ESCOM* es un juego de terror y supervivencia ambientado en la ESCOM: el jugador cuida la oficina de seguridad de 10 PM a 6 AM vigilando las cámaras, activando el láser de la puerta y administrando la batería. El juego original es de Carlos Adrián Hernández Torres; Gabriel Hurtado Avilés lo continúa en el repositorio del curso y los alumnos agregan funciones con Pull Requests.

Nuestro equipo aportó una auditoría de código y tres PR integrados:

- **Auditoría** ([PR #5](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/5)): revisión del commit `0adaaaa` (Android 0.1.1). Era solo documentación y se cerró sin fusionar; los hallazgos se aplicaron en [`95506ff`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/95506ff).
- **Panel de Opciones** ([PR #6](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/6)): volumen de música y de efectos guardado en `progreso.ini`, sonido de muestra y borrado del progreso.
- **Noche 3: la Operadora** ([PR #12](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/12)): una enemiga que avanza por las cámaras si no contestas el teléfono del escritorio, llamadas perdidas, un susto que bloquea las cámaras, respiración con batería baja, 23 sonidos y sus sprites.
- **Oficina de noche** ([PR #11](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/11)): arte nocturno de la oficina y la puerta, caja con palanca para el láser y los rayos detrás de la puerta, terminal de seguridad en el monitor y parpadeo de la luz.

### Tecnología y plataformas

- GameMaker LTS, lenguaje GML. Validación estática de recursos con `python tools/validate_project.py`.
- **Probado por mí:** el 14-dic-2026, la versión 0.1.17 instalada desde Google Play en el emulador de Android Studio (Pixel 8, Android 15, API 35): el botón y el panel de Opciones (bajar la música y volver al menú), la oficina de noche, la terminal del monitor con hora, energía, láser y cámara con movimiento, y la palanca que enciende el láser. Las capturas de esta ficha salen de esa prueba.
- **Pruebas del curso:** PR #6 en Windows y en un Galaxy S22+ ([resultados](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/pruebas-pr-6-2026-11-14.md)); PR #12 con la matriz de 12 casos ([`docs/noche3/pruebas.md`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/noche3/pruebas.md)) y el [QA del curso](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/qa/pr-12-noche3-operadora.md); PR #11 con su [QA del curso](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/qa/pr-11-oficina-noche.md) en Windows.
- No se probó en iOS.

### Cómo compilar y ejecutar

1. Instalar GameMaker LTS (IDE 2026.0.0.16, runtime 2026.0.0.23 o posterior).
2. `git clone https://github.com/gabrielhuav/Five-Nights-at-ESCOM.git`
3. `python tools/validate_project.py` para validar los recursos.
4. Abrir `Five Nights at ESCOM.yyp`, elegir el destino **Windows** y pulsar Run (F5).

Para Android sin compilar: instalarlo desde [Google Play](https://play.google.com/store/apps/details?id=ovh.gabrielhuav.fivenightsatescom). Las llaves de firma no están en el repositorio.

### Pruebas y límites

- La Noche 3 no la probé en el emulador: una partida nueva empieza en la Noche 1 y no jugué hasta la 3. Su evidencia son las capturas de antes y después que subí al repositorio ([`docs/capturas/noche3`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/tree/main/docs/capturas/noche3)) y el QA del curso.
- Las capturas de antes y después de la oficina de noche están en [`docs/capturas/oficina-noche`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/tree/main/docs/capturas/oficina-noche).
- El repositorio no declara una licencia de código abierto; los permisos de cada recurso están en [`docs/LICENCIAS.md`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/LICENCIAS.md).

### Mi aportación

| PR | Aportación | Commits |
|---|---|---|
| [#5](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/5) | Auditoría de código y recursos | — |
| [#6](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/6) | Botón de Opciones en el menú y su panel de volumen y progreso | [`081975c`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/081975c) |
| [#12](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/12) | Sprites y los 23 sonidos de la Noche 3, guion de audios y procedencia de los recursos, capturas de antes y después | [`060ad91`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/060ad91), [`4c52c4f`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/4c52c4f), [`43fbc62`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/43fbc62) |
| [#11](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/11) | Oficina y puerta de noche, palanca del láser, terminal en el monitor y parpadeo de la luz | [`b5c24bf`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/b5c24bf), [`69f17cb`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/69f17cb), [`4a4cb0f`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/4a4cb0f), [`9433483`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/9433483) |

Abrí los PR #5, #6, #11 y #12 desde mi fork; los de #6 y #12 reúnen también los commits de mis compañeros.

### Créditos

- **@VictorMoreno-Code:** aplicar el volumen a los sonidos del juego y el sonido de muestra (PR #6, [`634683a`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/634683a), [`4be76db`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/4be76db)); la Operadora, su teléfono con llamadas perdidas y la respiración con batería baja (PR #12, [`9d0c1c9`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/9d0c1c9)).
- **@IanRey692:** guardar y cargar el volumen y borrar el progreso (PR #6, [`4131c6c`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/4131c6c), [`ffbd91f`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/ffbd91f)); abrir la Noche 3, el susto que bloquea las cámaras y la matriz de pruebas (PR #12, [`a2eb6b3`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/a2eb6b3), [`fe8c1cd`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/fe8c1cd), [`0945d1d`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/0945d1d)).
- **[@gabrielhuav](https://github.com/gabrielhuav):** integración, QA, pausa táctil y correcciones finales de los PR.
- **Juego original:** Carlos Adrián Hernández Torres. *Five Nights at Freddy's* es marca de Scott Cawthon; este es un fangame educativo sin fines de lucro. La fuente Press Start 2P de la terminal está bajo SIL OFL 1.1.
- Esta ficha no copia el código del juego: enlaza el repositorio de origen, los PR y los commits.

## English

**Five Nights at ESCOM** is a GameMaker survival-horror fangame set at ESCOM: guard the security office from 10 PM to 6 AM with cameras, a door laser and a battery. The original game is by Carlos Adrián Hernández Torres; Gabriel Hurtado Avilés continues it in the course repository, where students add features through pull requests.

- **Team contributions:** a code audit (PR #5, documentation only, closed; findings applied in `95506ff`) and three merged PRs: the Options panel (#6), Night 3 with the Operator (#12) and the Night Office (#11).
- **Stack and platforms:** GameMaker LTS (GML), Windows and Android. Not tested on iOS.
- **Tested by me:** on Dec 14, 2026, version 0.1.17 from Google Play on the Android Studio emulator (Pixel 8, Android 15, API 35): Options button and panel, night office, monitor terminal and laser lever. Course QA records for PRs #6, #11 and #12 are linked above.
- **Build and run:** install GameMaker LTS (IDE 2026.0.0.16, runtime 2026.0.0.23 or later), clone the course repo, run `python tools/validate_project.py`, open `Five Nights at ESCOM.yyp` and run the Windows target. Or install it from [Google Play](https://play.google.com/store/apps/details?id=ovh.gabrielhuav.fivenightsatescom).
- **Limits:** I did not test Night 3 on the emulator (a new game starts at Night 1 and I did not play up to Night 3); its evidence is the before/after screenshots I added to `docs/capturas/noche3` and the course QA. The repo declares no open-source license; asset permissions are in `docs/LICENCIAS.md`.
- **My contribution:** the audit (#5); the Options button and panel UI (#6, `081975c`); the Night 3 sprites, 23 sounds, audio script, asset origin and screenshots (#12, `060ad91`, `4c52c4f`, `43fbc62`); and the whole Night Office: night art, laser lever box, monitor terminal and light flicker (#11, `b5c24bf`, `69f17cb`, `4a4cb0f`, `9433483`). I opened the four PRs from my fork.
- **Credits:** @VictorMoreno-Code (volume applied to game sounds; the Operator, phone and breathing), @IanRey692 (volume save/load and progress reset; Night 3 flow, stun scare and test matrix), @gabrielhuav (integration, QA and final fixes). Original game by Carlos Adrián Hernández Torres; Five Nights at Freddy's is a trademark of Scott Cawthon. AI use: [README for IAS](docs/README-for-IAS.md).

## Evidencias / Evidence

Capturas de la versión 0.1.17 de Google Play en el emulador Pixel 8 (Android 15), 14-dic-2026 / Version 0.1.17 from Google Play on the Pixel 8 emulator (Android 15), Dec 14, 2026.

<a href="docs/img/01_panel_opciones.jpg"><img src="docs/img/01_panel_opciones.jpg" alt="Panel de Opciones" loading="lazy"></a>

El panel de Opciones del PR #6 después de bajar la música con el botón «−»: los niveles de Música y Efectos, «Volver al menú» y «Borrar progreso». / The PR #6 Options panel after lowering the music with the «−» button.

<a href="docs/img/02_terminal_monitor.jpg"><img src="docs/img/02_terminal_monitor.jpg" alt="Terminal de seguridad en el monitor" loading="lazy"></a>

La oficina de noche del PR #11: la terminal del monitor muestra la noche, la hora, la energía, el láser «APAGADO» y la cámara con movimiento; atrás, la caja de la palanca con la luz roja. / The PR #11 night office: the monitor terminal with the laser off and the lever box with its red light.

<a href="docs/img/03_palanca_laser_activo.jpg"><img src="docs/img/03_palanca_laser_activo.jpg" alt="Láser activo detrás de la puerta" loading="lazy"></a>

Al tocar la palanca, la luz de la caja cambia a verde, la terminal marca el láser «ACTIVO» y los rayos rojos aparecen detrás de la puerta. / Tapping the lever turns its light green, the terminal shows the laser «ACTIVO» and the red rays appear behind the door.
