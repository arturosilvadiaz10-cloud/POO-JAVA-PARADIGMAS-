# Agregación

## 📌 Definición

La agregación es una relación de tipo todo-parte en la que un objeto contiene a otros, pero estos pueden existir de manera independiente.
Es una relación débil, ya que los objetos no dependen completamente del contenedor.

---

## 🧠 Idea clave

La agregación permite agrupar objetos sin que pierdan su independencia.
Esto facilita reutilizar los mismos objetos en diferentes contextos sin necesidad de crearlos nuevamente.

---

## 📦 Clases del ejemplo

* **Jugador:** representa a un jugador con su nombre.
* **Equipo:** contiene una lista de jugadores y permite agregarlos y mostrarlos.
* **Main:** clase principal donde se crean los jugadores y se agregan al equipo.

---

## ▶️ Cómo ejecutar

1. Abrir la terminal en:

   ```
   src/main/java
   ```

2. Compilar:

   ```
   javac -encoding UTF-8 com/sena/agregacion/src/*.java
   ```

3. Ejecutar:

   ```
   java com.sena.agregacion.src.Main
   ```
   
---

## 🧪 Salida esperada

En la consola se debe mostrar algo similar a:

```id="qowx4y"
Equipo: Tigres
- Luis
- Pedro
```

---

## 🎯 Aprendizaje logrado

Con este ejemplo entendí que los objetos pueden formar parte de una estructura sin depender completamente de ella.
En este caso, los jugadores existen por separado y luego se agrupan en un equipo, lo que representa claramente la relación de agregación.
