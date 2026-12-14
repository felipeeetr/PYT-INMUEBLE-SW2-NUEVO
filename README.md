# Gestión de Inmuebles

Aplicación de escritorio desarrollada en Java para administrar inmuebles residenciales. Permite registrar, consultar, actualizar y eliminar casas y apartamentos, asociarlos con propietarios existentes y gestionar sus características mediante una interfaz gráfica.

El sistema implementa arquitectura hexagonal y persistencia relacional utilizando JDBC y H2.

## Tecnologías

- **Java 21:** lógica de negocio y desarrollo de la aplicación.
- **JavaFX:** interfaz gráfica de escritorio.
- **Maven 3.9+:** gestión de dependencias, compilación y ejecución.
- **JDBC:** conexión y operaciones con la base de datos.
- **H2:** motor de base de datos relacional.
- **SQL:** definición del esquema y consultas.
- **JUnit 5:** pruebas unitarias y de persistencia.

## Funcionalidades

- **Registro:** creación de casas y apartamentos con validación de CHIP, datos obligatorios y propietario.
- **Consulta:** visualización de los inmuebles registrados en una tabla general.
- **Actualización:** modificación de atributos comunes y específicos de cada tipo de inmueble.
- **Eliminación:** eliminación del inmueble seleccionado sin afectar al propietario asociado.
- **Gestión de propietarios:** consulta de propietarios existentes para asociarlos a los inmuebles.
- **Gestión de casas:** registro de sótanos opcionales, incluyendo área y tipo de uso.
- **Conversión de inmuebles:** cambio entre casa y apartamento conservando el CHIP y gestionando los registros dependientes.

## Arquitectura hexagonal

El proyecto utiliza el patrón arquitectónico **Ports & Adapters**, separando las reglas del dominio, los casos de uso y los mecanismos externos de interfaz y persistencia.

| Capa | Responsabilidad |
|---|---|
| Dominio | Entidades, modelos, enumeraciones y excepciones del negocio. |
| Aplicación | Casos de uso, DTO y contratos de entrada y salida. |
| Adaptadores de entrada | Interfaz gráfica y controladores desarrollados con JavaFX. |
| Adaptadores de salida | Persistencia mediante JDBC, conexiones e inicialización de la base de datos. |
| Configuración | Inicialización y conexión manual de dependencias. |

La aplicación utiliza inyección manual de dependencias. El dominio no depende directamente de JavaFX ni de H2.

## Estructura del proyecto

```text
PYT-INMUEBLE-SW2-NUEVO/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── inmuebles/
│   │   │       ├── dominio/
│   │   │       │   ├── modelo/
│   │   │       │   └── excepciones/
│   │   │       ├── aplicacion/
│   │   │       │   ├── puertos/
│   │   │       │   │   ├── entrada/
│   │   │       │   │   └── salida/
│   │   │       │   ├── casos_uso/
│   │   │       │   └── dto/
│   │   │       ├── adaptadores/
│   │   │       │   ├── entrada/
│   │   │       │   │   └── javafx/
│   │   │       │   └── salida/
│   │   │       │       └── persistencia/
│   │   │       └── configuracion/
│   │   └── resources/
│   │       └── esquema.sql
│   └── test/
│       └── java/
│           └── inmuebles/
│               ├── aplicacion/
│               └── adaptadores/
│                   └── salida/
│                       └── persistencia/
├── data/
├── pom.xml
├── .gitignore
└── README.md
```

## Modelo de datos y persistencia

La aplicación utiliza H2 en modo archivo para conservar la información entre ejecuciones.

El esquema relacional contempla las siguientes tablas:

- `PROPIETARIO`
- `INMUEBLE`
- `APARTAMENTO`
- `CASA`
- `SOTANO`

La persistencia utiliza JDBC directamente, sin ORM. La jerarquía de inmuebles se implementa mediante una estrategia de herencia `JOINED`.

Al iniciar la aplicación:

- Se crea automáticamente el esquema definido en `src/main/resources/esquema.sql`.
- Se insertan propietarios predeterminados de forma idempotente.
- Se conserva la base de datos entre ejecuciones.

La ubicación predeterminada de la base de datos es:

```text
./data/inmuebles.mv.db
```

## Pruebas

El proyecto utiliza JUnit 5 para validar la lógica de aplicación y las operaciones de persistencia.

Las pruebas de persistencia utilizan una base H2 en memoria, independiente de la base de datos de desarrollo, evitando modificar los datos almacenados durante las pruebas.

## Instalación y ejecución

### Requisitos

- JDK 21 o superior.
- Maven 3.9 o superior.

### Compilar e instalar dependencias

Desde la raíz del repositorio:

```bash
mvn clean install
```

### Ejecutar la aplicación

```bash
mvn javafx:run
```

### Ejecutar las pruebas

```bash
mvn test
```

## Configuración de la base de datos

La conexión puede configurarse mediante variables de entorno:

| Variable | Descripción |
|---|---|
| `INMUEBLES_DB_URL` | URL de conexión JDBC. |
| `INMUEBLES_DB_USER` | Usuario de la base de datos. |
| `INMUEBLES_DB_PASSWORD` | Contraseña de la base de datos. |

Ejemplo en PowerShell:

```powershell
$env:INMUEBLES_DB_URL = "jdbc:h2:file:./data/inmuebles;DB_CLOSE_ON_EXIT=FALSE"
$env:INMUEBLES_DB_USER = "sa"
$env:INMUEBLES_DB_PASSWORD = ""

mvn javafx:run
```

## Diagramas y documentación

Los diagramas de diseño del sistema se encuentran en la [Wiki del proyecto](https://github.com/felipeeetr/PYT-INMUEBLE-SW2-NUEVO/wiki).

## Contexto

Proyecto académico de Ingeniería de Sistemas enfocado en diseño de software, programación orientada a objetos, persistencia relacional, pruebas automatizadas y aplicación de arquitectura hexagonal en una aplicación de escritorio.
