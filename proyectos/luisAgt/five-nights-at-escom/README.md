# Five Nights at ESCOM — Minijuego de la Noche 1 y menú de pausa

**Proyecto de equipo:** [gabrielhuav/Five-Nights-at-ESCOM](https://github.com/gabrielhuav/Five-Nights-at-ESCOM) · GameMaker (GML) · Android y Windows
**Aportación:** individual (Luis Ángel Agustín Fuentes, [@luisAgt](https://github.com/luisAgt))
**PRs:** [#16 — Feat: MiniGame after night 1](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/16) (fusionado el 09/12/2026) · [#2 — menú de pausa y salida al menú](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/2) (fusionado el 09/11/2026)

<p align="center">
  <img src="docs/img/00_vista_previa.jpg" width="720" alt="Vista previa del minijuego de la Noche 1"><br>
  <sub>Composición hecha con los sprites del minijuego. No es una captura del juego.</sub>
</p>

## Español

### Propósito

Al ganar la Noche 1, el jugador pasa a un minijuego en 2D: persigue a un profesor por tres escenarios de la escuela para que le revise su trabajo. Al alcanzarlo en el tercero aparece un susto y el juego vuelve al menú. Antes, Luis también agregó el menú de pausa durante las noches.

### Su aportación

**Minijuego tras la Noche 1 (PR #16)**

- Objeto `obj_MiniGameN1` con movimiento horizontal (`A`/`D` o flechas). El profesor se aleja mientras el jugador avanza.
- Tres escenarios: al alcanzar al profesor se reinician las posiciones y cambia el fondo. En el tercero se muestra el susto 90 cuadros y se regresa al menú.
- Sala `rm_MGN1` y transición desde el final de la Noche 1.
- Sprites del estudiante, del profesor y de los fondos. El PR indica que se generaron con ayuda de IA.

**Menú de pausa (PR #2)**

- Objeto `obj_pauseManager`: `ESC` o `P` pausan y reanudan, y congelan las instancias activas.
- Capa oscura con el texto de pausa y un botón **Salir al Menú**.

| Elemento | Enlace |
|---|---|
| Commit del minijuego | [`42ae868` FEAT: added minigame to finish the 1st night](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/42ae868909e42736de7529654cebd6ffb6e11fa5) |
| Commit fusionado | [`c98904c` Feat: MiniGame after night 1 (#16)](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/c98904c0ac49c7cd4c1d84135f051667eb0c571d) |
| Commit del menú de pausa | [`14d2cb7` add pause menu with resume and exit to main menu options](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/14d2cb7c44c5f0085e150f7efaa675b75e3ce163) |
| Código conservado aquí | [`codigo/obj_MiniGameN1/`](codigo/obj_MiniGameN1/) · [`codigo/obj_pauseManager/`](codigo/obj_pauseManager/) |
| Sprites originales | [`docs/img/`](docs/img/) |

### Tecnología y plataformas

- **Motor:** GameMaker LTS 2026 (GML).
- **Probado en:** Windows (QA del PR #2 y del PR #16) y Android (QA del PR #16).
- **Publicación:** el menú de pausa está en Google Play desde la versión 0.1.10 y el minijuego desde la 0.1.17.

### Pruebas y límites

- El PR #16 incluye un plan de prueba: ganar la Noche 1, recorrer los tres escenarios y comprobar el susto y el regreso al menú.
- Al integrar el PR #16, [@gabrielhuav](https://github.com/gabrielhuav) agregó control táctil para Android, limitó el minijuego a la Noche 1, ajustó la sala a 1280×720, quitó el fondo negro del profesor y registró el QA en Windows y Android. Esos commits son de Gabriel, no de Luis.
- La imagen del susto no se incluye en este portafolio porque es la fotografía de una persona.

### Créditos

- Proyecto original de 2025: Carlos Adrián Hernández Torres. Continuación: [@gabrielhuav](https://github.com/gabrielhuav).
- El PR #2 también incluye el apagón por batería y el atajo de prueba de Alexis Hernández ([@Alexis177](https://github.com/Alexis177)).
- Five Nights at ESCOM no declara una licencia de código abierto. El código y los sprites de [`codigo/`](codigo/) y [`docs/img/`](docs/img/) se muestran solo como evidencia del portafolio. Consulta [AUTHORS.md](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/AUTHORS.md) antes de reutilizarlos.

## English

**Purpose.** After winning Night 1, the player enters a 2D mini-game: they chase a professor across three school scenes so he will review their work. Catching him in the third scene triggers a jump scare and returns to the main menu. Earlier, Luis also added the in-game pause menu.

**Contribution.** `obj_MiniGameN1` with horizontal movement, three scenes, a jump scare and the return to the menu; the `rm_MGN1` room; the Night 1 transition; and the student, professor and background sprites (AI-assisted, as stated in the PR). Merged through [PR #16](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/16). He also added `obj_pauseManager` (`ESC`/`P` to pause and resume, and an **Exit to Menu** button), merged through [PR #2](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/2).

**Tested platforms.** Windows and Android. The pause menu ships on Google Play since version 0.1.10 and the mini-game since 0.1.17. Touch controls and other fixes added during integration were made by @gabrielhuav.

**License.** Five Nights at ESCOM does not declare an open-source license. The code and sprites kept here are portfolio evidence only.
