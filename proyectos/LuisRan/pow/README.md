# Politécnico Open World (POW): ajustes, controles y pruebas de reglas

Proyecto del profesor [@gabrielhuav](https://github.com/gabrielhuav). Repositorio original: [gabrielhuav/PolitecnicoOpenWorld](https://github.com/gabrielhuav/PolitecnicoOpenWorld) (licencia MIT). **Esta carpeta no copia el código**: solo documenta y enlaza mi aportación. Mis ramas están en [LuisRan/PolitecnicoOpenWorld](https://github.com/LuisRan/PolitecnicoOpenWorld).

## Español

- **Propósito.** POW es una app de exploración 2D con vista *top-down* que combina mapas reales de OpenStreetMap con un renderizado propio de interiores (edificios, plazas y salones del IPN). Mi entrega consistió en siete mejoras pequeñas, cada una ligada a un issue, con prueba de regresión y evidencia QA.
- **Tecnología y plataformas.** Kotlin Multiplatform: módulo `:shared` (`commonMain`/`commonTest`) con destino Android. **Probado:** pruebas unitarias en Android (JVM host) en el CI del repositorio y, para la interfaz, un emulador Android 17 / API 37 (PR #204 y #205). **No probado:** iOS (no hubo Mac) ni dispositivo físico.
- **Cómo compilar y ejecutar.** Clona el repositorio original, abre el proyecto en Android Studio con JDK 21 y ejecuta `./gradlew assembleDebug`. Pruebas de un PR, por ejemplo: `./gradlew :shared:testAndroidHostTest --tests "ovh.gabrielhuav.pow.features.settings.viewmodel.SettingsViewModelWidgetsTest"`. No se necesitan claves para esas pruebas.
- **Pruebas y límites.** El *PR Quality Gate* del repositorio (pruebas unitarias, `assembleDebug`, `:shared:testAndroidHostTest`, detekt y nombres de test compatibles con Kotlin/Native) pasó en cada PR; consulta la pestaña *Checks* de cada enlace. Límites: no se verificó el efecto de los widgets dentro del mundo abierto, solo el ajuste y su persistencia.
- **Aportación y créditos.** Individual dentro de un proyecto del profesor:

  | PR | Issue | Cambio | Fusión (UTC) |
  |---|---|---|---|
  | [#204](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/204) | #197 | Persistir los widgets de caché y FPS entre sesiones | 2026-12-14 |
  | [#205](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/205) | #198 | Acotar la escala de controles (0.6–1.4) en el ViewModel | 2026-12-14 |
  | [#206](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/206) | #199 | Pruebas de `GameStyleRules` | 2026-12-14 |
  | [#207](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/207) | #200 | Pruebas de presión de memoria y tope de peatones del campus | 2026-12-14 |
  | [#208](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/208) | #201 | Pruebas de `ControlsLayout` (acotado, decodificación e importación) | 2026-12-14 |
  | [#209](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/209) | #202 | Pruebas de reglas de ventanas, generador, apagón e interacción en interiores | 2026-12-14 |
  | [#210](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/210) | #203 | Pruebas de `CarYieldRules` (frenado y cesión de paso) | 2026-12-14 |

  También abrí el [PR #176](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/176) (validar IPv4 antes de habilitar el acceso por LAN en el menú online de Street Fighter), que quedó **cerrado sin fusionar**. Los PR #204–#210 tienen aprobación del profesor; la cuenta `zeedatik` también dejó una aprobación, no vinculante porque no es colaboradora del repositorio. Créditos: el juego es obra del profesor y su equipo.
- **Origen.** `main` de gabrielhuav/PolitecnicoOpenWorld en `d4c814ab` al abrir las ramas; merges: `2602c22` (#204), `84f3de8` (#205), `4722659` (#206), `e377be4` (#207), `fb6a9a2` (#208), `9652628` (#209), `91db59e` (#210).
- **Documentación.** No hay un `README for IAS` mío en este proyecto. **Uso de IA:** mis commits están asistidos por Claude (trailer `Co-Authored-By` en los commits); el alcance, la ejecución en el emulador y la aprobación de cada PR fueron míos.

## English

- **Purpose.** POW is a 2D top-down exploration app that mixes real OpenStreetMap maps with a custom indoor renderer for IPN buildings. My submission is seven small improvements, each tied to an issue, with a regression test and QA evidence.
- **Stack and tested platforms.** Kotlin Multiplatform (`:shared` module). Tested: Android JVM-host unit tests in the repository CI, and the UI on an Android 17 / API 37 emulator (PRs #204 and #205). Not tested: iOS (no Mac available) or a physical device.
- **Build and run.** Clone the upstream repository, open it in Android Studio with JDK 21, run `./gradlew assembleDebug`; run a PR's tests with the `:shared:testAndroidHostTest --tests ...` command shown above. No secrets are required.
- **Tests and limits.** The repository's PR Quality Gate (unit tests, `assembleDebug`, host tests, detekt, Kotlin/Native-safe test names) passed on each PR. The effect of the widgets inside the open world was not verified, only the setting and its persistence.
- **Contribution and credits.** Individual contribution to the instructor's project; the PR table above lists all seven merged PRs (#204–#210). PR #176 was closed without merging. The game is the instructor's and their team's work.
- **Origin.** [gabrielhuav/PolitecnicoOpenWorld](https://github.com/gabrielhuav/PolitecnicoOpenWorld), branched from `main` at `d4c814ab`; merge commits listed above.

## Evidencias / Evidence

![Antes del PR 204](docs/img/captura-1-antes-pr204.png)

Antes (`main`): tras cerrar y reabrir Ajustes, los widgets vuelven a su valor de fábrica.

![Después del PR 204](docs/img/captura-2-despues-pr204.png)

Después (PR #204): se conservan **Cache widget** apagado y **FPS widget** encendido tras reabrir.

![Controles, PR 205](docs/img/captura-3-controles-pr205.png)

PR #205: Ajustes → Controls con el control de tamaño en pantalla acotado (100 % máximo en vertical). Más capturas en [`pr-screenshots`](https://github.com/LuisRan/PolitecnicoOpenWorld/tree/1318ee1c0cc5f6dd98bc1c15f0e897e0083780c2/pr-screenshots).

**Video:** [pow-aportaciones.mp4](docs/video/pow-aportaciones.mp4) (18 s, sin audio). Resumen de mis PR #204–#210 hecho con HyperFrames a partir de las capturas reales de los PR; asistido por Claude (Anthropic). / Summary of my PRs #204–#210 made with HyperFrames from the PR screenshots, AI-assisted (Claude).
