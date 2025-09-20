# Challenge: Sorteo Amigo Secreto 🕵️‍♂️🎁

Este proyecto es una aplicación web simple desarrollada como parte del **Challenge de Lógica de Programación de Alura Latam y Oracle Next Education (ONE)**. 
El objetivo principal es poner en práctica conceptos fundamentales de la programación a través de la creación de una herramienta para sortear el tradicional
juego del "Amigo Secreto".



## ✅ Características Principales

La aplicación permite a los usuarios:

-   **Añadir participantes:** Ingresar los nombres de los amigos que participarán en el sorteo.
-   **Validar entradas:** El sistema evita que se agreguen nombres vacíos o duplicados a la lista.
-   **Realizar el sorteo:** Con un solo clic, se realiza un sorteo aleatorio y justo para asignar a quién le regala cada participante.
-   **Hacer que el juego "sea divertido" / tenga sentido:** Un juego de amigo secreto de 0 ni de 1 ni de 2 tiene mucho sentido, el mínimo para este juego ha sido fijado en 4.
-   **La Idea es generar un listado aleartorio de amigos secreto** Para que funcionara el sorteo una persona fuera del sorteo debiese ver los números.
-   **Reiniciar el juego:** Limpiar la lista y los resultados para comenzar un nuevo sorteo.

---

## 🛠️ Tecnologías Utilizadas

Este proyecto se construyó a partir de los archivos entregado por el programa de ONE, solo es necesario tener un navegador web para visualizar.

-   **HTML5:** Para la estructura y el contenido semántico de la página.
-   **CSS3:** Para el diseño, la personalización de estilos.
-   **JavaScript:** Para toda la lógica de la aplicación, validaciones y el algoritmo de sorteo.

---

## 🧠 Lógica Destacada: El Sorteo

El núcleo del sorteo se basa en el **Algoritmo de Fisher-Yates**, un método que garantiza una mezcla completamente aleatoria y equitativa de los participantes.
Esto asegura que cada posible combinación de resultados tenga la misma probabilidad de ocurrir, haciendo el sorteo justo.

Una vez mezclada la lista, se asigna el amigo secreto de forma circular: la persona en la posición `i` le regala a la persona en la posición `i+1`,
y el último participante de la lista le regala al primero.

---

## 🚀 Cómo Ejecutar el Proyecto

No necesitas instalar nada complicado. Sigue estos simples pasos:

1.  **Clona o descarga el repositorio:**
   
2.  **Abre el archivo `index.html` en tu navegador web** preferido.

¡Y listo! La aplicación estará funcionando localmente en tu máquina.
