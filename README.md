Tecnologías utilizadas

PHP 8+

MySQL (XAMPP / phpMyAdmin)

PDO (conexión segura)

HTML5

Git (control de versiones)

Estructura del Proyecto
tienda_php/
│── conexion.php
│── create.php
│── store.php
│── list.php
│── edit.php
│── update.php
│── delete.php

Configuración de Base de Datos
CREATE DATABASE inventario;
USE inventario;

CREATE TABLE productos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100),
    precio DECIMAL(10,2)
);

¿Cómo ejecutar?
Copiar la carpeta tienda_php dentro de:

C:\xampp\htdocs\
Abrir XAMPP y encender:

✔ Apache
✔ MySQL

3️ En el navegador ir a:
http://localhost/tienda_php/list.php

Git básico

git init
git add .
git commit -m "Versión inicial CRUD"

