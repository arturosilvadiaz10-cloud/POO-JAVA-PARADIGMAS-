# Composición

## 📌 Definición

La composición es una relación de tipo todo-parte fuerte en la que un objeto contiene a otros y controla completamente su creación y existencia.
Las partes no pueden existir de manera independiente sin el objeto principal.

---

## 🧠 Idea clave

La composición representa una relación fuerte donde los objetos dependen totalmente del contenedor.
Si el objeto principal deja de existir, sus componentes también.

---

## 📦 Clases del ejemplo

* **Habitacion:** representa una habitación con un nombre.
* **Casa:** contiene una lista de habitaciones y se encarga de crearlas y administrarlas.
* **Main:** clase principal donde se crea la casa y se agregan habitaciones.

---

## ▶️ Cómo ejecutar

1. Abrir la terminal en:

   ```
   src/main/java
   ```

2. Compilar:

   ```
   javac -encoding UTF-8 com/sena/composicion/src/*.java
   ```

3. Ejecutar:

   ```
   java com.sena.composicion.src.Main
   ```

---

## 🧪 Salida esperada

En la consola se debe mostrar algo similar a:

```id="0j2v8w"
Casa ubicada en: Calle 10 # 15-20
- Sala
- Cocina
- Habitación principal
```

---

## 🎯 Aprendizaje logrado

Con este ejemplo entendí que en la composición los objetos no existen por separado, sino que dependen completamente de otro objeto.
En este caso, las habitaciones son creadas y gestionadas por la casa, lo que representa una relación fuerte donde su existencia está directamente ligada al objeto principal.
