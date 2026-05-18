## Referencias y Recursos

* Las siguientes herramientas, tecnologías y recursos fueron utilizados como base para el desarrollo del sistema Nexus Guard, permitiendo la implementación de la arquitectura, seguridad y funcionalidades del proyecto.

## Tecnologías de Desarrollo
* **Node.js**
* Entorno de ejecución utilizado para construir el backend del sistema y ejecutar JavaScript fuera del navegador.
* **Express.js**
* Framework utilizado para la creación de la API REST, manejo de rutas y control de solicitudes HTTP.
* **JavaScript**
* Lenguaje principal utilizado tanto en frontend como en backend para la lógica del sistema.
* **HTML5**
* Utilizado para la estructura de las interfaces del sistema.
* **CSS3**
* Utilizado para el diseño visual, colores, layouts y responsividad del sistema.
  
---

## Seguridad y Autenticación
* **bcryptjs**
* Utilizada para el cifrado seguro de contraseñas de los usuarios.
* **JSON Web Tokens**
* Implementado para la gestión de sesiones seguras y control de acceso.
* **cors**
* Permite la comunicación entre el frontend y backend en diferentes puertos.

---

## Base de Datos

* **MySQL**
* Utilizado como motor principal de base de datos en la arquitectura del sistema.

---

## Control de Versiones y Desarrollo

* **Git**
* Utilizado para el seguimiento de cambios en el código fuente.
* **GitHub**
* Usado para almacenar el proyecto, colaboración del equipo y respaldo del código.
* **Visual Studio Code**
* Entorno principal de desarrollo utilizado por el equipo.

---

## Diseño y Prototipado
* **Figma**
* Utilizado para el diseño de prototipos y maquetación del sistema.

---

## Pruebas y Ejecución
* Google Chrome
* Mozilla Firefox
* Microsoft Edge

* Utilizados para pruebas de compatibilidad, rendimiento y visualización del sistema.

---

## Recursos de Consulta
* Documentación oficial de Node.js: https://nodejs.org/
* Documentación de Express.js: https://expressjs.com/
* Documentación de JWT: https://jwt.io/
* Documentación de MySQL: https://www.mysql.com/
* Documentación de PostgreSQL: https://www.postgresql.org/
* Documentación de Git: https://git-scm.com/


### Arquitectura del Sistema

## Descripción General

**Nexus Guard** implementa una arquitectura cliente-servidor en capas, diseñada para separar responsabilidades y facilitar el mantenimiento, la seguridad y la escalabilidad del sistema.

* La arquitectura se divide en tres capas principales:
---
## 1. Capa de Presentación (Frontend)

* La capa de presentación corresponde a la interfaz gráfica con la que interactúan los usuarios del sistema.

* Fue desarrollada utilizando:

* HTML5
* CSS3
* JavaScript puro

* Esta capa permite a los usuarios:

* Iniciar sesión
* Solicitar citas
* Gestionar registros
* Consultar información en tiempo real

* El frontend se ejecuta en el navegador y se comunica con el backend mediante peticiones HTTP utilizando `fetch()` y formato JSON.

## Funciones principales

* Interfaz responsiva
* Formularios dinámicos
* Dashboard con estadísticas
* Validación básica de datos
* Comunicación con API REST

---

## 2. Capa de Aplicación (Backend)

* La lógica del sistema se encuentra en un servidor desarrollado con:

* Node.js
* Express.js

* El backend procesa las solicitudes realizadas desde el frontend y controla:

* Autenticación de usuarios
* Gestión CRUD de citas
* Validación de información
* Generación de tokens JWT
* Seguridad y control de acceso
* Reglas de negocio

* El sistema implementa una API REST para conectar el frontend con la base de datos.

## Tecnologías utilizadas

* Express.js
* JWT (JSON Web Tokens)
* bcryptjs
* cors

## Funciones principales

* Inicio de sesión seguro
* Gestión de usuarios autorizados
* Administración de citas
* Protección de rutas
* Validación de sesiones
* Manejo de datos JSON

---

## 3. Capa de Datos (Base de Datos)

* La persistencia de la información se administra mediante una base de datos relacional utilizando:

* MySQL

* En esta capa se almacenan:

* Usuarios
* Citas
* Accesos
* Bitácoras
* Roles y permisos

* La base de datos utiliza claves primarias y foráneas para garantizar la integridad referencial y mantener la consistencia de los datos.

## Funciones principales

* Almacenamiento de información
* Consultas de datos
* Relación entre entidades
* Respaldo de registros
* Gestión de historial y bitácoras

<img width="840" height="341" alt="image" src="https://github.com/user-attachments/assets/b44fb5d2-dbd5-4452-bcc9-f27a3dac6d73" />
