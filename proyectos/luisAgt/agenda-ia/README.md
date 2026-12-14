# Agenda IA — Revisión, pruebas y fusión de PRs

**Proyecto de equipo:** [jesusGoliat/Agenda_AI](https://github.com/jesusGoliat/Agenda_AI) · Android nativo (Kotlin) con un agente de OpenAI
**Equipo:** Jesús Ángel González Arellano ([@jesusGoliat](https://github.com/jesusGoliat)), Javier de Jesús Gamez Rosas ([@Javier-Gamez](https://github.com/Javier-Gamez)), David Alexis Hernández González ([@Alexis177](https://github.com/Alexis177)) y Luis Ángel Agustín Fuentes ([@luisAgt](https://github.com/luisAgt))
**Ficha del proyecto:** [portafolio de jesusGoliat](../../jesusGoliat/agenda-ia/README.md)

## Español

### Propósito

Agenda IA convierte una frase o una instrucción de voz en acciones en el celular: eventos, alarmas, recordatorios y notas. El agente muestra el plan completo y pide una sola confirmación antes de ejecutarlo.

### Su aportación

Luis no escribió código de la app. Su papel fue revisar y probar en su celular las mejoras de Javier y fusionarlas en `main`.

| PR | Lo que revisó | Resultado de su revisión | Fusión |
|---|---|---|---|
| [#7 — editar y borrar notas](https://github.com/jesusGoliat/Agenda_AI/pull/7) | Crear la nota «integrales», pedir al agente cambiarla a «derivadas», confirmar y borrarla | [Encontró un error](https://github.com/jesusGoliat/Agenda_AI/pull/7#pullrequestreview-6197222519): el agente creó una nota nueva en lugar de editarla. Recomendó no fusionar. | Él la fusionó el 04/12/2026 ([`b53d434`](https://github.com/jesusGoliat/Agenda_AI/commit/b53d434)) |
| [#8 — ver y cancelar recordatorios](https://github.com/jesusGoliat/Agenda_AI/pull/8) | Crear un elemento, pedir al agente cambiarlo, confirmar y borrarlo (SHA `059d43a`) | [Sin errores](https://github.com/jesusGoliat/Agenda_AI/pull/8#pullrequestreview-6197356578); recomendó fusionar | Él la fusionó el 04/12/2026 ([`e6df3a6`](https://github.com/jesusGoliat/Agenda_AI/commit/e6df3a6)) |

Probó en un Samsung SM-S721B con Android 17.

### Límites

- El PR #7 se fusionó después de que su propia revisión reportó un error al editar notas. La página del PR no muestra si se corrigió antes de la fusión.
- En la revisión del PR #7 el campo del SHA quedó como `$sha`, así que no indica el commit exacto que probó.
- En la revisión del PR #8, los pasos hablan de un recordatorio y lo observado describe una nota. Revisa la revisión completa antes de citarla.
- Según la ficha de [@Javier-Gamez](../../Javier-Gamez/agenda-ia/README.md), el QA formal del proyecto (CP01–CP30) estaba asignado a Luis. En `docs/pruebas.md` del repositorio esos resultados siguen como pendientes.

### Créditos

- Base de la app y del agente: [@jesusGoliat](https://github.com/jesusGoliat). Edición de notas y recordatorios pendientes: [@Javier-Gamez](https://github.com/Javier-Gamez). Borrado de eventos: [@Alexis177](https://github.com/Alexis177).
- El repositorio original no declara una licencia. Esta ficha solo enlaza su contenido.

## English

**Purpose.** Agenda IA turns one sentence or voice instruction into phone actions (events, alarms, reminders and notes), shows the agent's full plan and asks for a single confirmation.

**Contribution.** Luis did not write app code. He reviewed and tested Javier's improvements on his own phone (Samsung SM-S721B, Android 17) and merged them into `main`: [PR #7](https://github.com/jesusGoliat/Agenda_AI/pull/7) (edit and delete notes) and [PR #8](https://github.com/jesusGoliat/Agenda_AI/pull/8) (list and cancel pending reminders).

**Limitations.** His PR #7 review reported that editing a note created a new one instead and recommended not merging; the PR was merged the same day, and the page does not show whether the issue was fixed first. The formal QA results (CP01–CP30) are still pending in the source repository.
