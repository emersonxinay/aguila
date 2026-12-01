# Documentación del Módulo `graficos`

El módulo `graficos` proporciona funciones nativas para crear ventanas de escritorio, dibujar primitivas y sprites PNG, renderizar texto y detectar entrada de teclado y mouse en tiempo real (60 FPS).

> **🎮 ¿Quieres crear tu primer videojuego paso a paso?** Revisa la guía práctica **[Creación de Videojuegos 2D en Águila](VIDEOJUEGOS.md)** con delta time, colisiones AABB, sprites, POO y un juego arcade completo.

## Configuración, Color y Control

### `graficos.ventana(ancho: Entero, alto: Entero, titulo: Texto)`
Inicializa una ventana gráfica de escritorio (con escala nativa `2x` y límite de `60 FPS`).
- **ancho**: Ancho lógico de la ventana en píxeles (por ejemplo `400` se muestra a `800` px).
- **alto**: Alto lógico de la ventana en píxeles (por ejemplo `300` se muestra a `600` px).
- **titulo**: Título que aparece en la barra de la ventana.

### `graficos.color(r: Entero, g: Entero, b: Entero) -> Entero`
Convierte componentes RGB (`0–255`) en el color entero usado por las funciones de dibujo y limpieza.

### `graficos.actualizar()`
Actualiza el contenido de la ventana con lo que se ha dibujado en el buffer. Debe llamarse al final de cada frame en un ciclo de animación. Mantiene un framerate estable de hasta 60 FPS.

### `graficos.limpiar(color: Entero)`
Limpia toda la pantalla rellenándola con un color sólido.
- **color**: Color obtenido con `graficos.color(r, g, b)` (opcional; si se omite o es `0`, limpia a negro).

### `graficos.abierta() -> Booleano`
Retorna `verdadero` mientras la ventana permanezca abierta y `falso` si el usuario intenta cerrarla (clic en `X` o tecla `Esc`). Útil para controlar el ciclo principal `mientras`.

## Entrada (Teclado y Mouse)

### `graficos.tecla(nombre: Texto) -> Booleano`
Verifica si una tecla específica está presionada en ese instante (*polled input*).
- **nombre**: Nombre de la tecla. Valores soportados:
  - Direcciones: `"Arriba"` / `"Up"`, `"Abajo"` / `"Down"`, `"Izquierda"` / `"Left"`, `"Derecha"` / `"Right"`
  - Control: `"Espacio"` / `"Space"`, `"Enter"`, `"Esc"` / `"Escape"`
  - Letras: `"A"`–`"Z"` o `"a"`–`"z"`
  - Números: `"0"`–`"9"`
  - Teclado numérico: `"Numpad0"`–`"Numpad9"`, `"Numpad+"`, `"Numpad-"`, `"Numpad*"`, `"Numpad/"`, `"NumpadEnter"`, `"Numpad."`
- **Retorna**: `verdadero` si la tecla está presionada, `falso` en caso contrario.

### `graficos.mouse_x() -> Entero`
Retorna la coordenada `x` actual del cursor dentro de la ventana.

### `graficos.mouse_y() -> Entero`
Retorna la coordenada `y` actual del cursor dentro de la ventana.

### `graficos.mouse_clic() -> Booleano`
Retorna `verdadero` si el botón izquierdo del mouse está presionado en ese instante.

## Primitivas de Dibujo y Sprites

### `graficos.punto(x: Entero, y: Entero, color: Entero)`
Dibuja un solo píxel.

### `graficos.linea(x1: Entero, y1: Entero, x2: Entero, y2: Entero, color: Entero)`
Dibuja una línea usando el algoritmo anti-aliasing de Xiaolin Wu para bordes suaves.

### `graficos.rectangulo(x: Entero, y: Entero, ancho: Entero, alto: Entero, color: Entero, relleno: Booleano)`
Dibuja un rectángulo.
- **relleno** *(opcional, por defecto `falso`)*: Si es `verdadero`, rellena el rectángulo. Si es `falso`, solo dibuja el borde.

### `graficos.poligono(puntos: Lista, color: Entero)`
Dibuja un polígono relleno definido por una lista de vértices (mínimo 3).
- **puntos**: Lista de listas `[[x1, y1], [x2, y2], ...]`. Utiliza algoritmo Scanline para el relleno.

### `graficos.texto(x: Entero, y: Entero, mensaje: Texto | Numero, color: Entero)`
Dibuja texto o números en la pantalla usando la fuente de mapa de bits incorporada (caracteres ASCII `32–127`; evita tildes o `ñ` en pantalla).

### `graficos.imagen(x: Entero, y: Entero, ruta: Texto) -> Booleano`
Carga (con caché automático en memoria) y dibuja una imagen en `(x, y)` respetando transparencia PNG (`alpha > 128`).

### `graficos.imagen_recorte(x: Entero, y: Entero, ruta: Texto, src_x: Entero, src_y: Entero, src_w: Entero, src_h: Entero) -> Booleano`
Dibuja una región específica `(src_x, src_y, src_w, src_h)` de una imagen o *sprite sheet* en la posición `(x, y)`.

## Ejemplo Completo

```aguila
importar graficos

graficos.ventana(400, 300, "Demo Graficos")

NEGRO = graficos.color(0, 0, 0)
ROJO  = graficos.color(255, 60, 60)
BLANCO = graficos.color(255, 255, 255)

x = 175

mientras graficos.abierta() {
    si graficos.tecla("Izquierda") { x = x - 3 }
    si graficos.tecla("Derecha")   { x = x + 3 }

    graficos.limpiar(NEGRO)
    graficos.texto(10, 10, "Mueve el cuadro con Izquierda / Derecha", BLANCO)
    graficos.rectangulo(x, 125, 50, 50, ROJO, verdadero)
    graficos.actualizar()
}
```
