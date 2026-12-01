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
    fn iniciar(px, py, velocidad) {
        este.x = px
        este.y = py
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

## 🕹️ Catálogo de Videojuegos Completos (Listos para Jugar y Modificar)

Todos los ejemplos siguientes están guardados en [`ejemplos/videojuegos/`](../ejemplos/videojuegos) para que puedas ejecutarlos al instante o modificarlos a tu gusto:

```bash
aguila ejemplos/videojuegos/pong.ag
```

---

### 1. Pong (2 Jugadores) — [`pong.ag`](../ejemplos/videojuegos/pong.ag)

**Controles:** Jugador 1 (`W` / `S`), Jugador 2 (`Arriba` / `Abajo`), `Espacio` para sacar.

```aguila
importar graficos
importar tiempo
importar azar

ANCHO = 400
ALTO = 300
graficos.ventana(ANCHO, ALTO, "Pong 2D - Aguila")

NEGRO    = graficos.color(12, 16, 28)
BLANCO   = graficos.color(245, 245, 245)
GRIS     = graficos.color(71, 85, 105)
CIAN     = graficos.color(56, 189, 248)
NARANJA  = graficos.color(249, 115, 22)
AMARILLO = graficos.color(250, 204, 21)

PALETA_W = 10
PALETA_H = 54
VEL_PALETA = 220.0
BOLA_TAM = 10

p1_y = 123.0
p2_y = 123.0
p1_puntos = 0
p2_puntos = 0

bola_x = 195.0
bola_y = 145.0
bola_vx = 180.0
bola_vy = 120.0
en_pausa = verdadero

funcion colisionan(ax, ay, aw, ah, bx, by, bw, bh) {
    retornar ax < bx + bw y ax + aw > bx y ay < by + bh y ay + ah > by
}

funcion reiniciar_bola(direccion) {
    global bola_x
    global bola_y
    global bola_vx
    global bola_vy
    bola_x = 195.0
    bola_y = 145.0
    bola_vx = 180.0 * direccion
    bola_vy = azar.entero(-140, 140)
    si bola_vy > -50 y bola_vy < 50 { bola_vy = 100.0 }
}

ultimo_tiempo = tiempo.sistema()

mientras graficos.abierta() {
    ahora = tiempo.sistema()
    dt = ahora - ultimo_tiempo
    ultimo_tiempo = ahora
    si dt > 0.05 { dt = 0.05 }

    si graficos.tecla("W") { p1_y = p1_y - VEL_PALETA * dt }
    si graficos.tecla("S") { p1_y = p1_y + VEL_PALETA * dt }
    si graficos.tecla("Arriba") { p2_y = p2_y - VEL_PALETA * dt }
    si graficos.tecla("Abajo")  { p2_y = p2_y + VEL_PALETA * dt }

    si p1_y < 10 { p1_y = 10.0 }
    si p1_y > ALTO - PALETA_H - 10 { p1_y = ALTO - PALETA_H - 10 }
    si p2_y < 10 { p2_y = 10.0 }
    si p2_y > ALTO - PALETA_H - 10 { p2_y = ALTO - PALETA_H - 10 }

    si en_pausa {
        si graficos.tecla("Espacio") o graficos.tecla("Enter") { en_pausa = falso }
    } sino {
        bola_x = bola_x + bola_vx * dt
        bola_y = bola_y + bola_vy * dt

        si bola_y <= 6 { bola_y = 6.0; bola_vy = -bola_vy }
        si bola_y >= ALTO - BOLA_TAM - 6 { bola_y = ALTO - BOLA_TAM - 6; bola_vy = -bola_vy }

        si bola_vx < 0 y colisionan(bola_x, bola_y, BOLA_TAM, BOLA_TAM, 18, p1_y, PALETA_W, PALETA_H) {
            bola_x = 18.0 + PALETA_W
            bola_vx = -bola_vx * 1.05
            bola_vy = ((bola_y + BOLA_TAM / 2) - (p1_y + PALETA_H / 2)) * 5.0
        }

        si bola_vx > 0 y colisionan(bola_x, bola_y, BOLA_TAM, BOLA_TAM, ANCHO - 28, p2_y, PALETA_W, PALETA_H) {
            bola_x = ANCHO - 28.0 - BOLA_TAM
            bola_vx = -bola_vx * 1.05
            bola_vy = ((bola_y + BOLA_TAM / 2) - (p2_y + PALETA_H / 2)) * 5.0
        }

        si bola_x < -BOLA_TAM {
            p2_puntos = p2_puntos + 1
            reiniciar_bola(1)
            en_pausa = verdadero
        }
        si bola_x > ANCHO {
            p1_puntos = p1_puntos + 1
            reiniciar_bola(-1)
            en_pausa = verdadero
        }
    }

    graficos.limpiar(NEGRO)
    para ry en rango(10, ALTO - 10, 18) {
        graficos.rectangulo(ANCHO / 2 - 2, ry, 4, 10, GRIS, verdadero)
    }
    graficos.rectangulo(18, p1_y, PALETA_W, PALETA_H, CIAN, verdadero)
    graficos.rectangulo(ANCHO - 28, p2_y, PALETA_W, PALETA_H, NARANJA, verdadero)
    graficos.rectangulo(bola_x, bola_y, BOLA_TAM, BOLA_TAM, AMARILLO, verdadero)
    graficos.texto(145, 16, p1_puntos, CIAN)
    graficos.texto(245, 16, p2_puntos, NARANJA)
    si en_pausa {
        graficos.texto(108, 265, "ESPACIO para sacar (W/S vs Flechas)", BLANCO)
    }
    graficos.actualizar()
}
```

---

### 2. Snake (La Serpiente) — [`snake.ag`](../ejemplos/videojuegos/snake.ag)

**Controles:** `Flechas` o `WASD` para girar, `Enter` o `R` para reiniciar.

```aguila
importar graficos
importar tiempo
importar azar

ANCHO = 400
ALTO = 300
CELDA = 20
COLS = ANCHO // CELDA
FILAS = ALTO // CELDA

graficos.ventana(ANCHO, ALTO, "Snake - Aguila")

NEGRO    = graficos.color(14, 18, 28)
GRID     = graficos.color(24, 30, 44)
VERDE    = graficos.color(34, 197, 94)
CABEZA   = graficos.color(74, 222, 128)
ROJO     = graficos.color(239, 68, 68)
BLANCO   = graficos.color(245, 245, 245)
AMARILLO = graficos.color(250, 204, 21)

cuerpo = [[10, 7], [9, 7], [8, 7]]
dir_x = 1
dir_y = 0
prox_x = 1
prox_y = 0
comida_x = 15
comida_y = 7
puntaje = 0
record = 0
gameover = falso
acumulado = 0.0
intervalo = 0.12

funcion colocar_comida() {
    global comida_x
    global comida_y
    valido = falso
    mientras no valido {
        comida_x = azar.entero(0, COLS - 1)
        comida_y = azar.entero(1, FILAS - 1)
        valido = verdadero
        para seg en cuerpo {
            si seg[0] == comida_x y seg[1] == comida_y {
                valido = falso
                romper
            }
        }
    }
}

funcion reiniciar_juego() {
    global dir_x
    global dir_y
    global prox_x
    global prox_y
    global puntaje
    global intervalo
    global gameover
    cuerpo.limpiar()
    cuerpo.agregar([10, 7])
    cuerpo.agregar([9, 7])
    cuerpo.agregar([8, 7])
    dir_x = 1
    dir_y = 0
    prox_x = 1
    prox_y = 0
    puntaje = 0
    intervalo = 0.12
    gameover = falso
    colocar_comida()
}

colocar_comida()
ultimo_tiempo = tiempo.sistema()

mientras graficos.abierta() {
    ahora = tiempo.sistema()
    dt = ahora - ultimo_tiempo
    ultimo_tiempo = ahora
    si dt > 0.05 { dt = 0.05 }

    si (graficos.tecla("Arriba") o graficos.tecla("W")) y dir_y != 1 { prox_x = 0; prox_y = -1 }
    si (graficos.tecla("Abajo") o graficos.tecla("S")) y dir_y != -1 { prox_x = 0; prox_y = 1 }
    si (graficos.tecla("Izquierda") o graficos.tecla("A")) y dir_x != 1 { prox_x = -1; prox_y = 0 }
    si (graficos.tecla("Derecha") o graficos.tecla("D")) y dir_x != -1 { prox_x = 1; prox_y = 0 }

    si gameover {
        si graficos.tecla("Enter") o graficos.tecla("R") { reiniciar_juego() }
    } sino {
        acumulado = acumulado + dt
        si acumulado >= intervalo {
            acumulado = 0.0
            dir_x = prox_x
            dir_y = prox_y
            nx = cuerpo[0][0] + dir_x
            ny = cuerpo[0][1] + dir_y

            si nx < 0 o nx >= COLS o ny < 1 o ny >= FILAS { gameover = verdadero }
            si no gameover {
                para seg en cuerpo {
                    si seg[0] == nx y seg[1] == ny { gameover = verdadero; romper }
                }
            }
            si gameover {
                si puntaje > record { record = puntaje }
            } sino {
                cuerpo.insertar(0, [nx, ny])
                si nx == comida_x y ny == comida_y {
                    puntaje = puntaje + 1
                    si intervalo > 0.065 { intervalo = intervalo - 0.003 }
                    colocar_comida()
                } sino {
                    cuerpo.eliminar(cuerpo.longitud() - 1)
                }
            }
        }
    }

    graficos.limpiar(NEGRO)
    para gx en rango(0, ANCHO, CELDA) { graficos.linea(gx, CELDA, gx, ALTO, GRID) }
    para gy en rango(CELDA, ALTO, CELDA) { graficos.linea(0, gy, ANCHO, gy, GRID) }
    graficos.rectangulo(comida_x * CELDA + 2, comida_y * CELDA + 2, CELDA - 4, CELDA - 4, ROJO, verdadero)

    para idx en rango(cuerpo.longitud()) {
        seg = cuerpo[idx]
        col = VERDE
        si idx == 0 { col = CABEZA }
        graficos.rectangulo(seg[0] * CELDA + 1, seg[1] * CELDA + 1, CELDA - 2, CELDA - 2, col, verdadero)
    }

    graficos.texto(10, 6, "Puntos: " + puntaje, BLANCO)
    graficos.texto(290, 6, "Record: " + record, AMARILLO)

    si gameover {
        graficos.rectangulo(75, 105, 250, 85, NEGRO, verdadero)
        graficos.rectangulo(75, 105, 250, 85, ROJO, falso)
        graficos.texto(150, 122, "GAME OVER", ROJO)
        graficos.texto(125, 145, "Puntaje: " + puntaje, BLANCO)
        graficos.texto(95, 168, "ENTER o R para reiniciar", AMARILLO)
    }
    graficos.actualizar()
}
```

---

### 3. Flappy Águila (Gravedad y Tubos) — [`flappy_aguila.ag`](../ejemplos/videojuegos/flappy_aguila.ag)

**Controles:** `Espacio`, `W` o `Arriba` para aletear; `Enter` o `R` para reintentar.

```aguila
importar graficos
importar tiempo
importar azar

ANCHO = 400
ALTO = 300
graficos.ventana(ANCHO, ALTO, "Flappy Aguila - Aguila")

CIELO    = graficos.color(18, 32, 58)
SUELO    = graficos.color(30, 41, 59)
VERDE    = graficos.color(34, 197, 94)
BORDE_V  = graficos.color(21, 128, 61)
AMARILLO = graficos.color(250, 204, 21)
NARANJA  = graficos.color(249, 115, 22)
ROJO     = graficos.color(239, 68, 68)
BLANCO   = graficos.color(245, 245, 245)

GRAVEDAD = 680.0
IMPULSO = -230.0
TUBO_ANCHO = 42
HUECO = 84
SUELO_Y = 276

funcion colisionan(ax, ay, aw, ah, bx, by, bw, bh) {
    retornar ax < bx + bw y ax + aw > bx y ay < by + bh y ay + ah > by
}

clase Tubo {
    fn iniciar(x) {
        este.x = x * 1.0
        este.hueco_y = azar.entero(48, SUELO_Y - HUECO - 36)
        este.pasado = falso
    }
}

ave_x = 88
ave_y = 140.0
ave_w = 22
ave_h = 18
ave_vy = 0.0
tubos = []
estado = "menu"
puntaje = 0
record = 0
salto_anterior = falso

funcion iniciar_partida() {
    global ave_y
    global ave_vy
    global puntaje
    global estado
    ave_y = 140.0
    ave_vy = 0.0
    puntaje = 0
    tubos.limpiar()
    tubos.agregar(nuevo Tubo(320))
    tubos.agregar(nuevo Tubo(500))
    tubos.agregar(nuevo Tubo(680))
    estado = "jugando"
}

ultimo_tiempo = tiempo.sistema()

mientras graficos.abierta() {
    ahora = tiempo.sistema()
    dt = ahora - ultimo_tiempo
    ultimo_tiempo = ahora
    si dt > 0.05 { dt = 0.05 }

    salto_actual = graficos.tecla("Espacio") o graficos.tecla("W") o graficos.tecla("Arriba")
    nuevo_salto = salto_actual y no salto_anterior
    salto_anterior = salto_actual

    si estado == "menu" {
        si nuevo_salto o graficos.tecla("Enter") {
            iniciar_partida()
            ave_vy = IMPULSO
        }
    } sino si estado == "jugando" {
        si nuevo_salto { ave_vy = IMPULSO }
        ave_vy = ave_vy + GRAVEDAD * dt
        ave_y = ave_y + ave_vy * dt

        si ave_y < 0 { ave_y = 0.0; ave_vy = 0.0 }
        si ave_y + ave_h >= SUELO_Y {
            estado = "gameover"
            si puntaje > record { record = puntaje }
        }

        para t en tubos {
            t.x = t.x - 125.0 * dt
            si no t.pasado y t.x + TUBO_ANCHO < ave_x {
                t.pasado = verdadero
                puntaje = puntaje + 1
            }
            si t.x + TUBO_ANCHO < 0 {
                t.x = t.x + 540.0
                t.hueco_y = azar.entero(48, SUELO_Y - HUECO - 36)
                t.pasado = falso
            }
            abajo_y = t.hueco_y + HUECO
            si colisionan(ave_x, ave_y, ave_w, ave_h, t.x, 0, TUBO_ANCHO, t.hueco_y) o colisionan(ave_x, ave_y, ave_w, ave_h, t.x, abajo_y, TUBO_ANCHO, SUELO_Y - abajo_y) {
                estado = "gameover"
                si puntaje > record { record = puntaje }
            }
        }
    } sino {
        si graficos.tecla("R") o graficos.tecla("Enter") { iniciar_partida() }
    }

    graficos.limpiar(CIELO)
    para t en tubos {
        graficos.rectangulo(t.x, 0, TUBO_ANCHO, t.hueco_y, VERDE, verdadero)
        graficos.rectangulo(t.x, 0, TUBO_ANCHO, t.hueco_y, BORDE_V, falso)
        abajo_y = t.hueco_y + HUECO
        graficos.rectangulo(t.x, abajo_y, TUBO_ANCHO, SUELO_Y - abajo_y, VERDE, verdadero)
        graficos.rectangulo(t.x, abajo_y, TUBO_ANCHO, SUELO_Y - abajo_y, BORDE_V, falso)
    }
    graficos.rectangulo(0, SUELO_Y, ANCHO, ALTO - SUELO_Y, SUELO, verdadero)
    graficos.rectangulo(ave_x, ave_y, ave_w, ave_h, AMARILLO, verdadero)
    graficos.rectangulo(ave_x + ave_w, ave_y + 6, 6, 5, NARANJA, verdadero)

    graficos.texto(10, 10, "Puntos: " + puntaje, BLANCO)
    graficos.texto(290, 10, "Record: " + record, AMARILLO)

    si estado == "menu" {
        graficos.texto(130, 85, "FLAPPY AGUILA", AMARILLO)
        graficos.texto(88, 115, "Presiona ESPACIO para volar", BLANCO)
    } sino si estado == "gameover" {
        graficos.rectangulo(75, 95, 250, 85, CIELO, verdadero)
        graficos.rectangulo(75, 95, 250, 85, ROJO, falso)
        graficos.texto(152, 112, "GAME OVER", ROJO)
        graficos.texto(130, 136, "Puntaje: " + puntaje, BLANCO)
        graficos.texto(95, 160, "ENTER o R para reintentar", AMARILLO)
    }
    graficos.actualizar()
}
```

---

### 4. Space Shooter (Disparos y Oleadas) — [`space_shooter.ag`](../ejemplos/videojuegos/space_shooter.ag)

**Controles:** `Izquierda` / `Derecha` (o `A` / `D`) para mover, `Espacio` para disparar, `Enter` o `R` para reiniciar.

```aguila
importar graficos
importar tiempo
importar azar

ANCHO = 400
ALTO = 300
graficos.ventana(ANCHO, ALTO, "Space Shooter - Aguila")

NEGRO    = graficos.color(8, 12, 24)
CIAN     = graficos.color(56, 189, 248)
AMARILLO = graficos.color(250, 204, 21)
ROJO     = graficos.color(239, 68, 68)
MORADO   = graficos.color(168, 85, 247)
BLANCO   = graficos.color(245, 245, 245)

funcion colisionan(ax, ay, aw, ah, bx, by, bw, bh) {
    retornar ax < bx + bw y ax + aw > bx y ay < by + bh y ay + ah > by
}

clase Bala {
    fn iniciar(px, py) {
        este.x = px
        este.y = py
        este.w = 4
        este.h = 10
        este.vel = 320.0
    }
}

clase Enemigo {
    fn iniciar(oleada) {
        este.w = 22
        este.h = 16
        este.x = azar.entero(10, ANCHO - 32) * 1.0
        este.y = -20.0
        este.vel = azar.entero(55, 95) + oleada * 12.0
    }
}

nave_x = 188.0
nave_y = 260.0
nave_w = 24
nave_h = 18
balas = []
enemigos = []
vidas = 3
puntaje = 0
record = 0
cooldown_disparo = 0.0
spawn_enemigo = 0.0
gameover = falso

funcion reiniciar() {
    global nave_x
    global vidas
    global puntaje
    global cooldown_disparo
    global spawn_enemigo
    global gameover
    nave_x = 188.0
    balas.limpiar()
    enemigos.limpiar()
    vidas = 3
    puntaje = 0
    cooldown_disparo = 0.0
    spawn_enemigo = 0.0
    gameover = falso
}

ultimo_tiempo = tiempo.sistema()

mientras graficos.abierta() {
    ahora = tiempo.sistema()
    dt = ahora - ultimo_tiempo
    ultimo_tiempo = ahora
    si dt > 0.05 { dt = 0.05 }

    si gameover {
        si graficos.tecla("Enter") o graficos.tecla("R") { reiniciar() }
    } sino {
        oleada = 1 + (puntaje // 10)
        si graficos.tecla("Izquierda") o graficos.tecla("A") { nave_x = nave_x - 220.0 * dt }
        si graficos.tecla("Derecha")   o graficos.tecla("D") { nave_x = nave_x + 220.0 * dt }
        si nave_x < 6 { nave_x = 6.0 }
        si nave_x > ANCHO - nave_w - 6 { nave_x = ANCHO - nave_w - 6 }

        cooldown_disparo = cooldown_disparo - dt
        si graficos.tecla("Espacio") y cooldown_disparo <= 0 {
            balas.agregar(nuevo Bala(nave_x + nave_w / 2 - 2, nave_y - 10))
            cooldown_disparo = 0.20
        }

        spawn_enemigo = spawn_enemigo + dt
        intervalo = 0.90 - oleada * 0.06
        si intervalo < 0.30 { intervalo = 0.30 }
        si spawn_enemigo >= intervalo {
            spawn_enemigo = 0.0
            enemigos.agregar(nuevo Enemigo(oleada))
        }

        bi = balas.longitud() - 1
        mientras bi >= 0 {
            b = balas[bi]
            b.y = b.y - b.vel * dt
            si b.y < -12 { balas.eliminar(bi) }
            bi = bi - 1
        }

        ei = enemigos.longitud() - 1
        mientras ei >= 0 {
            e = enemigos[ei]
            e.y = e.y + e.vel * dt
            eliminado = falso

            si colisionan(nave_x, nave_y, nave_w, nave_h, e.x, e.y, e.w, e.h) o e.y > ALTO {
                enemigos.eliminar(ei)
                vidas = vidas - 1
                eliminado = verdadero
                si vidas <= 0 {
                    gameover = verdadero
                    si puntaje > record { record = puntaje }
                }
            }

            si no eliminado {
                bi = balas.longitud() - 1
                mientras bi >= 0 {
                    b = balas[bi]
                    si colisionan(b.x, b.y, b.w, b.h, e.x, e.y, e.w, e.h) {
                        balas.eliminar(bi)
                        enemigos.eliminar(ei)
                        puntaje = puntaje + 1
                        romper
                    }
                    bi = bi - 1
                }
            }
            ei = ei - 1
        }
    }

    graficos.limpiar(NEGRO)
    para b en balas { graficos.rectangulo(b.x, b.y, b.w, b.h, AMARILLO, verdadero) }
    para e en enemigos {
        graficos.rectangulo(e.x, e.y, e.w, e.h, MORADO, verdadero)
        graficos.rectangulo(e.x + 4, e.y + 4, 4, 4, ROJO, verdadero)
        graficos.rectangulo(e.x + 14, e.y + 4, 4, 4, ROJO, verdadero)
    }
    graficos.poligono([
        [nave_x + nave_w / 2, nave_y],
        [nave_x + nave_w, nave_y + nave_h],
        [nave_x, nave_y + nave_h]
    ], CIAN)

    graficos.texto(10, 10, "Puntos: " + puntaje, BLANCO)
    graficos.texto(165, 10, "Vidas: " + vidas, CIAN)
    graficos.texto(290, 10, "Record: " + record, AMARILLO)

    si gameover {
        graficos.rectangulo(75, 100, 250, 85, NEGRO, verdadero)
        graficos.rectangulo(75, 100, 250, 85, ROJO, falso)
        graficos.texto(150, 118, "GAME OVER", ROJO)
        graficos.texto(130, 142, "Puntaje: " + puntaje, BLANCO)
        graficos.texto(95, 165, "ENTER o R para reintentar", CIAN)
    }
    graficos.actualizar()
}
```

---

### 5. Caza Objetivos con Mouse (Aim & Clicker) — [`caza_objetivos.ag`](../ejemplos/videojuegos/caza_objetivos.ag)

**Controles:** Mueve la mira con el mouse y haz clic izquierdo sobre las dianas durante 30 segundos.

```aguila
importar graficos
importar tiempo
importar azar

ANCHO = 400
ALTO = 300
graficos.ventana(ANCHO, ALTO, "Caza Objetivos (Mouse) - Aguila")

FONDO    = graficos.color(15, 23, 42)
ROJO     = graficos.color(239, 68, 68)
BLANCO   = graficos.color(248, 250, 252)
AMARILLO = graficos.color(250, 204, 21)
CIAN     = graficos.color(56, 189, 248)
VERDE    = graficos.color(34, 197, 94)

obj_x = 180
obj_y = 130
obj_tam = 34
puntaje = 0
record = 0
combo = 0
tiempo_restante = 30.0
terminado = falso
clic_anterior = falso

funcion mover_objetivo() {
    global obj_tam
    global obj_x
    global obj_y
    obj_tam = azar.entero(24, 38)
    obj_x = azar.entero(15, ANCHO - obj_tam - 15)
    obj_y = azar.entero(40, ALTO - obj_tam - 15)
}

funcion reiniciar() {
    global puntaje
    global combo
    global tiempo_restante
    global terminado
    puntaje = 0
    combo = 0
    tiempo_restante = 30.0
    terminado = falso
    mover_objetivo()
}

mover_objetivo()
ultimo_tiempo = tiempo.sistema()

mientras graficos.abierta() {
    ahora = tiempo.sistema()
    dt = ahora - ultimo_tiempo
    ultimo_tiempo = ahora
    si dt > 0.05 { dt = 0.05 }

    mx = graficos.mouse_x()
    my = graficos.mouse_y()
    clic_actual = graficos.mouse_clic()
    nuevo_clic = clic_actual y no clic_anterior
    clic_anterior = clic_actual

    si terminado {
        si graficos.tecla("Enter") o graficos.tecla("R") { reiniciar() }
    } sino {
        tiempo_restante = tiempo_restante - dt
        si tiempo_restante <= 0 {
            tiempo_restante = 0.0
            terminado = verdadero
            si puntaje > record { record = puntaje }
        }
        si no terminado y nuevo_clic {
            dentro = mx >= obj_x y mx <= obj_x + obj_tam y my >= obj_y y my <= obj_y + obj_tam
            si dentro {
                combo = combo + 1
                puntaje = puntaje + 10 + combo * 2
                mover_objetivo()
            } sino {
                combo = 0
            }
        }
    }

    graficos.limpiar(FONDO)
    si no terminado {
        graficos.rectangulo(obj_x, obj_y, obj_tam, obj_tam, ROJO, verdadero)
        margen = obj_tam // 4
        graficos.rectangulo(obj_x + margen, obj_y + margen, obj_tam - margen * 2, obj_tam - margen * 2, BLANCO, verdadero)
    }

    graficos.linea(mx - 8, my, mx + 8, my, CIAN)
    graficos.linea(mx, my - 8, mx, my + 8, CIAN)

    seg_mostrar = 0
    si tiempo_restante > 0 { seg_mostrar = 1 + (tiempo_restante // 1) }
    graficos.texto(10, 10, "Puntos: " + puntaje, BLANCO)
    graficos.texto(155, 10, "Tiempo: " + seg_mostrar + "s", VERDE)
    graficos.texto(290, 10, "Record: " + record, AMARILLO)

    si terminado {
        graficos.rectangulo(70, 95, 260, 90, FONDO, verdadero)
        graficos.rectangulo(70, 95, 260, 90, CIAN, falso)
        graficos.texto(138, 112, "TIEMPO AGOTADO", AMARILLO)
        graficos.texto(125, 138, "Puntaje final: " + puntaje, BLANCO)
        graficos.texto(95, 162, "ENTER o R para jugar otra vez", CIAN)
    }
    graficos.actualizar()
}
```

---

### 6. Mazmorra Top-Down (Mapa 2D, Monedas y Meta) — [`mazmorra_topdown.ag`](../ejemplos/videojuegos/mazmorra_topdown.ag)

**Controles:** `Flechas` o `WASD` para explorar. Recoge las 6 monedas amarillas (`$`) para desbloquear la salida verde (`G`) y evita las trampas rojas (`X`).  
*Nota:* Puedes cambiar fácilmente `graficos.rectangulo(...)` por `graficos.imagen(...)` o `graficos.imagen_recorte(...)` para renderizar sprites PNG.

```aguila
importar graficos
importar tiempo

ANCHO = 400
ALTO = 300
CELDA = 25
graficos.ventana(ANCHO, ALTO, "Mazmorra Top-Down - Aguila")

SUELO    = graficos.color(22, 25, 37)
MURO     = graficos.color(71, 85, 105)
JUGADOR  = graficos.color(56, 189, 248)
MONEDA   = graficos.color(250, 204, 21)
TRAMPA   = graficos.color(239, 68, 68)
SALIDA_C = graficos.color(100, 116, 139)
SALIDA_A = graficos.color(34, 197, 94)
BLANCO   = graficos.color(245, 245, 245)

funcion crear_mapa() {
    m = []
    m.agregar(["#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#"])
    m.agregar(["#", ".", ".", ".", "#", "$", ".", ".", ".", "#", ".", ".", "$", ".", ".", "#"])
    m.agregar(["#", ".", "#", ".", "#", ".", "#", "#", ".", "#", ".", "#", "#", "#", ".", "#"])
    m.agregar(["#", "$", "#", ".", ".", ".", ".", "#", ".", ".", ".", ".", ".", "#", ".", "#"])
    m.agregar(["#", ".", "#", "#", "#", "X", ".", "#", "#", "#", ".", "X", ".", "#", ".", "#"])
    m.agregar(["#", ".", ".", "$", "#", ".", ".", ".", "$", "#", ".", ".", ".", ".", ".", "#"])
    m.agregar(["#", "#", "#", ".", "#", ".", "#", ".", ".", "#", "#", "#", "X", "#", ".", "#"])
    m.agregar(["#", "$", ".", ".", ".", ".", "#", "$", ".", ".", ".", ".", ".", "#", ".", "#"])
    m.agregar(["#", ".", "#", "#", "X", ".", "#", "#", "#", ".", "#", "#", ".", ".", "G", "#"])
    m.agregar(["#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#"])
    retornar m
}

mapa = crear_mapa()
jx = 1
jy = 1
monedas = 0
total_monedas = 6
estado = "jugando"
cooldown = 0.0

funcion reiniciar() {
    global mapa
    global jx
    global jy
    global monedas
    global estado
    global cooldown
    mapa = crear_mapa()
    jx = 1
    jy = 1
    monedas = 0
    estado = "jugando"
    cooldown = 0.0
}

ultimo_tiempo = tiempo.sistema()

mientras graficos.abierta() {
    ahora = tiempo.sistema()
    dt = ahora - ultimo_tiempo
    ultimo_tiempo = ahora
    si dt > 0.05 { dt = 0.05 }

    si estado != "jugando" {
        si graficos.tecla("Enter") o graficos.tecla("R") { reiniciar() }
    } sino {
        cooldown = cooldown - dt
        si cooldown <= 0 {
            dx = 0
            dy = 0
            si graficos.tecla("Izquierda") o graficos.tecla("A") { dx = -1 }
            sino si graficos.tecla("Derecha") o graficos.tecla("D") { dx = 1 }
            sino si graficos.tecla("Arriba") o graficos.tecla("W") { dy = -1 }
            sino si graficos.tecla("Abajo") o graficos.tecla("S") { dy = 1 }

            si dx != 0 o dy != 0 {
                nx = jx + dx
                ny = jy + dy
                celda = mapa[ny][nx]
                si celda != "#" {
                    jx = nx
                    jy = ny
                    cooldown = 0.13
                    si celda == "$" { mapa[ny][nx] = "."; monedas = monedas + 1 }
                    sino si celda == "X" { estado = "gameover" }
                    sino si celda == "G" y monedas >= total_monedas { estado = "ganaste" }
                }
            }
        }
    }

    graficos.limpiar(SUELO)
    offset_y = 35
    para fila en rango(mapa.longitud()) {
        para col en rango(mapa[fila].longitud()) {
            px = col * CELDA
            py = offset_y + fila * CELDA
            c = mapa[fila][col]
            si c == "#" { graficos.rectangulo(px + 1, py + 1, CELDA - 2, CELDA - 2, MURO, verdadero) }
            sino si c == "$" { graficos.rectangulo(px + 7, py + 7, CELDA - 14, CELDA - 14, MONEDA, verdadero) }
            sino si c == "X" {
                graficos.rectangulo(px + 5, py + 5, CELDA - 10, CELDA - 10, TRAMPA, falso)
                graficos.linea(px + 6, py + 6, px + CELDA - 6, py + CELDA - 6, TRAMPA)
                graficos.linea(px + CELDA - 6, py + 6, px + 6, py + CELDA - 6, TRAMPA)
            } sino si c == "G" {
                col_meta = SALIDA_C
                si monedas >= total_monedas { col_meta = SALIDA_A }
                graficos.rectangulo(px + 3, py + 3, CELDA - 6, CELDA - 6, col_meta, verdadero)
            }
        }
    }

    graficos.rectangulo(jx * CELDA + 4, offset_y + jy * CELDA + 4, CELDA - 8, CELDA - 8, JUGADOR, verdadero)
    graficos.texto(10, 12, "Monedas: " + monedas + "/" + total_monedas, MONEDA)
    si monedas >= total_monedas { graficos.texto(195, 12, "Salida abierta! Ve a G", SALIDA_A) }
    sino { graficos.texto(195, 12, "Evita X | Recoge todo", BLANCO) }

    si estado == "gameover" {
        graficos.rectangulo(75, 105, 250, 80, SUELO, verdadero)
        graficos.rectangulo(75, 105, 250, 80, TRAMPA, falso)
        graficos.texto(138, 122, "CAISTE EN TRAMPA", TRAMPA)
        graficos.texto(95, 152, "ENTER o R para reintentar", BLANCO)
    } sino si estado == "ganaste" {
        graficos.rectangulo(75, 105, 250, 80, SUELO, verdadero)
        graficos.rectangulo(75, 105, 250, 80, SALIDA_A, falso)
        graficos.texto(125, 122, "ESCAPASTE CON EXITO!", SALIDA_A)
        graficos.texto(95, 152, "ENTER o R para jugar mas", BLANCO)
    }
    graficos.actualizar()
}
```

---

### 7. Laberinto Accesible con Radar de Voz — [`laberinto_voz.ag`](../ejemplos/videojuegos/laberinto_voz.ag)

**Controles:** `Flechas` para moverte (con narración automática), `Espacio` para pedir radar hablado hacia el objetivo más cercano, `Enter` para avanzar de nivel.

```aguila
importar graficos
importar voz
importar tiempo
importar azar

voz.activar()
voz.hablar("Iniciando laberinto hibrido accesible.")

ANCHO = 400
ALTO = 400
TAMANO = 40
ROJO = graficos.color(239, 68, 68)
VERDE = graficos.color(34, 197, 94)
NEGRO = graficos.color(10, 14, 24)
BLANCO = graficos.color(245, 245, 245)

graficos.ventana(ANCHO, ALTO, "Laberinto Accesible - Aguila")
graficos.actualizar()
tiempo.dormir(0.1)

nivel = 1
jugando = verdadero

mientras jugando y graficos.abierta() {
    voz.hablar_esperar("Nivel " + nivel + ".")
    voz.hablar("Usa las flechas para moverte y Espacio para el radar. Hay " + nivel + " objetivos.")

    jugador_x = 0
    jugador_y = 200
    metas_x = []
    metas_y = []

    para i en rango(nivel) {
        metas_x.agregar(azar.entero(1, 9) * TAMANO)
        metas_y.agregar(azar.entero(0, 9) * TAMANO)
    }

    nivel_completado = falso

    mientras no nivel_completado y graficos.abierta() {
        graficos.limpiar(NEGRO)
        l_metas = metas_x.longitud()
        para i en rango(l_metas) {
            graficos.rectangulo(metas_x[i], metas_y[i], TAMANO, TAMANO, VERDE, verdadero)
        }
        graficos.rectangulo(jugador_x, jugador_y, TAMANO, TAMANO, ROJO, verdadero)
        graficos.texto(10, 10, "Nivel: " + nivel + " | Faltan: " + l_metas, BLANCO)
        graficos.actualizar()

        movimiento = falso
        si graficos.tecla("Derecha")   { jugador_x = jugador_x + TAMANO; movimiento = verdadero; voz.hablar("Derecha") }
        si graficos.tecla("Izquierda") { jugador_x = jugador_x - TAMANO; movimiento = verdadero; voz.hablar("Izquierda") }
        si graficos.tecla("Arriba")    { jugador_y = jugador_y - TAMANO; movimiento = verdadero; voz.hablar("Arriba") }
        si graficos.tecla("Abajo")     { jugador_y = jugador_y + TAMANO; movimiento = verdadero; voz.hablar("Abajo") }

        si graficos.tecla("Espacio") {
            movimiento = verdadero
            l_metas = metas_x.longitud()
            si l_metas > 0 {
                meta_x = metas_x[0]
                meta_y = metas_y[0]
                radar = "Faltan " + l_metas + " objetivos. El siguiente esta "
                si meta_x > jugador_x { radar = radar + "a tu derecha " }
                si meta_x < jugador_x { radar = radar + "a tu izquierda " }
                si meta_y > jugador_y {
                    si meta_x != jugador_x { radar = radar + "y " }
                    radar = radar + "abajo."
                }
                si meta_y < jugador_y {
                    si meta_x != jugador_x { radar = radar + "y " }
                    radar = radar + "arriba."
                }
                voz.hablar(radar)
            }
        }

        si jugador_x < 0 { jugador_x = 0 }
        si jugador_x >= ANCHO { jugador_x = ANCHO - TAMANO }
        si jugador_y < 0 { jugador_y = 0 }
        si jugador_y >= ALTO { jugador_y = ALTO - TAMANO }

        i = metas_x.longitud() - 1
        mientras i >= 0 {
            si jugador_x == metas_x[i] y jugador_y == metas_y[i] {
                metas_x.eliminar(i)
                metas_y.eliminar(i)
                quedan = metas_x.longitud()
                si quedan > 0 { voz.hablar_esperar("Bien! Te faltan " + quedan) }
                romper
            }
            i = i - 1
        }

        si metas_x.longitud() == 0 { nivel_completado = verdadero }
        tiempo.dormir(0.05)
        si movimiento { tiempo.dormir(0.22) }
    }

    si nivel_completado {
        voz.hablar_esperar("Felicidades! Completaste el nivel " + nivel + ".")
        voz.hablar("Presiona Enter para el siguiente nivel, R para reiniciar, o Escape para salir.")
        esperando = verdadero
        mientras esperando y graficos.abierta() {
            si graficos.tecla("Enter") { nivel = nivel + 1; esperando = falso }
            si graficos.tecla("R") o graficos.tecla("r") { nivel = 1; esperando = falso }
            si graficos.tecla("Escape") { jugando = falso; esperando = falso }
            graficos.actualizar()
            tiempo.dormir(0.05)
        }
    } sino {
        jugando = falso
    }
}

voz.hablar("Juego terminado. Gracias por jugar!")
```

---

## 🎯 ¿Qué videojuegos puedes construir hoy con Águila?

| Género | Complejidad | Módulos recomendados | Ejemplo listo |
| :--- | :--- | :--- | :--- |
| **Pong / Breakout** | Básica | `graficos`, `tiempo`, `azar` | [`pong.ag`](../ejemplos/videojuegos/pong.ag) |
| **Snake** | Básica | `graficos`, `azar`, `lista` | [`snake.ag`](../ejemplos/videojuegos/snake.ag) |
| **Flappy Bird / Runner infinito** | Intermedia | `graficos`, `tiempo`, `azar`, POO (`clase`) | [`flappy_aguila.ag`](../ejemplos/videojuegos/flappy_aguila.ag) |
| **Arcade de esquivar** | Intermedia | `graficos`, `tiempo`, `azar`, POO | [`meteoritos.ag`](../ejemplos/videojuegos/meteoritos.ag) |
| **Space Shooter (disparos y oleadas)** | Intermedia | `graficos`, `tiempo`, `azar`, `lista`, POO | [`space_shooter.ag`](../ejemplos/videojuegos/space_shooter.ag) |
| **Aim Trainer / Clicker / Tablero** | Intermedia | `graficos` (`mouse_x`, `mouse_y`, `mouse_clic`) | [`caza_objetivos.ag`](../ejemplos/videojuegos/caza_objetivos.ag) |
| **Top-Down 2D / Mazmorras** | Avanzada | `graficos` (`rectangulo` / `imagen_recorte`), `tiempo` | [`mazmorra_topdown.ag`](../ejemplos/videojuegos/mazmorra_topdown.ag) |
| **Audiojuegos y juegos accesibles** | Básica / Intermedia | `voz`, `graficos`, `azar`, `tiempo` | [`laberinto_voz.ag`](../ejemplos/videojuegos/laberinto_voz.ag) |

---

## ⚠️ Consejos prácticos y errores comunes

1. **Usa `graficos.color(r, g, b)` para los colores:** Águila utiliza enteros decimales para los números (no literales hexadecimales `0x...`), así que `graficos.color(255, 0, 0)` es la forma más clara y segura de definir un color.
2. **Usa texto ASCII en `graficos.texto(...)`:** La fuente bitmap incorporada renderiza caracteres ASCII estándar (`32–127`). Evita tildes o la letra `ñ` dentro de `graficos.texto(...)` (por ejemplo, escribe `"Puntuacion"` o `"Arriba"` en pantalla).
3. **Usa `"Enter"` en `graficos.tecla(...)`:** El nombre correcto de la tecla Enter es `"Enter"` (o `"NumpadEnter"`), no `"Return"`.
4. **No uses `y` ni `o` como nombres de variables o parámetros:** En Águila `y` y `o` son palabras reservadas para los operadores lógicos (`AND` y `OR`). Usa nombres como `px, py` en lugar de `x, y` en tus parámetros de función.
5. **Declara `global` si reasignas variables globales dentro de una `funcion`:** Igual que en Python, si una función como `reiniciar()` cambia el valor de una variable definida afuera (por ejemplo `puntaje = 0`), añade `global puntaje` (una por línea) dentro de la función.
6. **Controla el tamaño de la ventana:** Como `graficos.ventana` escala `2x` de forma nativa, elige resoluciones lógicas como `400 × 300` o `480 × 360` (equivalentes a `800 × 600` y `960 × 720` en pantalla).
7. **No olvides `graficos.actualizar()`:** Si tu bucle `mientras` no llama a `graficos.actualizar()` en cada iteración, la ventana no refrescará los dibujos ni procesará el cierre.
