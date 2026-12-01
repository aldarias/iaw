# Instalación y gestión de XAMPP en Linux Ubuntu 24.04

Guía basada en la documentación de la **UD.3 Instalación de Gestores de Contenidos** para desplegar la pila de software XAMPP (Apache + MySQL + PHP + phpMyAdmin) en Ubuntu 24.04.

---

## 1. Proceso de instalación

### Paso 1: Descargar XAMPP
Descarga el instalador para Linux desde la página oficial de Apache Friends o directamente desde la terminal mediante `wget`:

```bash
wget https://sourceforge.net/projects/xampp/files/XAMPP%20Linux/8.2.12/xampp-linux-x64-8.2.12-0-installer.run
```

### Paso 2: Dar permisos de ejecución y lanzar el asistente
Asigna permisos de ejecución al archivo descargado y ejecútalo como superusuario:

```bash
sudo chmod +x xampp-linux-x64-8.2.12-0-installer.run
sudo ./xampp-linux-x64-8.2.12-0-installer.run
```

Durante el asistente gráfico de instalación, avanza pulsando **Next > Next > Finish**. Por defecto, XAMPP se instalará en el directorio `/opt/lampp`.

### Paso 3: Iniciar y comprobar la instalación
Arranca los servicios de XAMPP desde la terminal:

```bash
sudo /opt/lampp/lampp start
```

Para comprobar que funciona correctamente, abre el navegador web y accede a:
* **URL de comprobación:** `http://localhost`

---

## 2. Rutas y archivos importantes

En una instalación estándar de XAMPP en Linux, todos los archivos se alojan bajo `/opt/lampp`:

* **Carpeta raíz de Apache (DocumentRoot):** `/opt/lampp/htdocs`
  *(Aquí es donde debes alojar tus proyectos web y carpetas de CMS).*
* **Fichero de configuración de Apache:** `/opt/lampp/etc/httpd.conf`
* **Fichero de configuración de PHP (`php.ini`):** `/opt/lampp/etc/php.ini`

---

## 3. Gestión de servicios (Arrancar, reiniciar y apagar)

Para controlar todos los servicios incluidos en la pila XAMPP (Apache, MySQL y ProFTPD) desde la terminal, utiliza el script `lampp` con permisos de administrador:

* **Arrancar XAMPP:**
  ```bash
  sudo /opt/lampp/lampp start
  ```
* **Reiniciar XAMPP:** *(útil tras modificar `php.ini` o `httpd.conf`)*
  ```bash
  sudo /opt/lampp/lampp restart
  ```
* **Apagar / Detener XAMPP:**
  ```bash
  sudo /opt/lampp/lampp stop
  ```

---

## 4. Acceso a phpMyAdmin

Una vez arrancados los servicios de XAMPP, puedes administrar tus bases de datos MySQL/MariaDB de forma visual accediendo desde tu navegador web a la siguiente dirección:

* **URL de phpMyAdmin:** `http://localhost/phpmyadmin`


# 5. Como puedo hacer para poder acceder a la carpeta /opt/lampp/htdocs desde el usuario y crear una página

He generado el archivo `permisos_htdocs.md` detallando las dos formas de asignar permisos a tu usuario en Ubuntu para trabajar en `/opt/lampp/htdocs` y los pasos para crear y visualizar tu primera página web de prueba.

## Acceso a `/opt/lampp/htdocs` y creación de páginas desde el usuario

Por defecto, al instalar XAMPP con privilegios de administrador (`sudo`), la carpeta `/opt/lampp/htdocs` pertenece al usuario `root`, lo que impide que tu usuario normal pueda crear, editar o eliminar archivos directamente desde el explorador de archivos o un editor de código.

A continuación se explica cómo configurar los permisos de forma segura y crear tu primera página web.

---

### 1. Configurar permisos de acceso para tu usuario

Existen dos métodos habituales para trabajar cómodamente. El **Método A** es el más recomendado en entornos de desarrollo local, mientras que el **Método B** sigue la estructura de grupos web estándar (como se muestra en los apuntes para WordPress).

#### Método A: Cambiar el propietario de `htdocs` a tu usuario (Recomendado para desarrollo local)

Si eres el único usuario que va a programar en el equipo, la forma más sencilla es asignarte la propiedad de la carpeta `htdocs`:

1. Abre una terminal y ejecuta el siguiente comando (la variable `$USER` tomará automáticamente el nombre de tu usuario actual):
   ```bash
   sudo chown -R $USER:$USER /opt/lampp/htdocs
   ```

2. Asegúrate de que los permisos de lectura y escritura estén activos:
   ```bash
   sudo chmod -R 755 /opt/lampp/htdocs
   ```

#### Método B: Usar el grupo `www-data` o `daemon` (Entorno multiusuario / CMS)

Si prefieres mantener el propietario del servidor web (por ejemplo, para evitar problemas de subida de archivos en CMS como WordPress):

1. Añade tu usuario al grupo del servidor web (`www-data` o `daemon`, dependiendo de la configuración de Apache en XAMPP):
   ```bash
   sudo usermod -a -G www-data $USER
   ```

2. Cambia el propietario y los permisos de la carpeta para que el grupo tenga control total:
   ```bash
   sudo chown -R www-data:www-data /opt/lampp/htdocs
   sudo chmod -R 775 /opt/lampp/htdocs
   ```

> **Nota importante:** Si utilizas este segundo método, debes **cerrar la sesión de Ubuntu y volver a iniciarla** (o reiniciar) para que los cambios de grupo surtan efecto.

---

### 2. Crear una nueva página web

Una vez configurados los permisos, ya puedes trabajar sin usar `sudo`.

#### Paso 1: Crear la carpeta del proyecto
Crea un directorio para tu sitio web dentro de `htdocs` (por ejemplo, `mi_pagina`):

```bash
mkdir /opt/lampp/htdocs/mi_pagina
```

#### Paso 2: Crear el archivo principal (`index.html` o `index.php`)
Crea un archivo de prueba dentro de esa carpeta. Puedes hacerlo desde la terminal o abriendo la carpeta con tu editor favorito (como VS Code).

Por ejemplo, creando un archivo `index.php` desde la terminal:

```bash
cat << 'EOF' > /opt/lampp/htdocs/mi_pagina/index.php
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Mi primera página en XAMPP</title>
</head>
<body>
    <h1>¡Hola mundo desde Ubuntu 24.04!</h1>
    <p>Fecha y hora del servidor: <?php echo date('d/m/Y H:i:s'); ?></p>
</body>
</html>
EOF
```

#### Paso 3: Visualizar la página en el navegador
1. Asegúrate de que XAMPP está encendido:
   ```bash
   sudo /opt/lampp/lampp start
   ```
2. Abre tu navegador web y accede a la ruta correspondiente a la carpeta que acabas de crear:
   * **URL:** `http://localhost/mi_pagina`
