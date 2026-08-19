# Contenido de la lección

## ¿Qué es Room?

Room es una librería desarrollada por el equipo de Android de Google que simplifica el manejo de datos en bases de datos SQLite.

En definitiva, Room es el **ORM (Object Relational Mapping)** de Android propuesto por Google en Jetpack.

## Funcionamiento

Existen tres componentes fundamentales en Room:

*   **Database class**: Se encarga de albergar la base de datos y manejar aspectos como la apertura, conexión, cerrado, etc. También se encarga de proveer DAOs.
*   **DAOs (Data Access Objects)**: Proveen métodos que la aplicación usará como queries para recuperar o guardar datos.
*   **Entities**: Representan las tablas de la base de datos.

La pieza **Database Class** provee a la aplicación instancias de DAOs asociadas con la base de datos. La aplicación usará dichos DAOs para recuperar datos de la base de datos como instancias de Entities.

En la siguiente lección se verá paso a paso cómo usar Room en la aplicación FilmApp.