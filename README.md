#  Sistema Administrativo de Stands - FILEY

Sistema en línea de comandos para la gestión de espacios (stands) de la **Feria Internacional de la Lectura Yucatán (FILEY)**, implementando la arquitectura **MVC + DAO**, validaciones en controladores y manejo de excepciones personalizadas sobre base de datos relacional.

## 🚀 Características Principales
- **Gestión CRUD por entidad:** Operaciones completas para **Stands**, **Editoriales** y **Reservaciones** con separación entre conexión (`ConexionBD`) y acceso a datos.
- **Gestión de pagos:** Control de reservaciones vinculadas a stands y editoriales con fechas de reserva/vencimiento y aplicación de pronto pago.
- **Validaciones y excepciones:** Control de errores mediante `DatoInvalidoException`, `EntidadNoEncontradaException` y `AccesoDatosException`.
- **Motor de notificaciones:** Alertas administrativas a partir del estado actual de reservaciones, stands y editoriales.

## 📂 Documentación Técnica

- 📝 **[Especificación de Requisitos](docs/Requisitos.md)**
- 🏗️ **[Arquitectura MVC + DAO, Diagrama de Clases y Entidad-Relación](docs/Arquitectura.md)**

---
## 🎥 Evidencia (Prueba de Desempeño 5)
▶️ **[Clic aquí para ver el video explicativo](https://canva.link/37bbt4bgrwqaqtt)**