# PRÁCTICA EVALUABLE 2ª EVALUACIÓN

**Implantación de Aplicaciones Web (IAW)**

**CFGS ASIR**

**Profesor:** Francisco Aldarias

**Curso:** 2026-2027

*Centre Específic d'Educació a Distància de la Comunitat Valenciana (CEEDCV)*

## Índice

1. [Objetivo](#objetivo)

2. [Resultados de Aprendizaje Evaluados (2.ª Evaluación)](#resultados-de-aprendizaje-evaluados-2ª-evaluación)

3. [Visualización de la Aplicación](#visualización-de-la-aplicación)

4. [Enunciado y Fases del Proyecto](#enunciado-y-fases-del-proyecto)

5. [Recursos Sugeridos](#recursos-sugeridos)

6. [Entrega y Criterios de Evaluación](#entrega-y-criterios-de-evaluación)

## Objetivo

Crear una aplicación web colaborativa que permita a los miembros de un hogar gestionar las **compras domésticas**, utilizando herramientas de programación web en servidor, un sistema gestor de bases de datos y la adaptación de un gestor de contenidos (CMS).

La aplicación debe ofrecer una experiencia de usuario fluida, con una interfaz amigable que permita a los usuarios organizar la lista de la compra de manera efectiva, colaborar en tiempo real, registrar **tickets de compra** para analizar la evolución de precios por producto y establecimiento, y controlar la economía del hogar mediante el **cálculo del gasto mensual**.

## Resultados de Aprendizaje Evaluados (2.ª Evaluación)

De acuerdo con la Guía Didáctica del módulo (curso 2026-2027), esta práctica evalúa de forma escolar los siguientes **Resultados de Aprendizaje (RA)** correspondientes a las unidades **UD5, UD6 y UD7**:

| RA | Unidad | Descripción Oficial | Peso en la nota final del módulo | 
| ----- | ----- | ----- | ----- | 
| **RA5** | **UD5** | Genera documentos Web utilizando lenguajes de guiones de servidor. | 25% | 
| **RA6** | **UD6** | Genera documentos Web con acceso a bases de datos utilizando lenguajes de guiones de servidor. | 20% | 
| **RA7** | **UD7** | Realiza modificaciones en gestores de contenidos adaptando su apariencia y funcionalidades. | 15% | 

> **Nota sobre Google Calendar / Ofimática Web:** La integración con Google Calendar u otras herramientas de ofimática web se plantea en esta práctica como **funcionalidad extra (opcional)** para enriquecer el proyecto, sin formar parte de los mínimos obligatorios de RA5, RA6 y RA7.

## Visualización de la Aplicación

### 1. Pantalla Principal `[RA5, RA6]`

* **Encabezado:** Logo de la aplicación y nombre de esta, con botones de navegación (*Inicio, Lista de la Compra, Mis Compras, Añadir Producto, Tickets y Análisis, Gasto Mensual, Perfil, Logout*).

* **Lista de la Compra (Panel Central):** Muestra los artículos pendientes y adquiridos en formato de lista, con la siguiente información:

  * Nombre del producto y categoría (alimentación, limpieza, droguería, etc.).

  * Cantidad y unidad de medida.

  * Supermercado o lugar de compra habitual/sugerido.

  * Estado (pendiente / comprado).

  * Usuario que lo añadió y usuario responsable de la compra.

  * **Botones de acción (Editar, Eliminar):** Solo se activarán si el usuario logado es el creador del registro.

* **Mis Compras:** Un panel central que muestra los productos asignados al actual usuario logeado para ir a comprar, con opción rápida de **Marcar como comprado** (solicitando el precio final y el establecimiento si se desea registrar el gasto).

### 2. Formulario de Añadir Producto a la Lista `[RA5, RA6]`

* **Encabezado del Formulario:** "Añadir Nuevo Producto"

* **Campos:**

  * Campo de texto para el nombre del producto.

  * Selector de categoría y campo para la cantidad.

  * Área de texto para observaciones o marca preferida.

  * Selector de fecha límite deseada para la compra.

  * Selector de usuario asignado (opción para elegir entre los miembros del hogar).

* **Botón de Envío:** "Añadir a la Lista"

### 3. Módulo de Tickets de Compra y Análisis de Precios `[RA5, RA6]`

* **Registro de Tickets:** Formulario para dar de alta un ticket de compra completo (fecha, lugar de compra/supermercado, importe total y desglose de productos adquiridos con su precio unitario). Posibilidad de adjuntar imagen o PDF del ticket.

* **Comparador y Análisis de Precios:** Panel analítico con filtros y gráficos que permita comparar el precio de un mismo producto a lo largo del tiempo y según el **lugar de compra** (ej. Supermercado A vs. Supermercado B), detectando dónde resulta más económico adquirir cada artículo.

### 4. Módulo de Cálculo de Gasto Mensual `[RA5, RA6]`

* **Resumen Económico:** Vista que calcula automáticamente el **gasto mensual** del hogar a partir de los tickets y compras registradas.

* **Desglose y Filtros:** Permite filtrar por mes y año, mostrando el gasto total, el gasto desglosado por categorías (alimentación, hogar, etc.), por supermercado y por miembro de la unidad familiar.

### 5. Panel de Usuario (Perfil) `[RA5, RA6]`

* **Información del Usuario:** Nombre, Email, Rol (Administrador del hogar / Miembro).

* **Opciones:**

  * Cambiar contraseña.

  * Ver historial de compras realizadas.

  * Configuraciones de perfil y presupuestos mensuales de alerta.

### 6. *(EXTRA / Opcional)* Integración con Google Calendar / Hojas de Cálculo

* **Google Calendar:** Al planificar una compra grande o establecer una fecha límite para adquirir ciertos productos, ofrecer un botón opcional para agregar un recordatorio en el Google Calendar del usuario mediante autenticación OAuth.

* **Exportación a Hojas de Cálculo (CSV / Google Sheets):** Opción adicional para exportar el resumen de gastos mensuales o la comparativa de precios.

### Consideraciones de Diseño `[RA5, RA7]`

* **Estilo:** Utilizar un diseño limpio, moderno y *responsive* (pensado para poder consultarse desde el móvil mientras se está en el supermercado), coherente con la estética del gestor de contenidos adaptado.

* **Notificaciones:** Implementar un sistema de alertas visuales en la aplicación que informe sobre productos urgentes o cuando el gasto mensual se acerque a un umbral configurado.

## Enunciado y Fases del Proyecto

### Fase 1: Investigación y Planificación *(Apoyo documental a RA5, RA6 y RA7)*

1. **Documentación Inicial:** Elaborar un Documento Descriptivo que contenga:

   * **Introducción:** Propósito de la aplicación de gestión de compras domésticas y control de gastos.

   * **Análisis Técnico y de Integración:** Estudio de las tecnologías de servidor (PHP/MySQL), adaptación del gestor de contenidos (WordPress) y, en su caso, de la API extra de Google Calendar.

   * **Requerimientos Funcionales y No Funcionales:** Detalle completo de los requisitos (incluyendo la gestión de tickets y el cálculo de gastos).

   * **Características de la Implantación:**

     1. *Infraestructura:* Servidores, bases de datos y arquitectura necesaria.

     2. *Plan de Lanzamiento:* Cronograma de desarrollo y puesta en marcha.

     3. *Mantenimiento y Soporte:* Gestión de copias de seguridad, soporte y actualizaciones.

2. **Formato del Documento:** Estructura clara con encabezados, subtítulos y diagramas (modelo Entidad-Relación de la base de datos, diagramas de flujo, etc.).

### Fase 2: Instalación y Configuración *(Preparación del entorno para RA5, RA6 y RA7)*

3. **Instalación de Herramientas:**

   * Instalar un servidor web (Apache/Nginx) y un sistema gestor de bases de datos (MySQL/MariaDB).

   * Instalar el lenguaje de script de servidor (PHP).

4. **Configuración del Entorno:**

   * Configurar el intérprete de PHP, la gestión de subida de archivos (para los tickets) y el gestor de bases de datos.

### Fase 3: Desarrollo de la Aplicación `[RA5, RA6]`

5. **Programación de Documentos Web `[RA5]`:**

   * Crear formularios HTML/PHP para la gestión de la lista de la compra y el registro detallado de tickets.

   * Implementar el sistema de registro, autenticación de usuarios y gestión de sesiones (`$_SESSION`) y cookies.

   * Desarrollar la lógica de negocio en servidor: cálculos de totales mensuales, medias de precios por producto/establecimiento, manejo de errores, bucles y estructuras condicionales.

6. **Acceso a Bases de Datos `[RA6]`:**

   * Conectar la aplicación desde PHP a la base de datos MySQL/MariaDB (PDO o MySQLi).

   * Diseñar y crear las tablas necesarias (`usuarios`, `productos`, `lista_compra`, `establecimientos`, `tickets`, `lineas_ticket`, etc.).

   * Implementar operaciones CRUD completas (`SELECT`, `INSERT`, `UPDATE`, `DELETE`) y consultas SQL agregadas (`SUM`, `AVG`, `GROUP BY`) para los informes de gasto mensual y análisis de precios.

7. **Control de Accesos y Seguridad `[RA5, RA6]`:**

   * Implementar roles (administrador del hogar y miembros colaboradores) restringiendo acciones según el usuario autenticado.

   * Asegurar la información mediante cifrado de contraseñas (`password_hash`), consultas preparadas contra inyección SQL, escape de salida frente a XSS y validación de datos/archivos subidos.

8. ***(EXTRA / Opcional)*** **Integración de Aplicaciones Heterogéneas:**

   * Integrar de forma opcional la API de Google Calendar para crear recordatorios de fechas límite de compra desde el formulario.

### Fase 4: Adaptación de Gestores de Contenido `[RA7]`

9. **Selección y Adaptación de un Gestor de Contenidos `[RA7]`:**

   * Elegir un gestor de contenidos (WordPress) y adaptarlo para que funcione como portal o panel contenedor de la aplicación de compras domésticas.

   * Personalizar la apariencia (plantillas, hojas de estilo CSS, menús) y la funcionalidad (plantillas de página personalizadas, *shortcodes* o *plugins* propios) para integrar la aplicación web en el CMS según las necesidades del proyecto.

### Fase 5: Verificación y Documentación `[RA5, RA6, RA7]`

10. **Pruebas y Verificación `[RA5, RA6, RA7]`:**

    * Realizar pruebas funcionales (alta de tickets, precisión en el cálculo de gastos mensuales, comparativas de precios e integración en WordPress) y de rendimiento.

    * Verificar que todos los mecanismos de seguridad y control de acceso funcionen correctamente.

11. **Documentación Final `[RA5, RA6, RA7]`:**

    * Documentar el código fuente, la estructura de la base de datos y las modificaciones realizadas sobre el gestor de contenidos.

    * Elaborar un manual de usuario y un informe final detallando cada etapa del proyecto.

## Recursos Sugeridos

* **Lenguajes de Script:** PHP (y JavaScript/Chart.js para gráficas de precios y gastos).

* **Base de Datos:** MySQL / MariaDB.

* **Gestores de Contenidos:** WordPress.

* **Herramientas de Edición de Código:** Visual Studio Code.

## Entrega y Criterios de Evaluación

### Entrega

* **Carpeta compartida en OneDrive (`iaw-practica2`):** Tanto el informe final de documentación en formato digital (**PDF**) como el **vídeo explicativo** deberán alojarse en la carpeta compartida de OneDrive llamada **`iaw-practica2`**.
* **Aula Virtual:** Se deberá entregar en la tarea del Aula Virtual el **enlace a la carpeta compartida `iaw-practica2` de OneDrive** (asegurándose de que tenga permisos de lectura para el profesor) junto con la **URL pública** donde se encuentre desplegada e integrada la aplicación web en el gestor de contenidos.
* Se valorará la claridad, el detalle y la organización de la documentación, así como el correcto funcionamiento de la aplicación.

### Criterios de Evaluación

La práctica será evaluada en base a la documentación, la funcionalidad de la aplicación, la implementación de características de seguridad, la adaptación del CMS y la calidad del código, vinculándose directamente a **RA5**, **RA6** y **RA7**:

* **Comprensión de cada parte de la práctica** (realizar lo que se pide, incluyendo tickets, gasto mensual e integración en CMS): ** 2 puntos** `[RA5, RA6, RA7]`.

* **Funcionamiento correcto de la aplicación** y sus diferentes partes (lógica PHP, consultas SQL y visualización en WordPress): ** 2  puntos** `[RA5, RA6, RA7]`.

* **Aplicación de buenas prácticas** de seguridad (sesiones, contraseñas, inyección SQL) y organización del código: ** 2 puntos** `[RA5, RA6]`.

* **Documentación clara y detallada** del proceso (modelado BD, arquitectura y adaptaciones realizadas): **2 puntos** `[RA5, RA6, RA7]`.

* **Vídeo explicativo** del funcionamiento, código y adaptación del CMS: **2 puntos** `[RA5, RA6, RA7]`.

* **Funcionalidad Extra (Google Calendar):** Se valorará positivamente como mejora adicional sobre la nota práctica (sin superar el máximo de 10 puntos).