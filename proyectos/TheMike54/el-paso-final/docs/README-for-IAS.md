# README for IAS — El Paso Final

## Español

### Identificación y fuentes

- Responsable: **@TheMike54**, dueño del repositorio, en equipo con @VictorMoreno-Code e @IanRey692. Este archivo documenta mi uso de IA; el de mis compañeros está en su propio portafolio y en el registro del equipo.
- Corte documental: **14 de diciembre de 2026**.
- [Ficha del proyecto y evidencia](../README.md).
- Código de referencia: [`f0b5de3`](https://github.com/TheMike54/el-paso-final/commit/f0b5de3028118aa7d5d6b0440fe2b52dee447b0f).
- [Registro de IA y recursos del equipo](https://github.com/TheMike54/el-paso-final/blob/f0b5de3028118aa7d5d6b0440fe2b52dee447b0f/docs/uso-de-ia.md): cada herramienta, para qué se usó y la procedencia de los recursos de terceros.

### Uso de inteligencia artificial y revisión humana

Cada PR del repositorio dice qué herramienta de IA usó y qué parte produjo. En mis PR (#1, #5, #6, #11, #30, #37, #39, #64, #66 y #76) usé:

- **Claude Code (Anthropic):** escribió la mayor parte del GDScript, las escenas, los scripts de PowerShell, las pruebas y la documentación a partir del diseño y las decisiones del equipo. Los cambios críticos (guardado, física del jugador, contrato entre bloques, CI) pasaron además por un agente revisor en un contexto nuevo.
- **Codex (OpenAI), desde el 29-oct-2026:** tareas delimitadas de un plan (escenas de prueba, guiones, herramientas) en una copia aparte del repositorio; Claude Code las integró y revisó (PR #11).
- **Gemini y Google Flow (Nano Banana Pro):** las hojas de animación del personaje (PR #6) y el arte de La Celda y los pizarrones (PR #11), recortados y escalados por scripts.
- **Google Flow (Veo 3.1):** las cinemáticas de La Celda y de la Pluma y el fondo animado del menú (PR #11), escaladas con Real-ESRGAN en mi computadora; las voces del coro de la cinemática, con edge-tts.

Yo decidí el diseño y el alcance de cada cambio, aprobé cada plan antes de que se escribiera el código, corrí el validador (`validar.ps1` con `fallos=0`) y los guiones de prueba antes de cada PR, y probé a mano en el Galaxy S20 y en el Senwa S50 lo que no se comprueba sin pantalla (táctil, sensación del salto, rendimiento). Ningún PR entra a `main` sin el check `validar` del CI en verde. El arte, la música y los textos generados con IA son del equipo con todos los derechos reservados y no están cubiertos por la licencia MIT del código.

## English

### Identification and sources

- Author: **@TheMike54**, repository owner, in a team with @VictorMoreno-Code and @IanRey692. This file documents my own AI use; my teammates document theirs in their portfolios and in the team register.
- Documentation date: **December 14, 2026**.
- [Project page and evidence](../README.md).
- Source reference: [`f0b5de3`](https://github.com/TheMike54/el-paso-final/commit/f0b5de3028118aa7d5d6b0440fe2b52dee447b0f).
- [Team AI and asset register](https://github.com/TheMike54/el-paso-final/blob/f0b5de3028118aa7d5d6b0440fe2b52dee447b0f/docs/uso-de-ia.md).

### AI assistance and human review

Every PR in the repository states which AI tool it used and for which part. In my PRs (#1, #5, #6, #11, #30, #37, #39, #64, #66 and #76) I used:

- **Claude Code (Anthropic):** wrote most of the GDScript, scenes, PowerShell scripts, tests and documentation from the team's design and decisions. Critical changes (saving, player physics, the contract between blocks, CI) were also checked by a reviewer agent in a fresh context.
- **Codex (OpenAI), since Oct 29, 2026:** scoped tasks from a plan (test scenes, scripts, tools) in a separate copy, integrated and reviewed through Claude Code (PR #11).
- **Gemini and Google Flow (Nano Banana Pro):** the player's animation sheets (PR #6) and the La Celda art and chalkboards (PR #11), cropped and scaled by scripts.
- **Google Flow (Veo 3.1):** the La Celda and Pluma cutscenes and the animated menu background (PR #11), upscaled locally with Real-ESRGAN; the cutscene choir voices with edge-tts.

I decided the design and scope of each change, approved each plan before code was written, ran the validator (`validar.ps1`, `fallos=0`) and the scripted tests before every PR, and tested by hand on a Galaxy S20 and a Senwa S50 what cannot be checked headless (touch input, jump feel, performance). No PR reaches `main` without the `validar` CI check passing. AI-generated art, music and text belong to the team (all rights reserved) and are not covered by the code's MIT license.
