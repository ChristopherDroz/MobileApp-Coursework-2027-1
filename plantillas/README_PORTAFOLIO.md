# Plantilla del README principal del portafolio

Copia el modelo en `proyectos/tu-usuario/README.md`. Sustituye los ejemplos por los datos, rutas y evidencias de tus dos proyectos. Usa rutas relativas para las fichas y las capturas del repositorio. Usa enlaces que el revisor pueda abrir para los videos.

```md
# Portafolio de TU_USUARIO

DAMN · 2027-1 · 7CV4

## Nombre del primer proyecto

Explica en dos o tres líneas qué hace la aplicación y cuál fue tu aportación.

[Ficha del proyecto](proyecto-1/README.md) · [Video demostrativo](URL_DEL_VIDEO_1)

![Pantalla inicial](proyecto-1/docs/img/captura-1.png)
*Describe qué se puede comprobar en la pantalla inicial.*

![Función principal en uso](proyecto-1/docs/img/captura-2.png)
*Describe qué acción se muestra.*

![Resultado de la función](proyecto-1/docs/img/captura-3.png)
*Describe qué resultado se observa.*

## Nombre del segundo proyecto

Explica en dos o tres líneas qué hace la aplicación y cuál fue tu aportación.

[Ficha del proyecto](proyecto-2/README.md) · [Video demostrativo](URL_DEL_VIDEO_2)

![Pantalla inicial](proyecto-2/docs/img/captura-1.png)
*Describe qué se puede comprobar en la pantalla inicial.*

![Función principal en uso](proyecto-2/docs/img/captura-2.png)
*Describe qué acción se muestra.*

![Resultado de la función](proyecto-2/docs/img/captura-3.png)
*Describe qué resultado se observa.*
```

## Galería opcional en HTML

Puedes sustituir las tres imágenes de Markdown de cada proyecto por una tabla HTML. Enlaza cada miniatura a su captura original y usa un texto alternativo y un pie específicos.

```html
<table>
  <tr>
    <td align="center"><a href="proyecto-1/docs/img/captura-1.png"><img src="proyecto-1/docs/img/captura-1.png" width="220" alt="Pantalla inicial"></a><br>Pantalla inicial</td>
    <td align="center"><a href="proyecto-1/docs/img/captura-2.png"><img src="proyecto-1/docs/img/captura-2.png" width="220" alt="Función principal en uso"></a><br>Función principal</td>
    <td align="center"><a href="proyecto-1/docs/img/captura-3.png"><img src="proyecto-1/docs/img/captura-3.png" width="220" alt="Resultado de la función"></a><br>Resultado</td>
  </tr>
</table>
```

Abre tu README en GitHub antes de enviar el PR. Comprueba que las fichas, los videos y las capturas se pueden abrir y que cada ficha sigue la [plantilla de proyecto](README_PROYECTO.md).
