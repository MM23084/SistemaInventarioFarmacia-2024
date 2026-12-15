# Sistema de Inventario y Ventas para Farmacia

![Java](https://img.shields.io/badge/Java-8-orange?logo=openjdk&logoColor=white)
![NetBeans](https://img.shields.io/badge/NetBeans-Java%20Swing-blue)
![MySQL](https://img.shields.io/badge/MySQL-8.0-informational?logo=mysql&logoColor=white)
![Licencia](https://img.shields.io/badge/licencia-No%20especificada-lightgrey)

Aplicación de escritorio desarrollada en **Java Swing** para administrar el inventario, las ventas y los datos básicos de una farmacia. El sistema utiliza **MySQL** para la persistencia de datos y ofrece permisos diferenciados para administradores y asistentes.

## Funcionalidades

- Inicio de sesión con roles de usuario.
- Gestión de usuarios.
- Registro, modificación y eliminación de clientes.
- Registro, modificación y eliminación de proveedores.
- Administración de productos y existencias.
- Creación de ventas y detalle de productos vendidos.
- Actualización automática del inventario después de una venta.
- Consulta del historial de ventas.
- Generación de comprobantes de venta en PDF.
- Configuración de los datos de la farmacia.
- Visualización de gráficos de ventas por fecha.

## Roles y permisos

| Rol | Acceso disponible |
|---|---|
| Administrador | Gestión completa: usuarios, clientes, proveedores, productos, ventas y configuración |
| Asistente | Operaciones de venta y consultas; sin acceso a productos, proveedores, usuarios y configuración |

## Tecnologías

- Java 8
- Java Swing
- Apache Ant / NetBeans
- JDBC
- MySQL 8
- iText PDF
- JFreeChart
- JCalendar

Las bibliotecas requeridas se encuentran incluidas en `librerias/`, `dist/lib/` y `Librerias-usadas/`.

## Requisitos

- JDK 8
- Apache NetBeans IDE
- MySQL 8 o compatible
- Conector JDBC MySQL incluido en el proyecto

## Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/MM23084/SistemaInventarioFarmacia-2024.git
cd SistemaInventarioFarmacia-2024
```

### 2. Crear la base de datos

El proyecto espera una base de datos llamada `farmaciafinal` y la conexión está configurada para un servidor local:

```text
jdbc:mysql://localhost:3306/farmaciafinal
usuario: root
contraseña: vacía
```

No se incluye un archivo SQL de creación de esquema en el repositorio. Cree manualmente las tablas utilizadas por la aplicación:

- `usuarios`
- `clientes`
- `proveedor`
- `productos`
- `ventas`
- `detalle`
- `config`

La estructura principal esperada por las consultas incluye:

```sql
CREATE DATABASE IF NOT EXISTS farmaciafinal
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;

USE farmaciafinal;

CREATE TABLE usuarios (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    correo VARCHAR(100) NOT NULL UNIQUE,
    pass VARCHAR(255) NOT NULL,
    rol VARCHAR(50) NOT NULL
);

CREATE TABLE clientes (
    id INT AUTO_INCREMENT PRIMARY KEY,
    dni VARCHAR(20),
    nombre VARCHAR(100) NOT NULL,
    telefono VARCHAR(30),
    direccion VARCHAR(255)
);

CREATE TABLE proveedor (
    id INT AUTO_INCREMENT PRIMARY KEY,
    ruc VARCHAR(20),
    nombre VARCHAR(100) NOT NULL,
    telefono VARCHAR(30),
    direccion VARCHAR(255)
);

CREATE TABLE productos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    codigo VARCHAR(50),
    nombre VARCHAR(100) NOT NULL,
    proveedor INT,
    stock INT NOT NULL DEFAULT 0,
    precio DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (proveedor) REFERENCES proveedor(id)
);

CREATE TABLE ventas (
    id INT AUTO_INCREMENT PRIMARY KEY,
    cliente INT,
    vendedor VARCHAR(100),
    total DECIMAL(10,2) NOT NULL,
    fecha VARCHAR(20),
    FOREIGN KEY (cliente) REFERENCES clientes(id)
);

CREATE TABLE detalle (
    id INT AUTO_INCREMENT PRIMARY KEY,
    id_pro INT NOT NULL,
    cantidad INT NOT NULL,
    precio DECIMAL(10,2) NOT NULL,
    id_venta INT NOT NULL,
    FOREIGN KEY (id_pro) REFERENCES productos(id),
    FOREIGN KEY (id_venta) REFERENCES ventas(id)
);

CREATE TABLE config (
    id INT AUTO_INCREMENT PRIMARY KEY,
    ruc VARCHAR(20),
    nombre VARCHAR(100),
    telefono VARCHAR(30),
    direccion VARCHAR(255),
    mensaje VARCHAR(255)
);
```

### 3. Configurar la conexión

Modifique los parámetros de conexión en `src/Modelo/Conexion.java` si su servidor usa credenciales distintas:

```java
String myBD = "jdbc:mysql://localhost:3306/farmaciafinal?serverTimezone=UTC";
con = DriverManager.getConnection(myBD, "root", "");
```

### 4. Ejecutar desde NetBeans

1. Abra NetBeans.
2. Seleccione **File > Open Project**.
3. Abra la carpeta `SistemaInventarioFarmacia-2024`.
4. Confirme que las bibliotecas Java estén disponibles.
5. Ejecute el proyecto con `Run`.

La clase principal configurada es `sistemaventa.SistemaVenta`.

### 5. Ejecutar el JAR generado

Desde la raíz del proyecto:

```bash
java -jar dist/SistemaFarmacia.jar
```

También puede recompilar el proyecto con Apache Ant:

```bash
ant clean jar
java -jar dist/SistemaFarmacia.jar
```

> Antes de ejecutar el JAR, MySQL debe estar activo y la base de datos debe contener las tablas requeridas.

## Uso

1. Inicie sesión con un usuario registrado en la tabla `usuarios`.
2. Cree o seleccione clientes y proveedores.
3. Registre productos y asigne el proveedor correspondiente.
4. Abra el módulo de ventas.
5. Añada productos al detalle de venta y seleccione el cliente.
6. Genere la venta para actualizar automáticamente el stock.
7. Consulte el historial y exporte el comprobante en PDF.

## Estructura del proyecto

```text
src/
├── Modelo/        # Entidades y acceso a datos
├── Vista/         # Interfaces Java Swing
├── Reportes/      # Generación de gráficos
├── Img/           # Recursos gráficos
└── sistemaventa/  # Punto de entrada de la aplicación

dist/              # JAR compilado y dependencias
librerias/         # Bibliotecas utilizadas por el proyecto
nbproject/         # Configuración de NetBeans
build.xml          # Configuración de compilación con Ant
```

## Consideraciones de seguridad

Este repositorio corresponde a una aplicación académica/de demostración. Antes de utilizarlo en producción se recomienda:

- Migrar las contraseñas a hashes seguros.
- Excluir credenciales reales del código fuente.
- Parametrizar la configuración de MySQL mediante variables o un archivo externo.
- Añadir validaciones y manejo centralizado de errores.
- Implementar restricciones y índices adicionales en la base de datos.

## Estado del proyecto

Proyecto funcional desarrollado como aplicación de escritorio para la gestión básica de una farmacia.

## Autor

**MM23084**

Repositorio: [SistemaInventarioFarmacia-2024](https://github.com/MM23084/SistemaInventarioFarmacia-2024)

