# Encapsulación

## 📌 Definición

La encapsulación es un principio de la Programación Orientada a Objetos que consiste en proteger los datos internos de una clase, evitando que sean modificados directamente desde el exterior.
En su lugar, se utilizan métodos públicos (getters y setters) para acceder o modificar esos datos de forma controlada.

---

## 🧠 Idea clave

La encapsulación permite evitar errores y mantener el control sobre la información, ya que todas las modificaciones pasan por métodos que pueden validar los datos.
Esto ayuda a prevenir valores inválidos y mejora la seguridad del programa.

---

## 📦 Clases del ejemplo

* **CuentaBancaria:** se encarga de almacenar el titular y el saldo, además de controlar las operaciones de depósito y retiro.
* **Main:** clase principal donde se crea una cuenta bancaria y se prueban las operaciones.

---

## ▶️ Cómo ejecutar

1. Abrir la terminal en:

   ```
   src/main/java
   ```

2. Compilar:

   ```
   javac -encoding UTF-8 com/sena/encapsulacion/src/*.java
   ```

3. Ejecutar:

   ```
   java com.sena.encapsulacion.src.Main
   ```

---

## 🧪 Salida esperada

En la consola se debe mostrar algo similar a:

```
Titular: Laura
Saldo inicial: 500000
Depósito realizado correctamente.
Retiro realizado correctamente.
Saldo final: 540000
```

---

## 🎯 Aprendizaje logrado

Con este ejemplo entendí que los atributos de una clase no deben modificarse directamente, sino a través de métodos que controlen su uso.
La encapsulación permite centralizar la lógica dentro de la clase, asegurando que los datos se mantengan correctos y evitando modificaciones indebidas desde otras partes del programa.
