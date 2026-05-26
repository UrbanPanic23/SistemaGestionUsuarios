# Sistema de Gestión de Usuarios (DataSystem)

Sistema de escritorio en Java Swing para gestión de usuarios,
clientes y equipos con conexión a base de datos MySQL.

## Funcionalidades

- Inicio de sesión con roles: Administrador, Capturista, Técnico
- Registro y gestión de usuarios
- Gestión de clientes
- Registro de equipos
- Generación de reportes PDF

## Requisitos

- Java 8+
- MySQL
- NetBeans IDE (opcional)

## Estructura del proyecto

```
src/
  clases/Conexion.java       # Conexión a base de datos MySQL
  ventanas/                   # Interfaces gráficas (Login, Administrador, etc.)
  images/                     # Recursos gráficos
```

## Configuración

Editar `src/clases/Conexion.java` para configurar la conexión a MySQL:

```java
Connection cn = DriverManager.getConnection(
    "jdbc:mysql://localhost/bd_ds", "root", "");
```

## Correcciones de seguridad aplicadas

Se corrigieron **2 vulnerabilidades de inyección SQL**:

- **Login.java** (línea 117): consulta de autenticación usaba
  concatenación directa de cadenas. Reemplazada por
  `PreparedStatement` con parámetros (`?`).
- **Administrador.java** (línea 49): consulta de nombre de usuario
  tenía el mismo problema. Reemplazada por consulta parametrizada.

Ambas correcciones eliminan el riesgo de inyección SQL al
desacoplar los datos de entrada de la estructura de la consulta.
