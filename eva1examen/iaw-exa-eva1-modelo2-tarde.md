# EXAMEN DE IMPLANTACIÓN DE APLICACIONES WEB (IAW) - 1ª EVALUACIÓN
## MODELO 2

**Módulo Profesional:** Implantación de Aplicaciones Web (IAW) — 2º ASIR  
**Curso Académico:** 2026-2027 | **Centro:** CEEDCV  
**Profesor:** Paco Aldarias  
**Duración:** 1 hora y 30 minutos (90 minutos)  
**Calificación Total:** 10 puntos (Nota Final = Media Aritmética de RA1 y RA3)

---

### DATOS DEL ALUMNO/A
- **Nombre y Apellidos:** __________________________________________________________________
- **Fecha del Examen:** ________________________________________

---

### I. INSTRUCCIONES GENERALES Y CRITERIOS DE CALIFICACIÓN

1. **Normas de Permanencia y Firma de Asistencia:**
   - **Tiempo mínimo de permanencia:** No se podrá entregar el examen ni abandonar el aula hasta pasados **15 minutos** desde el inicio de la prueba.
   - **Firma obligatoria de asistencia:** Al entregar la prueba, el alumno/a **deberá firmar obligatoriamente la hoja de registro de asistencia** antes de salir del aula.

2. **Resultados de Aprendizaje (RA) Evaluados:**
   En este examen de 1ª Evaluación se evalúan **exclusivamente el RA1 y el RA3**:
   - **RA1: Prepara el entorno de desarrollo y los servidores de aplicaciones Web instalando e integrando las funcionalidades necesarias.**
     - *Abarca:* **UD1** (Tecnologías web, arquitectura cliente-servidor, HTTP/HTTPS, Git y GitHub) y **UD2** (Instalación y configuración de servidores web Apache/Nginx y SGBD MySQL/MariaDB).
   - **RA3: Administra gestores de contenidos adaptándolos a los requerimientos y garantizando la integridad de la información.**
     - *Abarca:* **UD4** (Administración de usuarios y roles, categorías, etiquetas, copias de seguridad regla 3-2-1 y autenticación 2FA).

3. **Estructura de la Prueba y Evaluación por RA:**
   - Cada Resultado de Aprendizaje (**RA1** y **RA3**) se valora de **0 a 10 puntos**.
   - **Nota Final del Examen:** Es la media aritmética simple entre la nota de RA1 y RA3:
     $$\text{Nota Final} = \frac{\text{Nota RA1} + \text{Nota RA3}}{2}$$
   - **Parte 1: Bloque Tipo Test (5,0 Puntos globales):** 20 preguntas con 4 opciones (1 cierta, 3 falsas). Respuesta correcta: **+0,25 ptos**. Respuesta incorrecta: **-0,0625 ptos** (4 mal restan 1 bien).
   - **Parte 2: Bloque de Desarrollo Corto (5,0 Puntos globales):** 5 preguntas de respuesta escrita corta (1,0 pto por pregunta).

---

## PARTE 1: BLOQUE TIPO TEST (20 PREGUNTAS - TOTAL: 5,0 PUNTOS)

---

### SECCIÓN 1.1: PREGUNTAS TIPO TEST DE RA1 (Preguntas 1 a 10)

#### Pregunta 1 [RA1]
¿Qué diferencia principal existe a nivel de seguridad y transporte entre los protocolos HTTP y HTTPS?
- **A)** HTTP utiliza el puerto 443 y HTTPS el puerto 80 por defecto.
- **B)** HTTPS añade una capa de cifrado mediante TLS/SSL para garantizar la confidencialidad e integridad del tráfico web.
- **C)** HTTP exige la instalación previa de un certificado X.509 en el servidor y HTTPS no lo requiere.
- **D)** HTTPS solo permite transmitir elementos multimedia, mientras que HTTP solo transmite texto plano.

#### Pregunta 2 [RA1]
En el flujo de trabajo distribuido de Git, ¿qué comando traslada los commits confirmados en la rama local `main` hacia el servidor remoto guardado bajo la etiqueta `origin`?
- **A)** `git pull origin main`
- **B)** `git push origin main`
- **C)** `git fetch origin main`
- **D)** `git clone origin main`

#### Pregunta 3 [RA1]
¿Qué característica técnica de la arquitectura de Nginx le otorga un rendimiento superior al de Apache ante peticiones web altamente concurrentes?
- **A)** Arquitectura multiproceso síncrona donde cada petición genera un nuevo proceso en memoria.
- **B)** Arquitectura orientada a eventos e impulsada por bucle de eventos asíncrono no bloqueante.
- **C)** Obligatoriedad de ejecutar la máquina virtual de Java Tomcat.
- **D)** Exclusividad de uso en sistemas operativos Windows Server.

#### Pregunta 4 [RA1]
En Apache2, ¿qué directiva dentro del archivo de host virtual autoriza el procesamiento de reglas de reescritura de URL y configuraciones locales contenidas en archivos `.htaccess` dentro de la raíz web?
- **A)** `AllowOverride All`
- **B)** `Options -Indexes`
- **C)** `Require all granted`
- **D)** `ServerAlias All`

#### Pregunta 5 [RA1]
¿Cuál es la función del script interactivo `mysql_secure_installation` tras la instalación inicial de MySQL Server en un sistema Linux?
- **A)** Crear automáticamente el esquema y las tablas de WordPress.
- **B)** Establecer la clave de root, eliminar cuentas anónimas, deshabilitar login remoto de root y borrar la BD de pruebas.
- **C)** Instalar el módulo de administración PHPMyAdmin en Apache.
- **D)** Cifrar el disco duro mediante LUKS antes de iniciar MySQL.

#### Pregunta 6 [RA1]
¿Qué significado técnico tiene el código de estado de respuesta HTTP `404 Not Found` devuelto por un servidor web?
- **A)** Error interno del servidor al procesar el script de PHP.
- **B)** El recurso o página web solicitada en el URL no ha sido encontrado en la ubicación del servidor.
- **C)** Acceso no autorizado por falta de autenticación HTTP.
- **D)** Redirección permanente del recurso a una nueva dirección IP.

#### Pregunta 7 [RA1]
¿Qué comando de Git muestra el estado actual del directorio de trabajo y del área de preparación (staging), indicando qué archivos han sido modificados o están sin seguimiento (untracked)?
- **A)** `git log --oneline`
- **B)** `git status`
- **C)** `git diff`
- **D)** `git show`

#### Pregunta 8 [RA1]
En un servidor web Apache2 sobre Ubuntu, ¿qué comando habilita el módulo de reescritura de URL (`mod_rewrite`) necesario para enlaces permanentes (permalinks) en aplicaciones web?
- **A)** `sudo a2enmod rewrite`
- **B)** `sudo a2ensite rewrite`
- **C)** `sudo systemctl enable rewrite`
- **D)** `sudo apache2ctl mod_rewrite`

#### Pregunta 9 [RA1]
¿Qué comando de Git se utiliza para traer los últimos cambios desde el repositorio remoto y fusionarlos automáticamente en la rama local activa en un solo paso?
- **A)** `git push`
- **B)** `git pull`
- **C)** `git commit`
- **D)** `git init`

#### Pregunta 10 [RA1]
En la directiva de Host Virtual de Apache, ¿qué parámetro especifica el directorio físico del disco donde se alojan los archivos web estáticos y dinámicos que se entregarán al cliente?
- **A)** `ServerName`
- **B)** `DocumentRoot`
- **C)** `DirectoryIndex`
- **D)** `Alias`

---

### SECCIÓN 1.2: PREGUNTAS TIPO TEST DE RA3 (Preguntas 11 a 20)

#### Pregunta 11 [RA3]
¿Qué nivel de permisos tiene por defecto el rol de **Suscriptor** en una instalación estándar de WordPress?
- **A)** Puede crear entradas pero no editarlas.
- **B)** Únicamente puede gestionar su propio perfil de usuario y leer contenidos del sitio.
- **C)** Puede publicar páginas dinámicas pero no moderar comentarios.
- **D)** Puede activar plugins instalados previa autorización del Editor.

#### Pregunta 12 [RA3]
¿En qué tabla de la base de datos de WordPress se almacena la dirección URL principal del sitio (`siteurl` y `home`), el título de la web y los ajustes globales de configuración?
- **A)** `wp_posts`
- **B)** `wp_users`
- **C)** `wp_options`
- **D)** `wp_terms`

#### Pregunta 13 [RA3]
¿Cuál de los siguientes plugins de seguridad es ampliamente utilizado en WordPress para implementar cortafuegos de aplicación web (WAF) y escaneo de malware?
- **A)** WooCommerce
- **B)** Wordfence Security
- **C)** Yoast SEO
- **D)** Elementor

#### Pregunta 14 [RA3]
En la gestión de mantenimiento de CMS, ¿qué ventaja aporta realizar copias de seguridad de la base de datos en formato de texto plano SQL mediante `mysqldump` frente a copiar los archivos binarios de la BD directamente?
- **A)** Ocupa diez veces más espacio permitiendo mejor compresión.
- **B)** Garantiza la portabilidad de los datos permitiendo importar el archivo SQL en cualquier versión o motor MySQL compatible.
- **C)** Ejecuta automáticamente el servidor web Apache durante el respaldo.
- **D)** Evita que la base de datos requiera contraseña de acceso.

#### Pregunta 15 [RA3]
En la estructura interna de directorios de WordPress, ¿en qué carpeta se alojan de forma organizada las plantillas de temas visuales, las extensiones (plugins) y los archivos subidos por los usuarios?
- **A)** `wp-admin`
- **B)** `wp-includes`
- **C)** `wp-content`
- **D)** `wp-bin`

#### Pregunta 16 [RA3]
¿Para qué se utiliza la directiva de protección en `.htaccess` que deniega el acceso remoto al archivo `wp-config.php`?
- **A)** Para acelerar las consultas a la base de datos relacional.
- **B)** Para evitar que usuarios externos o atacantes puedan leer las constantes con credenciales de la base de datos y claves de salting.
- **C)** Para impedir que el Administrador cierre sesión en el CMS.
- **D)** Para forzar el uso del puerto HTTP 80 en lugar de 443.

#### Pregunta 17 [RA3]
En WordPress, ¿qué permite lograr la creación de una Taxonomía Personalizada (Custom Taxonomy) mediante código PHP o plugins?
- **A)** Añadir nuevos tipos de usuarios al sistema de archivos del servidor.
- **B)** Definir formas personalizadas de clasificar contenidos adicionales a las Categorías y Etiquetas predeterminadas (por ejemplo, "Géneros de Película" o "Marcas").
- **C)** Cambiar la contraseña del usuario root de MySQL automáticamente.
- **D)** Duplicar el ancho de banda disponible del servidor Apache.

#### Pregunta 18 [RA3]
¿Qué política de caducidad y gestión de sesiones de usuario debe aplicarse en la administración de un CMS para prevenir el secuestro de sesión (Session Hijacking)?
- **A)** Permitir sesiones indefinidas sin tiempo límite de inactividad.
- **B)** Configurar la expiración automática de la cookie de sesión tras un periodo definido de inactividad y destruir la sesión al cerrar el navegador.
- **C)** Compartir la misma sesión HTTP entre todos los administradores del sitio.
- **D)** Guardar las contraseñas sin cifrar en la sesión del cliente.

#### Pregunta 19 [RA3]
¿Cuál es la orden de terminal adecuada en Linux para restaurar una copia de seguridad almacenada en el archivo `backup.sql` dentro de la base de datos `bd_cms` en MySQL?
- **A)** `mysql -u usuario -p bd_cms < backup.sql`
- **B)** `mysqldump -u usuario -p bd_cms > backup.sql`
- **C)** `cat backup.sql | apache2ctl restart`
- **D)** `mysqlimport --create-tables bd_cms backup.sql`

#### Pregunta 20 [RA3]
En la aplicación del principio de menor privilegio (Least Privilege) en la administración de CMS, ¿cuál es la buena práctica recomendada para las tareas de redacción habituales?
- **A)** Asignar a todos los empleados una cuenta con rol de Administrador.
- **B)** Crear cuentas con el rol estrictamente necesario (ej. Autor o Colaborador) y reservar el perfil de Administrador solo para tareas de mantenimiento.
- **C)** Eliminar todas las cuentas de usuario e ingresar de forma anónima.
- **D)** Compartir la clave del Administrador en el tablero público de la oficina.

---

### HOJA DE RESPUESTAS - PARTE 1 (TIPO TEST)

> **Instrucciones de rellenado:** Anote la letra de la opción seleccionada (A, B, C o D) en la casilla correspondiente a cada pregunta (del 1 al 20).

| Pregunta | Respuesta |
| :---: | :---: |
| **1** | |
| **2** | |
| **3** | |
| **4** | |
| **5** | |
| **6** | |
| **7** | |
| **8** | |
| **9** | |
| **10** | |
| **11** | |
| **12** | |
| **13** | |
| **14** | |
| **15** | |
| **16** | |
| **17** | |
| **18** | |
| **19** | |
| **20** | |

---

## PARTE 2: BLOQUE DE PREGUNTAS CORTAS DE DESARROLLO (5 PREGUNTAS - TOTAL: 5,0 PUNTOS)

---

### SECCIÓN 2.1: PREGUNTAS DE DESARROLLO DE RA1

#### Pregunta 1 (1,0 Punto) [RA1] — Protocolos Web y Cifrado SSL/TLS
Un administrador de sistemas debe migrar una aplicación web vulnerable de HTTP a HTTPS.
1. Explique brevemente las dos razones fundamentales por las que el uso de HTTP es inseguro en redes públicas.
2. Indique qué elemento de seguridad (certificado) se requiere instalar en el servidor web Apache/Nginx y qué entidad certificadora pública y gratuita se utiliza habitualmente en entornos Linux (mencionando la herramienta `certbot`).
3. Muestre la directiva Apache o Nginx necesaria para **forzar la redirección automática** del tráfico HTTP (puerto 80) hacia HTTPS (puerto 443).

#### Pregunta 2 (1,0 Punto) [RA1] — Arquitectura y Configuración de Servidores Web (Nginx)
Se desea configurar un servidor Nginx para responder al dominio `blog.empresa.local` sirviendo archivos estáticos desde `/var/www/blog`.
1. Muestre la estructura del bloque de servidor (`server {}`) en Nginx indicando la escucha en puerto 80, el `server_name` y la directiva `root`.
2. Explique brevemente la diferencia entre el modelo multiproceso de Apache y la arquitectura asíncrona por eventos de Nginx.

---

### SECCIÓN 2.2: PREGUNTAS DE DESARROLLO DE RA3

#### Pregunta 3 (1,0 Punto) [RA3] — Seguridad y Endurecimiento (Hardening) en WordPress
La seguridad de un CMS depende en gran medida del correcto aseguramiento de sus archivos de configuración y credenciales.
1. Describa qué constantes de seguridad adicionales deben añadirse a `wp-config.php` para desactivar la edición remota de código (`DISALLOW_FILE_EDIT`) y forzar la ejecución con SSL en el panel de administración (`FORCE_SSL_ADMIN`).
2. Indique dos medidas adicionales en el archivo `.htaccess` o mediante permisos de directorio para proteger el acceso al archivo `wp-config.php` contra lecturas no autorizadas.

#### Pregunta 4 (1,0 Punto) [RA3] — Arquitectura de Contenidos y Taxonomías en CMS
Un portal de noticias requiere estructurar su contenido de forma óptima para navegabilidad y buscadores.
1. Justifique cuándo debe utilizarse una **Categoría** y cuándo una **Etiqueta**, poniendo un ejemplo práctico del ámbito periodístico (ej. Sección "Deportes" vs Etiqueta "Champions League").
2. Explique qué son las **URL amigables (Permalinks / Slugs)** en un CMS y qué módulo del servidor Apache (`mod_rewrite`) es imprescindible activar para que funcionen correctamente.

#### Pregunta 5 (1,0 Punto) [RA3] — Plan de Recuperación Ante Desastres (DRP) en CMS
Tras un fallo crítico en el disco duro del servidor web, el administrador dispone de un backup compuesto por `bd_backup.sql` y el archivo comprimido `wp_files.tar.gz`.
Describa paso a paso el procedimiento completo para **restaurar totalmente el CMS** en un nuevo servidor Ubuntu, incluyendo el desempaquetado de archivos, la importación de la base de datos MySQL y el ajuste de permisos de usuario (`www-data`).

---

## ANEXO PARA EL PROFESORADO: SOLUCIONARIO Y CRITERIOS DE CORRECCIÓN (MODELO 2)

### 1. Solucionario de la Parte Tipo Test (Modelo 2)

| Pregunta | RA | Respuesta | Justificación Teórica |
| :---: | :---: | :---: | :--- |
| **Q1** | RA1 | **B** | HTTPS cifrado SSL/TLS protege la confidencialidad e integridad frente a interceptaciones. |
| **Q2** | RA1 | **B** | `git push origin main` envía los commits locales al repositorio remoto. |
| **Q3** | RA1 | **B** | Nginx emplea bucles de eventos asíncronos ofreciendo alto rendimiento con poca RAM. |
| **Q4** | RA1 | **A** | `AllowOverride All` habilita el procesamiento de archivos `.htaccess`. |
| **Q5** | RA1 | **B** | `mysql_secure_installation` asegura MySQL configurando credenciales y eliminando accesos inseguros. |
| **Q6** | RA1 | **B** | HTTP 444 indica que la URL solicitada no existe en el servidor. |
| **Q7** | RA1 | **B** | `git status` muestra el estado de archivos modificados y en staging. |
| **Q8** | RA1 | **A** | `a2enmod rewrite` activa el módulo de reescritura en Apache. |
| **Q9** | RA1 | **B** | `git pull` descarga y fusiona los cambios del remoto en la rama local. |
| **Q10** | RA1 | **B** | `DocumentRoot` especifica la ruta del directorio físico de la web. |
| **Q11** | RA3 | **B** | El Suscriptor únicamente gestiona su perfil y lee contenido. |
| **Q12** | RA3 | **C** | `wp_options` guarda la configuración global y las URL del sitio web. |
| **Q13** | RA3 | **B** | Wordfence es un plugin de seguridad de cortafuegos y escáner de malware. |
| **Q14** | RA3 | **B** | El formato SQL garantiza la portabilidad entre diferentes motores y versiones. |
| **Q15** | RA3 | **C** | `wp-content` contiene themes, plugins y uploads en WordPress. |
| **Q16** | RA3 | **B** | Proteger `wp-config.php` impide la lectura de credenciales de la BD. |
| **Q17** | RA3 | **B** | Las Custom Taxonomies permiten crear nuevas formas de clasificación temática. |
| **Q18** | RA3 | **B** | Expirar la sesión por inactividad previene el secuestro de sesiones HTTP. |
| **Q19** | RA3 | **A** | `mysql -u usuario -p bd < backup.sql` importa un volcado SQL en la BD. |
| **Q20** | RA3 | **B** | El principio de menor privilegio exige dar solo las atribuciones mínimas requeridas. |

---

### 2. Solucionario y Rúbrica de Desarrollo (Modelo 2)

#### Pregunta 1 (Protocolos y SSL/TLS) [RA1] (1,0 Punto)
- **1. Inseguridad HTTP (0,3 ptos):** Texto plano sin cifrar expuesto a sniffing / Man-in-the-Middle en la red.
- **2. Certificados y Let's Encrypt (0,3 ptos):** Requiere certificado X.509 instalado mediante Certbot (Let's Encrypt gratuito).
- **3. Redirección (0,4 ptos):** Regla `Redirect permanent / https://blog.empresa.local/` o `RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [L,R=301]`.

#### Pregunta 2 (Nginx Server Block) [RA1] (1,0 Punto)
- **1. Bloque server (0,5 ptos):**
  ```nginx
  server {
      listen 80;
      server_name blog.empresa.local;
      root /var/www/blog;
      index index.html index.php;
  }
  ```
- **2. Multiproceso vs Eventos (0,5 ptos):** Apache usa hilos/procesos por conexión (más RAM); Nginx usa eventos asíncronos no bloqueantes con un número fijo de procesos worker (muy eficiente).

#### Pregunta 3 (Hardening WordPress) [RA3] (1,0 Punto)
- **1. Constantes PHP (0,5 ptos):** `define('DISALLOW_FILE_EDIT', true);` y `define('FORCE_SSL_ADMIN', true);`.
- **2. Protección de archivo (0,5 ptos):** En `.htaccess`: `<Files wp-config.php> Order allow,deny Deny from all </Files>` y permisos `chmod 600 wp-config.php`.

#### Pregunta 4 (Taxonomías y Permalinks) [RA3] (1,0 Punto)
- **1. Categorías vs Etiquetas (0,5 ptos):** Categoría: "Deportes" (jerárquica, bloque amplio); Etiqueta: "Champions League" (no jerárquica, concepto concreto).
- **2. Permalinks / Slugs (0,5 ptos):** URLs legibles para humanos y motores de búsqueda. Requieren activar el módulo `mod_rewrite` en Apache.

#### Pregunta 5 (DRP e Importación) [RA3] (1,0 Punto)
- **1. Desempaquetar archivos (0,3 ptos):** `tar -xzf wp_files.tar.gz -C /var/www/html/`.
- **2. Importar BD (0,4 ptos):** `mysql -u usuario -p bd_cms < bd_backup.sql`.
- **3. Permisos (0,3 ptos):** `sudo chown -R www-data:www-data /var/www/html/` y `chmod 755 / 644`.
