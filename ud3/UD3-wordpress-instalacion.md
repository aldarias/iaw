# Instalación de WordPress

Nuestro siguiente movimiento será instalar el CMS WordPress, que será el que utilizaremos en IAW para crear nuestros sitios web. En primer lugar deberemos crear una base de datos de nombre `wordpress_db`.

## 1. Preparación y Descarga

1. **Abrimos phpMyAdmin:**
   * Abrimos `http://localhost/phpmyadmin`
   * Creamos la base de datos con nombre `wordpress_db`

2. **Descargamos WordPress:**
   * Desde la web oficial: `https://es.wordpress.org/download/`
   * O mediante terminal:
     ```bash
     wget https://es.wordpress.org/latest-es_ES.zip
     unzip latest-es_ES.zip
     ```

3. **Movemos el contenido descargado a la carpeta `htdocs`** que hay dentro de nuestra instalación de XAMPP (podemos renombrarlo si queremos):
   ```bash
   sudo mv ./wordpress /opt/lampp/htdocs/miweb
   ```

4. **Ajustamos los permisos para tener acceso:**
   ```bash
   sudo chown -R www-data:www-data /opt/lampp/htdocs/miweb
   sudo chmod -R 775 /opt/lampp/htdocs/miweb
   sudo usermod -a -G www-data TU_USUARIO
   ```
   *(Recordad cerrar sesión y volver a entrar para que el usuario se añada al grupo)*

---

## 2. Configurar WordPress

Ahora debemos configurar WordPress para poder empezar a trabajar:

1. **Crear el archivo de configuración:**
   ```bash
   cd /opt/lampp/htdocs/miweb
   sudo cp wp-config-sample.php wp-config.php
   ```

2. **Busca y cambia estas líneas** en el archivo `wp-config.php`:
   ```php
   define('DB_NAME', 'wordpress_db');
   define('DB_USER', 'root');
   define('DB_PASSWORD', '');
   define('DB_HOST', 'localhost');
   ```

---

## 3. Instalación desde el Navegador

Finalmente haremos unas últimas configuraciones desde el navegador:

1. Entra al sitio web: `http://localhost/miweb`
2. Escribe el título del sitio
3. Crea un usuario administrador
4. Define una contraseña
5. Haz clic en **Instalar WordPress**