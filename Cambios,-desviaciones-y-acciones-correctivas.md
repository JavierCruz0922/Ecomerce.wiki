> [Índice temático](https://github.com/JavierCruz0922/Ecomerce/wiki/Home)
>
> - [Ver ubicación en el proyecto · 6.5 Cambios realizados en las tareas y en la planificación](https://github.com/JavierCruz0922/Ecomerce/wiki/Documentaci%C3%B3n-en-el-orden-del-proyecto#65-cambios-realizados-en-las-tareas-y-en-la-planificaci%C3%B3n)
> - [Ver ubicación en el proyecto · 6.5.1 Modificación del alcance](https://github.com/JavierCruz0922/Ecomerce/wiki/Documentaci%C3%B3n-en-el-orden-del-proyecto#651-modificaci%C3%B3n-del-alcance)
> - [Ver ubicación en el proyecto · 6.5.2 Cambios en el estado de las tareas](https://github.com/JavierCruz0922/Ecomerce/wiki/Documentaci%C3%B3n-en-el-orden-del-proyecto#652-cambios-en-el-estado-de-las-tareas)
> - [Ver ubicación en el proyecto · 6.6 Seguimiento y ajustes al cronograma](https://github.com/JavierCruz0922/Ecomerce/wiki/Documentaci%C3%B3n-en-el-orden-del-proyecto#66-seguimiento-y-ajustes-al-cronograma)
> - [Ver ubicación en el proyecto · 6.6.1 Desviaciones identificadas](https://github.com/JavierCruz0922/Ecomerce/wiki/Documentaci%C3%B3n-en-el-orden-del-proyecto#661-desviaciones-identificadas)
> - [Ver ubicación en el proyecto · 6.6.2 Ajustes propuestos](https://github.com/JavierCruz0922/Ecomerce/wiki/Documentaci%C3%B3n-en-el-orden-del-proyecto#662-ajustes-propuestos)
> - [Ver ubicación en el proyecto · 6.7 Dificultades y acciones correctivas](https://github.com/JavierCruz0922/Ecomerce/wiki/Documentaci%C3%B3n-en-el-orden-del-proyecto#67-dificultades-y-acciones-correctivas)

## 6.5 Cambios realizados en las tareas y en la planificación

### 6.5.1 Modificación del alcance

Durante la ejecución se identificaron actividades técnicas adicionales necesarias para fortalecer la implementación y las pruebas.

**Tabla 4**

*Comparación del plan inicial y actualizado*

| **Concepto** | **Plan inicial** | **Plan actualizado** |
| --- | --- | --- |
| Número de tareas | 11 | 14 |
| Horas estimadas | 62 | 74 |
| Incremento de tareas | — | 3 |
| Incremento de horas | — | 12 |
Las tareas incorporadas fueron:

**Tabla 5**

*Actividades técnicas incorporadas*

| **Tarea** | **Descripción** | **Horas estimadas** |
| --- | --- | --- |
| T12 | Integración y validación de Livewire | 4 |
| T13 | Validación PostgreSQL y pruebas de concurrencia | 4 |
| T14 | Integración continua y sincronización GitHub/GitLab | 4 |
| Total adicional |   | 12 |
### 6.5.2 Cambios en el estado de las tareas

**Tabla 6**

*Seguimiento de las tareas del proyecto*

| **Tarea** | **Actividad** | **Situación actual** |
| --- | --- | --- |
| T01 | Configuración inicial | Funciona técnicamente; falta cierre administrativo. |
| T02 | Diseño de base de datos | Implementada; pendiente revisión cruzada. |
| T03 | Carga de productos | Implementada; pendiente revisión cruzada. |
| T04 | Autenticación y administración | Pendiente; actividad prioritaria. |
| T05 | Catálogo y vistas | Implementada; pendiente revisión cruzada. |
| T06 | Búsqueda y filtros | Implementada; pendiente revisión cruzada. |
| T07 | Carrito y control de stock | Pendiente. |
| T08 | Interfaz del carrito | Pendiente. |
| T09 | Pruebas y control de calidad | Parcial; falta validación integral. |
| T10 | Documentación y sustentación | Pendiente de consolidación final. |
| T11 | Propuesta de productos | Registrada como completada. |
| T12 | Integración Livewire | Implementada; pendiente revisión. |
| T13 | PostgreSQL y concurrencia | En curso; falta validar compras concurrentes. |
| T14 | CI y sincronización de repositorios | Pendiente de verificación y cierre. |
## 6.6 Seguimiento y ajustes al cronograma

**Tabla 7**

*Seguimiento del cronograma*

| **Hito** | **Fecha prevista** | **Estado del avance** | **Observaciones** |
| --- | --- | --- | --- |
| S1. Configuración y base de datos | 14/11/2026 | Alcance técnico implementado | La línea base se acredita en evidencias posteriores; no se confirma cumplimiento puntual de la fecha. |
| S2. Usuarios, administración y catálogo | 21/11/2026 | Cumplimiento parcial | Catálogo y filtros operativos; faltan autenticación y administración. |
| S3. Carrito y compra segura | 28/11/2026 | Pendiente | Completar las dependencias de autenticación y desarrollar el carrito. |
| S4. Pruebas y entrega final | 05/12/2026 | En preparación | Completar pruebas integrales, revisiones y evidencias de entrega. |
### 6.6.1 Desviaciones identificadas

El principal incumplimiento funcional identificado corresponde al segundo hito, programado para el 21 de noviembre de 2026. Aunque se avanzó en el catálogo y los filtros, no se completó el desarrollo de autenticación y administración de productos.

Esta situación afecta la secuencia prevista para la implementación del carrito, ya que la confirmación de compras requiere validar previamente la autenticación de los usuarios. Además, la ampliación del plan incorporó actividades adicionales de integración, pruebas de PostgreSQL y control de repositorios.

### 6.6.2 Ajustes propuestos

**Prioridad inmediata:** finalizar T04, correspondiente al registro, inicio de sesión y administración de productos, previa revisión de sus dependencias.

**Hito del 28 de noviembre:** desarrollar T07 y T08, incluyendo carrito, cantidades y cálculo de totales.

**Validación técnica posterior:** completar T13 con pruebas de transacciones, reversión de operaciones y concurrencia.

**Control de calidad:** ampliar T09 para cubrir los nueve requisitos funcionales.

**Gestión del proyecto:** completar revisiones cruzadas, verificar la sincronización de repositorios y registrar las horas reales.

**Cierre del 5 de diciembre:** consolidar documentación, evidencias, resultados de pruebas y sustentación.

Estas acciones constituyen una **propuesta de replanificación**, todavía sujeta a la asignación de responsables y validación del equipo. Se mantiene el 5 de diciembre de 2026 como fecha objetivo del cronograma documentado, sin que ello represente una confirmación de cumplimiento. La fecha y el formato específicos de la segunda entrega deben verificarse en el campus.

## 6.7 Dificultades y acciones correctivas

Durante el desarrollo se presentaron dificultades relacionadas con la configuración del entorno de pruebas en Windows, las rutas temporales utilizadas por Laravel, la integración de componentes Livewire y la visualización de imágenes del catálogo.También se identificaron incidencias relacionadas con la extensión PHP intl y la autenticación durante procedimientos de respaldo PostgreSQL.Estas situaciones se atendieron mediante ajustes de configuración, verificación de rutas, corrección del entorno de ejecución y pruebas de regresión.

Como actividades de gestión pendientes, se identificó la necesidad de verificar la sincronización entre GitHub y GitLab, completar el registro de revisiones cruzadas y documentar las horas efectivamente utilizadas por los integrantes.
