# NextHelp

Proyecto individual de [Luis Rangel (@LuisRan)](https://github.com/LuisRan). Repositorio: [LuisRan/NextHelp](https://github.com/LuisRan/NextHelp) · Versión documentada: etiqueta [`v0.2.0`](https://github.com/LuisRan/NextHelp/releases/tag/v0.2.0) (commit `4b889ec`); `main` al preparar esta ficha: `42db705`.

## Español

- **Propósito.** En una reunión, buscar un dato o recordar un acuerdo interrumpe la conversación. NextHelp permite escribir o dictar una pregunta breve y recibir la respuesta en la misma pantalla. Incluye respuestas de demostración sin Internet, conexión opcional a una API (`POST /v1/assistant/answer`, contrato en [`docs/mobile-api.yaml`](https://github.com/LuisRan/NextHelp/blob/main/docs/mobile-api.yaml)), historial local de las últimas 20 respuestas y un arcade lateral, «Cacería nocturna», con récords locales, música y efectos generados por código.
- **Tecnología y plataformas.** Android nativo con Kotlin y Jetpack Compose (Material 3), corrutinas y JUnit. minSdk 26, compileSdk 36, Gradle Wrapper 9.3.1, AGP 9.1.1, Kotlin 2.4.20. **Probado en:** emulador Android 15 (API 35) y teléfono Android físico con instalación desde la prueba cerrada de Google Play (0.2.0, según las capturas del repositorio). **No probado:** backend real ni dictado del dispositivo en todos los casos. El repositorio también conserva la app original de macOS (SwiftUI), que no forma parte de esta entrega.
- **Cómo compilar y ejecutar.** Requisitos: Android Studio, SDK Platform 36 y el JDK integrado de Android Studio (el entorno de referencia usó JDK 25).
  ```bash
  git clone https://github.com/LuisRan/NextHelp.git && cd NextHelp
  ./gradlew :app:testDebugUnitTest :app:assembleDebug   # APK en app/build/outputs/apk/debug/
  ```
  Abre **Asistente**, escribe `riesgo` y pulsa **Responder**; desde Inicio abre **Cacería nocturna** y pulsa **INICIAR**. No se necesitan claves; la firma de release no está en el repositorio.
- **Pruebas y límites.** 13 archivos de pruebas JUnit (arcade, historial, API, sonido, marca). [Android CI](https://github.com/LuisRan/NextHelp/actions) corre `:app:testDebugUnitTest` en cada push y PR; último run en `main` correcto ([ejecución](https://github.com/LuisRan/NextHelp/actions/runs/49140984243)). QA con capturas antes/después en [`docs/qa`](https://github.com/LuisRan/NextHelp/tree/main/docs/qa) y matriz en [`docs/pruebas.md`](https://github.com/LuisRan/NextHelp/blob/main/docs/pruebas.md). Límites: respuestas de muestra fijas; sin transcripción continua ni historial por sesión; varios casos de la matriz de Google Play siguen pendientes (ver el [expediente](https://github.com/LuisRan/NextHelp/blob/main/docs/entrega-2.md)).
- **Aportación y créditos.** Trabajo individual, no se asignó equipo: idea, diseño, código, QA, publicación en Google Play (0.1.0 y 0.2.0) y documentación. [PR fusionados](https://github.com/LuisRan/NextHelp/pulls?q=is%3Apr+is%3Amerged) (por ejemplo #2, #4, #6, #13, #18–#34, #36, #41–#42) y [notas de la versión 0.2.0](https://github.com/LuisRan/NextHelp/blob/main/docs/release-notes-0.2.0.md). Licencias y fuentes de dependencias en [`docs/licencias.md`](https://github.com/LuisRan/NextHelp/blob/main/docs/licencias.md).
- **Origen.** Repositorio propio: [LuisRan/NextHelp](https://github.com/LuisRan/NextHelp), commit `42db705`.
- **Documentación.** El proyecto no tiene un `README for IAS` aparte; sus decisiones técnicas están en el [README](https://github.com/LuisRan/NextHelp#readme), [`docs/idea.md`](https://github.com/LuisRan/NextHelp/blob/main/docs/idea.md) y [`docs/PORT_MOVIL.md`](https://github.com/LuisRan/NextHelp/blob/main/docs/PORT_MOVIL.md). **Uso de IA:** Claude (Anthropic) analizó y documentó la app original de macOS; Codex (OpenAI) asistió en el desarrollo Android, QA, autorrevisión y documentación. Mis decisiones: alcance, revisión y aprobación de los cambios.

## English

- **Purpose.** Looking things up during a meeting interrupts the conversation. NextHelp lets you type or dictate a short question and get an answer on the same screen: offline demo answers, an optional HTTP API, a local history of the last 20 answers, and a side-scrolling arcade game ("Cacería nocturna") with local high scores and code-generated music and sound effects.
- **Stack and tested platforms.** Native Android, Kotlin, Jetpack Compose (Material 3), coroutines, JUnit; minSdk 26, compileSdk 36, Gradle 9.3.1, AGP 9.1.1, Kotlin 2.4.20. Tested on an Android 15 (API 35) emulator and on a physical Android phone installed from the Google Play closed test (0.2.0). Not tested: a real backend, and voice dictation in all cases.
- **Build and run.** Android Studio with SDK 36 and the IDE-bundled JDK (reference: JDK 25): `./gradlew :app:testDebugUnitTest :app:assembleDebug`, then open **Asistente**, type `riesgo` and tap **Responder**; from Home open **Cacería nocturna** and tap **INICIAR**. No secrets are needed; signing keys are not in the repository.
- **Tests and limits.** 13 JUnit test files; GitHub Actions runs the unit tests on every push and PR. Limits: fixed demo answers, no continuous transcription, and some Google Play test-matrix cases are still pending.
- **Contribution and credits.** Solo project (no team was assigned): idea, design, code, QA, Google Play releases 0.1.0 and 0.2.0, and documentation. Merged PRs are linked above. AI use: Claude (Anthropic) for analysing the original macOS app; Codex (OpenAI) for Android development, QA, self-review and docs. There is no separate `README for IAS`.
- **Origin.** Own repository, [LuisRan/NextHelp](https://github.com/LuisRan/NextHelp), commit `42db705`, release tag `v0.2.0`.

## Evidencias / Evidence

![Pantalla de inicio](docs/img/captura-1-inicio.png)

Inicio de la app con acceso al asistente y al arcade.

![Asistente](docs/img/captura-2-asistente.png)

Pregunta `Pasos para completar el plan del proyecto` y respuesta con «Fuente: Respuesta de muestra».

![Arcade](docs/img/captura-3-arcade.png)

Partida de Cacería nocturna con escopeta, nivel 1/3 y controles táctiles.

Las capturas de Google Play (instalación y actualización 0.1.0 → 0.2.0) están en [`docs/evidencia/entrega-2`](https://github.com/LuisRan/NextHelp/tree/main/docs/evidencia/entrega-2) del repositorio original.

**Video / Vídeo:** [nexthelp-lanzamiento.mp4](docs/video/nexthelp-lanzamiento.mp4) (18 s, sin audio). Presentación tipo lanzamiento hecha con HyperFrames (HTML renderizado a video) a partir de las capturas reales de la app; asistida por Claude (Anthropic). / Launch-style presentation made with HyperFrames from the app's real screenshots, AI-assisted (Claude).
