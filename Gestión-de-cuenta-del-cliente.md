> [Índice temático](https://github.com/JavierCruz0922/Ecomerce/wiki/Home) · [Ver contenido complementario · Gestión de cuenta del cliente](https://github.com/JavierCruz0922/Ecomerce/wiki/Documentaci%C3%B3n-en-el-orden-del-proyecto#gesti%C3%B3n-de-cuenta-del-cliente)

**T15 académica / P20 · R01 (extensión).** Estado pendiente. Responsable JLCA. Horas estimadas y semana por acordar. Depende de integrar T04/P08.

## Alcance

- Desde el menú de cuenta, permitir al cliente autenticado actualizar su nombre y correo. Validar entradas y unicidad del correo.
- Permitir el cambio de contraseña con comprobación de la actual, confirmación de la nueva y hash de Laravel. Verificar que la contraseña anterior quede rechazada.
- Enlazar las dos pantallas desde el menú autenticado y conservar la acción Cerrar sesión.
- Proteger las acciones con sesión y CSRF. Aplicar los cambios a la cuenta autenticada y mantener sus privilegios.

## Validación esperada

Cubrir solicitudes válidas, correo duplicado, contraseña actual incorrecta, pérdida de acceso con la contraseña anterior, acceso sin sesión y actualización exclusiva de la cuenta propia. Ejecutar la regresión en SQLite aislado y un recorrido local en PostgreSQL. Registrar los resultados en el PR de implementación.

## Seguimiento

P08 comprende el acceso y cierre de sesión. P13 conserva la administración de productos. La referencia histórica a T15 técnica corresponde a T13/P15 académica, validación de PostgreSQL y concurrencia.

- [Tablero de tareas](https://github.com/JavierCruz0922/Ecomerce/wiki/Lista-de-tareas) · [Issue GitHub #10](https://github.com/JavierCruz0922/Ecomerce/issues/10) · [PR #9 de P08](https://github.com/JavierCruz0922/Ecomerce/pull/9).
- [Issue GitLab #15](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/15). [T04 en GitLab](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/4) · [Elementos de trabajo de GitLab](https://gitlab.com/javiercruz0922/ecomerce/-/work_items).
