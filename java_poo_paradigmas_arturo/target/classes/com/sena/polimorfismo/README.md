# Polimorfismo

## 📌 Definición

El polimorfismo es un principio de la Programación Orientada a Objetos que permite usar una misma referencia para objetos de diferentes clases.
Aunque se invoque el mismo método, cada objeto ejecuta su propia implementación.

---

## 🧠 Idea clave

El polimorfismo permite crear código más flexible y reutilizable, ya que una misma operación puede comportarse de distintas maneras según el tipo real del objeto.

---

## 📦 Clases del ejemplo

* **Animal:** clase base que define el método `hacerSonido`.
* **Perro:** clase que hereda de Animal y sobrescribe el método para emitir un ladrido.
* **Gato:** clase que hereda de Animal y sobrescribe el método para emitir un maullido.
* **Main:** clase principal donde se crean los objetos y se ejecutan los métodos.

---

## ▶️ Cómo ejecutar

1. Abrir la terminal en:

   ```
   src/main/java
   ```

2. Compilar:

   ```
   javac -encoding UTF-8 com/sena/polimorfismo/src/*.java
   ```

3. Ejecutar:

   ```
   java com.sena.polimorfismo.src.Main
   ```

---

## 🧪 Salida esperada

En la consola se debe mostrar algo similar a:

```id="snnrwl"
El perro ladra.
El gato maúlla.
```

---

## 🎯 Aprendizaje logrado

Con este ejemplo entendí que diferentes objetos pueden responder de manera distinta a un mismo método, incluso si se manejan con el mismo tipo de referencia.
El polimorfismo permite escribir código más general, manteniendo la capacidad de que cada clase tenga su propio comportamiento específico.
