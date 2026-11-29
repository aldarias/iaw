# EXAMEN DE PRIMERA EVALUACIÓN: IMPLANTACIÓN DE APLICACIONES WEB (IAW)
## MODELO 4

**Módulo Profesional:** Implantación de Aplicaciones Web (IAW) - 2º ASIR  
**Curso Académico:** 2026-2027 | **Centro:** CEEDCV  
**Profesor:** Paco Aldarias  
**Duración del Examen:** 1 hora y 30 minutos (90 minutos)  
**Calificación Total:** 10 Puntos (Media de ambos RA)  

---

### DATOS DEL ALUMNADO
- **Nombre y Apellidos del alumno/a:** ____________________________________________________________________
- **Fecha del Examen:** ____________________

---

## I. INSTRUCCIONES GENERALES Y NORMATIVA DE LA PRUEBA

1. **Estructura de la Prueba y Distribución por RA:**
   - La prueba se organiza estrictamente por **Resultados de Aprendizaje (RA)** de la primera evaluación.
   - Cada RA se evalúa de manera independiente sobre **10,0 puntos**, distribuidos de la siguiente forma:
     - **Preguntas de Tipo Test (5,0 Puntos):** 10 preguntas de opción múltiple (0,50 ptos por pregunta).
     - **Preguntas Cortas de Desarrollo (5,0 Puntos):** 5 preguntas de respuesta escrita corta (1,0 pto por pregunta).
   - **Nota Final del Examen:** Se calcula mediante la media aritmética simple de la calificación obtenida en los dos RA evaluados:
     $$\text{Nota Final} = \frac{\text{Nota RA1} + \text{Nota RA3}}{2}$$

2. **Criterios de Corrección del Bloque Tipo Test:**
   - Cada pregunta de test contiene **4 opciones de respuesta (A, B, C, D)**, de las cuales **solo una es correcta** y tres son falsas.
   - **Puntuación:** Respuesta correcta **+0,50 puntos**. Respuesta incorrecta **-0,125 puntos** (aplica la regla estándar: **4 preguntas mal restan 1 respuesta correcta**). Pregunta no contestada **0,00 puntos**.
     $$\text{Nota Test RA} = (\text{Aciertos} \times 0,50) - (\text{Errores} \times 0,125)$$

3. **Normas de Permanencia y Asistencia:**
   - **Permanencia mínima obligatoria:** Queda terminantemente prohibido abandonar el aula o entregar el examen hasta que hayan transcurrido al menos **15 minutos** desde el comienzo de la prueba.
   - **Control de firmas:** Al entregar el ejercicio, el alumno/a deberá **firmar obligatoriamente la planilla de control de asistencia** antes de salir del recinto.

---

### RESULTADOS DE APRENDIZAJE (RA) EVALUADOS

De acuerdo con la Guía Didáctica oficial del módulo IAW para el curso 2026-2027:

- **RA1: Prepara el entorno de desarrollo y los servidores de aplicaciones Web instalando e integrando las funcionalidades necesarias.**  
  *Abarca:*
  - **UD1 (Tecnologías de las aplicaciones web):** Arquitectura cliente-servidor, protocolos HTTP/HTTPS, URLs, puertos y control de versiones con Git/GitHub.
  - **UD2 (Instalación de servidores de aplicaciones web):** Requerimientos del sistema, configuración de servidores web Apache/Nginx y SGBD MySQL/MariaDB.
- **RA2: Implanta gestores de contenidos seleccionándolos y estableciendo la configuración de sus parámetros.**  
  *(Nota informativa: Unidad Didáctica UD3 dualizada en empresa según la Guía Didáctica)*.
- **RA3: Administra gestores de contenidos adaptándolos a los requerimientos y garantizando la integridad de la información.**  
  *Abarca:*
  - **UD4 (Administración de gestores de contenidos):** Gestión de usuarios, roles y permisos, taxonomías (categorías y etiquetas), seguridad (2FA) y copias de seguridad (regla 3-2-1).

---

# 1. RESULTADO DE APRENDIZAJE 1 (RA1)
> **Prepara el entorno de desarrollo y los servidores de aplicaciones Web instalando e integrando las funcionalidades necesarias.**  
> **Valoración del RA1:** 0,0 a 10,0 Puntos (5,0 Puntos Test + 5,0 Puntos Desarrollo).

---

## 1.1 PREGUNTAS TIPO TEST [RA1] (Total: 5,0 Puntos - 0,50 ptos/pregunta)

> **Instrucciones:** Lea atentamente cada enunciado y seleccione únicamente la opción correcta (A, B, C o D). Cada error descuenta 0,125 puntos. Responda en la tabla de respuestas situada al final del bloque.

#### Pregunta 1 [RA1]
En la arquitectura cliente-servidor web, ¿cuál es el puerto estándar por defecto utilizado por el protocolo seguro HTTPS para la transmisión de información cifrada mediante SSL/TLS?
- A) Puerto 80
- B) Puerto 21
- C) Puerto 443
- D) Puerto 8080

#### Pregunta 2 [RA1]
¿Qué método de petición HTTP transfiere los parámetros del formulario integrados explícitamente dentro de la propia URL de la solicitud?
- A) Método POST
- B) Método GET
- C) Método PUT
- D) Método DELETE

#### Pregunta 3 [RA1]
Tras instalar Git en un equipo de desarrollo, ¿qué comando debe ejecutarse para establecer de forma global el nombre de usuario que firmará las confirmaciones (commits)?
- A) `git set user.name "Nombre"`
- B) `git config --global user.name "Nombre"`
- C) `git init --user "Nombre"`
- D) `git commit --user "Nombre"`

#### Pregunta 4 [RA1]
En Git, ¿cuál es la función principal de la zona conocida como *Staging Area* (Área de Preparación o Índice)?
- A) Almacenar las copias de seguridad remotas en el servidor GitHub.
- B) Servir como espacio intermedio donde se seleccionan las modificaciones que se incluirán en el próximo commit.
- C) Guardar las contraseñas cifradas de acceso al servidor SSH.
- D) Reemplazar automáticamente el directorio de trabajo sin necesidad de hacer commit.

#### Pregunta 5 [RA1]
En el servidor web Apache sobre Linux, ¿cuál es la directiva dentro de un archivo de Host Virtual que especifica la ruta absoluta del sistema de archivos donde se alojan los documentos web públicos?
- A) `ServerName`
- B) `DocumentRoot`
- C) `DirectoryIndex`
- D) `ServerAlias`

#### Pregunta 6 [RA1]
Tras instalar el servidor MySQL en Ubuntu (`sudo apt install mysql-server`), ¿qué comando de consola ejecuta el script interactivo recomendado para eliminar usuarios anónimos y deshabilitar el acceso remoto como root?
- A) `sudo mysql_secure_installation`
- B) `sudo mysql_admin_setup`
- C) `sudo systemctl secure mysql`
- D) `sudo mysql_config_wizard`

#### Pregunta 7 [RA1]
¿Qué comando de Git permite crear de forma simultánea una nueva rama llamada `caracteristica-login` y posicionar el entorno de trabajo activo en ella?
- A) `git branch caracteristica-login --switch`
- B) `git checkout -b caracteristica-login`
- C) `git merge -b caracteristica-login`
- D) `git init branch caracteristica-login`

#### Pregunta 8 [RA1]
¿Cuál es la característica principal de la arquitectura del servidor web Nginx en comparación con el modelo multihilo tradicional de Apache?
- A) Nginx asigna un proceso hijo exclusivo por cada conexión HTTP entrante.
- B) Nginx utiliza una arquitectura asíncrona orientada a eventos con bajo consumo de memoria.
- C) Nginx no soporta el procesamiento de archivos estáticos HTML.
- D) Nginx requiere obligatoriamente el sistema operativo Windows Server para funcionar.

#### Pregunta 9 [RA1]
¿Qué sentencia SQL otorga correctamente todos los privilegios sobre la base de datos `bd_iaw` al usuario `'usuario_iaw'@'localhost'`?
- A) `ALLOW ALL ON bd_iaw TO 'usuario_iaw'@'localhost';`
- B) `GRANT ALL PRIVILEGES ON bd_iaw.* TO 'usuario_iaw'@'localhost';`
- C) `SET PERMISSIONS ON bd_iaw.* FOR 'usuario_iaw'@'localhost';`
- D) `GRANT ALL ON DATABASE bd_iaw USER 'usuario_iaw';`

#### Pregunta 10 [RA1]
En la plataforma GitHub, ¿cómo se denomina la acción mediante la cual se propone al propietario de un repositorio original la incorporación de cambios realizados en un repositorio bifurcado (*fork*)?
- A) Merge Request Local
- B) Commit Push
- C) Pull Request (PR)
- D) Fork Sync

---

### HOJA DE RESPUESTAS - 1.1 TIPO TEST [RA1]

> **Instrucciones:** Anote la letra correspondiente a la respuesta elegida (A, B, C o D) en la casilla adyacente a cada número de pregunta.

| Pregunta | Respuesta [RA1] |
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

---

## 1.2 PREGUNTAS CORTAS DE DESARROLLO [RA1] (Total: 5,0 Puntos - 1,0 pto/pregunta)

> **Instrucciones:** Responda razonadamente a las siguientes 5 preguntas de desarrollo corto centradas en los contenidos del Resultado de Aprendizaje 1 (UD1 y UD2).

#### Pregunta 1.2.1 [RA1] — Git y Control de Versiones (1,0 Punto)
Imagina que te encuentras trabajando en la rama `main` de un proyecto web en Git.
1. Indique el comando exacto para crear y situarse en una nueva rama llamada `mejora-interfaz`.
2. Suponga que realiza modificaciones en el archivo `index.html`. Escriba los comandos para añadir el archivo al área de staging y confirmar los cambios con el mensaje `"Añadido nuevo encabezado"`.
3. Detalle la secuencia de comandos para regresar a la rama `main` y fusionar en ella el trabajo realizado en `mejora-interfaz`.

#### Pregunta 1.2.2 [RA1] — Apache y Servidores Web (1,0 Punto)
Un administrador necesita configurar un sitio web denominado `tienda.local` en un servidor Ubuntu con Apache.
1. Indique el comando de consola para crear el directorio de contenidos `/var/www/tienda` y asignar su propiedad al usuario del servidor web (`www-data`).
2. Escriba la estructura esencial del fichero Host Virtual (`/etc/apache2/sites-available/tienda.conf`) definiendo el puerto 80, el `ServerName` y el `DocumentRoot`.
3. Muestre los comandos de consola para habilitar dicho sitio virtual y recargar la configuración del servicio Apache.

#### Pregunta 1.2.3 [RA1] — Bases de Datos MySQL (1,0 Punto)
Antes de instalar un gestor de contenidos, se debe preparar la base de datos en MySQL desde la consola interactiva (`mysql -u root -p`).
Escriba la sintaxis SQL exacta para:
1. Crear la base de datos `cms_db` con codificación de caracteres `utf8mb4` y cotejamiento `utf8mb4_unicode_ci`.
2. Crear el usuario `cms_user` en `localhost` con la contraseña `'PassSegura2026!'`.
3. Conceder todos los privilegios a `cms_user` sobre `cms_db`, aplicar los cambios con `FLUSH PRIVILEGES` y salir de MySQL.

#### Pregunta 1.2.4 [RA1] — Protocolos Web y Cifrado (1,0 Punto)
Explicación conceptual de la seguridad web:
1. Detalle la diferencia operativa y de seguridad entre el protocolo HTTP y el protocolo HTTPS.
2. Explique brevemente qué papel juegan los certificados digitales X.509 y el protocolo TLS/SSL en el establecimiento de un canal seguro en el puerto 443.

#### Pregunta 1.2.5 [RA1] — Gestión de Errores en Git (1,0 Punto)
Compare el efecto exacto de las siguientes tres operaciones en Git cuando un desarrollador desea deshacer o modificar cambios:
1. `git checkout -- archivo.txt` (o `git restore archivo.txt`).
2. `git reset HEAD archivo.txt` (o `git restore --staged archivo.txt`).
3. `git reset --hard HEAD~1`.

---

# 2. RESULTADO DE APRENDIZAJE 3 (RA3)
> **Administra gestores de contenidos adaptándolos a los requerimientos y garantizando la integridad de la información.**  
> **Valoración del RA3:** 0,0 a 10,0 Puntos (5,0 Puntos Test + 5,0 Puntos Desarrollo).

---

## 2.1 PREGUNTAS TIPO TEST [RA3] (Total: 5,0 Puntos - 0,50 ptos/pregunta)

> **Instrucciones:** Lea atentamente cada enunciado y seleccione únicamente la opción correcta (A, B, C o D). Cada error descuenta 0,125 puntos. Responda en la tabla de respuestas situada al final del bloque.

#### Pregunta 11 [RA3]
En la gestión de usuarios predefinidos en WordPress, ¿qué perfil permite redactar y modificar artículos propios pero **impide publicarlos directamente**, requiriendo la aprobación de un Editor o Administrador?
- A) Suscriptor
- B) Colaborador
- C) Autor
- D) Editor

#### Pregunta 12 [RA3]
¿Cuál es la diferencia estructural en WordPress entre las **Categorías** y las **Etiquetas**?
- A) Las categorías son no jerárquicas y las etiquetas permiten crear subetiquetas jerárquicas.
- B) Las categorías son jerárquicas (admiten subcategorías) para organizar temas amplios, mientras que las etiquetas no son jerárquicas y definen conceptos específicos.
- C) Las etiquetas son obligatorias para publicar y las categorías son opcionales.
- D) No existe ninguna diferencia funcional entre ambas.

#### Pregunta 13 [RA3]
En la administración y mantenimiento de CMS, ¿qué exige la regla de copias de seguridad conocida como **3-2-1**?
- A) Guardar 3 copias en la misma máquina, en 2 carpetas distintas y 1 en la nube.
- B) Mantener al menos 3 copias de los datos, en 2 soportes o medios diferentes, y conservar al menos 1 copia fuera de las instalaciones (*offsite* / nube).
- C) Realizar 3 copias diarias durante 2 semanas y guardarlas durante 1 mes.
- D) Instalar 3 plugins de backup en 2 servidores web diferentes.

#### Pregunta 14 [RA3]
¿Qué mecanismo de seguridad en el inicio de sesión de un CMS requiere introducir un código temporal dinámico generado en el móvil además de la contraseña habitual?
- A) Cifrado estático HTTP
- B) Autenticación de Dos Factores (2FA)
- C) Módulo `mod_rewrite`
- D) Filtro por archivo `.htaccess`

#### Pregunta 15 [RA3]
¿Cuáles son los dos componentes fundamentales que deben respaldarse de forma obligatoria para garantizar la restauración completa de un sitio WordPress?
- A) Los archivos del núcleo/temas/uploads y la base de datos MySQL relacional.
- B) Únicamente el archivo `index.php` y el archivo `style.css`.
- C) La memoria RAM del servidor y el historial de navegación del administrador.
- D) El certificado SSL y el registro de nombres de dominio DNS.

#### Pregunta 16 [RA3]
En un servidor Linux, ¿cuáles son los permisos de sistema de archivos recomendados para los directorios y archivos estándar de un CMS WordPress respectivamente?
- A) Directorios `777` y Archivos `777`
- B) Directorios `755` y Archivos `644`
- C) Directorios `600` y Archivos `400`
- D) Directorios `700` y Archivos `755`

#### Pregunta 17 [RA3]
¿Qué rol de usuario en WordPress es el único facultado para instalar nuevos plugins, modificar el tema activo del sitio y editar los ajustes generales del sistema?
- A) Editor
- B) Autor
- C) Administrador
- D) Colaborador

#### Pregunta 18 [RA3]
¿Qué herramienta de consola propia de MySQL permite exportar la estructura y los datos de una base de datos en un archivo con extensión `.sql` para realizar copias de seguridad?
- A) `mysqladmin`
- B) `mysqldump`
- C) `mysqlcheck`
- D) `mysqlimport`

#### Pregunta 19 [RA3]
¿Por qué es vital mantener permanentemente actualizados el núcleo (core), los temas y los plugins de un gestor de contenidos?
- A) Porque de lo contrario el servidor web apaga automáticamente el servicio cada 24 horas.
- B) Para corregir vulnerabilidades de seguridad conocidas que podrían ser explotadas por atacantes.
- C) Porque las actualizaciones eliminan automáticamente todos los comentarios de los usuarios.
- D) Porque es obligatorio según la licencia GPL para mantener el software activo.

#### Pregunta 20 [RA3]
¿Qué herramienta de administración permite registrar y auditar las acciones realizadas por los distintos usuarios (inicios de sesión, edición de páginas, borrado de contenidos) dentro de un CMS?
- A) Registros de actividad (*Activity Logs*)
- B) Inspección de archivos `.zip`
- C) Herramientas de depuración CSS
- D) Gestor de plantillas HTML

---

### HOJA DE RESPUESTAS - 2.1 TIPO TEST [RA3]

> **Instrucciones:** Anote la letra correspondiente a la respuesta elegida (A, B, C o D) en la casilla adyacente a cada número de pregunta.

| Pregunta | Respuesta [RA3] |
| :---: | :---: |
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

## 2.2 PREGUNTAS CORTAS DE DESARROLLO [RA3] (Total: 5,0 Puntos - 1,0 pto/pregunta)

> **Instrucciones:** Responda razonadamente a las siguientes 5 preguntas de desarrollo corto centradas en los contenidos del Resultado de Aprendizaje 3 (UD4).

#### Pregunta 2.2.1 [RA3] — Control de Accesos y Roles en CMS (1,0 Punto)
Un portal de noticias corporativo implementado en WordPress requiere organizar su equipo de trabajo.
1. Describa las responsabilidades y permisos del rol de **Editor** frente al rol de **Colaborador**.
2. Explique por qué el rol de Colaborador no puede publicar directamente sus entradas en el sitio web y qué perfil debe intervenir para revisarlas y publicarlas.

#### Pregunta 2.2.2 [RA3] — Estrategia de Copias de Seguridad (1,0 Punto)
Explique la aplicación práctica de la regla de respaldo **3-2-1** para un sitio de comercio electrónico alojado en un servidor VPS:
1. Indique qué datos específicos deben respaldarse.
2. Defina qué significa guardar 3 copias, en 2 soportes diferentes y 1 ubicación *offsite*, citando ejemplos concretos de soportes (ej. NAS, almacenamiento en la nube).

#### Pregunta 2.2.3 [RA3] — Taxonomía y Estructuración de Contenidos (1,0 Punto)
Para un blog de tecnología y ciberseguridad:
1. Diseñe una estructura jerárquica de 2 **Categorías** principales (con 2 subcategorías cada una).
2. Proponga 4 **Etiquetas** relevantes no jerárquicas y justifique la diferencia conceptual entre usar categorías o etiquetas al clasificar un artículo sobre "Vulnerabilidades en WordPress".

#### Pregunta 2.2.4 [RA3] — Seguridad y Bastionado (*Hardening*) en CMS (1,0 Punto)
Menciones y justifique 3 medidas esenciales de seguridad técnica para proteger una instalación de WordPress contra accesos no autorizados y ataques de fuerza bruta (ej. uso de 2FA, limitación de intentos de login, protección del archivo `wp-config.php`).

#### Pregunta 2.2.5 [RA3] — Plan de Recuperación ante Desastres (*Disaster Recovery*) (1,0 Punto)
Ante un fallo grave del servidor web, se necesita restaurar un CMS WordPress en un nuevo servidor Ubuntu limpio:
1. Indique la secuencia de pasos para restaurar la base de datos a partir del archivo `backup.sql`.
2. Explique cómo se restauran los archivos web comprimidos (`backup_files.tar.gz`) en la ruta `/var/www/html` y la verificación necesaria en el archivo `wp-config.php`.

---

## ANEXO PARA EL PROFESORADO: SOLUCIONARIO Y CRITERIOS DE EVALUACIÓN

### 1. Solucionario Bloque Tipo Test

#### 1.1 Solucionario Test RA1 (Preguntas 1 a 10)

| Pregunta | Respuesta | Justificación Teórica [RA1] |
| :---: | :---: | :--- |
| **1** | **C** | El protocolo seguro HTTPS utiliza el puerto bien conocido **443** con cifrado TLS/SSL. |
| **2** | **B** | El método **GET** envía los parámetros codificados en la propia URL visible del navegador. |
| **3** | **B** | El comando oficial de Git es `git config --global user.name "Nombre"`. |
| **4** | **B** | El *Staging Area* es el espacio intermedio donde se preparan los archivos antes de confirmar el commit. |
| **5** | **B** | La directiva `DocumentRoot` en Apache especifica el directorio raíz que contiene los archivos web. |
| **6** | **A** | El script interactivo oficial de bastionado tras la instalación de MySQL es `mysql_secure_installation`. |
| **7** | **B** | `git checkout -b <nombre>` crea la rama y conmuta a ella de forma inmediata. |
| **8** | **B** | Nginx destaca por su arquitectura asíncrona orientada a eventos con consumo óptimo de memoria. |
| **9** | **B** | La sintaxis SQL correcta es `GRANT ALL PRIVILEGES ON bd_iaw.* TO 'usuario_iaw'@'localhost';`. |
| **10** | **C** | Un **Pull Request (PR)** en GitHub es la solicitud formal para integrar cambios desde un fork al repositorio original. |

#### 2.1 Solucionario Test RA3 (Preguntas 11 a 20)

| Pregunta | Respuesta | Justificación Teórica [RA3] |
| :---: | :---: | :--- |
| **11** | **B** | El rol **Colaborador** redacta borradores pero no tiene permiso para publicar ni subir archivos multimedia. |
| **12** | **B** | Las **Categorías** son jerárquicas (permiten subcategorías) y las **Etiquetas** son independientes y específicas. |
| **13** | **B** | La regla **3-2-1** exige 3 copias de seguridad, en 2 medios distintos y al menos 1 copia almacenada fuera de las instalaciones (*offsite* / nube). |
| **14** | **B** | La **Autenticación de Dos Factores (2FA)** añade un código dinámico temporal enviado al dispositivo móvil del usuario. |
| **15** | **A** | La restauración completa exige respaldar tanto la **base de datos relacional MySQL** como la carpeta de **archivos web** (núcleo, temas, plugins, uploads). |
| **16** | **B** | Por seguridad en Linux, se recomiendan permisos **755** para directorios y **644** para archivos pertenecientes al usuario del servidor web (`www-data`). |
| **17** | **C** | El rol de **Administrador** posee control total del sistema, incluyendo instalación de plugins, temas y configuración general. |
| **18** | **B** | La utilidad de comandos propia de MySQL para volcado de base de datos es `mysqldump`. |
| **19** | **B** | Mantener el software actualizado es la medida primordial para corregir fallos y vulnerabilidades de seguridad conocidas. |
| **20** | **A** | Los **Activity Logs** (registros de actividad) permiten auditar las acciones realizadas por los usuarios en el CMS. |

---

### 2. Solucionario y Rúbrica Bloque de Desarrollo

#### 1.2 Soluciones Desarrollo RA1

- **Pregunta 1.2.1 [RA1] — Git Ramas y Merge (1,0 Puntos):**
  1. `git checkout -b mejora-interfaz` *(0,3 ptos)*
  2. `git add index.html` y `git commit -m "Añadido nuevo encabezado"` *(0,3 ptos)*
  3. `git checkout main` seguido de `git merge mejora-interfaz` *(0,4 ptos)*

- **Pregunta 1.2.2 [RA1] — Apache Host Virtual (1,0 Puntos):**
  1. `sudo mkdir -p /var/www/tienda` y `sudo chown -R www-data:www-data /var/www/tienda` *(0,3 ptos)*
  2. Estructura `<VirtualHost *:80>`, `ServerName tienda.local`, `DocumentRoot /var/www/tienda` *(0,4 ptos)*
  3. `sudo a2ensite tienda.conf` y `sudo systemctl reload apache2` *(0,3 ptos)*

- **Pregunta 1.2.3 [RA1] — SQL MySQL (1,0 Puntos):**
  1. `CREATE DATABASE cms_db DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;` *(0,3 ptos)*
  2. `CREATE USER 'cms_user'@'localhost' IDENTIFIED BY 'PassSegura2026!';` *(0,3 ptos)*
  3. `GRANT ALL PRIVILEGES ON cms_db.* TO 'cms_user'@'localhost'; FLUSH PRIVILEGES; EXIT;` *(0,4 ptos)*

- **Pregunta 1.2.4 [RA1] — Protocolos Web y Cifrado (1,0 Puntos):**
  1. Explicación de HTTP (texto plano, puerto 80) vs HTTPS (cifrado asimétrico/simétrico, puerto 443) *(0,5 ptos)*.
  2. Función del certificado X.509 para autenticar el servidor y TLS/SSL para establecer el canal seguro *(0,5 ptos)*.

- **Pregunta 1.2.5 [RA1] — Gestión de Errores Git (1,0 Puntos):**
  1. `git checkout -- file`: Descarta los cambios del directorio de trabajo volviendo al último commit *(0,33 ptos)*.
  2. `git reset HEAD file`: Saca el archivo de la zona de staging manteniéndolo en el directorio de trabajo *(0,33 ptos)*.
  3. `git reset --hard HEAD~1`: Elimina el último commit y descarta destructivamente todos los cambios locales *(0,34 ptos)*.

#### 2.2 Soluciones Desarrollo RA3

- **Pregunta 2.2.1 [RA3] — Roles WordPress (1,0 Puntos):**
  1. Editor (gestión completa de todos los contenidos) vs Colaborador (solo redacta borradores sin publicar) *(0,5 ptos)*.
  2. Justificación de seguridad editorial: el borrador queda en "Pendiente de revisión" y debe ser publicado por un Editor o Administrador *(0,5 ptos)*.

- **Pregunta 2.2.2 [RA3] — Regla 3-2-1 (1,0 Puntos):**
  1. Datos a respaldar: Base de datos SQL + Archivos/Uploads *(0,3 ptos)*.
  2. 3 copias (original + 2 backups), 2 soportes (disco local SSD + NAS), 1 offsite (nube Google Drive / AWS S3) *(0,7 ptos)*.

- **Pregunta 2.2.3 [RA3] — Taxonomía CMS (1,0 Puntos):**
  1. 2 categorías principales con 2 subcategorías (ej. *Ciberseguridad -> Vulnerabilidades, Malware*) *(0,4 ptos)*.
  2. 4 etiquetas (ej. `#wordpress`, `#patch`, `#cve-2026`, `#php`) y justificación jerárquica vs temática puntual *(0,6 ptos)*.

- **Pregunta 2.2.4 [RA3] — Hardening CMS (1,0 Puntos):**
  Explicación de 3 medidas: 2FA obligatorio, limitación de reintentos de login (*Limit Login Attempts*) y denegación de ejecución de scripts PHP en `/uploads` o protección de `wp-config.php` en `.htaccess` *(1,0 pto)*.

- **Pregunta 2.2.5 [RA3] — Disaster Recovery (1,0 Puntos):**
  1. Importación SQL: `mysql -u usuario -p cms_db < backup.sql` *(0,5 ptos)*.
  2. Descompresión de archivos `tar -xzvf backup_files.tar.gz -C /var/www/html` y verificación de credenciales DB en `wp-config.php` *(0,5 ptos)*.
