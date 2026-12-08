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

## Corte de calidad de la Entrega 3 · 08/12/2026

El corte integral del 06/12/2026 registró 93 pruebas en SQLite, 25 en PostgreSQL, 52 controles HTTP y cinco escenarios de concurrencia. T08 registró 10 pruebas y 137 aserciones en SQLite aislado y quedó cerrada. JLCA confirmó la navegación con teclado en los flujos probados en Edge. En Brave móvil emulado (400 × 648) se confirmó el pedido #5 de PAP001 por $1.500 COP. T09 sigue abierta.

[Informe integral](https://gitlab.com/javiercruz0922/ecomerce/-/blob/e76dce410e254ea7e4fef72fac0fdabd9b78582d/docs/VERIFICACION-INTEGRAL-20261206/INFORME_VERIFICACION_INTEGRAL.md) · [Validación T08](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/8#note_4427220079) · [Capturas de T09](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/9#note_4428114705) · [Traza y prueba de teclado](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/9#note_4428089168) · [Pedido #5 en Brave](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/9#note_4428205077) · [Evidencias de la Entrega 3](https://github.com/JavierCruz0922/Ecomerce/wiki/Evidencias-Entrega-3).
