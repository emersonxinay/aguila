# 🎲 Documentación del Módulo `azar`

El módulo `azar` permite generar números aleatorios, seleccionar elementos al azar, barajar listas y trabajar con distribuciones estadísticas en Águila.

Para usarlo, impórtalo al inicio de tu archivo:

```aguila
importar azar
```

---

## Referencia rápida

| Función | Qué hace | Ejemplo |
| :--- | :--- | :--- |
| `azar.entero(min, max)` | Entero aleatorio en `[min, max]` (ambos incluidos) | `azar.entero(1, 6)` → `4` |
| `azar.decimal()` | Decimal aleatorio en `[0.0, 1.0)` | `azar.decimal()` → `0.731...` |
| `azar.uniforme(a, b)` | Decimal aleatorio en `[a, b)` | `azar.uniforme(10, 20)` → `14.82...` |
| `azar.elegir(lista)` | Devuelve 1 elemento al azar (`nulo` si está vacía) | `azar.elegir(["a", "b"])` → `"b"` |
| `azar.muestra(lista, k)` | Nueva lista con `k` elementos **sin repetir** | `azar.muestra([1, 2, 3, 4], 2)` → `[3, 1]` |
| `azar.barajar(lista)` | Mezcla la lista **en su lugar** (modifica la original) | `azar.barajar(cartas)` → `cartas` queda `[3, 1, 4, 2]` |
| `azar.ponderado(items, pesos)` | Elige un elemento según probabilidades/pesos | `azar.ponderado(["A", "B"], [80, 20])` → `"A"` |
| `azar.normal(mu, sigma)` | Distribución normal (media `mu`, desv. `sigma`) | `azar.normal(100, 15)` → `108.42...` |
| `azar.exponencial(lambda)` | Distribución exponencial (tasa `lambda`) | `azar.exponencial(0.5)` → `1.38...` |
| `azar.semilla(n)` | Fija la semilla para resultados reproducibles | `azar.semilla(1234)` → `nulo` (fija la secuencia) |

> **Alternativa rápida:** si ya importaste `mate`, también tienes `mate.aleatorio()` para obtener un decimal en `[0.0, 1.0)`.

---

## Recetas comunes

### 1. Moneda, dado o probabilidad (sí/no)
```aguila
importar azar

# Moneda (50/50)
moneda = azar.elegir(["cara", "cruz"])

# Dado de 6 caras
dado = azar.entero(1, 6)

# Probabilidad del 30% (ej. golpe crítico)
es_critico = azar.decimal() < 0.30
```

### 2. Rifa o sorteo sin ganadores repetidos
```aguila
importar azar

participantes = ["Ana", "Luis", "Sofía", "Carlos", "Elena"]
ganadores = azar.muestra(participantes, 3)
imprimir("Ganadores:", ganadores)
```

### 3. Barajar un mazo o mezclar preguntas
```aguila
importar azar

preguntas = ["P1", "P2", "P3", "P4"]
azar.barajar(preguntas)
imprimir("Orden del examen:", preguntas)
```

### 4. Sistema de premios / loot por rareza
```aguila
importar azar

items = ["común", "poco común", "raro", "legendario"]
pesos = [60, 25, 12, 3]

premio = azar.ponderado(items, pesos)
imprimir("Obtuviste:", premio)
```

### 5. Generar un código o PIN aleatorio
```aguila
importar azar

caracteres = ["A", "B", "C", "D", "X", "Y", "Z", "1", "2", "3", "4", "9"]
codigo = ""

para i en rango(6) {
    codigo = codigo + azar.elegir(caracteres)
}
imprimir("Código:", codigo)
```

### 6. Color RGB o posición aleatoria (juegos / gráficos)
```aguila
importar azar

r = azar.entero(0, 255)
g = azar.entero(0, 255)
b = azar.entero(0, 255)

pos_x = azar.uniforme(0.0, 800.0)
pos_y = azar.uniforme(0.0, 600.0)
```

### 7. Datos realistas y simulaciones (estadística)
```aguila
importar azar

# Estatura realista (promedio 170 cm, desviación 8 cm)
estatura = azar.normal(170, 8)

# Tiempo entre llegadas de clientes (promedio 1 / 0.2 = 5 min)
minutos_espera = azar.exponencial(0.2)
```

### 8. Pruebas reproducibles (misma secuencia siempre)
```aguila
importar azar

# Úsalo solo en tests o depuración; quítalo para aleatoriedad real
azar.semilla(42)
imprimir(azar.entero(1, 100))
imprimir(azar.entero(1, 100))
```

---

## Notas importantes

- **`azar.entero(min, max)`** lanza error si `min > max`.
- **`azar.ponderado(items, pesos)`** requiere que ambas listas tengan la misma longitud, que todos los pesos sean `>= 0` y que la suma sea mayor que `0`.
- **`azar.barajar(lista)`** modifica la lista original y devuelve `nulo`; no asignes su retorno (`azar.barajar(lista)` en lugar de `lista = azar.barajar(lista)`).
- No llames a **`azar.semilla(...)`** si quieres resultados distintos en cada ejecución (por defecto Águila inicializa el generador con entropía del sistema).
