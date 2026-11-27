# 🛡️ Manejo de Errores y Excepciones en Águila

El manejo de errores evita que tu programa se detenga abruptamente cuando ocurre un fallo imprevisto (división entre cero, datos inválidos, fallos de red o reglas de negocio incumplidas).

---

## Referencia rápida

| Estructura | Sintaxis en Águila | Para qué sirve |
| :--- | :--- | :--- |
| **Proteger código** | `intentar { ... }` | Envuelve código que puede fallar |
| **Captura simple** | `capturar { ... }` | Atrapa cualquier error sin usar variable |
| **Captura con variable** | `capturar Error como e { ... }` | Atrapa el error y lo guarda en `e` |
| **Cierre garantizado** | `finalmente { ... }` | Se ejecuta **siempre** (falle o no) |
| **Provocar error** | `lanzar "mensaje"` | Lanza una excepción (texto, diccionario u objeto) |

---

## 1. `intentar` y `capturar` (básico)

Si algo falla dentro de `intentar`, el programa salta a `capturar` y sigue funcionando normalmente:

```aguila
intentar {
    resultado = 10 / 0
    imprimir("Resultado:", resultado)
} capturar {
    imprimir("⚠️ No se puede dividir entre cero, pero el programa sigue vivo.")
}

imprimir("✅ El programa continúa normalmente.")
```

---

## 2. Inspeccionar el error (`capturar Error como e`)

Usa `capturar Error como e` para leer el mensaje o los datos del error:

```aguila
intentar {
    lanzar "El archivo de configuración está dañado"
} capturar Error como e {
    imprimir("🚨 Error capturado:", e)
}
```

---

## 3. Limpieza segura con `finalmente`

El bloque `finalmente` se ejecuta **siempre**, ideal para cerrar conexiones, archivos o sesiones:

```aguila
conexion_abierta = verdadero

intentar {
    imprimir("1. Consultando servidor...")
    lanzar "Tiempo de espera agotado"
} capturar Error como err {
    imprimir("2. Error manejado:", err)
} finalmente {
    conexion_abierta = falso
    imprimir("3. Conexión cerrada de forma segura:", conexion_abierta)
}
```

---

## 4. Lanzar errores estructurados (diccionarios y clases)

No estás limitado a lanzar textos: puedes lanzar **diccionarios** o **instancias de clases** con código, módulo y detalles.

### Con diccionario
```aguila
intentar {
    lanzar {
        "codigo": 404,
        "modulo": "Usuarios",
        "mensaje": "Usuario no encontrado"
    }
} capturar Error como err {
    imprimir("Error", err["codigo"], "en", err["modulo"], ":", err["mensaje"])
}
```

### Con clase personalizada (POO + Excepciones)
```aguila
clase ErrorStock {
    fn iniciar(codigo, mensaje) {
        este.codigo = codigo
        este.mensaje = mensaje
    }

    fn detalle() {
        retornar "[" + este.codigo + "] " + este.mensaje
    }
}

funcion comprar(stock, cantidad) {
    si cantidad > stock {
        lanzar nuevo ErrorStock("ERR_STOCK", "No hay suficientes unidades")
    }
    retornar stock - cantidad
}

intentar {
    comprar(3, 10)
} capturar Error como err {
    imprimir("Alerta:", err.detalle())
}
```

---

## 5. Propagación y re-lanzamiento (`rethrow`)

Si una función lanza un error y no lo atrapa, el error sube automáticamente por la pila de llamadas hasta el primer `intentar / capturar`:

```aguila
funcion nivel_base() {
    lanzar "Fallo crítico en base de datos"
}

funcion servicio() {
    intentar {
        nivel_base()
    } capturar Error como err {
        imprimir("[Log interno]:", err)
        lanzar err # Re-lanza el error a la capa superior
    }
}

intentar {
    servicio()
} capturar Error como err_final {
    imprimir("Capturado en la capa principal:", err_final)
}
```

---

## Patrones útiles para proyectos reales

### 1. Reintentos con respaldo (*Retry + Fallback*)
```aguila
funcion conectar_con_reintentos(max_intentos) {
    intento = 1

    mientras intento <= max_intentos {
        intentar {
            imprimir("Intentando conectar (#", intento, ")...")
            si intento < 3 {
                lanzar "Red inestable"
            }
            retornar "CONECTADO"
        } capturar Error como e {
            imprimir("Falló:", e)
            intento = intento + 1
        }
    }

    retornar "MODO_OFFLINE_CACHE"
}

imprimir("Estado:", conectar_con_reintentos(3))
```

### 2. Patrón Resultado (sin excepciones para validaciones frecuentes)
```aguila
funcion buscar_usuario(id) {
    si id <= 0 {
        retornar {"exito": falso, "error": "ID inválido", "datos": nulo}
    }
    retornar {"exito": verdadero, "error": nulo, "datos": {"id": id, "nombre": "Ana"}}
}

res = buscar_usuario(-1)
si no res["exito"] {
    imprimir("Aviso:", res["error"])
}
```

---

## Equivalencias rápidas (Águila vs Python vs JavaScript / Java)

| Mecanismo | 🦅 Águila | 🐍 Python | 🟨 JavaScript / ☕ Java |
| :--- | :--- | :--- | :--- |
| **Zona protegida** | `intentar { }` | `try:` | `try { }` |
| **Captura simple** | `capturar { }` | `except:` | `catch { }` |
| **Captura con variable** | `capturar Error como e { }` | `except Exception as e:` | `catch (e) { }` |
| **Bloque de cierre** | `finalmente { }` | `finally:` | `finally { }` |
| **Lanzar excepción** | `lanzar ...` | `raise ...` | `throw ...` |

---

## Notas importantes

- Para acceder a la variable del error usa siempre **`capturar Error como e { ... }`** (sin paréntesis).
- Si no necesitas inspeccionar el error, puedes escribir simplemente **`capturar { ... }`**.
- Puedes lanzar cualquier valor con `lanzar`: texto, número, diccionario o instancia de una clase.
