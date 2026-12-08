# Postmortem del Proyecto · Catálogo Virtual de Papelería KICF

**Subgrupo** SGB05_8 · **PDF de entrega** `TSP_E3_SGB05_postmortem.pdf` · **Página wiki** `Postmortem`

## Resumen consolidado

El equipo desarrolló un catálogo virtual de papelería que cuenta con registro e inicio de sesión, búsqueda por nombre o SKU, filtros, fichas de producto, carrito de compras, confirmación de pedidos y administración del inventario. La carga inicial incluye 20 referencias. La aplicación valida las existencias disponibles al agregar productos y vuelve a comprobarlas al momento de confirmar el pedido. El proyecto se construyó con Laravel, Blade y Tailwind CSS, utilizando PostgreSQL para las pruebas en el entorno local de desarrollo y SQLite en memoria para la regresión automatizada.

Durante el desarrollo del ejercicio se organizaron los roles, las tareas y los hitos necesarios para avanzar de forma ordenada. La revisión cruzada y las pruebas nos permitieron detectar a tiempo cómo dependían entre sí la autenticación, la administración, el carrito y el inventario. Para consolidar el trabajo final, mantuvimos el historial de ambos repositorios y dejamos a GitLab como la fuente principal de integración, sincronizando hacia GitHub mediante un espejo en la rama `main`. En el corte del 08/12/2026, ambas plataformas quedaron alineadas en el commit `f3aeaacc`. [Estado de implementación](https://github.com/JavierCruz0922/Ecomerce/wiki/Lista-de-tareas)

## Reflexión sobre el proceso WSP/TSPi

**Planear de forma incremental y asignar roles según nuestras capacidades.** En el desarrollo de este proceso nos dimos cuenta de lo fundamental que es definir bien las etapas y tareas de cada entregable, de modo que se vayan evidenciando las funciones de la aplicación paso a paso. Esto facilita validar que cada módulo aporte valor real antes de pasar al siguiente. De igual forma, entendimos que los roles no deben repartirse al azar: es clave seleccionarlos y distribuirlos analizando qué habilidades tiene actualmente cada integrante y cuáles puede aprender o reforzar más rápido para no frenar el ritmo del equipo.

**Compartir el conocimiento.** Uno de los retos principales fue arrancar sin tener el conocimiento técnico completo de todas las herramientas. Por ejemplo, el error 42703 al confirmar un pedido nos dejó claro que actualizar el código y actualizar la base de datos son pasos distintos, ya que faltaba correr la migración de `orders.checkout_token`. Documentar cómo revisar el estado de las migraciones, reproducir el fallo y verificar el descuento de inventario permitió que cualquiera en el equipo pudiera entender el problema y resolverlo si volvía a pasar. [Resultados de la incidencia](https://gitlab.com/javiercruz0922/ecomerce/-/blob/f3aeaacc81e56b2ae9782feda6d746bea2bd8915/docs/PR-19-MR-8/RESULTADOS_PRUEBAS.md)

**Guiar el aprendizaje con ejemplos prácticos.** En la tarea T08, acompañar los pasos de agregar, editar y quitar productos con datos reales ayudó mucho a alinear criterios. Ver que al pasar PAP003 de dos a cuatro unidades el total subía de $9.000 a $18.000 COP, o que al intentar pedir 50 unidades de PAP016 el sistema topaba en 15, sirvió para conectar lo que se ve en pantalla con las pruebas automatizadas. Explicar exactamente qué se debe observar facilita que el compañero entienda cómo validar una funcionalidad por su cuenta. [Validación del carrito](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/8#note_4427220079)

**Mejorar la comunicación y el manejo de repositorios.** Tuvimos varias dificultades con la organización del trabajo en equipo y la sincronización entre GitHub y GitLab. Al manejar más de un PR o MR al mismo tiempo, las sincronizaciones se cruzaron en desorden y nos generaron conflictos en las ramas. A esto se sumó la necesidad de aclarar el alcance de cada tarea, como cuando revisamos T08 y definimos que las pruebas móviles y de teclado iban en T09. Aprendimos que la comunicación mejora cuando dejamos claro desde el inicio qué se espera de cada tarea y coordinamos el orden en que se integran los cambios. [T08 en GitLab](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/8) · [T09 en GitLab](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/9)

## Roles y compromiso del equipo

El plan nos llevó a repartir cinco roles de TSPi entre dos personas, asumiendo cada uno varias responsabilidades (liderazgo y desarrollo por un lado; planeación, calidad, proceso y soporte por el otro). Esta carga nos obligó a ponernos de acuerdo sobre quién ejecutaba, quién revisaba y quién subía las evidencias para no pisarnos el trabajo. [Plan del proyecto](https://gitlab.com/javiercruz0922/ecomerce/-/blob/f3aeaacc81e56b2ae9782feda6d746bea2bd8915/docs/condiciones_y_reglas_del_proyecto.md)

Para futuras ocasiones, el compromiso es asignar siempre a una persona responsable y a otra revisora por cada tarea. Al momento de entregar un avance para revisión, quien lo hizo debe explicar el objetivo, qué versión probó, cómo reproducir los pasos y qué quedó pendiente. Quien recibe debe replicar al menos una prueba y validar con sus propias palabras que todo funciona. Mantendremos el canal de comunicación activo para avisar bloqueos a tiempo y dejaremos los acuerdos y evidencias registrados en GitLab.

## Calidad y evidencias

En la verificación integral del 06/12/2026 pasaron 93 pruebas en SQLite, 25 en PostgreSQL, 52 controles HTTP y cinco escenarios de concurrencia. En el corte del 08/12/2026, las pruebas del carrito registraron 10 casos y 137 aserciones exitosas. Complementamos esto con validación manual, capturas de pantalla y pruebas de navegación con teclado en Edge. En Brave, probando la vista móvil de 400 × 648, se confirmó el pedido #5 por $1.500 COP. Con esto cerramos T08 y dejamos T09 en curso para ese corte. [Informe integral](https://gitlab.com/javiercruz0922/ecomerce/-/blob/e76dce410e254ea7e4fef72fac0fdabd9b78582d/docs/VERIFICACION-INTEGRAL-20261206/INFORME_VERIFICACION_INTEGRAL.md) · [Índice de evidencias de T09](https://github.com/JavierCruz0922/Ecomerce/wiki/Evidencias-Entrega-3)

Los tiempos se registraron según la actividad realizada: T08 tomó 20 minutos de pruebas y T09 llevó 1 hora de validación manual. La wiki enlaza directamente a las entradas oficiales de GitLab para mantener la trazabilidad sin duplicar información. [Tiempos de T08](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/8#note_4427220079) · [Tiempos de T09](https://gitlab.com/javiercruz0922/ecomerce/-/work_items/9#note_4428240731) · [Registro en la wiki](https://gitlab.com/javiercruz0922/ecomerce/-/wikis/07-Equipo/Registro-Tiempos-Desarrollo)

## Conclusiones y mejoras para futuras ocasiones

* **JLCA:** Definir las tareas de forma incremental y repartir los roles con cabeza fría es clave. Hay que mirar qué sabe hacer cada uno hoy y qué puede aprender rápido, esto facilita el que los procesos en equipo fluyan mejor.

* **JLCA:** La comunicacion fente a las dudas del proyecto o el conocimiento se deben resolver a tiempo con el fin de no generar retrasos en el cumplimiento de las tareas.

* **JLCA:**  Tuvimos tropiezos organizándonos y cruzando PRs y MRs entre GitHub y GitLab porque faltó coordinar el orden de integración. Para futuras ocasiones, hay que acordar reglas claras antes de fusionar ramas y avisar cada movimiento.

* **JLCA:** El marco de trabajo WSP/TSPi nos sirvió para poner orden en medio de las dificultades técnicas. Más allá de llenar formatos, su utilidad real estuvo en obligarnos a dejar evidencia de lo que probábamos, dividir responsabilidades y revisar el trabajo del otro con criterio antes de darlo por terminado.

## Video de sustentación

**Enlace del video** Subido por aparte / Agregar enlace aquí
