# Mi Primer App React - Actividad Programación III

## Informe breve

**¿Para qué sirve el archivo `package.json`?**

Es el archivo de configuración principal de un proyecto Node.js. En él se define el nombre y la versión del proyecto, las dependencias (librerías) que necesita para funcionar, y los scripts que se pueden ejecutar con `npm run <script>` (como `dev`, `build`, `preview`). Gracias a este archivo, cualquier otra persona puede clonar el proyecto y, ejecutando `npm install`, reconstruir automáticamente la carpeta `node_modules` con todas las dependencias necesarias, sin tener que subirlas al repositorio.

**¿Qué diferencia notaron entre ejecutar un archivo directamente con Node.js y levantar el servidor de React?**

Al ejecutar `node app.js` se corre un simple script de JavaScript: Node.js interpreta el archivo, lo ejecuta línea por línea y termina el proceso apenas finaliza (en este caso, mostrando un mensaje por consola y nada más). No hay navegador ni interfaz visual involucrada.

En cambio, al ejecutar `npm run dev` se levanta un servidor de desarrollo (Vite) que queda corriendo de forma continua, sirviendo la aplicación React en una dirección local (por ejemplo `http://localhost:5173`). Este servidor compila y transforma el código JSX a JavaScript que el navegador entiende, y además habilita el Hot Module Replacement (HMR), que actualiza la página automáticamente en el navegador cada vez que se guarda un cambio en el código, sin necesidad de recargar manualmente.