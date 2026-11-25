> [Índice temático](https://github.com/JavierCruz0922/Ecomerce/wiki/Home)
>
> - [Ver ubicación en el proyecto · 6.2 Avance de la aplicación web](https://github.com/JavierCruz0922/Ecomerce/wiki/Documentaci%C3%B3n-en-el-orden-del-proyecto#62-avance-de-la-aplicaci%C3%B3n-web)
> - [Ver ubicación en el proyecto · 6.2.1 Funcionalidades implementadas y pendientes](https://github.com/JavierCruz0922/Ecomerce/wiki/Documentaci%C3%B3n-en-el-orden-del-proyecto#621-funcionalidades-implementadas-y-pendientes)
> - [Ver ubicación en el proyecto · 6.2.2 Resultados obtenidos](https://github.com/JavierCruz0922/Ecomerce/wiki/Documentaci%C3%B3n-en-el-orden-del-proyecto#622-resultados-obtenidos)
> - [Ver ubicación en el proyecto · 6.2.3 Funcionalidades pendientes](https://github.com/JavierCruz0922/Ecomerce/wiki/Documentaci%C3%B3n-en-el-orden-del-proyecto#623-funcionalidades-pendientes)

### 6.2.1 Funcionalidades implementadas y pendientes

**Tabla 1**

*Funcionalidades implementadas y pendientes*

| **Funcionalidad** | **Estado** | **Avance** |
| --- | --- | --- |
| Configuración de Laravel | Implementado | Estructura del proyecto, dependencias y entorno de desarrollo. |
| Integración de Livewire | Implementado | Componentes interactivos y pruebas de funcionamiento. |
| Página de inicio | Funcional | Acceso al catálogo y navegación principal. |
| Catálogo de productos | Funcional | Visualización de 20 artículos. |
| Detalle de productos | Funcional | Nombre, descripción, precio, imagen y existencias. |
| Búsqueda de productos | Funcional | Búsquedas exactas y parciales. |
| Filtros avanzados | Funcional | Categoría, color, material y rango de precios. |
| Diseño adaptable | Validado | Pruebas en resoluciones móviles, tabletas y escritorio. |
| Registro de usuarios | Pendiente | Existe validación del modelo de usuario, pero falta implementar el registro web. |
| Inicio y cierre de sesión | Pendiente | Falta implementar la autenticación desde la interfaz. |
| Administración de productos | Pendiente | Falta desarrollar la gestión de productos y los permisos administrativos. |
| Carrito de compras | Pendiente | Falta incorporar selección, cantidades y sumatoria. |
| Confirmación de pedidos | Pendiente | Falta implementar las operaciones transaccionales y la actualización de inventario. |
### 6.2.2 Resultados obtenidos

El catálogo permite consultar los 20 productos mediante sus fichas individuales, acceder a sus características y visualizar sus imágenes. También se implementaron filtros combinados que permiten localizar artículos de acuerdo con diferentes criterios.

Las validaciones de navegación contemplan resoluciones de 390, 768 y 1440 píxeles, así como interacciones mediante teclado. Se integraron 20 imágenes con sus respectivas referencias de atribución y se verificó su disponibilidad.

Estas funcionalidades representan el avance principal de la interfaz de usuario y permiten demostrar parcialmente los requisitos funcionales del sistema.

### 6.2.3 Funcionalidades pendientes

- **Autenticación y usuarios:** implementar formularios de registro, inicio y cierre de sesión, administración segura de sesiones y protección de las funcionalidades restringidas.

- **Administración del catálogo:** habilitar las operaciones de creación y retiro de productos para usuarios autorizados, evitando que los clientes accedan a estas funciones.

- **Proceso de compra:** desarrollar el carrito, permitir modificar cantidades, calcular los totales con precios almacenados en la base de datos y confirmar pedidos sin superar las existencias disponibles.

[Capturas del catálogo y sus filtros](https://github.com/JavierCruz0922/Ecomerce/wiki/Evidencias-visuales-del-informe-TSP-E2)
