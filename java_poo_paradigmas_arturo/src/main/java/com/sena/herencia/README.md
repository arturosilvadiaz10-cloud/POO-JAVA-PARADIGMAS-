# Herencia

## 📌 Definición

La herencia es un principio de la Programación Orientada a Objetos que permite que una clase (hija) reutilice los atributos y métodos de otra clase (padre).
Esto facilita la creación de nuevas clases basadas en una ya existente, evitando duplicar código.

---

## 🧠 Idea clave

La herencia permite organizar el código en jerarquías y reutilizar funcionalidades comunes.
Cada clase hija puede agregar nuevas características o comportamientos sin modificar la clase padre.

---

## 📦 Clases del ejemplo

* **Empleado:** clase base que contiene los atributos `nombre` y `salario`, además del método `mostrarInformacion`.
* **Gerente:** clase hija que hereda de Empleado y agrega el atributo `area`.
* **Desarrollador:** clase hija que hereda de Empleado y agrega el atributo `lenguaje`.
* **Main:** clase principal donde se crean objetos y se muestran los datos.

---

## ▶️ Cómo ejecutar

1. Abrir la terminal en:

   ```
   src/main/java
   ```

2. Compilar:

   ```
   javac -encoding UTF-8 com/sena/herencia/src/*.java
   ```

3. Ejecutar:

   ```
   java com.sena.herencia.src.Main
   ```

---

## 🧪 Salida esperada

En la consola se debe mostrar algo similar a:

```id="hztkaf"
Nombre: María
Salario: 4500000.0
Área: Tecnología
-----
Nombre: Carlos
Salario: 3800000.0
Lenguaje principal: Java
```

---

## 🎯 Aprendizaje logrado

Con este ejemplo entendí que la herencia permite reutilizar código y evitar repetir atributos y métodos en varias clases.
Además, ayuda a organizar mejor el programa, ya que cada clase hija se enfoca solo en lo que la hace diferente, mientras comparte lo común con la clase padre.
