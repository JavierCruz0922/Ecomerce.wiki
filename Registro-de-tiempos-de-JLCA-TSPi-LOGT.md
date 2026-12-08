> [Índice temático](https://github.com/JavierCruz0922/Ecomerce/wiki/Home) · [Ver contenido complementario · Registro de tiempos de JLCA](https://github.com/JavierCruz0922/Ecomerce/wiki/Documentaci%C3%B3n-en-el-orden-del-proyecto#registro-de-tiempos-de-jlca)

| Campo del formulario | Información |
| --- | --- |
| Proyecto | Catálogo Virtual de Papelería KICF |
| Equipo | B05_8 |
| Responsable | Javier Leonardo Cruz Aguilar (JLCA) |
| Tutora | Diana Angelica Cruz Ortega |
| Parte / período | Segunda entrega · corte del 24/11/2026 |
| Ciclo TSPi | Por confirmar |
| Zona horaria | Bogotá (UTC−05:00) |

## LOGT individual por sesión

Registra una fila por sesión de trabajo. Usa fechas en formato DD/MM/AAAA y horas de 24 horas. Calcula el **tiempo neto Δ** en minutos como el tiempo transcurrido entre el inicio y el fin, menos las interrupciones. Registra las pausas, la fase y el ID de tarea, el componente y la evidencia. Usa 0 en interrupciones cuando conste que la sesión fue continua. Los guiones indican datos pendientes de registro.

El validador es un campo del equipo. En las tareas desarrolladas en este repositorio, **JLCA** registra la ejecución y el responsable original valida. Si el responsable original es JLCA, valida **JCBM**. Consulta las asignaciones en la trazabilidad de tareas de esta página.

### JLCA · Javier Leonardo Cruz Aguilar

Reconstrucción del tiempo de JLCA con las referencias de las [tablas de tareas](https://github.com/JavierCruz0922/Ecomerce/wiki/Lista-de-tareas). Los valores **≈** son estimaciones pendientes de validación por JCBM. Las horas de esta tabla son marcas de Git en Bogotá. Las interrupciones de las sesiones reales siguen sin documentar.

- Entre integraciones del mismo día, se asigna el intervalo al PR que cierra la ventana y se redondea al minuto más próximo. El intervalo puede incluir espera de revisión y trabajo de otra tarea.
- Para el primer PR, se usa el tramo observable entre su primer commit y la integración. Puede faltar trabajo anterior al commit.
- El PR #5 se estima en dos tramos, desde la integración anterior hasta el último commit de esa noche y desde el primer commit de la mañana hasta la integración. Las horas entre ambas fechas quedan fuera del cálculo.
- T01 y T14 quedan pendientes de duración porque solo tienen una marca de evidencia y carecen de un intervalo comparable entre PR.

| Fecha de inicio | Hora de inicio de referencia | Fecha de fin | Hora de fin de referencia | Interrupciones (min) | Δ estimado (min) | Fase / tarea TSP | Componente | Comentarios / evidencia | Validador |
| --- | --- | --- | --- | ---: | ---: | --- | --- | --- | --- |
| — | — | — | — | — | — | Soporte · [T01](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/1) | Entorno Laravel y Git | [Commit 251b59b](https://github.com/JavierCruz0922/Ecomerce/commit/251b59b) · registro del 07/11/2026 17:44:49 | JCBM |
| 21/11/2026 | 16:35:53 | 21/11/2026 | 16:59:19 | — | ≈23 | Diseño · [T02](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/2) | Esquema de base de datos | [PR #1](https://github.com/JavierCruz0922/Ecomerce/pull/1) · integración 21/11/2026 16:59:19 · [Comentario técnico](https://github.com/JavierCruz0922/Ecomerce/pull/1#issuecomment-7070202895) · [Primer commit](https://github.com/JavierCruz0922/Ecomerce/commit/9ef328d) | JCBM |
| 21/11/2026 | 16:59:19 | 21/11/2026 | 18:50:45 | — | ≈111 | Pruebas · [T09](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/9) | Preparación de QA y regresión | [PR #2](https://github.com/JavierCruz0922/Ecomerce/pull/2) · integración 21/11/2026 18:50:45 | JCBM |
| 21/11/2026 | 18:50:45 | 21/11/2026 | 21:42:39 | — | ≈172 | Implem. · [T03](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/3) | Seeder de catálogo | [PR #3](https://github.com/JavierCruz0922/Ecomerce/pull/3) · integración 21/11/2026 21:42:39 · [Comentario técnico](https://github.com/JavierCruz0922/Ecomerce/pull/3#issuecomment-7073060462) | JCBM |
| 21/11/2026 | 21:42:39 | 21/11/2026 | 22:08:31 | — | ≈26 | Soporte técnico · [T12](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/12) | Integración y demo Livewire | [PR #4](https://github.com/JavierCruz0922/Ecomerce/pull/4) · integración 21/11/2026 22:08:31 · [Comentario técnico](https://github.com/JavierCruz0922/Ecomerce/pull/4#issuecomment-7073313506) | JCBM |
| 21/11/2026 | 22:08:31 | 21/11/2026 | 22:39:32 | — | ≈31 | Implem. · [T05](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/5) | Catálogo, detalle y navegación | [PR #5](https://github.com/JavierCruz0922/Ecomerce/pull/5) · [Commit del 21/11](https://github.com/JavierCruz0922/Ecomerce/commit/bd9e8c0) | JCBM |
| 22/11/2026 | 07:56:11 | 22/11/2026 | 08:15:50 | — | ≈20 | Implem. · [T05](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/5) | Catálogo, detalle y navegación | [PR #5](https://github.com/JavierCruz0922/Ecomerce/pull/5) · integración 22/11/2026 08:15:50 · [Comentario técnico](https://github.com/JavierCruz0922/Ecomerce/pull/5#issuecomment-7079950500) · [Commit del 22/11](https://github.com/JavierCruz0922/Ecomerce/commit/d4ddcea) | JCBM |
| 22/11/2026 | 08:15:50 | 22/11/2026 | 09:00:15 | — | ≈44 | Implem. · [T05](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/5) | Imágenes, licencias y créditos | [PR #6](https://github.com/JavierCruz0922/Ecomerce/pull/6) · integración 22/11/2026 09:00:15 · [Comentario técnico 1](https://github.com/JavierCruz0922/Ecomerce/pull/6#issuecomment-7080213189) · [Comentario técnico 2](https://github.com/JavierCruz0922/Ecomerce/pull/6#issuecomment-7081342321) | JCBM |
| 22/11/2026 | 09:00:15 | 22/11/2026 | 10:07:55 | — | ≈68 | Implem. · [T06](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/6) | Búsqueda y filtros | [PR #7](https://github.com/JavierCruz0922/Ecomerce/pull/7) · integración 22/11/2026 10:07:55 · [Comentario técnico](https://github.com/JavierCruz0922/Ecomerce/pull/7#issuecomment-7081063936) | JCBM |
| 22/11/2026 | 10:07:55 | 22/11/2026 | 13:49:19 | — | ≈221 | Pruebas · [T13](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/13) | Validación de PostgreSQL 18 | [PR #8](https://github.com/JavierCruz0922/Ecomerce/pull/8) · integración 22/11/2026 13:49:19 | JCBM |
| — | — | — | — | — | — | Soporte técnico · [T14](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/14) | Espejo GitHub y GitLab | [Verificación del 22/11/2026](https://github.com/JavierCruz0922/Ecomerce/wiki/Evidencia-t%C3%A9cnica-hist%C3%B3rica-del-22-de-noviembre) | JCBM |

**Total preliminar de JLCA para los ocho PR: 716 min (11 h 56 min).**

## Trazabilidad de tareas desarrolladas por JLCA

Las estimaciones corresponden al alcance completo de cada tarea. Los PR, commits y pruebas acreditan el avance técnico. Las horas ejecutadas estimadas provienen de las ventanas del LOGT y están pendientes de validación por JCBM.


| Tarea | Aporte acreditado | Responsable | Responsable original | Validador asignado | Estimación de la tarea | Horas ejecutadas estimadas | Evidencia |
| --- | --- | --- | --- | --- | ---: | --- | --- |
| [T01](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/1) | Configuración inicial de Laravel, Git y entorno. | JLCA | JCBM | JCBM | 4 h | Pendiente de registro | [Instalación inicial](https://github.com/JavierCruz0922/Ecomerce/commit/251b59b) |
| [T02](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/2) | Esquema de catálogo, usuarios y pedidos. | JLCA | JLCA | JCBM | 5 h | ≈23 min | [PR #1](https://github.com/JavierCruz0922/Ecomerce/pull/1) |
| [T03](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/3) | Carga inicial reproducible de 20 productos. | JLCA | JCBM | JCBM | 4 h | ≈2 h 52 min | [PR #3](https://github.com/JavierCruz0922/Ecomerce/pull/3) |
| [T05](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/5) | Catálogo, navegación, detalle, imágenes y créditos. | JLCA | JCBM | JCBM | 6 h | ≈1 h 35 min | [PR #5](https://github.com/JavierCruz0922/Ecomerce/pull/5) · [PR #6](https://github.com/JavierCruz0922/Ecomerce/pull/6) |
| [T06](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/6) | Búsqueda por nombre o SKU y filtros combinados. | JLCA | JLCA | JCBM | 5 h | ≈1 h 08 min | [PR #7](https://github.com/JavierCruz0922/Ecomerce/pull/7) |
| [T09](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/9) | Preparación de QA y regresión técnica. La matriz funcional R01–R09 sigue pendiente. | JLCA | JCBM | JCBM | 6 h | ≈1 h 51 min | [PR #2](https://github.com/JavierCruz0922/Ecomerce/pull/2) · [Resultados](https://github.com/JavierCruz0922/Ecomerce/wiki/Pruebas-y-control-de-calidad) |
| [T12](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/12) | Integración de Livewire y verificación de la demo. | JLCA | JLCA | JCBM | 4 h | ≈26 min | [PR #4](https://github.com/JavierCruz0922/Ecomerce/pull/4) |
| [T13](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/13) | PostgreSQL 18, respaldo y recuperación. Concurrencia y reversión de compras siguen pendientes. | JLCA | JLCA | JCBM | 4 h | ≈3 h 41 min | [PR #8](https://github.com/JavierCruz0922/Ecomerce/pull/8) · [Base de datos](https://github.com/JavierCruz0922/Ecomerce/wiki/Avance-de-la-base-de-datos) |
| [T14](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/14) | Sincronización comprobada de GitHub y GitLab. Validación de CI pendiente. | JLCA | JLCA | JCBM | 4 h | Pendiente de registro | [Evidencia del 22/11](https://github.com/JavierCruz0922/Ecomerce/wiki/Evidencia-t%C3%A9cnica-hist%C3%B3rica-del-22-de-noviembre) |

**Total de horas ejecutadas estimadas: 11 h 56 min.**

## Otras tareas planificadas de JLCA

| Tarea | Responsable del plan | Validador | Estimación | Horas ejecutadas | Actividad |
| --- | --- | --- | ---: | --- | --- |
| [T04](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/4) | JLCA | Sin asignar en este registro | 7 h | Pendiente de registro | Registro, inicio de sesión y administración de productos. |
| [T07](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/7) | JLCA | Sin asignar en este registro | 8 h | Pendiente de registro | Carrito y validación estricta de stock. |
| [T10](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/10) | JLCA | Sin asignar en este registro | 2 h | Pendiente de registro | Sustentación y entrega final, aporte previsto. |

## Fuentes y conciliación

- Las horas planificadas de JLCA se tomaron del [CSV académico](https://github.com/JavierCruz0922/Ecomerce/blob/f10f7cfc8222a83077f03903c356f2d13be42963/docs/Seguimiento_Tareas_TSP_ampliado.csv) y suman 59 h con la asignación de este registro. Las 11 h 56 min reconstruidas a partir de los PR están pendientes de validación.
- Los responsables originales se tomaron del [seguimiento de la segunda entrega](https://github.com/JavierCruz0922/Ecomerce/wiki/Lista-de-tareas). Allí T12, T13 y T14 figuran a cargo de JLCA. El CSV conserva esas tres asignaciones como «Por acordar».
- Para validar una duración, registra la fecha, el tiempo empleado y la evidencia en la tarea correspondiente. JCBM deja constancia de la revisión de los tiempos vinculados a los PR.

## Referencia del formulario

[Formulario LOGT de TSPi, material del Software Engineering Institute](https://niccs.cisa.gov/sites/default/files/documents/pdf/intro%20to%20assured%20sw%20eng_classpresentations.pdf) · [Medición del tiempo en TSP, secciones 1.4.7 y 1.4.8](https://resources.sei.cmu.edu/asset_files/TechnicalReport/2010_005_001_15254.pdf)

## Tiempos oficiales asociados a tareas · 08/12/2026

| Tarea | Actividad | Tiempo registrado en GitLab | Evidencia |
| --- | --- | ---: | --- |
| [T01](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/1) | Configuración inicial | 2 h | Tiempo acumulado de la tarea |
| [T08](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/8) | Pruebas del carrito y límites de stock | 20 min | [Validación T08](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/8#note_4427220079) |
| [T09](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/9) | QA manual en Edge y Brave | 1 h | [Registro de 1 h de T09](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/9#note_4428240731) |
| [T11](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/11) | Propuesta de catálogo de 20 productos | 3 h | Tiempo acumulado de la tarea |
| **Total de entradas oficiales** | | **6 h 20 min** | [Tablero](https://gitlab.com/javiercruz0922/ecomerce/-/work_items) |

La hora de T09 fue informada como aproximada por JLCA. Cada entrada se cuenta una vez. Las demás tareas carecen de tiempo imputado en GitLab al corte. Las reconstrucciones históricas, las estimaciones y las duraciones de CI conservan su propio registro.
