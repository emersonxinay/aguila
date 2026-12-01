# 🎮 Creación de Videojuegos 2D en Águila

Con **Águila** puedes programar tus propios videojuegos 2D en español desde cero, sin configurar motores pesados ni pelear con código complejo. En esta guía aprenderás todo lo que necesitas para crear ventanas, dibujar figuras y sprites, leer teclado y mouse, controlar el tiempo, detectar colisiones y estructurar un juego completo a **60 FPS**.

---

## 📦 Requisitos y dónde se ejecuta

El módulo `graficos` abre ventanas nativas de escritorio (Windows, macOS y Linux), por lo que los videojuegos deben ejecutarse desde tu computadora con la CLI de Águila (no en el laboratorio web WASM).

1. **Instala Águila** (si aún no lo tienes):
   ```bash
   npm install -g aguila-lang
   ```
2. **Guarda tu código** en un archivo, por ejemplo `mi_juego.ag`.
3. **Ejecútalo**:
   ```bash
   aguila mi_juego.ag
   ```

> **💡 Nota sobre la ventana:** `graficos.ventana(ancho, alto, titulo)` aplica automáticamente una escala **2x** para que el estilo pixel/arcade se vea grande y nítido en pantallas modernas. Por ejemplo, una ventana lógica de `400 × 300` se verá de `800 × 600` píxeles reales en pantalla.

---

## ⚡ Tu primer juego en 30 segundos

Crea un archivo `cuadro.ag` y mueve un personaje por la pantalla con las flechas o `WASD`:

```aguila
importar graficos

ANCHO = 400
ALTO = 300

graficos.ventana(ANCHO, ALTO, "Mi Primer Juego en Aguila")

NEGRO = graficos.color(15, 18, 30)
CIAN  = graficos.color(56, 189, 248)
BLANCO = graficos.color(245, 245, 245)

x = 185
y = 135
velocidad = 3

mientras graficos.abierta() {
    # 1. Leer entrada del jugador
    si graficos.tecla("Izquierda") o graficos.tecla("A") { x = x - velocidad }
    si graficos.tecla("Derecha")   o graficos.tecla("D") { x = x + velocidad }
    si graficos.tecla("Arriba")    o graficos.tecla("W") { y = y - velocidad }
    si graficos.tecla("Abajo")     o graficos.tecla("S") { y = y + velocidad }

    # 2. Limpiar el cuadro anterior y dibujar el nuevo
    graficos.limpiar(NEGRO)
    graficos.texto(10, 10, "Usa las flechas o WASD. ESC para salir", BLANCO)
    graficos.rectangulo(x, y, 30, 30, CIAN, verdadero)

    # 3. Mostrar en pantalla (60 FPS)
    graficos.actualizar()
}
```

---

## 🔄 Anatomía del Game Loop (60 FPS)

Todo videojuego funciona dentro de un ciclo continuo (`mientras graficos.abierta()`). Cada vuelta se conoce como **frame** (cuadro) y Águila lo sincroniza a un máximo de **60 FPS**:

```
┌───────────────────────────────────────────────────────────┐
│                mientras graficos.abierta()                │
│                                                           │
│  1. Entrada    → Leer teclado (tecla) y mouse (mouse_*)   │
│  2. Lógica     → Mover entidades, calcular física/puntos  │
│  3. Limpiar    → Borrar pantalla con graficos.limpiar()   │
│  4. Dibujar    → Figuras, sprites y textos en el buffer   │
│  5. Actualizar → Mostrar todo con graficos.actualizar()   │
└───────────────────────────────────────────────────────────┘
```

- `graficos.abierta()` devuelve `falso` automáticamente cuando el jugador cierra la ventana con la `X` o presiona la tecla `Esc`.
- Siempre llama a `graficos.actualizar()` al final de cada iteración para mostrar lo que dibujaste y mantener la ventana responsiva.

---

## 🧰 Referencia de módulos para videojuegos

Puedes combinar los siguientes módulos incluidos de serie en Águila:

### 1. Módulo `graficos` (Ventana, dibujo y controles)

| Categoría | Función | Qué hace |
| :--- | :--- | :--- |
| **Ventana** | `graficos.ventana(ancho, alto, titulo)` | Abre la ventana gráfica (escala 2x, 60 FPS) |
| | `graficos.abierta()` | Retorna `verdadero` mientras la ventana siga abierta y sin `Esc` |
| | `graficos.limpiar(color)` | Rellena la pantalla con un color (por defecto `0`, negro) |
| | `graficos.actualizar()` | Dibuja el frame actual en la ventana |
| **Colores** | `graficos.color(r, g, b)` | Convierte RGB (`0–255`) al entero de color que usan las funciones |
| **Primitivas** | `graficos.punto(x, y, color)` | Dibuja un píxel |
| | `graficos.linea(x1, y1, x2, y2, color)` | Dibuja una línea suavizada (anti-aliasing) |
| | `graficos.rectangulo(x, y, w, h, color, relleno)` | Dibuja un rectángulo (`relleno` es opcional; por defecto `falso`) |
| | `graficos.poligono(puntos, color)` | Dibuja un polígono relleno con `[[x1, y1], [x2, y2], ...]` |
| | `graficos.texto(x, y, mensaje, color)` | Dibuja texto o números con fuente bitmap (ASCII 32–127) |
| **Sprites** | `graficos.imagen(x, y, ruta)` | Dibuja una imagen (PNG con transparencia) y la cachea en memoria |
| | `graficos.imagen_recorte(x, y, ruta, sx, sy, sw, sh)` | Dibuja un recorte de un sprite sheet |
| **Teclado** | `graficos.tecla(nombre)` | Retorna `verdadero` si la tecla está presionada ahora mismo |
| **Mouse** | `graficos.mouse_x()` | Posición X del cursor dentro de la ventana |
| | `graficos.mouse_y()` | Posición Y del cursor dentro de la ventana |
| | `graficos.mouse_clic()` | Retorna `verdadero` si se mantiene presionado el clic izquierdo |

#### Teclas soportadas en `graficos.tecla(nombre)`
- **Direcciones:** `"Arriba"` / `"Up"`, `"Abajo"` / `"Down"`, `"Izquierda"` / `"Left"`, `"Derecha"` / `"Right"`
- **Acción:** `"Espacio"` / `"Space"`, `"Enter"`, `"Esc"` / `"Escape"`
- **Letras:** `"A"`–`"Z"` o `"a"`–`"z"`
- **Números:** `"0"`–`"9"`
- **Teclado numérico:** `"Numpad0"`–`"Numpad9"`, `"Numpad+"`, `"Numpad-"`, `"Numpad*"`, `"Numpad/"`, `"NumpadEnter"`, `"Numpad."`

👉 Consulta más detalles técnicos en la [documentación de `graficos`](GRAFICOS.md).

---

### 2. Módulos de apoyo esenciales

| Módulo | Funciones clave en juegos | Para qué se usa |
| :--- | :--- | :--- |
| **`tiempo`** | `tiempo.sistema()` · `tiempo.dormir(seg)` | Calcular `delta_time`, cooldowns y temporizadores |
| **`azar`** | `azar.entero(min, max)` · `azar.uniforme(a, b)` · `azar.elegir(lista)` · `azar.ponderado(items, pesos)` | Generar enemigos, loot, mapas y eventos aleatorios ([ver guía `azar`](AZAR.md)) |
| **`lista`** | `.agregar(x)` · `.eliminar(i)` · `.longitud()` · `.limpiar()` | Administrar listas de balas, enemigos y partículas sin fugas de memoria |
| **`voz`** | `voz.activar()` · `voz.hablar(texto)` · `voz.hablar_esperar(texto)` | Narración por voz y videojuegos híbridos accesibles |

> **🔊 Nota sobre audio:** El módulo `audio` (`reproducir`, `reproducir_3d`) está en fase experimental/en construcción dentro de la librería estándar actual. Mientras evoluciona el motor multimedia nativo, puedes construir juegos visuales completos a 60 FPS y también juegos narrados/accesibles usando `voz`.

---

## 🧩 Recetas listas para copiar y usar

### 1. Movimiento fluido con `delta_time` y límites de pantalla

Usar `tiempo.sistema()` evita que el juego corra más rápido o más lento según el PC del jugador:

```aguila
importar graficos
importar tiempo

ANCHO = 400
ALTO = 300
graficos.ventana(ANCHO, ALTO, "Movimiento con Delta Time")

NEGRO = graficos.color(10, 10, 20)
VERDE = graficos.color(34, 197, 94)

x = 180.0
y = 130.0
tam = 32
velocidad = 180.0 # píxeles por segundo

ultimo_tiempo = tiempo.sistema()

mientras graficos.abierta() {
    ahora = tiempo.sistema()
    dt = ahora - ultimo_tiempo
    ultimo_tiempo = ahora

    # Evitar saltos grandes si la ventana se pausó
    si dt > 0.05 { dt = 0.05 }

    si graficos.tecla("Izquierda") { x = x - velocidad * dt }
    si graficos.tecla("Derecha")   { x = x + velocidad * dt }
    si graficos.tecla("Arriba")    { y = y - velocidad * dt }
    si graficos.tecla("Abajo")     { y = y + velocidad * dt }

    # Mantener dentro de los bordes
    si x < 0 { x = 0.0 }
    si x > ANCHO - tam { x = ANCHO - tam }
    si y < 0 { y = 0.0 }
    si y > ALTO - tam { y = ALTO - tam }

    graficos.limpiar(NEGRO)
    graficos.rectangulo(x, y, tam, tam, VERDE, verdadero)
    graficos.actualizar()
}
```

---

### 2. Detección de colisiones 2D (AABB)

La colisión entre dos cajas rectangulares (*Axis-Aligned Bounding Box*) sirve para disparos, monedas, plataformas y enemigos:

```aguila
funcion colisionan(ax, ay, aw, ah, bx, by, bw, bh) {
    retornar ax < bx + bw y ax + aw > bx y ay < by + bh y ay + ah > by
}

# Ejemplo de uso:
si colisionan(jugador.x, jugador.y, 24, 24, moneda.x, moneda.y, 16, 16) {
    puntaje = puntaje + 10
}
```

---

### 3. Mouse y botones clicables en pantalla

Ideal para menús, juegos *point-and-click*, disparos apuntados o tableros:

```aguila
importar graficos

graficos.ventana(400, 300, "Botones con Mouse")

FONDO = graficos.color(20, 24, 38)
AZUL = graficos.color(37, 99, 235)
AZUL_HOVER = graficos.color(59, 130, 246)
BLANCO = graficos.color(255, 255, 255)

bx = 140
by = 120
bw = 120
bh = 44
clics = 0
clic_anterior = falso

mientras graficos.abierta() {
    mx = graficos.mouse_x()
    my = graficos.mouse_y()
    clic_actual = graficos.mouse_clic()

    sobre_boton = mx >= bx y mx <= bx + bw y my >= by y my <= by + bh

    # Detectar un solo clic por pulsación (flanco de subida)
    si sobre_boton y clic_actual y no clic_anterior {
        clics = clics + 1
    }
    clic_anterior = clic_actual

    graficos.limpiar(FONDO)

    color_btn = AZUL
    si sobre_boton { color_btn = AZUL_HOVER }

    graficos.rectangulo(bx, by, bw, bh, color_btn, verdadero)
    graficos.texto(bx + 26, by + 18, "CLIC AQUI", BLANCO)
    graficos.texto(150, 70, "Puntos: " + clics, BLANCO)

    graficos.actualizar()
}
```

---

### 4. Sprites PNG y animaciones con Sprite Sheets

`graficos.imagen` carga archivos PNG (respetando transparencia) y los guarda en caché automáticamente para no leer del disco en cada frame. Si tienes una hoja de sprites (*sprite sheet*), usa `graficos.imagen_recorte`:

```aguila
importar graficos
importar tiempo

graficos.ventana(400, 300, "Animacion de Sprite")
FONDO = graficos.color(30, 30, 45)

frame = 0
acumulado = 0.0
ultimo = tiempo.sistema()

mientras graficos.abierta() {
    ahora = tiempo.sistema()
    dt = ahora - ultimo
    ultimo = ahora

    acumulado = acumulado + dt
    si acumulado >= 0.15 { # Cambiar cuadro cada 150 ms
        acumulado = 0.0
        frame = (frame + 1) % 4
    }

    graficos.limpiar(FONDO)
    # Recorta un cuadro de 32x32 píxeles de la fila 0
    graficos.imagen_recorte(184, 134, "assets/heroe_sheet.png", frame * 32, 0, 32, 32)
    graficos.actualizar()
}
```

---

### 5. Entidades ordenadas con POO (`clase`)

Organiza jugadores, balas, enemigos o plataformas usando [Programación Orientada a Objetos](POO.md):

```aguila
importar graficos

clase Estrella {
    fn iniciar(x, y, velocidad) {
        este.x = x
        este.y = y
        este.velocidad = velocidad
    }

    fn actualizar(dt, alto_pantalla) {
        este.y = este.y + este.velocidad * dt
        si este.y > alto_pantalla {
            este.y = 0.0
        }
    }

    fn dibujar(color_estrella) {
        graficos.rectangulo(este.x, este.y, 2, 2, color_estrella, verdadero)
    }
}
```

---

### 6. Estados del juego y limpieza de memoria

Divide tu juego en estados (`"menu"`, `"jugando"`, `"gameover"`). Al reiniciar una partida, usa `.limpiar()` en tus listas de enemigos o proyectiles para liberar referencias al instante:

```aguila
estado = "menu"

si estado == "gameover" y graficos.tecla("Enter") {
    enemigos.limpiar()
    proyectiles.limpiar()
    puntaje = 0
    estado = "jugando"
}
```

---

### 7. Videojuegos accesibles con `voz`

Águila incluye el módulo `voz` para narrar eventos del juego, crear audiojuegos o hacer juegos híbridos accesibles para personas ciegas o con baja visión:

```aguila
importar graficos
importar voz

voz.activar()
voz.hablar("Bienvenido. Presiona Espacio para lanzar el dado.")

graficos.ventana(400, 300, "Juego Accesible")
# Dentro del bucle puedes usar voz.hablar("...") al ocurrir eventos importantes
```

---

## 🚀 Proyecto completo: "Esquiva los Meteoritos"

Copia este código en un archivo llamado `meteoritos.ag` y ejecútalo con `aguila meteoritos.ag`. Incluye menú de inicio, nave dibujada con `poligono`, meteoritos aleatorios, dificultad progresiva, colisiones AABB, récord de puntuación y reinicio instantáneo:

```aguila
importar graficos
importar tiempo
importar azar

# --- Configuracion general ---
ANCHO = 400
ALTO = 300

graficos.ventana(ANCHO, ALTO, "Esquiva los Meteoritos - Aguila")

# Paleta de colores
NEGRO    = graficos.color(10, 14, 26)
BLANCO   = graficos.color(240, 244, 248)
GRIS     = graficos.color(148, 163, 184)
CIAN     = graficos.color(56, 189, 248)
ROJO     = graficos.color(239, 68, 68)
NARANJA  = graficos.color(249, 115, 22)
AMARILLO = graficos.color(250, 204, 21)

funcion colisionan(ax, ay, aw, ah, bx, by, bw, bh) {
    retornar ax < bx + bw y ax + aw > bx y ay < by + bh y ay + ah > by
}

clase Nave {
    fn iniciar() {
        este.w = 22
        este.h = 20
        este.x = 189.0
        este.y = 256.0
        este.vel = 210.0
    }

    fn reiniciar() {
        este.x = 189.0
        este.y = 256.0
    }

    fn mover(dt) {
        si graficos.tecla("Izquierda") o graficos.tecla("A") {
            este.x = este.x - este.vel * dt
        }
        si graficos.tecla("Derecha") o graficos.tecla("D") {
            este.x = este.x + este.vel * dt
        }
        si graficos.tecla("Arriba") o graficos.tecla("W") {
            este.y = este.y - este.vel * dt
        }
        si graficos.tecla("Abajo") o graficos.tecla("S") {
            este.y = este.y + este.vel * dt
        }

        si este.x < 4 { este.x = 4.0 }
        si este.x > ANCHO - este.w - 4 { este.x = ANCHO - este.w - 4 }
        si este.y < 30 { este.y = 30.0 }
        si este.y > ALTO - este.h - 4 { este.y = ALTO - este.h - 4 }
    }

    fn dibujar() {
        cx = este.x + este.w / 2
        puntos = [
            [cx, este.y],
            [este.x + este.w, este.y + este.h],
            [este.x, este.y + este.h]
        ]
        graficos.poligono(puntos, CIAN)
    }
}

clase Meteorito {
    fn iniciar(nivel) {
        este.tam = azar.entero(14, 26)
        este.x = azar.entero(4, ANCHO - este.tam - 4)
        este.y = -este.tam
        este.vel = azar.entero(90, 150) + nivel * 18
        este.color = ROJO
        si azar.entero(0, 1) == 1 {
            este.color = NARANJA
        }
    }

    fn actualizar(dt) {
        este.y = este.y + este.vel * dt
    }

    fn dibujar() {
        graficos.rectangulo(este.x, este.y, este.tam, este.tam, este.color, verdadero)
        graficos.rectangulo(este.x, este.y, este.tam, este.tam, AMARILLO, falso)
    }
}

# --- Estado del juego ---
nave = nuevo Nave()
meteoritos = []
estrellas = []

para i en rango(25) {
    estrellas.agregar([azar.entero(0, ANCHO - 2), azar.entero(0, ALTO - 2), azar.entero(20, 60)])
}

estado = "menu"
puntaje = 0
mejor_puntaje = 0
tiempo_spawn = 0.0
tiempo_vivo = 0.0
ultimo_tiempo = tiempo.sistema()

mientras graficos.abierta() {
    ahora = tiempo.sistema()
    dt = ahora - ultimo_tiempo
    ultimo_tiempo = ahora
    si dt > 0.05 { dt = 0.05 }

    # Fondo animado de estrellas
    para estrella en estrellas {
        estrella[1] = estrella[1] + estrella[2] * dt
        si estrella[1] > ALTO {
            estrella[1] = 0
            estrella[0] = azar.entero(0, ANCHO - 2)
        }
    }

    si estado == "menu" {
        si graficos.tecla("Espacio") o graficos.tecla("Enter") {
            nave.reiniciar()
            meteoritos.limpiar()
            puntaje = 0
            tiempo_spawn = 0.0
            tiempo_vivo = 0.0
            estado = "jugando"
        }
    } sino {
        si estado == "jugando" {
            tiempo_vivo = tiempo_vivo + dt
            nivel = 1 + (puntaje // 15)

            nave.mover(dt)

            # Generar nuevos meteoritos
            tiempo_spawn = tiempo_spawn + dt
            intervalo = 0.65 - nivel * 0.04
            si intervalo < 0.22 { intervalo = 0.22 }

            si tiempo_spawn >= intervalo {
                tiempo_spawn = 0.0
                meteoritos.agregar(nuevo Meteorito(nivel))
            }

            # Actualizar meteoritos y revisar colisiones
            i = meteoritos.longitud() - 1
            mientras i >= 0 {
                m = meteoritos[i]
                m.actualizar(dt)

                si colisionan(nave.x + 3, nave.y + 3, nave.w - 6, nave.h - 6, m.x, m.y, m.tam, m.tam) {
                    estado = "gameover"
                    si puntaje > mejor_puntaje {
                        mejor_puntaje = puntaje
                    }
                    romper
                }

                si m.y > ALTO {
                    meteoritos.eliminar(i)
                    puntaje = puntaje + 1
                }
                i = i - 1
            }
        } sino {
            # Estado gameover
            si graficos.tecla("R") o graficos.tecla("Enter") {
                nave.reiniciar()
                meteoritos.limpiar()
                puntaje = 0
                tiempo_spawn = 0.0
                tiempo_vivo = 0.0
                estado = "jugando"
            }
        }
    }

    # --- Renderizado ---
    graficos.limpiar(NEGRO)

    para estrella en estrellas {
        graficos.punto(estrella[0], estrella[1], GRIS)
    }

    si estado == "menu" {
        nave.dibujar()
        graficos.texto(95, 90, "ESQUIVA LOS METEORITOS", AMARILLO)
        graficos.texto(78, 125, "Muevete con Flechas o WASD", BLANCO)
        graficos.texto(76, 155, "Presiona ESPACIO para iniciar", CIAN)
    } sino {
        para m en meteoritos {
            m.dibujar()
        }
        nave.dibujar()

        graficos.texto(10, 10, "Puntos: " + puntaje, BLANCO)
        graficos.texto(290, 10, "Record: " + mejor_puntaje, AMARILLO)

        si estado == "gameover" {
            graficos.rectangulo(70, 95, 260, 95, NEGRO, verdadero)
            graficos.rectangulo(70, 95, 260, 95, ROJO, falso)
            graficos.texto(145, 115, "GAME OVER", ROJO)
            graficos.texto(125, 140, "Puntaje final: " + puntaje, BLANCO)
            graficos.texto(92, 165, "R o ENTER para reintentar", CIAN)
        }
    }

    graficos.actualizar()
}
```

---

## 🎯 ¿Qué videojuegos puedes construir hoy con Águila?

| Género | Complejidad | Módulos recomendados |
| :--- | :--- | :--- |
| **Pong / Breakout** | Básica | `graficos`, `tiempo` |
| **Snake / Laberintos en cuadrícula** | Básica | `graficos`, `azar`, `lista` |
| **Arcade de esquivar o Space Shooter** | Intermedia | `graficos`, `tiempo`, `azar`, POO (`clase`) |
| **Flappy Bird / Runner infinito** | Intermedia | `graficos`, `tiempo`, `azar`, `imagen` |
| **Juegos de tablero / Clicker / Puzzle** | Intermedia | `graficos` (`mouse_x`, `mouse_y`, `mouse_clic`), `lista` |
| **Top-Down 2D con sprites** | Avanzada | `graficos` (`imagen_recorte`), `tiempo`, POO |
| **Audiojuegos y juegos accesibles** | Básica / Intermedia | `voz`, `graficos`, `azar`, `tiempo` |

---

## ⚠️ Consejos prácticos y errores comunes

1. **Usa `graficos.color(r, g, b)` para los colores:** Águila utiliza enteros decimales para los números (no literales hexadecimales `0x...`), así que `graficos.color(255, 0, 0)` es la forma más clara y segura de definir un color.
2. **Usa texto ASCII en `graficos.texto(...)`:** La fuente bitmap incorporada renderiza caracteres ASCII estándar (`32–127`). Evita tildes o la letra `ñ` dentro de `graficos.texto(...)` (por ejemplo, escribe `"Puntuacion"` o `"Arriba"` en pantalla).
3. **Usa `"Enter"` en `graficos.tecla(...)`:** El nombre correcto de la tecla Enter es `"Enter"` (o `"NumpadEnter"`), no `"Return"`.
4. **Controla el tamaño de la ventana:** Como `graficos.ventana` escala `2x` de forma nativa, elige resoluciones lógicas como `400 × 300` o `480 × 360` (equivalentes a `800 × 600` y `960 × 720` en pantalla).
5. **No olvides `graficos.actualizar()`:** Si tu bucle `mientras` no llama a `graficos.actualizar()` en cada iteración, la ventana no refrescará los dibujos ni procesará el cierre.
