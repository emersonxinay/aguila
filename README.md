# 🦅 Águila — Programa en tu idioma, construye cualquier cosa

![Logo Águila](https://raw.githubusercontent.com/emersonxinay/aguila/main/logo_aguila.svg)

> **Creado por [Emerson Espinoza](https://github.com/emersonxinay)** — El primer lenguaje de programación profesional en español para Latinoamérica y el mundo.

**Águila** combina la **claridad de Python** con la **velocidad de Rust**, 100% en español. No es un lenguaje de juguete: puedes aprender desde cero en minutos y construir desde **scripts, videojuegos y bots** hasta **APIs REST, ciencia de datos y software profesional**.

🌐 **[Prueba Águila en vivo en el navegador (sin instalar nada): aguila.compilandocode.com/laboratorio](https://aguila.compilandocode.com/laboratorio)**

[![NPM Version](https://img.shields.io/npm/v/aguila-lang)](https://www.npmjs.com/package/aguila-lang)
[![VS Code Extension](https://img.shields.io/visual-studio-marketplace/v/aguila-lang.aguila-vscode)](https://marketplace.visualstudio.com/items?itemName=aguila-lang.aguila-vscode)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## ⚡ Empieza en 30 segundos

### Opción A: Pruébalo directo en la web
Abre el laboratorio interactivo y ejecuta tu primer programa al instante:
👉 **[aguila.compilandocode.com/laboratorio](https://aguila.compilandocode.com/laboratorio)**

### Opción B: Instálalo en tu computadora
```bash
npm install -g aguila-lang
```

Crea un archivo `hola.ag`:
```aguila
nombre = leer("¿Cómo te llamas? ")
imprimir("¡Hola,", nombre, "! Bienvenido a Águila 🦅")
```

Y ejecútalo:
```bash
aguila hola.ag
```

### Extensión oficial para VS Code (recomendado)
Resaltado de sintaxis, autocompletado inteligente y snippets:
👉 **[Instalar desde VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=aguila-lang.aguila-vscode)**

[![Instalación y Demo de Águila](https://img.youtube.com/vi/1-ud5QwsytQ/0.jpg)](https://www.youtube.com/watch?v=1-ud5QwsytQ)

---

## 🛠️ ¿Qué puedes construir con Águila?

Con un solo lenguaje en español puedes crear proyectos reales en múltiples áreas:

| Área | Qué puedes crear | Módulos / Guías |
| :--- | :--- | :--- |
| **🌐 Web y APIs Backend** | Servidores HTTP, APIs REST, bases de datos y apps Full-Stack con Nido | [Guía Full-Stack Nido](docs/guia_fullstack_nido.md) · [Guía API](docs/guia_api_aguila.md) |
| **🎮 Videojuegos y Gráficos** | Juegos 2D a 60 FPS, colisiones, sprites y lógica aleatoria | [Videojuegos 2D](docs/VIDEOJUEGOS.md) · [Gráficos](docs/GRAFICOS.md) · [Tortuga](docs/TORTUGA.md) · [`azar`](docs/AZAR.md) |
| **📊 Ciencia de Datos** | Leer CSV, filtrar tablas, estadística y generar gráficas profesionales | [Ciencia de Datos](docs/CIENCIA_DE_DATOS.md) |
| **🤖 Bots y Automatización** | Bots de Telegram con `.env`, scripts de archivos, JSON y tareas | [Bots de Telegram](docs/TELEGRAM.md) |
| **🧱 Software Profesional (POO)** | Clases, herencia, encapsulamiento (`privado`/`protegido`), polimorfismo | [Guía de POO](docs/POO.md) |
| **🎓 Aprendizaje y Educación** | Lógica de programación sin barrera del idioma y puente directo a Python/JS | [Tutorial Paso a Paso](docs/tutorial.md) · [Águila vs Python](docs/vs_python.md) |

---

## 📘 Aprende la sintaxis en 2 minutos

### 1. Variables, condicionales y bucles
```aguila
nombre = "Águila"
edad = 20

si edad >= 18 {
    imprimir("Hola", nombre, "- Acceso permitido ✅")
} sino {
    imprimir("Acceso restringido")
}

para i en rango(1, 6) {
    imprimir("Contando:", i)
}
```

### 2. Funciones y manejo de errores
```aguila
funcion dividir(a, b) {
    si b == 0 {
        lanzar "No se puede dividir entre cero"
    }
    retornar a / b
}

intentar {
    imprimir(dividir(10, 0))
} capturar Error como e {
    imprimir("Error controlado:", e)
}
```
👉 Ver limpieza con `finalmente`, errores con clases y patrones en **[Manejo de Errores](docs/MANEJO_ERRORES.md)**.

### 3. Números aleatorios, sorteos y juegos (`azar`)
```aguila
importar azar

dado = azar.entero(1, 6)
premio = azar.ponderado(["común", "raro", "legendario"], [70, 25, 5])
imprimir("Dado:", dado, "| Premio:", premio)
```
👉 Ver todas las funciones y recetas en **[Guía de `azar`](docs/AZAR.md)**.

### 4. Programación Orientada a Objetos (POO)
```aguila
clase Cuenta {
    publico titular = ""
    privado saldo = 0

    fn iniciar(titular, inicial) {
        este.titular = titular
        este.saldo = inicial
    }

    fn depositar(monto) {
        este.saldo = este.saldo + monto
    }

    fn ver_saldo() {
        retornar este.saldo
    }
}

cuenta = nuevo Cuenta("Ana", 100)
cuenta.depositar(50)
imprimir(cuenta.titular, "tiene $", cuenta.ver_saldo())
```
👉 Ver herencia, polimorfismo, composición y patrones en **[Guía de POO](docs/POO.md)**.

### 5. Ciencia de Datos y Gráficas
```aguila
importar datos
importar graficas

df = datos.leer_csv("ventas.csv")
ventas_altas = df.filtrar(fila => fila["total"] > 1000)

histograma = graficas.Histograma(
    titulo: "Distribución de Ventas",
    datos: ventas_altas["total"]
)
histograma.guardar("ventas.png")
```

### 6. Bots de Telegram
```aguila
importar env
importar telegram

gestor_env = nuevo env.GestorEnv()
gestor_env.configurar(".env")
TOKEN = gestor_env.obtener("TELEGRAM_TOKEN")

mi_bot = nuevo telegram.MotorBot()
mi_bot.arrancar(TOKEN)
```

---

## 📚 Documentación completa

### Primeros pasos
*   🎓 **[Tutorial Paso a Paso](docs/tutorial.md):** Aprende desde cero con ejemplos claros.
*   📘 **[Manual de Referencia](docs/manual.md):** Sintaxis completa, tipos y funciones nativas.
*   🐍 **[Águila vs Python](docs/vs_python.md):** Si ya sabes Python, domina Águila en 5 minutos.
*   📖 **[Glosario Python → Águila](docs/GLOSARIO_PYTHON.md):** Equivalencias rápidas palabra por palabra.

### Guías prácticas y módulos
*   🧱 **[Programación Orientada a Objetos (POO)](docs/POO.md):** Clases, herencia, visibilidad, polimorfismo y patrones reales.
*   🛡️ **[Manejo de Errores y Excepciones](docs/MANEJO_ERRORES.md):** `intentar`, `capturar`, `finalmente`, `lanzar` y patrones de resiliencia.
*   🎲 **[Números Aleatorios (`azar`)](docs/AZAR.md):** Enteros, decimales, sorteos, barajados y probabilidades.
*   📋 **[Módulo de Listas (`lista`)](docs/LISTA.md):** Manipulación eficiente de colecciones.
*   📊 **[Ciencia de Datos](docs/CIENCIA_DE_DATOS.md):** DataFrames, CSV y gráficas.
*   🎮 **[Creación de Videojuegos 2D](docs/VIDEOJUEGOS.md):** Game loop a 60 FPS, colisiones, sprites, mouse y un proyecto arcade completo.
*   🎨 **[Gráficos 2D](docs/GRAFICOS.md)** y **[Tortuga](docs/TORTUGA.md):** Referencia de dibujo e interactividad.
*   🤖 **[Bots de Telegram](docs/TELEGRAM.md):** Automatización y bots en minutos.
*   🌐 **[Desarrollo Full-Stack con Nido](docs/guia_fullstack_nido.md)** y **[Ejemplos Profesionales](docs/EJEMPLOS_PROFESIONALES.md)**.

---

## 🆚 Comparativa rápida: Python vs Águila

Aprender con Águila te prepara de forma natural para cualquier lenguaje de la industria:

| Característica | Python | Águila |
| :--- | :--- | :--- |
| Función | `def suma(a, b):` | `funcion suma(a, b) {` |
| Condicional | `if x > 0:` | `si x > 0 {` |
| Bucle | `for i in range(10):` | `para i en rango(10) {` |
| Imprimir | `print("Hola")` | `imprimir("Hola")` |
| Leer entrada | `input("Nombre: ")` | `leer("Nombre: ")` |
| Clase | `class Auto:` | `clase Auto {` |
| Errores | `try: ... except Exception as e:` | `intentar { } capturar Error como e { }` |

---

## ♿ Accesibilidad Inclusiva (A11Y)

Águila es pionero en **accesibilidad desde el núcleo del compilador** para programadores ciegos o con baja visión:
1. **Mensajes de error claros y humanos:** Pensados para leerse limpiamente en lectores de pantalla (**NVDA, JAWS, VoiceOver**).
2. **Consola (REPL) sin ruido visual:** Salidas ordenadas y predecibles para navegación por teclado.
3. **Manejo seguro de errores:** Control total con `intentar` y `capturar`.

---

## 🚀 Novedades recientes (v2.9.x)

- **Motor WebAssembly actualizado:** `importar azar` y módulos estándar funcionando directo en el laboratorio web.
- **Manejo de excepciones nativo:** Bloques `intentar`, `capturar` y `lanzar`.
- **POO con visibilidad estricta:** `publico`, `protegido` y `privado`, además de herencia y `super`.
- **Sintaxis moderna:** `importar`, `leer()`, lambdas, listas por comprensión y `.limpiar()` para rendimiento en videojuegos.
- **Más detalles:** [Novedades v2.9.1](docs/NOVEDADES_v2.9.1.md).

---

## 🌟 Nuestra Misión

El talento es universal, pero la barrera del idioma deja fuera a millones de futuros creadores en Hispanoamérica. **Águila** nace para democratizar el acceso a la programación profesional en español, sin sacrificar potencia ni rendimiento.

**Águila es y siempre será 100% GRATIS para usar.**

*   💬 **Feedback y sugerencias:** Abre un Issue en este repositorio o únete a la comunidad.
*   📩 **Alianzas, instituciones y patrocinios:** [xinayespinoza@gmail.com](mailto:xinayespinoza@gmail.com)

---

### 📄 Licencia
MIT © [Emerson Espinoza](https://github.com/emersonxinay)
