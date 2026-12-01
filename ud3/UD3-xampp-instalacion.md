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