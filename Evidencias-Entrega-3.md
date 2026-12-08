# Evidencias de la Entrega 3

Corte del 08/12/2026 · SGB05_8

| Evidencia | Resultado y fuente |
| --- | --- |
| Regresión y concurrencia | 93 pruebas en SQLite, 25 en PostgreSQL, 52 controles HTTP y cinco escenarios concurrentes. [Informe integral](https://gitlab.com/javiercruz0922/ecomerce/-/blob/e76dce410e254ea7e4fef72fac0fdabd9b78582d/docs/VERIFICACION-INTEGRAL-20261206/INFORME_VERIFICACION_INTEGRAL.md). |
| Incidencia T07 · 42703 | Diagnóstico de la migración de `checkout_token` y confirmación posterior. [MR !8](https://gitlab.com/javiercruz0922/ecomerce/-/merge_requests/8) · [PR #19](https://github.com/JavierCruz0922/Ecomerce/pull/19). |
| Interfaz del carrito · T08 | Alta, edición, eliminación, totales y límite de stock. 10 pruebas y 137 aserciones. [Validación T08](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/8#note_4427220079) · [Captura del límite](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/8#note_4427238951). |
| QA de escritorio y móvil · T09 | Catálogo, filtros, carrito, pedidos y administración. [Capturas de T09](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/9#note_4428114705). |
| Foco y teclado en Edge | JLCA confirmó los flujos probados en Edge y la activación con Enter en el Catálogo móvil. [Traza y prueba de teclado](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/9#note_4428089168). |
| Brave móvil emulado | Pedido #5 de PAP001 por $1.500 COP, en 400 × 648. [Pedido #5 en Brave](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/9#note_4428205077). |
| Integridad de repositorios | `main` sincronizado en `f3aeaacc`. [GitLab](https://gitlab.com/javiercruz0922/ecomerce/-/commit/f3aeaacc81e56b2ae9782feda6d746bea2bd8915) · [GitHub](https://github.com/JavierCruz0922/Ecomerce/commit/f3aeaacc81e56b2ae9782feda6d746bea2bd8915). |
| Tiempos | 20 min de T08 y 1 h aproximada de T09, registrada en GitLab. [Validación T08](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/8#note_4427220079) · [Registro de 1 h de T09](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/9#note_4428240731). |

[Entrega 3](https://github.com/JavierCruz0922/Ecomerce/wiki/Entrega-3) · [Postmortem](https://github.com/JavierCruz0922/Ecomerce/wiki/Postmortem) · [Registro de tiempos](https://github.com/JavierCruz0922/Ecomerce/wiki/Registro-de-tiempos-de-JLCA-TSPi-LOGT).

## Evidencia de inspección

- [Una inspección](https://github.com/JavierCruz0922/Ecomerce/wiki/Una-inspeccion)
