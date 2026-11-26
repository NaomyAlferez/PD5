# Arquitectura del Sistema Administrativo de Stands

## 1. Visión General y Patrón Arquitectónico
El sistema está estructurado bajo el patrón **Modelo-Vista-Controlador (MVC)** combinado con el patrón **Data Access Object (DAO)** para el desacoplamiento de la persistencia en base de datos relacional.

* **`mx.uady.filey.config`**: Gestiona la configuración global (`ConfiguracionSistema`) y la conexión centralizada a la base de datos (`ConexionBD`).
* **`mx.uady.filey.modelo`**: Representa las entidades del dominio (`Stand`, `Editorial`, `Reservacion`, `EstadoStand`).
* **`mx.uady.filey.dao`**: Encapsula todas las consultas SQL y el acceso a datos (`StandDAO`, `EditorialDAO`, `ReservacionDAO`).
* **`mx.uady.filey.controlador`**: Orquesta las reglas de negocio, valida los datos de entrada y coordina la comunicación entre la vista y los DAOs (`StandControlador`, `EditorialControlador`, `ReservacionControlador`).
* **`mx.uady.filey.vista`**: Gestiona la entrada y salida por consola (`ConsolaVista`).
* **`mx.uady.filey.servicio`**: Contiene lógica de apoyo como la generación de alertas (`ServicioNotificaciones`).
* **`mx.uady.filey.excepcion`**: Define la jerarquía de excepciones personalizadas para el manejo controlado de errores.

---

## 2. Diagrama de Clases

```mermaid
classDiagram
    class Main {
        +main(String[] args) void
    }

    class ConexionBD {
        +obtenerConexion() Connection
    }

    class ConfiguracionSistema

    class ConsolaVista {
        +mostrarMensaje(String mensaje) void
        +mostrarNotificaciones(List~String~ alertas) void
    }

    class ServicioNotificaciones {
        +generarAlertas(List~Reservacion~, List~Stand~, List~Editorial~) List~String~
    }

    class Stand {
        -int id
        -double metrosCuadrados
        -double precio
        -EstadoStand estado
    }

    class EstadoStand {
        <<enumeration>>
        DISPONIBLE
        RESERVADO
        OCUPADO
    }

    class Editorial {
        -int id
        -String nombre
        -String correo
        -String telefono
    }

    class Reservacion {
        -int id
        -int idStand
        -int idEditorial
        -LocalDate fechaReserva
        -LocalDate fechaVencimiento
        -double montoPagado
        -boolean aplicaProntoPago
    }

    class StandDAO {
        +insertar(Stand) boolean
        +obtenerTodos() List~Stand~
        +obtenerPorId(int) Stand
        +actualizar(Stand) boolean
        +eliminar(int) boolean
    }

    class EditorialDAO {
        +insertar(Editorial) boolean
        +obtenerTodos() List~Editorial~
        +obtenerPorId(int) Editorial
        +actualizar(Editorial) boolean
        +eliminar(int) boolean
    }

    class ReservacionDAO {
        +insertar(Reservacion) boolean
        +obtenerTodos() List~Reservacion~
        +obtenerPorId(int) Reservacion
        +actualizar(Reservacion) boolean
        +eliminar(int) boolean
    }

    class StandControlador {
        -StandDAO standDAO
        -ConsolaVista vista
        +registrarStand(Stand) boolean
        +listarStands() List~Stand~
        +buscarStandPorId(int) Stand
        +actualizarStand(Stand) boolean
        +eliminarStand(int) boolean
    }

    class EditorialControlador {
        -EditorialDAO editorialDAO
        -ConsolaVista vista
        +registrarEditorial(Editorial) boolean
        +listarEditoriales() List~Editorial~
        +buscarEditorialPorId(int) Editorial
        +actualizarEditorial(Editorial) boolean
        +eliminarEditorial(int) boolean
    }

    class ReservacionControlador {
        -ReservacionDAO reservacionDAO
        -ConsolaVista vista
        +registrarReservacion(Reservacion) boolean
        +listarReservaciones() List~Reservacion~
        +buscarReservacionPorId(int) Reservacion
        +actualizarReservacion(Reservacion) boolean
        +eliminarReservacion(int) boolean
    }

    class AccesoDatosException {
        -String operacion
        +getOperacion() String
    }

    class DatoInvalidoException {
        -String campo
        +getCampo() String
    }

    class EntidadNoEncontradaException {
        -String entidad
        -int id
        +getEntidad() String
        +getId() int
    }

    Main --> StandControlador
    Main --> EditorialControlador
    Main --> ReservacionControlador
    Main --> ConsolaVista
    Main --> ServicioNotificaciones

    StandControlador --> StandDAO
    StandControlador --> ConsolaVista
    StandControlador ..> DatoInvalidoException : lanza

    EditorialControlador --> EditorialDAO
    EditorialControlador --> ConsolaVista
    EditorialControlador ..> DatoInvalidoException : lanza

    ReservacionControlador --> ReservacionDAO
    ReservacionControlador --> ConsolaVista
    ReservacionControlador ..> DatoInvalidoException : lanza

    StandDAO ..> ConexionBD : usa
    EditorialDAO ..> ConexionBD : usa
    ReservacionDAO ..> ConexionBD : usa

    StandDAO ..> AccesoDatosException : lanza
    StandDAO ..> EntidadNoEncontradaException : lanza
    EditorialDAO ..> AccesoDatosException : lanza
    EditorialDAO ..> EntidadNoEncontradaException : lanza
    ReservacionDAO ..> AccesoDatosException : lanza
    ReservacionDAO ..> EntidadNoEncontradaException : lanza

    Stand --> EstadoStand
    StandDAO --> Stand
    EditorialDAO --> Editorial
    ReservacionDAO --> Reservacion