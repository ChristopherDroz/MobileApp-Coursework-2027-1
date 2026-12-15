# README for IAS — Five Nights at ESCOM

## Español

### Identificación y fuentes

- Responsable: **@TheMike54**, en equipo con @VictorMoreno-Code e @IanRey692. Este archivo documenta mi uso de IA; el de mis compañeros está en su propio portafolio.
- Corte documental: **14 de diciembre de 2026**.
- [Ficha del proyecto y evidencia](../README.md).
- Código de referencia: [`ae1037c`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/ae1037c) (PR #6), [`015dedd`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/015dedd) (PR #12) y [`5f0afd3`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/5f0afd3) (PR #11).
- [Licencias y procedencia de los recursos](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/LICENCIAS.md) · [Guion de audios de la Noche 3](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/noche3/guion-de-audios.md) · [QA del PR #12](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/qa/pr-12-noche3-operadora.md) · [QA del PR #11](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/qa/pr-11-oficina-noche.md).

### Uso de inteligencia artificial y revisión humana

Según `docs/LICENCIAS.md` del repositorio y la descripción del PR #12, mis recursos se hicieron así:

- **Google Flow (Nano Banana Pro):** los sprites de la Operadora y del asomado de la Noche 3, montados sobre las fotografías de las cámaras del juego con Python (Pillow); y el arte de la oficina de noche (oficina, puerta, Prismoso en la puerta, caja del láser y marco del monitor), editado a partir de la fotografía original de la oficina.
- **edge-tts (voces neuronales de Microsoft):** las voces de las llamadas y de la Operadora, procesadas con ffmpeg.
- **Sin IA generativa:** los sonidos sin voz (teléfono, pasos, grito, respiración, aturdido), sintetizados con ffmpeg; los rayos del láser y el efecto de la pantalla de la terminal, dibujados por código con Pillow. La terminal usa la fuente Press Start 2P (SIL OFL 1.1).
- **Claude Code (Anthropic):** apoyo para escribir y revisar el código GML de mis commits (botón y panel de Opciones, palanca del láser, terminal del monitor y parpadeo de la luz), los scripts de Python que montan las imágenes, y la documentación (guion de audios, procedencia de recursos y capturas de antes y después).

Yo decidí qué debía hacer cada cambio, elegí entre las imágenes y voces generadas, revisé el código antes de cada commit y probé en GameMaker en Windows; el responsable del curso hizo el QA de los PR #11 y #12 antes de fusionarlos y confirmó el 11 de diciembre de 2026 el permiso para distribuir estos recursos en Google Play. El 14 de diciembre de 2026 volví a comprobar en el emulador de Android la versión 0.1.17 publicada (panel de Opciones, oficina de noche, terminal y palanca del láser).

## English

### Identification and sources

- Author: **@TheMike54**, in a team with @VictorMoreno-Code and @IanRey692. This file documents my own AI use; my teammates document theirs in their portfolios.
- Documentation date: **December 14, 2026**.
- [Project page and evidence](../README.md).
- Source reference: [`ae1037c`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/ae1037c) (PR #6), [`015dedd`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/015dedd) (PR #12) and [`5f0afd3`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/5f0afd3) (PR #11).
- [Asset licenses and provenance](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/LICENCIAS.md) · [Night 3 audio script](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/noche3/guion-de-audios.md) · [PR #12 QA](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/qa/pr-12-noche3-operadora.md) · [PR #11 QA](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/qa/pr-11-oficina-noche.md).

### AI assistance and human review

Per the repository's `docs/LICENCIAS.md` and the PR #12 description:

- **Google Flow (Nano Banana Pro):** the Night 3 Operator and peeking sprites, composited onto the game's camera photos with Python (Pillow); and the night office art (office, door, Prismoso at the door, laser box, monitor frame), edited from the original office photo.
- **edge-tts (Microsoft neural voices):** the call and Operator voices, processed with ffmpeg.
- **No generative AI:** the non-voice sounds (phone, steps, scream, breathing, stun), synthesized with ffmpeg; the laser rays and the terminal screen effect, drawn by code with Pillow. The terminal uses the Press Start 2P font (SIL OFL 1.1).
- **Claude Code (Anthropic):** helped write and review the GML in my commits (Options button and panel, laser lever, monitor terminal, light flicker), the Python scripts that composite the images, and the documentation (audio script, asset provenance, before/after screenshots).

I decided what each change had to do, chose among the generated images and voices, reviewed the code before each commit and tested it in GameMaker on Windows; the course owner ran the QA of PRs #11 and #12 before merging and confirmed on Dec 11, 2026 the permission to distribute these assets on Google Play. On Dec 14, 2026 I re-checked the published 0.1.17 build on the Android emulator (Options panel, night office, terminal and laser lever).
