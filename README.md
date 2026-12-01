# Rick And Morty API

Esta página web sirve para consultar y mostrar de forma visual los personajes de **Rick and Morty** consumiendo datos en tiempo real desde la API pública de la serie (`https://rickandmortyapi.com/api/character`).

## ¿Para qué sirve?

- **Visualizar personajes fácilmente:** Permite ver de un vistazo los personajes que entrega la API con su nombre, imagen y estado (`status`), resaltando visualmente si el personaje está `"Alive"` o no.
- **Consultar información actualizada sin escribir datos a mano:** En lugar de crear tarjetas estáticas en HTML, la página pide los datos directamente al servicio externo y arma las tarjetas automáticamente cada vez que carga.
- **Practicar desarrollo frontend y consumo de APIs:** Sirve como proyecto de práctica para afianzar peticiones asíncronas (`fetch`, `async/await`), manejo de JSON, control de errores (`try/catch`) y manipulación del DOM (`createElement`, `querySelector`, `appendChild`).
- **Servir como base escalable:** Funciona como punto de partida limpio para sumar mejoras futuras, como estilos CSS, filtros por estado o nombre, paginación o vista de detalles de cada personaje.

## Paso a paso de cómo usarla

1. **Prepara los archivos del proyecto:** Asegúrate de tener `index.html` y `main.js` guardados dentro de la misma carpeta.
2. **Verifica la conexión a internet:** Como la página consulta una API externa en línea y carga las imágenes de los personajes desde la web, necesitas conexión a internet para que aparezcan los datos y las fotos.
3. **Abre la página en el navegador:**
   - Abre `index.html` directamente en tu navegador web, o
   - Ábrelo usando un servidor local (como **Live Server** en Visual Studio Code), que es la forma más recomendada al desarrollar proyectos web.
4. **Revisa las tarjetas generadas:** Al cargar la página, el script consulta la API automáticamente y va insertando cada tarjeta de personaje dentro del contenedor `.cards-container`.
5. **Revisa la consola si algo falla:** Si no cargan las tarjetas o hay algún problema de red o de respuesta de la API, abre las herramientas de desarrollador del navegador (`F12` o clic derecho -> *Inspeccionar* -> pestaña *Console*) para ver el detalle del error registrado por `console.error(error)`.
