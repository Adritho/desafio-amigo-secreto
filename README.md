# Challenge: Sorteo Amigo Secreto 🕵️‍♂️🎁

Este proyecto es una aplicación web simple desarrollada como parte del **Challenge de Lógica de Programación de Alura Latam y Oracle Next Education (ONE)**. El objetivo es crear una herramienta que permite ingresar una lista de nombres y sortear un único "amigo secreto" de forma aleatoria.

---

## ✅ Características Principales

-   **Adicionar participantes:** Ingresar nombres a una lista visible.
-   **Validar entradas:** El sistema evita que se agreguen nombres vacíos o duplicados.
-   **Visualizar la lista:** Los nombres ingresados se muestran en tiempo real.
-   **Sorteo aleatorio simple:** Al hacer clic en "Sortear Amigo", se selecciona **un único nombre** de la lista al azar y se muestra como resultado.
-   **Reiniciar el juego:** Limpiar la lista y los resultados para comenzar de nuevo.

---

## 🧠 Lógica Destacada: El Sorteo

El núcleo del sorteo es una simple pero efectiva selección aleatoria. La lógica funciona de la siguiente manera:

1.  **Se genera un índice aleatorio:** Se utiliza `Math.random()` para obtener un número aleatorio entre 0 y la cantidad total de amigos en la lista.
2.  **Se redondea el índice:** Con `Math.floor()`, se asegura que el número sea un entero válido que corresponda a una posición en la lista (un índice de array).
3.  **Se selecciona el nombre:** Se utiliza el índice aleatorio generado para acceder y obtener el nombre del amigo en esa posición específica de la lista.

Este método garantiza que cada participante tenga la misma probabilidad de ser seleccionado.

---

## 🚀 Cómo Ejecutar el Proyecto

1.  **Clona o descarga el repositorio.**
2.  **Abre el archivo `index.html` en tu navegador web.**
