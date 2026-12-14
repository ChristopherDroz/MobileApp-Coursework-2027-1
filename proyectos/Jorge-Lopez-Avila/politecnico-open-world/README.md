# Politécnico Open World (POW) — Peleador invitado Alexis Syntaxis

**Proyecto de equipo:** [gabrielhuav/PolitecnicoOpenWorld](https://github.com/gabrielhuav/PolitecnicoOpenWorld) · Android / Kotlin Multiplatform
**Mi fork:** [Jorge-Lopez-Avila/PolitecnicoOpenWorld](https://github.com/Jorge-Lopez-Avila/PolitecnicoOpenWorld)
**Aportación:** individual (Jorge López Ávila, [@Jorge-Lopez-Avila](https://github.com/Jorge-Lopez-Avila))
**PR:** [#158 — fix: standardize Alexis Syntaxis sprites, add fighter CI and static CDMX streets](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/158) · fusionado el 05/11/2026

## Español

### Propósito

Jorge agregó un peleador invitado a *Titulación por Combate*, el modo de pelea de POW. El personaje es una parodia ficticia llamada **Alexis Syntaxis**. Se puede elegir desde el inicio, tiene su propia hoja de sprites y juega una partida completa sin que la app se cierre al atacar.

### Su aportación

- Registro del peleador `SfFighterId.ALEXIS_SYNTAXIS` con hoja dedicada de 2560×6656 (celdas de 256 px) y datos de animación propios.
- Desbloqueado de inicio y presente en el selector, sin cambiar la escalera del arcade (sigue con 15 peleas).
- Escenario hogar: UNAM CU.
- Corrección del cierre al golpear: los cuadros de ataque apuntaban fuera de la imagen original.
- Cambio de nombre a un personaje ficticio y retiro del audio de victoria con voz real, por derechos de imagen.
- Plan de QA con casos de selección, ataques, audio de victoria, progreso guardado y pruebas unitarias.

| Elemento | Enlace |
|---|---|
| Pull request | [gabrielhuav/PolitecnicoOpenWorld#158](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/158), fusionado |
| Commits propios | [`ad6f7477` integración de animaciones y pruebas](https://github.com/gabrielhuav/PolitecnicoOpenWorld/commit/ad6f7477) · [`bc1ba4cb` tabla de pruebas](https://github.com/gabrielhuav/PolitecnicoOpenWorld/commit/bc1ba4cb) · [`9774cefe` diff limitado al peleador](https://github.com/gabrielhuav/PolitecnicoOpenWorld/commit/9774cefe) · [`ad6a825e` cambio a Alexis Syntaxis](https://github.com/gabrielhuav/PolitecnicoOpenWorld/commit/ad6a825e) |
| Rama de trabajo | [`feature/aleks-syntek-fighter`](https://github.com/Jorge-Lopez-Avila/PolitecnicoOpenWorld/tree/feature/aleks-syntek-fighter) |
| Plan de QA y evidencias | [`docs/` en la rama `entrega/examen-parcial-1`](https://github.com/Jorge-Lopez-Avila/PolitecnicoOpenWorld/tree/entrega/examen-parcial-1/docs) |
| Código conservado aquí (MIT) | [`codigo/`](codigo/) |

Dentro del mismo PR, [@gabrielhuav](https://github.com/gabrielhuav) agregó después la estandarización de sprites, el flujo de CI de peleadores, las calles estáticas de la CDMX y los proveedores de mapas sin clave. Esas partes no forman parte de esta ficha.

### Tecnología y plataformas

- **Implementado en:** Kotlin Multiplatform (`shared/commonMain`) y la capa Android de POW.
- **Probado en:** teléfono Android físico en horizontal con el APK debug de la rama (30/09/2026). El plan no registra el modelo.

### Pruebas y límites

- Partida completa contra Paramédico Cruz Roja: carrera, golpes, patada voladora, especial, Super Arte, derribo y levantada, sin cierres.
- Pruebas unitarias: `:app:testDebugUnitTest` (125) y `:shared:testAndroidHostTest` (217) en verde, según sus capturas de evidencia.
- No es rival de la escalera del arcade ni tiene combo propio. Las hitboxes vienen de la plantilla compartida.

### Uso de IA

Según su índice de entrega, usó Claude para recortar y armar la hoja de sprites, registrar al peleador, convertir audio y redactar el primer plan de QA, y ChatGPT para generar las hojas de sprites. El equipo revisó y ejecutó todo.

### Créditos

- Proyecto original: [@gabrielhuav](https://github.com/gabrielhuav) y el equipo de POW.
- El código de [`codigo/`](codigo/) son líneas de los commits de Jorge, reproducidas bajo la [licencia MIT de POW](LICENSE).

## English

**Purpose.** Jorge added a guest fighter to *Titulación por Combate*, POW’s fighting mode: **Alexis Syntaxis**, a fictional parody character. The fighter is unlocked from the start, uses a dedicated sprite atlas and frame data, and plays a full match without crashing on attacks.

**Contribution.** Registered `SfFighterId.ALEXIS_SYNTAXIS` with a 2560×6656 atlas, default unlock, character-select entry outside the arcade ladder, and UNAM CU as home stage. Fixed the crash caused by attack frames outside the original image. Renamed the character to a fictional name and removed the real-voice victory clip for likeness reasons. Wrote a QA plan with recorded evidence. Merged through [PR #158](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/158). Later commits in the same PR by @gabrielhuav (sprite standardization, fighter CI, static CDMX streets, key-free map providers) are not part of this contribution.

**Tested platforms.** Physical Android phone in landscape with the branch debug APK. App and shared unit test suites passed.

## Evidencias / Evidence

Cuadros de la grabación de QA de Jorge del 30/09/2026, antes del cambio de nombre. Se recortó la barra superior. Video completo: [`TC-01_TC-02_partida_aleks.mp4`](https://github.com/Jorge-Lopez-Avila/PolitecnicoOpenWorld/blob/entrega/examen-parcial-1/docs/evidencias/TC-01_TC-02_partida_aleks.mp4).

| | |
|:---:|:---:|
| <img src="docs/img/00_portada.jpg" width="400" loading="lazy"><br>Golpe en salto | <img src="docs/img/01_patada.jpg" width="400" loading="lazy"><br>Ataque de pie |
| <img src="docs/img/02_especial.jpg" width="400" loading="lazy"><br>Ataque especial | <img src="docs/img/03_super_arte.jpg" width="400" loading="lazy"><br>Super Arte |
