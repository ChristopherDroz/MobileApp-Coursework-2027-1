# El Paso Final · Pruebas de regresión de controles táctiles

Fragmentos de GDScript escritos por [TheMike54](https://github.com/TheMike54) para comprobar el editor de controles táctiles del juego. El código se reproduce bajo la [licencia MIT original](LICENSE).

El [PR de origen #76](https://github.com/TheMike54/el-paso-final/pull/76) conserva el contexto de la corrección. El [guion original](https://github.com/TheMike54/el-paso-final/blob/f0b5de3028118aa7d5d6b0440fe2b52dee447b0f/herramientas/pruebas/prueba_controles_configurables.gd) contiene las escenas y dependencias necesarias para ejecutar las pruebas.

## Tamaño y funcionamiento del deslizador

[Líneas 154–161 en el guion original](https://github.com/TheMike54/el-paso-final/blob/f0b5de3028118aa7d5d6b0440fe2b52dee447b0f/herramientas/pruebas/prueba_controles_configurables.gd#L154-L161)

```gdscript
	await _esperar_cuadros(2)
	var tamanos: HSlider = e.get_node(^"Barra/Filas/Deslizadores/Tamano") as HSlider
	_caso("los deslizadores miden al menos el alto de un toque", tamanos.size.y >= Tema.ALTO_TOQUE and (e.get_node(^"Barra/Filas/Deslizadores/Opacidad") as Control).size.y >= Tema.ALTO_TOQUE)
	var escala: float = e.copia.escalas[SALTAR]
	var pista: Rect2 = tamanos.get_global_rect()
	_clic_en_vista(pista.position + pista.size * Vector2(0.8, 0.5), true)
	_clic_en_vista(pista.position + pista.size * Vector2(0.8, 0.5), false)
	_caso("sin tocar antes ningun boton, el deslizador de tamano agranda Saltar", e.copia.escalas[SALTAR] > escala + 0.1 and tamanos.editable)
```

## Acceso al centro de la vista a 1280 × 720

[Líneas 166–178 en el guion original](https://github.com/TheMike54/el-paso-final/blob/f0b5de3028118aa7d5d6b0440fe2b52dee447b0f/herramientas/pruebas/prueba_controles_configurables.gd#L166-L178)

```gdscript
	# En 1280x720, que sin ventana hay que pedir: la barra va arriba y el centro de la vista queda libre.
	var ventana: Vector2i = get_window().size
	get_window().size = Vector2i(1280, 720)
	await _esperar_cuadros(3)
	var centro: Vector2 = e.size / 2.0
	_caso("la vista del editor mide 1280x720", e.size.is_equal_approx(Vector2(1280.0, 720.0)))
	e.copia.colocar(SALTAR, centro, e.size, Rect2(Vector2.ZERO, e.size), 0.0)
	e.seleccion = SALTAR + 1
	_clic_en_vista(centro, true)
	_caso("la barra no tapa un boton puesto en el centro: se puede volver a tocar", e.seleccion == SALTAR)
	_clic_en_vista(centro, false)
	get_window().size = ventana
	await _esperar_cuadros(2)
```

## Simulación de un clic en Godot

[Líneas 185–193 en el guion original](https://github.com/TheMike54/el-paso-final/blob/f0b5de3028118aa7d5d6b0440fe2b52dee447b0f/herramientas/pruebas/prueba_controles_configurables.gd#L185-L193)

```gdscript
# Un clic que entra por la vista y llega al control de encima, como en el juego.
func _clic_en_vista(punto: Vector2, abajo: bool) -> void:
	var evento: InputEventMouseButton = InputEventMouseButton.new()
	evento.button_index = MOUSE_BUTTON_LEFT
	evento.button_mask = MOUSE_BUTTON_MASK_LEFT if abajo else 0
	evento.pressed = abajo
	evento.position = punto
	evento.global_position = punto
	get_viewport().push_input(evento, true)
```
