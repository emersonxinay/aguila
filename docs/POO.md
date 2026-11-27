# 🧱 Programación Orientada a Objetos (POO) en Águila

La Programación Orientada a Objetos te permite modelar cualquier cosa del mundo real —usuarios, cuentas bancarias, productos, personajes de videojuegos, sensores o bots— agrupando **datos (atributos)** y **acciones (métodos)** dentro de **clases**.

---

## Referencia rápida

| Concepto | Sintaxis en Águila | Qué hace |
| :--- | :--- | :--- |
| **Definir clase** | `clase Persona { ... }` | Crea un molde/tipo de dato |
| **Constructor** | `fn iniciar(a, b) { ... }` | Se ejecuta automáticamente al crear el objeto |
| **Autorreferencia** | `este` (también `yo`) | Apunta a la instancia actual |
| **Crear objeto** | `nuevo Persona("Ana")` o `Persona("Ana")` | Crea una instancia en memoria |
| **Público** | `publico x = 0` (por defecto) | Accesible desde cualquier parte |
| **Protegido** | `protegido x = 0` | Accesible en la clase y sus clases hijas |
| **Privado** | `privado x = 0` | Accesible solo dentro de la misma clase |
| **Herencia** | `clase Hija(Padre) { ... }` | Hereda atributos y métodos de la clase padre |
| **Llamar al padre** | `super.iniciar(...)` / `super.metodo()` | Ejecuta el constructor o método del padre |
| **Errores y contratos** | `lanzar "msg"` / `intentar { } capturar Error como e { }` | Valida reglas de negocio y contratos |

---

## 1. Tu primera clase en 10 segundos

```aguila
clase Mascota {
    fn iniciar(nombre, especie, edad) {
        este.nombre = nombre
        este.especie = especie
        este.edad = edad
    }

    fn presentarse() {
        imprimir("Hola, soy", este.nombre, "un", este.especie, "de", este.edad, "años")
    }
}

# Puedes crear objetos con o sin la palabra 'nuevo'
gato = nuevo Mascota("Michi", "gato", 2)
perro = Mascota("Firulais", "perro", 4)

gato.presentarse()
perro.presentarse()
```

---

## 2. Estado y comportamiento (métodos)

Los métodos usan `este` para leer o actualizar el estado interno del objeto:

```aguila
clase Contador {
    fn iniciar(inicio) {
        este.valor = inicio
    }

    fn incrementar(paso) {
        este.valor = este.valor + paso
    }

    fn reiniciar() {
        este.valor = 0
    }
}

c = nuevo Contador(10)
c.incrementar(5)
imprimir("Valor actual:", c.valor) # 15
```

---

## 3. Encapsulamiento (`publico`, `protegido`, `privado`)

Evita que código externo modifique datos sensibles directamente:

```aguila
clase Billetera {
    publico titular = ""
    privado saldo = 0

    fn iniciar(titular, inicial) {
        este.titular = titular
        este.saldo = inicial
    }

    fn depositar(monto) {
        si monto <= 0 {
            lanzar "El monto debe ser mayor a 0"
        }
        este.saldo = este.saldo + monto
    }

    fn ver_saldo() {
        retornar este.saldo
    }
}

b = nuevo Billetera("Emerson", 300)
b.depositar(150)
imprimir(b.titular, "tiene $", b.ver_saldo())

# Acceder a b.saldo desde fuera bloquea la ejecución:
# Error de ejecución: Propiedad o método 'saldo' es privado
```

---

## 4. Herencia y `super`

Modela relaciones **"ES UN"** reutilizando lógica de la clase padre. Cuando una subclase necesita acceder directamente a un atributo del padre, decláralo como **`protegido`**:

```aguila
clase Cuenta {
    protegido saldo = 0

    fn iniciar(inicial) {
        este.saldo = inicial
    }

    fn ver_saldo() {
        retornar este.saldo
    }
}

clase CuentaAhorro(Cuenta) {
    fn iniciar(inicial, tasa) {
        super.iniciar(inicial)
        este.tasa = tasa
    }

    fn aplicar_interes() {
        este.saldo = este.saldo + (este.saldo * este.tasa)
    }
}

ahorro = nuevo CuentaAhorro(1000, 0.10)
ahorro.aplicar_interes()
imprimir("Saldo con interés:", ahorro.ver_saldo()) # 1100
```

---

## 5. Polimorfismo y contratos (interfaces)

Múltiples clases comparten el mismo método pero cada una se comporta a su manera:

```aguila
clase Notificador {
    fn enviar(mensaje) {
        lanzar "Debes implementar enviar() en la subclase"
    }
}

clase Email(Notificador) {
    fn enviar(mensaje) { imprimir("📧 Email:", mensaje) }
}

clase WhatsApp(Notificador) {
    fn enviar(mensaje) { imprimir("💬 WhatsApp:", mensaje) }
}

clase SMS(Notificador) {
    fn enviar(mensaje) { imprimir("📱 SMS:", mensaje) }
}

canales = [nuevo Email(), nuevo WhatsApp(), nuevo SMS()]

para canal en canales {
    canal.enviar("Tu código de acceso es 4829")
}
```

---

## 6. Composición e inyección de dependencias

Modela relaciones **"TIENE UN"** para combinar piezas intercambiables sin herencias rígidas:

```aguila
clase MotorElectrico {
    fn arrancar() { retornar "Silencio total... 100% eléctrico ⚡" }
}

clase MotorGasolina {
    fn arrancar() { retornar "Vroom V8 🔥" }
}

clase Auto {
    fn iniciar(modelo, motor) {
        este.modelo = modelo
        este.motor = motor
    }

    fn encender() {
        imprimir(este.modelo, "->", este.motor.arrancar())
    }
}

tesla = nuevo Auto("Model 3", nuevo MotorElectrico())
mustang = nuevo Auto("Mustang GT", nuevo MotorGasolina())
tesla.encender()
mustang.encender()
```

---

## ¿Qué puedes construir con POO en Águila?

### 1. Encadenamiento de métodos (*Builder / Fluent API*)
Retorna `este` en cada método para construir expresiones limpias:

```aguila
clase Consulta {
    fn iniciar(tabla) {
        este.tabla = tabla
        este.limite = 10
        este.filtro = ""
    }

    fn donde(condicion) {
        este.filtro = condicion
        retornar este
    }

    fn limitar(n) {
        este.limite = n
        retornar este
    }

    fn construir() {
        retornar "SELECT * FROM " + este.tabla + " WHERE " + este.filtro + " LIMIT " + texto(este.limite)
    }
}

sql = nuevo Consulta("usuarios").donde("activo = 1").limitar(5).construir()
imprimir(sql)
```

### 2. Sistemas de negocio (Carrito, Inventario, Banco, CRUD)
```aguila
clase Producto {
    fn iniciar(nombre, precio) {
        este.nombre = nombre
        este.precio = precio
    }
}

clase Carrito {
    fn iniciar() {
        este.items = []
    }

    fn agregar(producto) {
        este.items.agregar(producto)
    }

    fn total() {
        suma = 0
        para p en este.items {
            suma = suma + p.precio
        }
        retornar suma
    }
}

carrito = nuevo Carrito()
carrito.agregar(nuevo Producto("Teclado", 45))
carrito.agregar(nuevo Producto("Mouse", 25))
imprimir("Total a pagar: $", carrito.total()) # 70
```

### 3. Patrón Estrategia (*Strategy*) — Descuentos, Pagos o IA
```aguila
clase SinDescuento {
    fn calcular(total) { retornar total }
}

clase DescuentoVIP {
    fn calcular(total) { retornar total * 0.80 }
}

clase Caja {
    fn iniciar(estrategia) {
        este.estrategia = estrategia
    }

    fn cobrar(monto) {
        retornar este.estrategia.calcular(monto)
    }
}

caja_vip = nuevo Caja(nuevo DescuentoVIP())
imprimir("Total VIP: $", caja_vip.cobrar(100)) # 80
```

### 4. Videojuegos y simulaciones (POO + módulo `azar`)
```aguila
importar azar

clase Guerrero {
    fn iniciar(nombre, vida, ataque_min, ataque_max) {
        este.nombre = nombre
        este.vida = vida
        este.ataque_min = ataque_min
        este.ataque_max = ataque_max
    }

    fn atacar(objetivo) {
        dano = azar.entero(este.ataque_min, este.ataque_max)
        objetivo.vida = objetivo.vida - dano
        imprimir(este.nombre, "golpea a", objetivo.nombre, "por", dano, "de daño!")
    }

    fn esta_vivo() {
        retornar este.vida > 0
    }
}

heroe = nuevo Guerrero("Águila", 100, 12, 25)
jefe = nuevo Guerrero("Dragón", 120, 10, 20)

heroe.atacar(jefe)
jefe.atacar(heroe)
```

### 5. Validaciones seguras con `intentar ... capturar`
```aguila
clase Stock {
    fn iniciar(cantidad) {
        este.cantidad = cantidad
    }

    fn retirar(n) {
        si n > este.cantidad {
            lanzar "Stock insuficiente"
        }
        este.cantidad = este.cantidad - n
    }
}

s = nuevo Stock(5)
intentar {
    s.retirar(10)
} capturar Error como e {
    imprimir("Error controlado:", e)
}
```

---

## Equivalencias rápidas (Águila vs Python vs Java/JS)

| Característica | 🦅 Águila | 🐍 Python | ☕ Java / JS |
| :--- | :--- | :--- | :--- |
| Clase | `clase Auto { }` | `class Auto:` | `class Auto { }` |
| Constructor | `fn iniciar(...)` | `def __init__(self, ...)` | `constructor(...)` / `Auto(...)` |
| Instancia actual | `este` / `yo` | `self` | `this` |
| Instanciar | `nuevo Auto()` o `Auto()` | `Auto()` | `new Auto()` |
| Herencia | `clase Moto(Auto)` | `class Moto(Auto):` | `class Moto extends Auto` |
| Padre | `super.metodo()` | `super().metodo()` | `super.metodo()` |
| Visibilidad | `publico`, `protegido`, `privado` | `_var`, `__var` | `public`, `protected`, `private` |
| Excepciones | `intentar { } capturar Error como e { }` | `try: ... except Exception as e:` | `try { } catch (e) { }` |

---

## Notas importantes

- Usa **`privado`** para datos exclusivos de la clase actual, y **`protegido`** si las clases hijas también necesitan leerlos o modificarlos.
- Para recorrer listas de objetos se usa `para item en lista { ... }`.
- Para capturar la variable de error usa `capturar Error como e { ... }` (o `capturar { ... }` si no necesitas la variable).
