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

La aplicación debe ofrecer una experiencia de usuario fluida, con una interfaz amigable que permita a los usuarios organizar la lista de la compra de manera efectiva, colaborar en tiempo real, importar **tickets de compra** para analizar la evolución de precios por producto y establecimiento, y controlar la economía del hogar mediante el **cálculo del gasto mensual**.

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

* **Importación de Tickets:** Permite importar un ticket desde un documento de texto `.md` o `.css`, cumplimentado con la plantilla del proyecto. El documento incluirá fecha, establecimiento, importe total y líneas de productos con cantidad y precio unitario. Antes de guardar, la aplicación mostrará los datos importados para que el usuario pueda revisarlos y corregirlos.

* **Comparador y Análisis de Precios:** Panel analítico con filtros y gráficos que permita comparar el precio de un mismo producto a lo largo del tiempo y según el **lugar de compra** (ej. Supermercado A vs. Supermercado B), detectando dónde resulta más económico adquirir cada artículo.

### 4. Módulo de Cálculo de Gasto Mensual `[RA5, RA6]`

* **Resumen Económico:** Vista que calcula automáticamente el **gasto mensual** del hogar a partir de los tickets y compras registradas.

* **Desglose y Filtros:** Permite filtrar por mes y año, mostrando el gasto total, el gasto desglosado por categorías (alimentación, hogar, etc.), por supermercado.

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

   * Configurar el intérprete de PHP, la importación y validación de documentos `.md` y `.css` para los tickets, y el gestor de bases de datos.

### Fase 3: Desarrollo de la Aplicación `[RA5, RA6]`

5. **Programación de Documentos Web `[RA5]`:**

   * Crear formularios HTML/PHP para la gestión de la lista de la compra y la importación de tickets desde documentos `.md` y `.css`.

   * Implementar el sistema de registro, autenticación de usuarios y gestión de sesiones (`$_SESSION`) y cookies.

   * Desarrollar la lógica de negocio en servidor: cálculos de totales mensuales, medias de precios por producto/establecimiento, manejo de errores, bucles y estructuras condicionales.

6. **Acceso a Bases de Datos `[RA6]`:**

   * Conectar la aplicación desde PHP a la base de datos MySQL/MariaDB (PDO o MySQLi).

   * Diseñar y crear las tablas necesarias (`usuarios`, `productos`, `lista_compra`, `establecimientos`, `tickets`, `lineas_ticket`, etc.).

   * Implementar operaciones CRUD completas (`SELECT`, `INSERT`, `UPDATE`, `DELETE`) y consultas SQL agregadas (`SUM`, `AVG`, `GROUP BY`) para los informes de gasto mensual y análisis de precios.

7. **Control de Accesos y Seguridad `[RA5, RA6]`:**

   * Implementar roles (administrador del hogar y miembros colaboradores) restringiendo acciones según el usuario autenticado.

   * Asegurar la información mediante cifrado de contraseñas (`password_hash`), consultas preparadas contra inyección SQL, escape de salida frente a XSS y validación del formato y contenido de los documentos importados.

8. ***(EXTRA / Opcional)*** **Integración de Aplicaciones Heterogéneas:**

   * Integrar de forma opcional la API de Google Calendar para crear recordatorios de fechas límite de compra desde el formulario.

### Fase 4: Adaptación de Gestores de Contenido `[RA7]`

9. **Selección y Adaptación de un Gestor de Contenidos `[RA7]`:**

   * Elegir un gestor de contenidos (WordPress) y adaptarlo para que funcione como portal o panel contenedor de la aplicación de compras domésticas.

   * Personalizar la apariencia (plantillas, hojas de estilo CSS, menús) y la funcionalidad (plantillas de página personalizadas, *shortcodes* o *plugins* propios) para integrar la aplicación web en el CMS según las necesidades del proyecto.

### Fase 5: Verificación y Documentación `[RA5, RA6, RA7]`

10. **Pruebas y Verificación `[RA5, RA6, RA7]`:**

    * Realizar pruebas funcionales (importación de tickets `.md` y `.css`, precisión en el cálculo de gastos mensuales, comparativas de precios e integración en WordPress) y de rendimiento.

    * Verificar que todos los mecanismos de seguridad y control de acceso funcionen correctamente.

11. **Documentación Final `[RA5, RA6, RA7]`:**

    * Documentar el código fuente, la estructura de la base de datos y las modificaciones realizadas sobre el gestor de contenidos.

    * Elaborar un manual de usuario y un informe final detallando cada etapa del proyecto.

## Recursos Sugeridos

* **Lenguajes de Script:** PHP (y JavaScript/Chart.js para gráficas de precios y gastos).

* **Base de Datos:** MySQL / MariaDB.

* **Gestores de Contenidos:** WordPress.

* **Herramientas de Edición de Código:** Visual Studio Code.
  
* **Inteligencia artificial generativa:** Gemini, Chatgpt, etc.

## Entrega y Criterios de Evaluación

### Entrega

* **Carpeta compartida en OneDrive (`iaw-practica2`):** Tanto el informe final de documentación en formato digital (**PDF**) como el **vídeo explicativo** deberán alojarse en la carpeta compartida de OneDrive llamada **`iaw-practica2`**.
* **Aula Virtual:** Se deberá entregar en la tarea del Aula Virtual el **enlace a la carpeta compartida `iaw-practica2` de OneDrive** (asegurándose de que tenga permisos de lectura para el profesor) junto con la **URL pública** donde se encuentre desplegada e integrada la aplicación web en el gestor de contenidos.
* Se valorará la claridad, el detalle y la organización de la documentación, así como el correcto funcionamiento de la aplicación.

### Criterios de Evaluación

La evaluación se realiza por separado para cada resultado de aprendizaje, con una nota de **0 a 10**. En cada criterio, el docente seleccionará una puntuación dentro del intervalo del nivel alcanzado:

| Nivel | Puntuación | Descripción general |
| ----- | ----- | ----- |
| **No contemplado** | **0** | No se presenta el aspecto evaluado o no funciona. |
| **Inicial** | **1–4** | Se aborda de forma incompleta, con errores importantes o sin cubrir los requisitos básicos. |
| **En desarrollo** | **5–7** | Cumple los requisitos principales, aunque presenta carencias o errores menores. |
| **Excelente** | **8–10** | Cumple los requisitos de forma completa, correcta, segura y bien integrada. |

#### Rúbrica RA5 — Documentos web con lenguajes de guiones de servidor

| Criterio | No contemplado (0) | Inicial (1–4) | En desarrollo (5–7) | Excelente (8–10) |
| ----- | ----- | ----- | ----- | ----- |
| Formularios y páginas web dinámicas | No hay páginas o formularios funcionales. | Hay páginas estáticas o formularios incompletos que no procesan correctamente los datos. | Los formularios y páginas dinámicas principales funcionan, con algún error o validación incompleta. | Los formularios y páginas son completos, coherentes y muestran respuestas claras ante los distintos resultados. |
| Lógica de servidor y gestión de usuarios | No existe lógica de servidor operativa. | La lógica es parcial; autenticación, sesiones o cálculos presentan fallos importantes. | La lógica principal, la autenticación y los cálculos funcionan, con carencias menores. | La lógica está bien organizada; autenticación, sesiones, permisos y cálculos funcionan correctamente y se gestionan los errores. |
| Calidad, validación y pruebas | No se valida la entrada ni se aportan pruebas. | Validación y pruebas escasas; quedan errores que impiden el uso normal. | Se validan los datos principales y se prueban los flujos habituales. | Validación adecuada, errores controlados y pruebas que demuestran el funcionamiento de los flujos principales. |

#### Rúbrica RA6 — Documentos web con acceso a bases de datos

| Criterio | No contemplado (0) | Inicial (1–4) | En desarrollo (5–7) | Excelente (8–10) |
| ----- | ----- | ----- | ----- | ----- |
| Modelo y conexión con la base de datos | No existe conexión o modelo de datos utilizable. | El modelo o la conexión son incompletos y dificultan las operaciones básicas. | El modelo representa las entidades principales y la conexión permite las operaciones habituales. | El modelo es coherente y la conexión es fiable; las relaciones y restricciones necesarias están correctamente definidas. |
| Operaciones y consultas | No se realizan operaciones de base de datos funcionales. | CRUD o consultas incompletos, con errores en tickets, compras o informes. | CRUD y consultas principales funcionan; los informes de gastos o precios tienen carencias menores. | CRUD completo y consultas agregadas correctas para tickets, gastos mensuales y comparación de precios. |
| Importación, integridad y seguridad de datos | No se importan tickets ni se protege el acceso a datos. | La importación `.md`/`.css` es incompleta, o los datos importados no se validan adecuadamente. | Se importan y revisan los campos principales de ambos formatos; hay validación y protección básica de las consultas. | Ambos formatos se importan correctamente, se validan y revisan antes de guardar; las consultas y el acceso a datos están protegidos. |

#### Rúbrica RA7 — Adaptación de gestores de contenidos

| Criterio | No contemplado (0) | Inicial (1–4) | En desarrollo (5–7) | Excelente (8–10) |
| ----- | ----- | ----- | ----- | ----- |
| Integración de la aplicación en el CMS | No se integra la aplicación en el gestor de contenidos. | La integración es parcial o la navegación entre el CMS y la aplicación falla. | La aplicación se integra y se puede utilizar desde el CMS, con pequeños problemas de navegación o presentación. | La integración es completa y coherente con la estructura y navegación del CMS. |
| Adaptación de apariencia y funcionalidades | No se modifica la apariencia ni la funcionalidad del CMS. | Se realizan cambios mínimos o que no se adaptan a las necesidades de la aplicación. | Se personalizan estilos y funcionalidades principales, aunque con inconsistencias. | La apariencia es coherente y adaptable; las plantillas, estilos o funcionalidades personalizadas están bien implementados. |
| Verificación y presentación | No se verifica la adaptación. | La adaptación presenta problemas visibles en el uso o en distintos tamaños de pantalla. | Se comprueba el funcionamiento y la presentación, con detalles menores por corregir. | La adaptación se verifica en los flujos principales y ofrece una presentación consistente y *responsive*. |

**Cálculo de la nota por RA:** para cada RA, se suman las puntuaciones obtenidas en sus criterios y se divide el resultado entre el número de criterios de esa rúbrica. Se puede asignar cualquier nota del intervalo del nivel correspondiente, incluidos decimales. Así se obtiene una nota independiente de **0 a 10 para RA5, RA6 y RA7**. La funcionalidad extra de Google Calendar podrá mejorar la valoración, pero no elevará ninguna nota por encima de 10 ni sustituirá los criterios obligatorios.