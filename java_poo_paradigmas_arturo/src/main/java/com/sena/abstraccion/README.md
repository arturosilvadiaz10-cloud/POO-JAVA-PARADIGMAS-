# Abstracción

## 📌 Definición

La abstracción es un principio de la Programación Orientada a Objetos que consiste en representar las características esenciales de un objeto, ocultando los detalles innecesarios.
En Java se implementa comúnmente mediante clases abstractas, las cuales definen comportamientos generales que luego son concretados en clases hijas.

---

## 🧠 Idea clave

La abstracción permite centrarse en lo importante de un objeto sin preocuparse inicialmente por su implementación.
Esto facilita el diseño del programa, ya que primero se define una idea general y luego se desarrollan los detalles específicos.

---

## 📦 Clases del ejemplo

* **Figura:** clase abstracta que define el método `calcularArea` y un método común `mostrarTipo`.
* **Circulo:** clase que hereda de Figura e implementa el cálculo del área de un círculo.
* **Rectangulo:** clase que hereda de Figura e implementa el cálculo del área de un rectángulo.
* **Main:** clase principal donde se crean objetos y se muestran los resultados.

---

## ▶️ Cómo ejecutar

1. Abrir la terminal en:

   ```
   src/main/java
   ```

2. Compilar:

   ```
   javac -encoding UTF-8 com/sena/abstraccion/src/*.java
   ```

3. Ejecutar:

   ```
   java com.sena.abstraccion.src.Main
   ```
   
---

## 🧪 Salida esperada

En la consola se debe mostrar algo similar a:

```id="7e2zgc"
Soy una figura geométrica.
Área del círculo: 78.53981633974483
Soy una figura geométrica.
Área del rectángulo: 24.0
```

---

## 🎯 Aprendizaje logrado

Con este ejemplo entendí que la abstracción permite definir una estructura general sin especificar todos los detalles desde el inicio.
Las clases hijas se encargan de implementar el comportamiento específico, lo que hace el código más organizado, reutilizable y fácil de mantener.
