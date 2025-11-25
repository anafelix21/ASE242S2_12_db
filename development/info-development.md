# Elaboración de script de implementación de base de datos

INFORME DE IMPLEMENTACIÓN E INSERCIÓN DE BASE DE DATOS
Proyecto: PochitoWeb
1. Introducción

El presente informe describe detalladamente el proceso de creación, estructuración e inserción de registros en la base de datos PochitoWeb, desarrollada en MySQL.
El objetivo principal es implementar una base de datos funcional que permita la gestión integral de usuarios, administradores, productos, pedidos y reclamos del negocio Carnicería Pochito.
A continuación, se presentan las sentencias SQL explicadas paso a paso, junto con la descripción de su función dentro del sistema.

2. Implementación de la Base de Datos
2.1 Creación de la base de datos

En primer lugar, se eliminó la base de datos si existía previamente para evitar conflictos. Luego, se creó una nueva base de datos llamada pochitoweb y se activó para trabajar sobre ella:

DROP DATABASE IF EXISTS pochitoweb;
CREATE DATABASE pochitoweb;
USE pochitoweb;

2.2 Creación de tablas principales
2.2.1 Tabla usuarios

Registra los datos personales de los clientes que utilizan la plataforma.
Incluye información como nombres, apellidos, correo electrónico, contraseña y datos opcionales como DNI y dirección.

2.2.2 Tabla administradores

Contiene la información de los administradores del sistema, responsables de gestionar la página web y sus productos.
Se incluye un campo fecha_creacion que almacena la fecha de registro del administrador.

2.2.3 Tabla categorias

Define los grupos de productos disponibles en la tienda, como “Carne de Res”, “Carne de Pollo”, “Parrillas”, entre otros.
El campo nombre es único para evitar duplicaciones.

2.3 Creación de tablas relacionadas con productos
2.3.1 Tabla productos

Registra los datos de los productos, incluyendo su nombre, descripción, precio, imagen, stock y la categoría a la que pertenece.
El campo categoria_id se vincula con la tabla categorias mediante una clave foránea, lo que garantiza la integridad referencial.

2.3.2 Tabla producto_categorias

Establece la relación muchos a muchos entre productos y categorías.
Esto permite que un producto pertenezca a más de una categoría si se desea.
Contiene dos claves foráneas que enlazan con productos y categorias.

2.4 Creación de tablas de pedidos
2.4.1 Tabla pedidos

Guarda los datos generales de cada compra, como el usuario que realizó el pedido, subtotal, IGV, costo de envío, método de pago y dirección.
El campo usuario_id se relaciona con la tabla usuarios para identificar al comprador.

2.4.2 Tabla pedido_items

Contiene los detalles de cada pedido, registrando los productos adquiridos, su precio unitario, cantidad y subtotal.
Está vinculada con la tabla pedidos mediante una clave foránea.

2.5 Creación del carrito de compras
2.5.1 Tabla carrito

Permite almacenar temporalmente los productos que el usuario selecciona antes de finalizar la compra.
Relaciona al usuario con los productos elegidos y registra la cantidad y la fecha de agregado.

2.6 Creación de tablas de reclamos y recomendaciones
2.6.1 Tabla reclamos

Permite a los usuarios registrar quejas o reclamos sobre productos o servicios.
Cada reclamo se relaciona con el usuario que lo envió y se guarda con una fecha y tipo predefinido (“reclamo”).

2.6.2 Tabla recomendaciones

Recoge las sugerencias o comentarios positivos enviados por los usuarios.
También mantiene relación directa con la tabla usuarios.

2.7 Creación de usuarios de MySQL

Finalmente, se crean usuarios con permisos de acceso a la base de datos para pruebas y administración:

CREATE USER IF NOT EXISTS 'wilfredo'@'%' IDENTIFIED BY '12345678';
CREATE USER IF NOT EXISTS 'jimena'@'%' IDENTIFIED BY 'jimena123456';
GRANT ALL PRIVILEGES ON pochitoweb.* TO 'wilfredo'@'%';
GRANT ALL PRIVILEGES ON pochitoweb.* TO 'jimena'@'%';
FLUSH PRIVILEGES;


Estos usuarios cuentan con permisos completos sobre la base de datos pochitoweb.

2.8 Verificación de estructura

Para confirmar la correcta creación de tablas y registros, se ejecutan las siguientes sentencias:

SHOW TABLES;
SELECT COUNT(*) AS total_usuarios FROM usuarios;
SELECT COUNT(*) AS total_productos FROM productos;
SELECT COUNT(*) AS total_categorias FROM categorias;
SELECT COUNT(*) AS total_admins FROM administradores;


Estas consultas permiten verificar que las tablas existen y que se insertaron datos correctamente.

3. Inserción de Registros
3.1 Inserción de categorías base

Se insertan las categorías principales del negocio para clasificar los productos:

INSERT IGNORE INTO categorias (nombre) VALUES
('Carne de Res / Vacuno'),
('Carne de Cerdo'),
('Carne de Pollo'),
('Todo para Asar'),
('Cuchillos y Utensilios'),
('Parrillas y Soportes'),
('Limpieza y Mantenimiento'),
('Combustible y Encendido'),
('Equipos adicionales');


Estas categorías representan los distintos tipos de productos que ofrece la tienda.

3.2 Inserción de productos base

Se cargan veinte productos con sus respectivos datos, precios, imágenes y stock inicial.
Cada producto está asociado a una categoría mediante el campo categoria_id:

INSERT INTO productos (nombre, descripcion, precio, tiene_oferta, imagen, stock, categoria_id)
VALUES (...);


Los productos incluyen carnes de res, cerdo, pollo, artículos para parrillas y utensilios complementarios.

3.3 Relación producto–categoría

Se establece la relación entre cada producto y su categoría con la tabla producto_categorias:

INSERT INTO producto_categorias (producto_id, categoria_id) VALUES (...);


Esto asegura que los productos se muestren correctamente en sus respectivas categorías dentro del sistema.

3.4 Inserción de usuarios de prueba

Se crean dos usuarios de base de datos (wilfredo y jimena) con acceso completo a la base de datos para realizar pruebas de conexión, lectura y escritura.

4. Resumen General del Proceso
Etapa	Acción	Descripción General
1	Creación de la base de datos	Se genera la base pochitoweb para almacenar toda la información.
2	Creación de tablas base	Se definen las tablas de usuarios, administradores y categorías.
3	Creación de tablas relacionales	Se crean productos, pedidos, carrito, reclamos y relaciones.
4	Inserción de datos base	Se insertan categorías y productos iniciales.
5	Creación de usuarios de prueba	Se asignan usuarios con privilegios de acceso.
6	Verificación	Se ejecutan consultas para comprobar la correcta implementación.
5  Conclusión

La implementación de la base de datos PochitoWeb permite gestionar de manera estructurada y eficiente los datos del negocio.
Cada tabla está diseñada con claves primarias y foráneas que garantizan la integridad y coherencia de la información.
El proceso de inserción de datos base facilita las pruebas iniciales del sistema, asegurando una correcta relación entre productos, categorías y usuarios.
Con ello, la base de datos queda lista para integrarse con la aplicación web y administrar operaciones reales del comercio.