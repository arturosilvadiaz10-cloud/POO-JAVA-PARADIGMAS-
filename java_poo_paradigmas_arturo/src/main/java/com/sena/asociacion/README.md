# Asociación

## 📌 Definición

La asociación es una relación entre dos clases donde los objetos pueden interactuar entre sí, pero sin depender completamente uno del otro.
Cada objeto puede existir de manera independiente.

---

## 🧠 Idea clave

La asociación permite conectar objetos para que colaboren entre sí sin que exista una dependencia fuerte.
Esto hace que el diseño sea más flexible y fácil de modificar.

---

## 📦 Clases del ejemplo

* **Profesor:** representa a una persona que tiene un nombre.
* **Curso:** representa un curso que está relacionado con un profesor.
* **Main:** clase principal donde se crea el profesor y se asigna a un curso.

---

## ▶️ Cómo ejecutar

1. Abrir la terminal en:

   ```
   src/main/java
   ```

2. Compilar:

   ```
   javac -encoding UTF-8 com/sena/asociacion/src/*.java
   ```

3. Ejecutar:

   ```
   java com.sena.asociacion.src.Main
   ```

---

## 🧪 Salida esperada

En la consola se debe mostrar algo similar a:

```id="t9r4dy"
Curso: POO en Java
Profesor: Andrés Gómez
```

---

## 🎯 Aprendizaje logrado

Con este ejemplo entendí que dos clases pueden relacionarse sin depender completamente una de la otra.
La asociación permite que los objetos colaboren de forma flexible, ya que pueden existir y funcionar por separado.
