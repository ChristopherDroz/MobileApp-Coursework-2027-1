# El Paso Final

<a href="docs/img/01_la_celda.jpg"><img src="docs/img/01_la_celda.jpg" alt="La Celda, la zona inicial, en el emulador de Android" loading="lazy"></a>

**Equipo:** [@TheMike54](https://github.com/TheMike54) · [@VictorMoreno-Code](https://github.com/VictorMoreno-Code) · [@IanRey692](https://github.com/IanRey692)
**Tecnología:** Godot 4.7.2 (GDScript) · Android `arm64-v8a` y `armeabi-v7a`
**Google Play:** [El Paso Final (beta abierta)](https://play.google.com/store/apps/details?id=com.themike54.elpasofinal)
**Origen:** [TheMike54/el-paso-final](https://github.com/TheMike54/el-paso-final), rama `main`, commit [`f0b5de3`](https://github.com/TheMike54/el-paso-final/commit/f0b5de3028118aa7d5d6b0440fe2b52dee447b0f) (30-nov-2026), con el [CI en verde](https://github.com/TheMike54/el-paso-final/actions/runs/47960444364)
**Video:** [https://youtu.be/Aiyu65K8m48](https://youtu.be/Aiyu65K8m48)
**Documentación de IA:** [README for IAS](docs/README-for-IAS.md) · **Pruebas de los controles táctiles:** [fragmentos del guion de regresión](pruebas-controles-tactiles.md)

## Español

### Propósito

*El Paso Final* es un metroidvania 2D para Android hecho por nuestro equipo desde cero. Un alumno de ESCOM se queda dormido ensayando su presentación de Trabajo Terminal y despierta debajo de la escuela: tiene que subir zona por zona hasta su salón. Está pensado para teléfonos de gama baja y se juega con botones táctiles o con un control.

La versión entregada tiene dos zonas jugables (La Celda y Las Raíces), combate con katana, curación, impulso, cuatro espacios de guardado, mapa, tienda, viaje rápido, amuletos, útiles, una mochila con preguntas y botones táctiles que el jugador acomoda con un editor.

### Tecnología y plataformas

- Motor Godot `4.7.2.stable` (edición estándar, GDScript), renderer Compatibility. Desarrollo en Windows 11.
- Implementado para Android (`arm64-v8a` y `armeabi-v7a`) y para Windows en el editor. No se probó en iOS.
- **Probado por mí:**
  - Samsung Galaxy S20 (SM-G980F, Android 13), táctil: movimiento, combate, daño, curar, impulso, salto y capas de fondo, registrados en [`docs/pruebas.md`](https://github.com/TheMike54/el-paso-final/blob/f0b5de3028118aa7d5d6b0440fe2b52dee447b0f/docs/pruebas.md).
  - Senwa S50 (teléfono de gama baja, ARM de 32 bits): banco, guardado y primer uso de los efectos en Las Raíces, en el mismo registro.
  - Emulador de Android Studio (Pixel 8, Android 15, API 35, x86_64 con traducción de ARM), APK de desarrollo del 30-nov-2026, el 14-dic-2026: menú, nueva partida, cinemática, La Celda, pausa, configuración, editor de botones táctiles e inventario. Las capturas de esta ficha salen de esa prueba; el juego corrió entre 52 y 59 FPS según el registro de Godot.
- Mis compañeros probaron en una tablet Galaxy Tab S9 FE con control Xbox ([issue #3](https://github.com/TheMike54/el-paso-final/issues/3)) y en un teléfono con control ([issue #4](https://github.com/TheMike54/el-paso-final/issues/4)).

### Cómo compilar y ejecutar

Requisitos: Windows, Git y Godot 4.7.2 estable (edición estándar). No hace falta ninguna llave para correrlo en el editor.

```powershell
git clone https://github.com/TheMike54/el-paso-final.git
cd el-paso-final
git checkout f0b5de3
setx GODOT_PATH "C:\ruta\a\Godot_v4.7.2-stable_win64_console.exe"   # después, abrir una terminal nueva
& $env:GODOT_PATH --headless --path . --import
.\herramientas\verificar-entorno.ps1     # termina con ENTORNO OK
.\herramientas\validar.ps1               # imprime fallos=0
& $env:GODOT_PATH --path .               # corre el juego
```

Para jugarlo en Android sin compilar: [Google Play](https://play.google.com/store/apps/details?id=com.themike54.elpasofinal). Para exportar un APK hacen falta las plantillas de exportación de Godot 4.7.2 y el SDK de Android; la llave de firma de publicación no está en el repositorio.

### Pruebas y límites

- **Automáticas:** el validador del proyecto y los guiones de prueba corren en GitHub Actions en cada PR ([`ci.yml`](https://github.com/TheMike54/el-paso-final/blob/f0b5de3028118aa7d5d6b0440fe2b52dee447b0f/.github/workflows/ci.yml)); el check `validar` es obligatorio para fusionar a `main`.
- **Manuales:** la tabla de casos y resultados está en [`docs/pruebas.md`](https://github.com/TheMike54/el-paso-final/blob/f0b5de3028118aa7d5d6b0440fe2b52dee447b0f/docs/pruebas.md).
- **Límites:** la v1 llega hasta el final de Las Raíces; los tres jefes de la historia no están en esta versión. En el emulador la cinemática de La Celda se vio en negro durante sus 2 min 10 s y luego el juego pasó a la sala con normalidad; en los teléfonos de las pruebas se ve. No se probó en iOS.

### Mi aportación

Soy el dueño del repositorio: armé la base del proyecto, el núcleo del juego, La Celda, los menús, el CI y la publicación en Google Play, y revisé los PR de mis compañeros.

| Aportación | PR |
|---|---|
| Configuración inicial: validador, hooks de git y automatización de GitHub | [#1](https://github.com/TheMike54/el-paso-final/pull/1) |
| Núcleo del juego: movimiento, combate, salas, espacios de guardado, mapa, menús, diálogos, entrada táctil y con control, capas de física y herramientas de prueba | [#5](https://github.com/TheMike54/el-paso-final/pull/5) |
| Enemigos que se mueven, tienda, pago en estaciones, viaje rápido, menú de pausa y menús de gis | [#6](https://github.com/TheMike54/el-paso-final/pull/6) |
| La Celda con su arte, sonido y cinemáticas; sistemas de enemigos, amuletos y jefes | [#11](https://github.com/TheMike54/el-paso-final/pull/11) |
| Flujo manual de publicación a Google Play y CI reforzado | [#30](https://github.com/TheMike54/el-paso-final/pull/30) |
| Páginas del menú con flechas laterales, panel de detalle y mochila de útiles | [#37](https://github.com/TheMike54/el-paso-final/pull/37) |
| Mesa y sillas del banco de Las Raíces y limpieza de código muerto tras una auditoría | [#39](https://github.com/TheMike54/el-paso-final/pull/39) |
| Correcciones del sprint 4: menús, curación, sonido y precalentamiento de partículas | [#64](https://github.com/TheMike54/el-paso-final/pull/64) |
| El Eterno de `raices_3` también entrega el mapa de La Celda | [#66](https://github.com/TheMike54/el-paso-final/pull/66) |
| Respuestas largas de la caja de preguntas y deslizadores del editor táctil | [#76](https://github.com/TheMike54/el-paso-final/pull/76) |

También documenté el estado y las decisiones del proyecto ([#43](https://github.com/TheMike54/el-paso-final/pull/43), [#59](https://github.com/TheMike54/el-paso-final/pull/59), [#65](https://github.com/TheMike54/el-paso-final/pull/65)) y abrí los issues de seguimiento de pruebas y errores ([#47](https://github.com/TheMike54/el-paso-final/issues/47) a [#63](https://github.com/TheMike54/el-paso-final/issues/63)).

### Créditos

- **@VictorMoreno-Code:** íconos de amuletos, preguntas de la mochila, Hongo Escupidor, sala del impulso y pantalla de cierre, segunda mitad de Las Raíces, capas de fondo y música de cierre ([#32](https://github.com/TheMike54/el-paso-final/pull/32), [#33](https://github.com/TheMike54/el-paso-final/pull/33), [#35](https://github.com/TheMike54/el-paso-final/pull/35), [#36](https://github.com/TheMike54/el-paso-final/pull/36), [#38](https://github.com/TheMike54/el-paso-final/pull/38), [#68](https://github.com/TheMike54/el-paso-final/pull/68), [#69](https://github.com/TheMike54/el-paso-final/pull/69)); pruebas en tablet con control.
- **@IanRey692:** base y primera mitad de Las Raíces con la Polilla, Cucaracha, saliente oculta, música de Las Raíces y arte de sus enemigos ([#31](https://github.com/TheMike54/el-paso-final/pull/31), [#34](https://github.com/TheMike54/el-paso-final/pull/34), [#41](https://github.com/TheMike54/el-paso-final/pull/41), [#42](https://github.com/TheMike54/el-paso-final/pull/42), [#74](https://github.com/TheMike54/el-paso-final/pull/74), [#75](https://github.com/TheMike54/el-paso-final/pull/75)); pruebas en teléfono con control.
- **Licencias:** el código es MIT ([`LICENSE`](LICENSE) del fragmento de pruebas y [`LICENSE`](https://github.com/TheMike54/el-paso-final/blob/f0b5de3028118aa7d5d6b0440fe2b52dee447b0f/LICENSE) del repositorio); el arte, la música y los textos son del equipo con todos los derechos reservados. Fuente Cabin Sketch bajo SIL OFL 1.1. La procedencia de cada recurso está en [`docs/uso-de-ia.md`](https://github.com/TheMike54/el-paso-final/blob/f0b5de3028118aa7d5d6b0440fe2b52dee447b0f/docs/uso-de-ia.md).
- Esta ficha no copia el código del juego: enlaza el repositorio de origen, el commit entregado y cada PR.

## English

**El Paso Final** is an original 2D metroidvania for Android built by our team in Godot 4.7.2 (GDScript). An ESCOM student falls asleep rehearsing his thesis presentation and wakes up beneath the school; he has to climb back, zone by zone, to his classroom. It targets low-end phones and plays with touch buttons or a gamepad.

- **Delivered version:** two playable zones (La Celda and Las Raíces), katana combat, healing, dash, four save slots, map, shop, fast travel, charms, tools, a backpack quiz and touch buttons the player can rearrange in an editor.
- **Stack and platforms:** Godot `4.7.2.stable`, Compatibility renderer, developed on Windows 11, built for Android (`arm64-v8a`, `armeabi-v7a`). Not tested on iOS.
- **Tested by me:** Galaxy S20 (SM-G980F, Android 13) and Senwa S50 (low-end, 32-bit ARM), logged in [`docs/pruebas.md`](https://github.com/TheMike54/el-paso-final/blob/f0b5de3028118aa7d5d6b0440fe2b52dee447b0f/docs/pruebas.md); Android Studio emulator (Pixel 8, Android 15, API 35) on 14-Dec-2026 with the 30-Nov-2026 development APK: menu, new game, La Celda, pause, settings, touch editor and inventory, at 52–59 FPS. My teammates tested on a Galaxy Tab S9 FE and a phone with gamepads ([#3](https://github.com/TheMike54/el-paso-final/issues/3), [#4](https://github.com/TheMike54/el-paso-final/issues/4)).
- **Build and run:** install Godot 4.7.2 stable, clone the repo, check out `f0b5de3`, set `GODOT_PATH`, run the import, `verificar-entorno.ps1` and `validar.ps1`, then run the project (commands above). No key is needed to run it in the editor; the release signing key is not in the repo. Or install it from [Google Play](https://play.google.com/store/apps/details?id=com.themike54.elpasofinal) (open beta).
- **Testing and limits:** the validator and scripted tests run in GitHub Actions on every PR ([green run at `f0b5de3`](https://github.com/TheMike54/el-paso-final/actions/runs/47960444364)). Version 1 ends at Las Raíces; the three story bosses are not in it. On the emulator the La Celda cutscene showed black for its 2 min 10 s and then the room loaded normally; it plays on the test phones.
- **My contribution:** I own the repository. Project setup, validator and CI, the game core, enemies, shop and fast travel, La Celda, the menus, fixes and Google Play publishing (#1, #5, #6, #11, #30, #37, #39, #64, #66, #76), plus the project docs (#43, #59, #65) and PR reviews.
- **Credits:** @VictorMoreno-Code (charm icons, backpack questions, Spitting Mushroom, dash room, closing screen, second half of Las Raíces, background layers, closing music; tablet QA) and @IanRey692 (Las Raíces base and first half, Cockroach and Moth, hidden ledge, Las Raíces music and enemy art; phone QA). Code is MIT; art, music and story text belong to the team. Cabin Sketch font under SIL OFL 1.1. AI use: [README for IAS](docs/README-for-IAS.md).

## Evidencias / Evidence

Capturas del APK de desarrollo en el emulador Pixel 8 (Android 15), 14-dic-2026 / Development APK on the Pixel 8 emulator (Android 15), 14-Dec-2026.

<a href="docs/img/01_la_celda.jpg"><img src="docs/img/01_la_celda.jpg" alt="La Celda con los botones táctiles" loading="lazy"></a>

La Celda, la zona inicial de mi PR #11, con los corazones del HUD y los botones táctiles Pausa, Mapa y Saltar. / La Celda, the starting zone from my PR #11, with the HUD hearts and the Pause, Map and Jump touch buttons.

<a href="docs/img/02_inventario.jpg"><img src="docs/img/02_inventario.jpg" alt="Página de Inventario del menú" loading="lazy"></a>

La página de Inventario con las flechas laterales para cambiar de página (PR #37): vida, Inspiración, PejeCoins, arma, habilidades y mapas de una partida nueva. / The Inventory page with the side arrows to switch pages (PR #37), on a new save.

<a href="docs/img/03_editor_controles_tactiles.jpg"><img src="docs/img/03_editor_controles_tactiles.jpg" alt="Editor de botones táctiles" loading="lazy"></a>

El editor de botones táctiles con los deslizadores de tamaño y opacidad que corregí en el PR #76, y los botones Curar, Impulso, Atacar y Saltar listos para moverse. / The touch button editor with the size and opacity sliders fixed in PR #76.
