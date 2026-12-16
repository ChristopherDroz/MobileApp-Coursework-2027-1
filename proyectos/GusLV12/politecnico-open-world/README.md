# Politécnico Open World (POW) — Colisiones unificadas del mundo abierto

**Proyecto de equipo:** [gabrielhuav/PolitecnicoOpenWorld](https://github.com/gabrielhuav/PolitecnicoOpenWorld) · Android / Kotlin Multiplatform
**Aportación:** individual (Gustavo Linares Villegas, [@GusLV12](https://github.com/GusLV12))
**Fork del equipo:** [NagaPams/PolitecnicoOpenWorld](https://github.com/NagaPams/PolitecnicoOpenWorld), donde se desarrolló la aportación
**PR:** [#185 — fix(map): add unified sandbox collision resolver](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/185) · fusionado el 07/11/2026

## Español

### Propósito

En el mundo abierto, el jugador, los autos, el tráfico, las patrullas y el mapa usaban reglas de colisión distintas. Eso causaba barreras invisibles, autos y jugador separados al subir o bajar, y fallas cuando las calles no cargaban desde Overpass. Gustavo unificó esas reglas en una base compartida.

### Su aportación

- Geometría de colisión orientada para cada vehículo según su `CarModel` (huella rectangular) y colisionadores circulares para los personajes a pie.
- El jugador, el tráfico y las patrullas se detienen en su última posición válida frente a edificios y muros, sin teletransportarse.
- Los segmentos `CARRIL_*` funcionan como guías de navegación y ya no bloquean el paso.
- Validación de la posición al subir y bajar de un vehículo contra obstáculos y otros autos.
- Jugador, vehículo, cámara y capa Leaflet se mantienen alineados al subir, manejar y bajar.
- Red de calles local de respaldo cuando no hay datos remotos.
- Un solo impacto por contacto entre vehículos (`VehicleContactLatch`), con el primer contacto ordenado por id.

| Elemento | Enlace |
|---|---|
| Pull request | [gabrielhuav/PolitecnicoOpenWorld#185](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/185), fusionado |
| Commit principal | [`3e75d0ae` fix(map): unify sandbox collision handling](https://github.com/gabrielhuav/PolitecnicoOpenWorld/commit/3e75d0ae) |
| Commit de seguimiento | [`209227fd` un solo impacto por contacto entre vehículos](https://github.com/gabrielhuav/PolitecnicoOpenWorld/commit/209227fd) |
| Código conservado aquí (MIT) | [`VehicleCollisionGeometry.kt`](codigo/VehicleCollisionGeometry.kt) · [`VehicleContactLatch.kt`](codigo/VehicleContactLatch.kt) |

El commit principal cambia 31 archivos (+1105/−193) en `map_exterior`, `NpcAiManager`, `PoliceManager` y la configuración de colisiones exteriores.

### Tecnología y plataformas

- **Implementado en:** lógica compartida KMP (`shared/commonMain`) y la capa Android del mapa exterior.
- **Probado en:** Motorola One Fusion, Android 11 (API 30), mapa CARTO / caché local.

### Pruebas y límites

Verificación automática reportada en el PR: `:app:assembleDebug`, `:app:testDebugUnitTest`, `:shared:testAndroidHostTest`, `:shared:compileKotlinIosSimulatorArm64`, detekt con baseline, `check_kmp_test_names.sh` y `git diff --check`.

Verificación manual: el mundo abierto carga; a pie el jugador se detiene antes de encimarse con autos estacionados; al subir hay una sola representación de jugador y vehículo; al bajar, el avatar aparece junto al auto; las barreras estáticas frenan al vehículo sin teletransportarlo.

Riesgo que el PR dejó anotado: mantener la aceleración contra el mismo auto estacionado podía repetir el efecto de choque. El commit `209227fd` lo atiende con un registro de contacto por par de vehículos.

### Créditos

- Proyecto original: [@gabrielhuav](https://github.com/gabrielhuav) y el equipo de POW.
- El código conservado en [`codigo/`](codigo/) se reproduce bajo la [licencia MIT de POW](LICENSE).

## English

**Purpose.** The Open World sandbox used different collision rules for the player, vehicles, traffic, patrols and the map layer. This caused invisible barriers, player/vehicle separation when boarding or exiting, and failures when roads did not load from Overpass.

**Contribution.** Gustavo added a shared collision foundation: model-based oriented vehicle footprints, circular colliders for on-foot actors, stop-at-last-valid-position behavior near buildings and walls, lane segments as navigation-only guides, validated boarding and exit positions, aligned player/vehicle/camera/Leaflet rendering, a local road-network fallback, and a per-vehicle-pair contact latch so each collision emits one impact. Merged through [PR #185](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/185).

**Tested platforms.** Motorola One Fusion, Android 11 (API 30). Build, unit, KMP host and iOS simulator compilation checks, detekt and KMP test-name checks passed, as reported in the PR.

## Evidencias / Evidence

Los videos de antes y después están en la sección **Before / After** del [PR #185](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/185). Este portafolio todavía no tiene capturas propias de esta aportación.

The before and after videos are in the **Before / After** section of [PR #185](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/185). This portfolio does not include screenshots of this contribution yet.
