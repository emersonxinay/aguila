# Águila - El Primer Lenguaje de Programación Profesional de Latinoamérica 🦅

![Logo Águila](https://raw.githubusercontent.com/emersonxinay/aguila/main/logo_aguila.svg)

> **Creado por [Emerson Espinoza](https://github.com/emersonxinay)**

**Águila** es un lenguaje de programación moderno, diseñado para ser la herramienta definitiva para desarrolladores de habla hispana. A diferencia de lenguajes educativos, Águila es **profesional**, compilado y de alto rendimiento, listo para construir software real.

🌐 **[Visita la Web Oficial: aguila.compilandocode.com](https://aguila.compilandocode.com)**

[![NPM Version](https://img.shields.io/npm/v/aguila-lang)](https://www.npmjs.com/package/aguila-lang)
[![VS Code Extension](https://img.shields.io/visual-studio-marketplace/v/aguila-lang.aguila-vscode)](https://marketplace.visualstudio.com/items?itemName=aguila-lang.aguila-vscode)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 🚀 Novedades en v2.9.1
- **Sistema de Excepciones:** Introducción de los bloques nativos `intentar` y `capturar` para el manejo seguro de errores en tiempo de ejecución.
- **Gestión de Módulos Moderna:** Nueva palabra reservada `importar` (se mantiene `usar` por compatibilidad hacia atrás).
- **Entrada Estándar:** Nueva función global `leer()` para recibir texto interactivo desde la terminal (se mantiene `ingresar()` como alias).
- **Control Manual de Memoria:** Nuevo método `.limpiar()` en colecciones (Listas y Diccionarios) para liberar referencias y memoria proactivamente (vital para rendimiento a 60 FPS en videojuegos).
- **Rendimiento Extremo (LTO):** Reestructuración interna para una compilación ultra-optimizada y preparada para despliegues a producción.
- **Todo lo de v2.8.1:** Lambdas, Listas por comprensión, y OOP con visibilidad estricta.

---

## 💡 ¿Por qué Águila?

Águila rompe la barrera del idioma sin sacrificar potencia. Es la fusión perfecta entre la **simplicidad de Python** y la **velocidad de Rust**.

*   **100% en Español:** Escribe `si`, `mientras`, `funcion`. Tu código habla tu idioma.
*   **Potencia Profesional:** No es un juguete. Es un lenguaje compilado capaz de ejecutar algoritmos complejos y aplicaciones reales.
*   **Puente Universal:** Al aprender la lógica y sintaxis con Águila, **dominar luego lenguajes en inglés** (como Python o JavaScript) será mucho más rápido y natural, ya que los conceptos son idénticos.
*   **Ecosistema Moderno:** Cuenta con su propio gestor de paquetes, extensión oficial para VS Code y herramientas de desarrollo de clase mundial.

---

## ♿ Accesibilidad: El Primer Lenguaje para Programadores con Discapacidad Visual

Águila se enorgullece de ser pionero en **Accesibilidad Inclusiva (A11Y)** desde el núcleo del compilador, pensando siempre en las personas ciegas o con baja visión:

1. **Lectura de Errores Optimizada:** A diferencia de lenguajes tradicionales que arrojan muros de texto técnico impronunciables, los mensajes de error de Águila están diseñados sintácticamente para que los **Lectores de Pantalla (NVDA, JAWS, VoiceOver)** los lean de forma humana, clara y directa.
2. **Terminal Interactiva (REPL) Amigable:** La consola de Águila no tiene ruido visual. Respeta los estándares de salto de línea y delimitadores para que el cursor del lector de pantalla se posicione exactamente donde el desarrollador ciego lo necesita.
3. **Manejo de Excepciones Táctil:** Con los nuevos bloques `intentar` y `capturar`, el programador ciego tiene el control absoluto de cómo su aplicación interactúa y reporta fallos, permitiéndole crear aplicaciones inclusivas para otros usuarios.

*Nuestro objetivo es que cualquier persona, sin importar su nivel de visión, pueda desarrollar sistemas backend avanzados y lógica computacional fluida en su propio idioma.*

---

## 🚀 Empezar es Fácil

### 1. Instala el Lenguaje
```bash
npm install -g aguila-lang
```

### 2. Instala la Extensión (Recomendado)
Para la mejor experiencia, instala la extensión oficial en **Visual Studio Code**.
*   🎨 Resaltado de sintaxis completo
*   ✨ Autocompletado inteligente
*   ⚡ Snippets de código

[**👉 Instalar Extensión desde Marketplace**](https://marketplace.visualstudio.com/items?itemName=aguila-lang.aguila-vscode)

### 🎥 Instalación y Demo

[![Instalación y Demo de Águila](https://img.youtube.com/vi/1-ud5QwsytQ/0.jpg)](https://www.youtube.com/watch?v=1-ud5QwsytQ)

---

## 📘 Tour de Sintaxis

Águila es expresivo y potente. Mira lo que puedes hacer:

### Variables y Tipos
```aguila
# Inferencia de tipos (Dinámico)
nombre = "Águila"
version = 2.8.0

# Tipado Estático (Opcional)
contador: Numero = 0
activo: Logico = verdadero
```

### Control de Flujo
```aguila
si edad >= 18 {
    imprime("Eres mayor de edad")
} sino {
    imprime("Eres menor")
}

# Bucles naturales
para i = 1 hasta 10 {
    imprime(a"Contando: {i}")
}

mientras activo {
    romper  # Salir del bucle
}
```

### Funciones
```aguila
funcion saludar(nombre) {
    retornar a"Hola, {nombre}!"
}

imprime(saludar("Mundo"))
```

### Estructuras de Datos
```aguila
# Listas
frutas = ["Manzana", "Banana", "Uva"]
frutas.agregar("Naranja")
frutas[0] = "Pera"

# Diccionarios
usuario = {
    "nombre": "Emerson",
    "rol": "Admin"
}
imprime(usuario["nombre"])
```

### Ciencia de Datos (¡Nuevo!)
Manipula datos y genera gráficas fácilmente:

```aguila
importar datos
importar graficas

# Cargar CSV y filtrar
df = datos.leer_csv("ventas.csv")
ventas_altas = df.filtrar(fila => fila["total"] > 1000)

# Generar Gráfica
histograma = graficas.Histograma(
    titulo: "Distribución de Ventas",
    datos: ventas_altas["total"]
)
histograma.guardar("ventas.png")
```

### Bots de Telegram y .env (¡Nuevos!)
Crea bots nativos con recarga en caliente de variables de entorno:

```aguila
importar env
importar telegram

# Carga variables desde el archivo .env automáticamente
gestor_env = nuevo env.GestorEnv()
gestor_env.configurar(".env")
TOKEN = gestor_env.obtener("TELEGRAM_TOKEN")

# Iniciar un bot es así de simple
mi_bot = nuevo telegram.MotorBot()
mi_bot.arrancar(TOKEN)
```

---

## 🆚 Comparativa: Python vs Águila

El mismo poder, en Español.

| Característica | Python | Águila |
| :--- | :--- | :--- |
| Definir función | `def suma(a, b):` | `funcion suma(a, b) {` |
| Condicional | `if x > 0:` | `si x > 0 {` |
| Bucle | `for i in range(10):` | `para i = 0 hasta 10 {` |
| Imprimir | `print("Hola")` | `imprime("Hola")` |
| Interpolación | `f"Hola {x}"` | `a"Hola {x}"` |

---

## 📚 Documentación y Recursos

*   🎓 **[Tutorial Paso a Paso](docs/tutorial.md):** Aprende desde cero con ejemplos.
*   📘 **[Manual de Referencia](docs/manual.md):** Documentación técnica completa.
*   🎲 **[Guía de Números Aleatorios (`azar`)](docs/AZAR.md):** Genera enteros, decimales, sorteos, barajados y distribuciones.
*   🐍 **[Guía para Pythonistas](docs/vs_python.md):** Migra tus conocimientos.

---

## 🌟 Desbloqueando el Potencial de Hispanoamérica

### El Problema
El talento es universal, pero las oportunidades no. En Hispanoamérica, tenemos millones de mentes brillantes, creativas y emprendedoras. Sin embargo, existe una barrera invisible que frena nuestro crecimiento tecnológico: **el idioma**.

Hoy, para aprender a programar, primero tienes que aprender inglés. Esto deja fuera a una inmensa mayoría de futuros innovadores.

### La Solución: Águila
Presentamos **Águila**, el primer lenguaje de programación de **grado profesional** diseñado nativamente en español.

No es un juguete educativo. Águila es una herramienta de ingeniería seria. Combina la facilidad de aprendizaje de Python con una arquitectura híbrida capaz de compilar a binario nativo de alto rendimiento.

### ¿Por qué Patrocinar?
Al apoyar a Águila, inviertes en la **infraestructura educativa del futuro de Hispanoamérica**.

1.  **Impacto Social Masivo:** Democratizamos el acceso a la economía digital para millones.
2.  **Soberanía Tecnológica:** Creamos herramientas hechas por nosotros, para nosotros.
3.  **Futuro Profesional:** La puerta de entrada para la próxima generación de desarrolladores.

### 📢 Únete a la Revolución Global

Buscamos aliados estratégicos para asegurar que Águila vuele alto y perdure:

*   **🏢 Empresas e Inversionistas Globales:** Tanto del mundo hispano como del mercado angloparlante. Apostar por Águila es invertir en el crecimiento de su propio alcance, desbloqueando el potencial de 500 millones de futuros desarrolladores.
*   **🌍 Comunidad Hispana:** Unamos fuerzas desde España hasta toda América Latina.
*   **👨‍💻 Profesionales y Mentores:** Su apoyo es vital para garantizar la sostenibilidad técnica y económica a largo plazo. No dejemos que esto sea solo un intento; hagámoslo el estándar.

Construyamos juntos un futuro tecnológico sin barreras.

📩 **Hablemos de negocios y futuro:** [xinayespinoza@gmail.com](mailto:xinayespinoza@gmail.com)

---

## 🔒 Estado del Proyecto

El núcleo de Águila se desarrolla actualmente en un repositorio **privado** para mantener un ciclo de desarrollo ágil y controlado.

**¡Águila es y siempre será 100% GRATIS para usar!**

Sin embargo, ¡queremos construir esto contigo!
*   **Futuro Open Source:** Tenemos planes de liberar el código gradualmente a medida que se estabilice.
*   **Feedback:** Tu opinión es vital. Si tienes sugerencias o encuentras problemas en las versiones publicadas, por favor abre un Issue.

---

### 📄 Licencia
MIT © [Emerson Espinoza](https://github.com/emersonxinay)
