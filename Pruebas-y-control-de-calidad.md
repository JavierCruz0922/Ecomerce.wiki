> [Índice temático](https://github.com/JavierCruz0922/Ecomerce/wiki/Home) · [Ver ubicación en el proyecto · 6.4 Pruebas y control de calidad](https://github.com/JavierCruz0922/Ecomerce/wiki/Documentaci%C3%B3n-en-el-orden-del-proyecto#64-pruebas-y-control-de-calidad)

**Tabla 3**

*Resultados de las pruebas técnicas*

| **Indicador** | **Resultado** |
| --- | --- |
| Pruebas PHPUnit | 57 aprobadas |
| Aserciones | 1.238 |
| Pruebas fallidas | 0 |
| Validaciones de navegador aprobadas | 47 |
| Validaciones informativas | 6 |
| Validaciones de navegador fallidas | 0 |
| Imágenes verificadas | 20 de 20 |
Las pruebas PHPUnit se ejecutaron utilizando SQLite en memoria para mantener aislada la base PostgreSQL de desarrollo. Se validaron principalmente el catálogo, los filtros, las migraciones, la carga inicial de productos y componentes técnicos existentes.

**Estos resultados no representan la validación total del comercio electrónico**, debido a que todavía no se encuentran implementados los procesos completos de autenticación, administración y compra. Será necesario ampliar las pruebas cuando se incorporen las funcionalidades pendientes.
