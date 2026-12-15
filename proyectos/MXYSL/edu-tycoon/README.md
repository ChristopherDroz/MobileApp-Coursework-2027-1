# EDU Tycoon — Simulador de gestión universitaria

<p align="center">
  <a href="https://github.com/gabrielhuav/EDU_Tycoon"><img src="https://img.shields.io/badge/Kotlin-2.2-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin"></a>
  <img src="https://img.shields.io/badge/libGDX-1.14-E74A45?style=for-the-badge" alt="libGDX">
  <img src="https://img.shields.io/badge/Android-API_24--36-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android">
  <a href="https://github.com/gabrielhuav/EDU_Tycoon"><img src="https://img.shields.io/badge/EDU_Tycoon-1.4-6C1D45?style=for-the-badge" alt="Versión de referencia 1.4"></a>
</p>

<p align="center">
  <a href="https://github.com/gabrielhuav/EDU_Tycoon/blob/main/assets/back_main.png"><img src="https://raw.githubusercontent.com/gabrielhuav/EDU_Tycoon/main/assets/back_main.png" width="760" alt="Portada oficial de EDU Tycoon con el campus politécnico"></a><br>
  <sub>Arte del videojuego, no captura de pantalla.</sub>
</p>

## Español

### Propósito

**EDU Tycoon** es un videojuego educativo de gestión y simulación para Android. Su objetivo es combinar decisiones estratégicas sobre la administración de una institución universitaria con retos académicos y progresión del jugador. El usuario construye y mejora un campus isométrico, distribuye inversiones, gestiona ingresos, conoce las instalaciones y desarrolla su institución ante nuevas necesidades del alumnado.

La versión integrada del proyecto fue desarrollada colectivamente y está documentada en el [repositorio original](https://github.com/gabrielhuav/EDU_Tycoon). La referencia actual de este portafolio es la **versión 1.4** del repositorio principal, no una compilación de los cambios locales que aún no se hayan publicado.

### Funcionalidades principales

- Campus universitario isométrico, con **18 edificios** y distintos niveles visuales.
- Compra, construcción y mejora de instalaciones con costos, ingresos y capacidad de alumnado.
- Actividades académicas: **90 preguntas de opción múltiple** en la versión documentada del repositorio principal (cinco por edificio), con recompensas de conocimiento y dinero.
- Sistemas de experiencia, energía y salud; descanso en dormitorios y alimentación dentro del campus.
- Interiores de edificios, ambientación musical y efectos sonoros propios.
- Progresión económica, cuadrillas de construcción, ciclo día/noche y decisiones que afectan los resultados.
- Decoraciones, popularidad, posibles paros y un **Instituto Rival con IA** configurable por dificultad.
- Tres ranuras de guardado, autoguardado y funcionamiento sin necesidad de iniciar sesión.

### Tecnología y plataformas

| Tecnología | Uso |
|---|---|
| **Kotlin** | Lógica del juego y pantallas |
| **libGDX** | Motor de juego, renderizado e interacción |
| **KTX y VisUI** | Utilidades Kotlin y componentes de interfaz |
| **Tiled** | Diseño del mapa y las capas isométricas |
| **gdx-ai** | Comportamiento del instituto rival |
| **Room** | Persistencia de partidas en Android |
| **Gradle / Android Studio** | Compilación, empaquetado y pruebas |

**Plataforma:** Android 7.0 o posterior, según la configuración descrita en el README del repositorio principal. El desarrollo se probó durante el trabajo del equipo mediante compilaciones debug e instalación en Android/emulador; esta ficha no sustituye una certificación de funcionamiento en todos los dispositivos.

### Cómo compilar y ejecutar

1. Instala Android Studio, un JDK compatible y el SDK de Android (plataforma 36, según el repositorio principal).
2. Clona el código original:

   ```bash
   git clone https://github.com/gabrielhuav/EDU_Tycoon.git
   cd EDU_Tycoon
   ```

3. Sincroniza Gradle en Android Studio y abre la configuración `android`, o genera un APK de depuración:

   ```bash
   ./gradlew :android:assembleDebug
   ```

   En Windows: `gradlew.bat :android:assembleDebug`.

4. Instala y ejecuta en un emulador o teléfono Android compatible:

   ```bash
   ./gradlew :android:installDebug
   ```

Consulta los detalles técnicos del [README original](https://github.com/gabrielhuav/EDU_Tycoon#-compilar-y-probar).

### Pruebas y limitaciones

Durante el desarrollo del equipo se generaron APK debug y se realizaron pruebas del campus, edificios, compras, interfaces, audio y guardado. Como evidencia reproducible del proyecto integrado, consulta el [historial de comprobaciones automáticas](https://github.com/gabrielhuav/EDU_Tycoon/actions/workflows/android-ci.yml), la [matriz de pruebas](https://github.com/gabrielhuav/EDU_Tycoon/blob/main/docs/pruebas.md) y los registros del propio repositorio.

Las pruebas manuales en múltiples modelos físicos y la documentación visual específica de esta entrega deben completarse con capturas tomadas de una ejecución real. Algunas funciones de versiones locales en desarrollo —como bancos adicionales de preguntas por nivel y nuevos menús— pueden no formar parte de la versión publicada; **no se presentan aquí como funcionalidades ya integradas**.

### Aportación y créditos

La participación en EDU Tycoon fue colaborativa: integración de elementos del campus, posicionamiento y representación de edificios, mejoras de interacción, recursos ambientales y validación de compilaciones para Android. Las funcionalidades posteriores (IA rival, decoraciones, día/noche y otros sistemas integrados al proyecto) corresponden también al trabajo de otros integrantes y equipos; **no se atribuyen a una sola persona**.

Enlaces para revisar las contribuciones y la evolución:

- [Repositorio principal de EDU Tycoon](https://github.com/gabrielhuav/EDU_Tycoon)
- [Fork de trabajo del equipo FiniteMusic](https://github.com/FiniteMusic/EDU_Tycoon)
- [Pull Request #7 del equipo](https://github.com/FiniteMusic/EDU_Tycoon/pull/7)
- [Historial de aportaciones en el proyecto principal](https://github.com/gabrielhuav/EDU_Tycoon/pulls?q=is%3Apr+is%3Aclosed)
- [Créditos y licencias de recursos](https://github.com/gabrielhuav/EDU_Tycoon/blob/main/docs/Licencias.md)

**Referencia de origen:** rama `main`, commit [`a7a0a52`](https://github.com/gabrielhuav/EDU_Tycoon/commit/a7a0a52e7223430bf05384aa848ce15720ce9a2a), consultado el 15 de diciembre de 2026.

### Documentación y uso de herramientas de IA

La arquitectura, reglas de contribución y requisitos de compilación se describen en [`README_for_IAs`](https://github.com/gabrielhuav/EDU_Tycoon/tree/main/README_for_IAs). Durante el proceso de documentación y propuestas técnicas se utilizaron asistentes de IA como herramienta de apoyo; sus resultados requieren revisión humana, pruebas y atribución correcta del trabajo colaborativo.

### Evidencias pendientes para la entrega

La plantilla del curso requiere un **video de demostración** y **tres capturas distintas** tomadas de la ejecución del juego:

1. Pantalla de bienvenida o selección de partida.
2. Campus isométrico en funcionamiento con edificios y HUD.
3. Ficha de edificio, interiores o reto académico.

**Enlace al video:** pendiente de incorporar.

**Galería de capturas:** pendiente de adjuntar archivos propios en `docs/img/`, con nombres `captura-1.png`, `captura-2.png` y `captura-3.png`. No se incluyen imágenes ficticias ni se presentan ilustraciones del repositorio como evidencias de ejecución.

---

## English

### Project overview

**EDU Tycoon** is an educational isometric tycoon game for Android. Players manage a university campus by purchasing and upgrading buildings, earning revenue, completing academic challenges, and balancing institutional resources.

The integrated repository documents 18 campus buildings, construction systems, academic progression, health and energy, interiors, an AI-controlled rival institution, campus decoration, day/night cycles, and local save slots. The reference is the upstream project's published **1.4** version.

### Stack and testing

The game uses **Kotlin, libGDX, KTX, VisUI, gdx-ai, Tiled, Room, Gradle, and Android Studio**. Build and run steps are provided above; the upstream repository contains automated CI checks and testing documentation. The evidence gallery and demo video for this personal course submission are still pending.

### Contribution and attribution

My work took place within a larger team effort on campus integration, building presentation, user interaction, and Android gameplay testing. Features delivered by other teams are credited to the collective project rather than claimed as individual work. The main source is [gabrielhuav/EDU_Tycoon](https://github.com/gabrielhuav/EDU_Tycoon), commit [`a7a0a52`](https://github.com/gabrielhuav/EDU_Tycoon/commit/a7a0a52e7223430bf05384aa848ce15720ce9a2a). See also [the team fork](https://github.com/FiniteMusic/EDU_Tycoon) and [licenses](https://github.com/gabrielhuav/EDU_Tycoon/blob/main/docs/Licencias.md).
