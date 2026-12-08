# Una inspección · Entrega 3

**Caso seleccionado** [MR !6 · T14/P04, CI de GitLab y GitHub](https://gitlab.com/javiercruz0922/ecomerce/-/merge_requests/6) · [PR #17](https://github.com/JavierCruz0922/Ecomerce/pull/17) · [T14](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/14).

**PDF académico** `TSP_E3_SGB05_inspeccion.pdf`. La fuente es la pestaña **Resumen** del MR !6, que conserva la descripción y la actividad original. [Descargar el PDF adjunto en T14](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/14#note_4429277162).

## Recorrido de la inspección

| Etapa | Evidencia verificada |
| --- | --- |
| Preparación | Base `c979a8d03df68dfc66f9b47f69dfb153e63fe9da`. SHA funcional inicial `ff8452c`. [Guía de reproducción](https://gitlab.com/javiercruz0922/ecomerce/-/blob/f54b64379f4388c7da1c5be5deadc8ad3684982c/docs/PR-17-MR-6/CONFIRMACION_PRUEBAS.md). |
| Defecto O1 | El runner sin `.env` mostró 66 advertencias en PHPUnit. La revisión técnica devolvió la solicitud a corrección. [Hallazgo en el MR](https://gitlab.com/javiercruz0922/ecomerce/-/merge_requests/6#note_4405872997) · [Registro en T14](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/14#note_4405734483). |
| Corrección y reinspección | El commit `c69f485198d1b20341f0957cbb10553a8099bad8` prepara un `.env` vacío antes de PHPUnit. GitLab y GitHub registraron 67 pruebas y 1.833 aserciones sin las advertencias de O1. [Reinspección técnica](https://gitlab.com/javiercruz0922/ecomerce/-/merge_requests/6#note_4405912536) · [Pipeline GitLab 3159127330](https://gitlab.com/javiercruz0922/ecomerce/-/pipelines/3159127330). |
| Revisión y aprobación humanas | @barbosajc205 publicó una revisión documental que incluye `c69f485` y el SHA final `f54b643`, y aprobó formalmente el MR el 06/12/2026 a las 10:42:20 (Bogotá). GitHub registra la aprobación de @Juanito205 sobre el SHA final `f54b64379f4388c7da1c5be5deadc8ad3684982c`. [Comentario](https://gitlab.com/javiercruz0922/ecomerce/-/merge_requests/6#note_4408782044) · [Aprobación GitLab](https://gitlab.com/javiercruz0922/ecomerce/-/merge_requests/6#note_4408787226) · [Revisión en GitHub](https://github.com/JavierCruz0922/Ecomerce/pull/17). |
| Fusión | GitLab integró el MR el 06/12/2026 a las 10:42:39 (Bogotá) en `29eadcd267c26f17f2e562fdf412e8314cd6ea37`. El pipeline final de `f54b643` pasó. El PR #17 apunta al mismo commit de fusión. [Commit](https://gitlab.com/javiercruz0922/ecomerce/-/commit/29eadcd267c26f17f2e562fdf412e8314cd6ea37) · [Pipeline 3159132796](https://gitlab.com/javiercruz0922/ecomerce/-/pipelines/3159132796). |

La fila del Inspector 1 se complementó el 08/12/2026 con el usuario, la aprobación disponible y un intervalo de 66,5–80,5 min estimados para el MR !6 y el PR #17. El comentario humano documenta una revisión documental. No se verificaron líneas revisadas, minutos efectivos ni ejecución independiente del inspector humano. La aprobación y la fusión conservan sus fechas originales.

## Estimación del Inspector 1

Los intervalos se calcularon como 1,9 a 2,3 veces la duración técnica de Claude que consta para cada par. El Inspector 1 se identifica como @barbosajc205 en GitLab y @Juanito205 en GitHub. Los intervalos son de planificación y no se imputaron como tiempo ejecutado.

| Solicitudes | Referencia técnica de Claude | Inspector 1, tiempo estimado |
| --- | ---: | ---: |
| [MR !4](https://gitlab.com/javiercruz0922/ecomerce/-/merge_requests/4) · [PR #15](https://github.com/JavierCruz0922/Ecomerce/pull/15) | 25 min | 47,5–57,5 min |
| [MR !5](https://gitlab.com/javiercruz0922/ecomerce/-/merge_requests/5) · [PR #16](https://github.com/JavierCruz0922/Ecomerce/pull/16) | 14 min | 26,6–32,2 min |
| [MR !6](https://gitlab.com/javiercruz0922/ecomerce/-/merge_requests/6) · [PR #17](https://github.com/JavierCruz0922/Ecomerce/pull/17) | 35 min | 66,5–80,5 min |
| [MR !7](https://gitlab.com/javiercruz0922/ecomerce/-/merge_requests/7) · [PR #18](https://github.com/JavierCruz0922/Ecomerce/pull/18) | 20 min | 38–46 min |
| [MR !8](https://gitlab.com/javiercruz0922/ecomerce/-/merge_requests/8) · [PR #19](https://github.com/JavierCruz0922/Ecomerce/pull/19) | 25 min | 47,5–57,5 min |

El PDF también conserva el pipeline fallido de main en el commit de fusión. El pipeline del MR pasó antes de fusionar. El corte integral posterior sobre d64654d registró CI exitosa en main. [Pipeline del merge](https://gitlab.com/javiercruz0922/ecomerce/-/pipelines/3160775291) · [CI del corte integral](https://gitlab.com/javiercruz0922/ecomerce/-/pipelines/3161660993).

## Comparación de los cinco MR más recientes

| Solicitud y tarea | Revisión y hallazgos | Aprobación en GitLab | Fusión |
| --- | --- | --- | --- |
| [!4 · Administración](https://gitlab.com/javiercruz0922/ecomerce/-/merge_requests/4) · [T04](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/4) | I2-01, I2-02 e I2-04 corregidos y reinspeccionados. I2-03 señala la falta de trazabilidad de la aprobación humana al SHA final. [Hallazgos](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/4#note_4410251890). | [@barbosajc205](https://gitlab.com/javiercruz0922/ecomerce/-/merge_requests/4#note_4408798382), anterior al cambio final. | `9a1537c` |
| [!5 · Carrito](https://gitlab.com/javiercruz0922/ecomerce/-/merge_requests/5) · [T07](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/7) | [Validación técnica conforme](https://gitlab.com/javiercruz0922/ecomerce/-/merge_requests/5#note_4405734162), sin defectos registrados en esa inspección. | [@barbosajc205](https://gitlab.com/javiercruz0922/ecomerce/-/merge_requests/5#note_4408792016). | `c438520` |
| [!6 · CI](https://gitlab.com/javiercruz0922/ecomerce/-/merge_requests/6) · [T14](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/14) | O1 devuelto, corregido y reinspeccionado. Caso seleccionado para Entrega 3. | [@barbosajc205](https://gitlab.com/javiercruz0922/ecomerce/-/merge_requests/6#note_4408787226). | `29eadcd` |
| [!7 · Fontaine](https://gitlab.com/javiercruz0922/ecomerce/-/merge_requests/7) · [T14](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/14) | [Validación técnica de H-04](https://gitlab.com/javiercruz0922/ecomerce/-/merge_requests/7#note_4410625267), build sin el aviso. | API sin aprobador individual atribuido. | `1d303ee` |
| [!8 · Incidencia 42703](https://gitlab.com/javiercruz0922/ecomerce/-/merge_requests/8) · [T07](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/7) | Migraciones pendientes en entorno local. [Confirmación de JLCA](https://gitlab.com/javiercruz0922/ecomerce/-/merge_requests/8#note_4410766305) y [revisión humana](https://gitlab.com/javiercruz0922/ecomerce/-/merge_requests/8#note_4411352189). | [@barbosajc205](https://gitlab.com/javiercruz0922/ecomerce/-/merge_requests/8#note_4411352493). | `f3aeaac` |

Los cinco MR figuran fusionados. Las tareas T04, T07 y T14 ya figuran cerradas en GitLab.
