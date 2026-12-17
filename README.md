# Servidor Web con Express.js

## Descripción
Proyecto básico desarrollado con **Node.js y Express.js**, que permite crear un servidor web local y gestionar rutas para mostrar diferentes páginas HTML.

## Funcionalidades
- Creación de un servidor web utilizando Express.js.
- Configuración del puerto 3000.
- Uso de `express.static()` para servir archivos estáticos desde la carpeta `public`.
- Gestión de rutas mediante `app.get()`.
- Envío de archivos HTML utilizando `res.sendFile()` y el módulo `path`.

## Tecnologías utilizadas
- JavaScript
- Node.js
- Express.js
- HTML

## Ejecución del proyecto

1. Instalar las dependencias:
   ```bash
   npm install express
   ```

2. Iniciar el servidor:
   ```bash
   node app.js
   ```

3. Abrir en el navegador:
   `http://localhost:3000`

## Objetivo
Practicar los fundamentos de Express.js, la creación de servidores, el manejo de rutas y la conexión entre el backend y archivos HTML.
