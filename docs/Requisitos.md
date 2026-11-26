# Especificacion de Requisitos

## 1. Requisitos Funcionales

| ID | Nombre | Descripcion |
| --- | --- | --- |
| RF-01 | CRUD de Stands | Registrar, consultar (todos y por ID), actualizar y eliminar stands. |
| RF-02 | CRUD de Editoriales | Registrar, consultar (todos y por ID), actualizar y eliminar editoriales. |
| RF-03 | CRUD de Reservaciones | Registrar, consultar (todos y por ID), actualizar y eliminar reservaciones vinculando stand y editorial. |
| RF-04 | Validacion de datos | Validar IDs, precios, dimensiones, correo, montos y fechas antes de guardar o actualizar. |
| RF-05 | Alertas y notificaciones | Generar notificaciones a partir del estado de stands, editoriales y reservaciones. |

## 2. Requisitos No Funcionales

| ID | Nombre | Descripcion |
| --- | --- | --- |
| RNF-01 | Arquitectura MVC + DAO | Separar vista, controladores, modelos, DAOs y conexion a base de datos. |
| RNF-02 | Manejo de excepciones | Usar DatoInvalidoException, EntidadNoEncontradaException y AccesoDatosException. |
| RNF-03 | Consultas seguras | Usar PreparedStatement y cerrar recursos con try-with-resources. |
| RNF-04 | Control de versiones | Mantener el codigo y la documentacion actualizados en Git y GitHub. |