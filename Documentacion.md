# 🎉 **IEEE 830 - Especificación de Requisitos de Software (ERS)** 🎉

👉**[VER DOCUMENTO ORIGINAL](https://docs.google.com/document/d/181asPgRty5E_zeGLfXPsfp_R_RInSES4/edit?usp=sharing&ouid=101065391696446254315&rtpof=true&sd=true)**👈

## 📄 1. Información del Documento

- **Título:** ANIMATI APP
- **Fecha:** 2024
- **Revisión:** 1.0.0
- **Autores:** Equipo AnimatiWA
- **Verificado por:** Equipo de Pruebas Animati

---

## 🌟 2. Introducción

### 🎯 2.1 Propósito
El propósito de **Animati App** es brindar a los usuarios una plataforma digital eficiente para la compra de productos personalizados. La aplicación busca mejorar la experiencia de compra en línea ofreciendo una variedad de artículos creativos y únicos que satisfacen las necesidades y gustos específicos de los clientes.

### 🌍 2.2 Alcance
El proyecto incluye el desarrollo de una aplicación móvil que permita a los usuarios:
- 🔐 Registrarse e iniciar sesión.
- 🔍 Navegar y buscar productos personalizados.
- 🛒 Añadir productos a un carrito de compras.
- 💳 Realizar el proceso de pago de manera segura.
- 🗂 Acceder a su historial de compras.
- 👤 Gestionar su perfil de usuario.

La aplicación estará disponible para dispositivos Android y contará con una interfaz intuitiva diseñada para ofrecer una experiencia de usuario óptima.

---

## 🛠️ 3. Descripción General

### 📦 3.1 Perspectiva del Producto
**Animati App** se enmarca dentro de la tendencia creciente del comercio electrónico y la personalización de productos. Su diseño y funcionalidad están orientados a facilitar la compra de artículos únicos y personalizados, brindando a los usuarios una plataforma moderna y confiable para realizar sus adquisiciones.

### 👥 3.2 Características de los Usuarios
**Administrador**
- **Formación:** Manejo de herramientas informáticas.
- **Actividades:** Control y manejo del sistema en general.

**Visitante**
- **Formación:** Manejo de entornos App.
- **Actividades:** Observa e indaga información sobre productos y servicios disponibles, y compras que puede realizar en la tienda virtual de papelería.

### 🚧 3.3 Restricciones
- 🛠️ La aplicación debe ser compatible con la versión estable actual de Android.
- 🔒 La seguridad de los datos de los usuarios es prioritaria, por lo que se implementarán medidas de encriptación para proteger la información personal y las transacciones.
- ⏳ El proyecto deberá completarse dentro del cronograma establecido por el ISPC.

---

## ✅ 4. Requisitos Específicos

### 📌 4.1 Requisitos Funcionales
- **Registro e inicio de sesión:** El usuario debe poder registrarse con un correo electrónico y contraseña, y poder iniciar sesión de manera segura.
- **Navegación de productos:** La aplicación debe permitir la visualización y búsqueda de productos con opciones de filtrado.
- **Carrito de compras:** El usuario debe poder añadir productos a su carrito, revisar los artículos seleccionados y proceder al pago.
- **Proceso de pago:** Se debe integrar una pasarela de pago segura para procesar las compras.
- **Historial de compras:** Los usuarios deben poder acceder a un historial de todas sus compras realizadas.
- **Gestión de perfil:** Los usuarios deben poder editar su perfil para mantener su información actualizada.

---

## 📅 5. Product Backlog

### 📝 5.1 Historias de Usuario

- **#US1:** Registro de Usuarios: Como usuario, quiero poder registrarme en la aplicación para acceder a las funciones de compra.
- **#US2:** Inicio de Sesión: Como usuario registrado, quiero poder iniciar sesión en la aplicación para acceder a mi cuenta.
- **#US3:** Recuperación de Contraseña: Como usuario, quiero poder recuperar mi contraseña en caso de olvidarla para seguir usando mi cuenta.
- **#US4:** Navegación por Productos: Como usuario, quiero poder navegar y buscar productos en la tienda para encontrar lo que deseo comprar.
- **#US5:** Detalle de Producto: Como usuario, quiero poder ver los detalles de un producto para tomar una decisión de compra informada.
- **#US6:** Añadir Producto al Carrito: Como usuario, quiero poder añadir productos a un carrito de compras para comprarlos más tarde.
- **#US7:** Visualizar Carrito de Compras: Como usuario, quiero poder ver los productos en mi carrito de compras para revisarlos antes de hacer una compra.
- **#US8:** Proceso de Pago: Como usuario, quiero poder realizar el pago de los productos en mi carrito para completar mi compra.
- **#US9:** Historial de Compras: Como usuario, quiero poder ver mi historial de compras para revisar las transacciones anteriores.
- **#US10:** Gestión de Perfil de Usuario: Como usuario, quiero poder editar mi perfil para mantener mi información actualizada.
- **#US11:** Como desarrollador, quiero que el back-end previamente utilizado en el proyecto web se pueda usar en la aplicación móvil.


### 🛠️ 5.2 Tareas (Tasks)

- **#TK1:** Registro de Usuario
  - **TK1.1:** Diseñar la interfaz de registro de usuario.
  - **TK1.2:** Implementar la funcionalidad de registro con validación de datos.
  - **TK1.3:** Conectar la pantalla de registro con la base de datos.
  - **TK1.4:** Implementar notificaciones de error en caso de fallos de registro.
  
- **#TK2:** Inicio de Sesión
  - **TK2.1:** Diseñar la interfaz de inicio de sesión.
  - **TK2.2:** Implementar la funcionalidad de inicio de sesión.
  - **TK2.3:** Integrar el inicio de sesión con la base de datos.
  - **TK2.4:** Implementar el manejo de sesiones y cookies.

- **#TK3:** Recuperación de Contraseña
  - **TK3.1:** Diseñar la interfaz de recuperación de contraseña.
  - **TK3.2:** Implementar la funcionalidad de recuperación de contraseña.
  - **TK3.3:** Configurar el envío de correos electrónicos de recuperación.
  - **TK3.4:** Implementar la validación del token de recuperación.

- **#TK4:** Navegación por Productos
  - **TK4.1:** Diseñar la interfaz de listado de productos.
  - **TK4.2:** Implementar la funcionalidad de búsqueda y filtrado.
  - **TK4.3:** Integrar la pantalla de productos con la base de datos.
  - **TK4.4:** Implementar la paginación para la lista de productos.

- **#TK5:** Detalle de Producto
  - **TK5.1:** Diseñar la interfaz de detalle de producto.
  - **TK5.2:** Implementar la funcionalidad de visualización de detalles.
  - **TK5.3:** Conectar la pantalla de detalles con la base de datos.
  - **TK5.4:** Implementar la sección de opiniones de usuarios.

- **#TK6:** Añadir Producto al Carrito
  - **TK6.1:** Diseñar la interfaz de carrito de compras.
  - **TK6.2:** Implementar la funcionalidad de añadir productos al carrito.
  - **TK6.3:** Conectar el carrito con la base de datos para almacenar los productos añadidos.
  - **TK6.4:** Implementar notificaciones de confirmación de adición al carrito.

- **#TK7:** Visualizar Carrito de Compras
  - **TK7.1:** Diseñar la interfaz de visualización del carrito.
  - **TK7.2:** Implementar la funcionalidad de modificación y eliminación de productos en el carrito.
  - **TK7.3:** Integrar la pantalla del carrito con la base de datos.
  - **TK7.4:** Implementar el cálculo automático del total de la compra.

- **#TK8:** Proceso de Pago
  - **TK8.1:** Diseñar la interfaz del proceso de pago.
  - **TK8.2:** Implementar la funcionalidad de selección de método de pago.
  - **TK8.3:** Integrar el proceso de pago con la API de un proveedor de pagos.
  - **TK8.4:** Implementar la confirmación y notificación de compra exitosa.

- **#TK9:** Historial de Compras
  - **TK9.1:** Diseñar la interfaz del historial de compras.
  - **TK9.2:** Implementar la funcionalidad de visualización del historial.
  - **TK9.3:** Conectar el historial con la base de datos para mostrar las compras anteriores.
  - **TK9.4:** Implementar filtros de búsqueda en el historial.

- **#TK10:** Gestión de Perfil de Usuario
  - **TK10.1:** Diseñar la interfaz de edición de perfil.
  - **TK10.2:** Implementar la funcionalidad de actualización de datos del perfil.
  - **TK10.3:** Integrar la edición de perfil con la base de datos.
  - **TK10.4:** Implementar la validación de datos y notificaciones de éxito o error.

- **#TK11:** Identificar y documentar los roles de Scrum Master y del equipo de desarrollo en el Wiki del proyecto.

- **#TK12:** Configurar el proyecto Kanban en GitHub.

- **#TK13:** Crear y agregar Issues en GitHub para cada Historia de Usuario.

- **#TK14:** Documentar el proyecto según el estándar IEEE 830, incluyendo requisitos adicionales.

- **#TK15:** Revisar y alinear el contenido y la disposición de la tienda con el nuevo desarrollo de e-commerce.

- **#TK16:** Establecer la estructura del Wiki en GitHub y registrar las ceremonias Scrum.

- **#TK17:** Crear Milestones en GitHub para los Sprints con fechas de inicio y fin.

- **#TK18:** Implementar y mantener el tablero Kanban con las columnas: To Do, In Progress, Testing, Testing Passed, Done.

### #TK19: Revisión del Back-End Antiguo
- **TK19.1:** Configurar el back-end antiguo para que se ejecute correctamente, incluida la creación de un entorno virtual para Django.
- **TK19.2:** Analizar los modelos, vistas y serializers preexistentes para definir el uso de cada endpoint del back-end.
- **TK19.3:** Hacer las correcciones necesarias para que los endpoints funcionen correctamente y mantengan un formato estandarizado.
- **TK19.4:** Testear los endpoints para comprobar su funcionamiento y verificar el formato de la petición que reciben y la información que devuelven.

### #TK20: Diseño del Proyecto en Figma
- **TK20.1:** Crear el diseño inicial de la aplicación en Figma.
- **TK20.2:** Definir el estilo visual general (colores, tipografías, iconos).
- **TK20.3:** Diseñar las pantallas principales de la aplicación (Inicio, Registro, Contacto, etc.).
- **TK20.4:** Compartir los enlaces y especificaciones del diseño con el equipo de desarrollo.


---

## 🚀 **¡Gracias por leer!** 🚀

Para más detalles y actualizaciones sobre el proyecto **Animati App**, no dudes en visitar el [Documento Original](https://docs.google.com/document/d/181asPgRty5E_zeGLfXPsfp_R_RInSES4/edit?usp=sharing&ouid=101065391696446254315&rtpof=true&sd=true). ¡Esperamos que disfrutes de esta experiencia de compra única y personalizada! 🎉
