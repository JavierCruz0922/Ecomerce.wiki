> [Índice temático](https://github.com/JavierCruz0922/Ecomerce/wiki/Home)
>
> - [Ver ubicación en el proyecto · 6.3 Avance de la base de datos](https://github.com/JavierCruz0922/Ecomerce/wiki/Documentaci%C3%B3n-en-el-orden-del-proyecto#63-avance-de-la-base-de-datos)
> - [Ver ubicación en el proyecto · 6.3.1 Diseño e implementación](https://github.com/JavierCruz0922/Ecomerce/wiki/Documentaci%C3%B3n-en-el-orden-del-proyecto#631-dise%C3%B1o-e-implementaci%C3%B3n)
> - [Ver ubicación en el proyecto · 6.3.2 Resultados de la implementación](https://github.com/JavierCruz0922/Ecomerce/wiki/Documentaci%C3%B3n-en-el-orden-del-proyecto#632-resultados-de-la-implementaci%C3%B3n)
> - [Ver ubicación en el proyecto · 6.3.3 Actividades pendientes de base de datos](https://github.com/JavierCruz0922/Ecomerce/wiki/Documentaci%C3%B3n-en-el-orden-del-proyecto#633-actividades-pendientes-de-base-de-datos)

### 6.3.1 Diseño e implementación

Se implementó la estructura inicial de la base de datos utilizando PostgreSQL 18.6. El diseño contempla la administración de productos, categorías, usuarios, pedidos y detalles de pedidos.

Entre las principales características implementadas se encuentran:

- Definición de tablas y relaciones mediante migraciones de Laravel.

- Restricciones de integridad referencial.

- Identificadores únicos para los productos.

- Validaciones de precios y cantidades.

- Estructuras para almacenar pedidos y sus respectivos detalles.

- Mecanismos de retiro lógico para conservar información histórica.

- Carga reproducible de datos mediante seeders.

### 6.3.2 Resultados de la implementación

**Tabla 2**

*Resultados de la implementación de la base de datos*

| **Elemento** | **Resultado verificado** |
| --- | --- |
| Motor de base de datos | PostgreSQL 18.6 |
| Tablas identificadas | 13 |
| Migraciones registradas | 4 |
| Productos cargados | 20 |
| Categorías | 4 |
| Unidades de inventario | 702 |
| Identificación de productos | SKU únicos PAP001–PAP020 |
| Seeder | Validado como idempotente |
| Respaldo de base de datos | Generado y comprobado |
| Restauración | Evidencia manual de restauración independiente |
| Integridad del esquema | DDL contrastado sin diferencias normalizadas |
La carga inicial se realizó mediante un seeder diseñado para evitar duplicaciones. Se comprobó que ejecutar nuevamente el proceso no genera artículos adicionales ni sobrescribe los precios o las cantidades existentes.

También se verificó la consistencia del esquema y se documentaron procedimientos de respaldo y recuperación.

### 6.3.3 Actividades pendientes de base de datos

- Registrar pedidos y sus detalles desde la aplicación.

- Descontar inventario únicamente cuando se confirme una compra válida.

- Rechazar cantidades superiores al stock disponible.

- Implementar transacciones para mantener la consistencia entre pedidos e inventario.

- Garantizar la reversión de operaciones cuando ocurra un error.

- Comprobar que dos compras simultáneas no puedan vender la última unidad disponible.

Estas verificaciones deberán realizarse utilizando una base PostgreSQL independiente para pruebas, sin comprometer los datos del entorno de desarrollo.

**Estado de la base de datos:** la estructura, la información inicial y los procedimientos de recuperación cuentan con evidencia técnica. La operación transaccional de compras permanece pendiente.
