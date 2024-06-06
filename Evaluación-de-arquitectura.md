# Concerns

### Facilidad de operación

Los usuarios del sistema, de los cuales se asume que no tienen mayores conocimientos informáticos, deben poder ser capaces de hacer uso del sistema eficientemente y sin complicaciones.

* **Atributo de calidad**: usabilidad.
* **Decisión de arquitectura**: implementación de herramientas de retroalimentación inmediata y ayuda contextual.
* **Trade-off**: costo y la complejidad de su implementación.
* El diseño actual del proyecto **aborda en su mayoría** este concern, a través de una interfaz de usuario lo más simple posible y con nombres e indicaciones lo más claras posibles. Además, por ejemplo, se agregaron elementos tales como información sobre herramientas (tooltip) para ayudar al usuario.

### Recuperación de fallos

Tras la ocurrencia de un fallo, es esencial poder restaurar el funcionamiento normal del sistema.

* **Atributo de calidad**: disponibilidad.
* **Decisión de arquitectura**: realización de copias de seguridad periódicas de la base de datos.
* **Trade-off**: mayor uso de almacenamiento.
* El diseño actual del proyecto **aborda parcialmente** este concern, a través de los estados de excepción en la API; sin embargo, como se pudo ver con los casos de prueba, no se abordan todos los fallos posibles de la API ni fallos derivados de otros componentes, tales como la base de datos.

### Autorización

Un tallerista debe poder acceder a la página para subir propuesta de taller, pero debe ser negado cualquier intento de acceso a las otras páginas.

* **Atributo de calidad**: seguridad.
* **Decisión de arquitectura**: implementar un sistema de autenticación y autorización.
* **Trade-off**: impacto en la facilidad de operación.
* El diseño actual del proyecto **no aborda** este concern; para abordarlo, sería necesario implementar la decisión de arquitectura mencionada anteriormente. Específicamente, la librería FastApi incluye un módulo security que puede ser de utilidad para la implementación.