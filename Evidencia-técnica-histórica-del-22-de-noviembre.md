> [Índice temático](https://github.com/JavierCruz0922/Ecomerce/wiki/Home) · [Ver contenido complementario · Evidencia técnica histórica del 22 de noviembre](https://github.com/JavierCruz0922/Ecomerce/wiki/Documentaci%C3%B3n-en-el-orden-del-proyecto#evidencia-t%C3%A9cnica-hist%C3%B3rica-del-22-de-noviembre)

> **Evidencia histórica del 22/11/2026.** Esta página conserva el estado documentado en ese corte. Los enlaces de GitLab a la rama main y al commit f10f7cf devolvieron HTTP 404 en la comprobación anterior. Se conservan como referencias históricas. Los enlaces a GitHub y a las matrices permiten rastrear el trabajo del corte.

**Fecha** 22/11/2026

`main` quedó sincronizada en [GitHub](https://github.com/JavierCruz0922/Ecomerce/tree/main) y [GitLab](https://gitlab.com/javiercruz0922/ecomerce/-/tree/main). Se verificó el mismo SHA completo en ambos remotos, `00af441afb89df5b4322c4db66e5c15cc1e97722`. Antes del push, GitLab estaba 19 commits por detrás y tenía 0 commits exclusivos. El avance fue por fast-forward.

## PR integrados y evidencias

| PR | Alcance | Evidencia técnica |
| --- | --- | --- |
| [#2](https://github.com/JavierCruz0922/Ecomerce/pull/2) | Base del proyecto | Revisión formal pendiente |
| [#3](https://github.com/JavierCruz0922/Ecomerce/pull/3) | T03/P07 — Datos del catálogo | [Revisión técnica](https://github.com/JavierCruz0922/Ecomerce/pull/3#issuecomment-7073060462) |
| [#4](https://github.com/JavierCruz0922/Ecomerce/pull/4) | T12/P03 — Livewire | [Revisión técnica](https://github.com/JavierCruz0922/Ecomerce/pull/4#issuecomment-7073313506) |
| [#5](https://github.com/JavierCruz0922/Ecomerce/pull/5) | T05/P09 — Catálogo visual | [Cierre técnico](https://github.com/JavierCruz0922/Ecomerce/pull/5#issuecomment-7079676118) |
| [#6](https://github.com/JavierCruz0922/Ecomerce/pull/6) | T05/P09 — Imágenes y licencias | [Validación](https://github.com/JavierCruz0922/Ecomerce/pull/6#issuecomment-7080213189) |
| [#7](https://github.com/JavierCruz0922/Ecomerce/pull/7) | T06/P10 — Búsqueda y filtros | [Aprobación técnica](https://github.com/JavierCruz0922/Ecomerce/pull/7#issuecomment-7081063936) |

## Regresión posterior a la sincronización

Se ejecutó `composer test` en el checkout de `00af441` con SQLite en memoria. El resultado esperado y obtenido fue de **57 pruebas aprobadas y 1.238 aserciones**.

La incidencia de imágenes quedó resuelta en el entorno de desarrollo local. [Evidencia de resolución](https://github.com/JavierCruz0922/Ecomerce/pull/6#issuecomment-7081342321).

## Revisión cruzada TSP

- [ ] **Pendiente.** Una persona del equipo debe revisar la integración y registrar su aprobación o sus observaciones. Las evidencias enlazadas corresponden a comentarios técnicos. GitHub no registra aprobaciones formales de revisión cruzada para los PR #2 a #7.


## Avance técnico — PostgreSQL 18 y recuperación KICF

**Fecha** 22/11/2026. **Estado** Línea base técnica de PostgreSQL validada. T13/P15 académica, T15 técnica, sigue abierta para pruebas transaccionales y de concurrencia.

- **Evidencia del usuario.** PostgreSQL 18.6 en `kicf_development`, cuatro migraciones y 13 tablas. Catálogo de 20 productos, 20 SKU únicos, cuatro categorías y 702 unidades. Respaldo CUSTOM/gzip con 93 entradas en la cabecera del índice. Restauración independiente comprobada. Script SQL generado y revisado.
- **Evidencia del corte.** Conexión y catálogo confirmados en solo lectura. El script coincide con el DDL activo. SQLite aislado pasó 57 pruebas y 1.238 aserciones. Laravel sobre PostgreSQL sirvió los 20 detalles, imágenes y atribuciones. Los filtros exactos, parciales y combinados pasaron. Edge headless aprobó 34 controles, 14 actualizaciones Livewire HTTP 200 y vistas de 390, 768 y 1440 px. Pint, sintaxis PHP, Composer y Vite pasaron.
- **Pendiente.** Pedidos transaccionales, concurrencia, bloqueos, actualización simultánea, prevención de sobreventa, rollback y revisión cruzada humana. El código de GitLab se actualizará después de la integración aprobada en GitHub.

[PR #8 abierto en GitHub](https://github.com/JavierCruz0922/Ecomerce/pull/8) · [Commit de revisión](https://github.com/JavierCruz0922/Ecomerce/commit/bcc3c9cab7795765b58e63a7ebd8d911ee92189c) · [Matriz de validación](https://github.com/JavierCruz0922/Ecomerce/blob/bcc3c9cab7795765b58e63a7ebd8d911ee92189c/docs/VALIDACION_POSTGRESQL_18_KICF.md) · [Arquitectura y recuperación](https://github.com/JavierCruz0922/Ecomerce/blob/bcc3c9cab7795765b58e63a7ebd8d911ee92189c/docs/BASE_DATOS_POSTGRESQL.md) · [Issue T13/P15](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/13).

## Sincronización y validación limpia de main tras el PR #8

**22/11/2026, Bogotá.** GitLab avanzó tres commits por fast-forward, desde `00af441` hasta `f10f7cf`. GitHub y GitLab se verificaron en el mismo commit `f10f7cfc8222a83077f03903c356f2d13be42963`, con árbol `7add8617b6196cce6f969c330748a02328803bf4`.

- Se instaló desde `composer.lock` y `package-lock.json` en una copia temporal del `main` integrado. La copia comenzó sin `.env`, `.env.testing`, SQLite persistente ni caché de configuración del entorno de desarrollo.
- Se ejecutó el bloque PowerShell de `docs/PLAN_PRUEBAS.md`. Verificó SQLite en memoria con claves foráneas activadas. PHPUnit pasó **57 pruebas y 1.238 aserciones**, salida 0, en 5,231 s.
- Composer, requisitos de plataforma, Pint y build de Vite pasaron. Se comprobó el manifiesto y sus archivos CSS/JS, 70 enlaces internos y las 14 filas de tareas TSP.
- La integración del PR #8 está acreditada en GitHub. La revisión cruzada humana sigue sin constancia formal en la verificación previa. T13/P15 permanece abierta para transacciones y concurrencia.

[PR #8](https://github.com/JavierCruz0922/Ecomerce/pull/8) · [Commit en GitHub](https://github.com/JavierCruz0922/Ecomerce/commit/f10f7cfc8222a83077f03903c356f2d13be42963) · [Commit en GitLab](https://gitlab.com/javiercruz0922/ecomerce/-/commit/f10f7cfc8222a83077f03903c356f2d13be42963).
