# [Historia de usuario: registro de gestión de talleristas](https://github.com/evwng/proyecto-apprende-G5/issues/4)

En el Hito 2 se desarrolló código para implementar la Historia de Usuario "Registro de gestión de talleristas", el cual se encuentra específicamente en el archivo /pages/gestion de talleristas.py.

### Casos de prueba

En esta Historia de Usuario no se encontraron casos de prueba relevantes, debido a que, al ser ingresadas a partir de elementos de despliegue de selección múltiples, todas las entradas son válidas.

### Evaluación de arquitectura

1. **Facilidad de operación**:
2. **Recuperación de fallos**:
3. **Autorización**:

# [Historia de usuario: Propuesta de clase](https://github.com/evwng/proyecto-apprende-G5/issues/5)

En el Hito 3 se desarrolló código para implementar la Historia de Usuario "Propuesta de Clase", la cual se encuentra específicamente en el archivo /pages/subir propuesta de taller.py.

### Casos de prueba

En el Hito 3 se evaluó como uno de los casos de prueba el método _crear_propuesta_. El método espera como entrada un objeto de la clase _propuesta__ y lo guarda en la base de datos para retornar código de estatus 200 en caso de ser exitoso, y código de estatus 400 en caso de fallar. En la página se hacen uso de elementos tales como despliegue de selección múltiple y controles deslizantes que abarcan solamente entradas válidas y tienen un valor por defecto, además de tener en consideración que el atríbuto _descripcion_ es un string nulificable, entonces el único atríbuto que puede causar algún fallo es _id_tallerista_. No obstante, al ingresar entradas válidas o inválidas, los resultados son los esperados, por lo que no se realizan cambios respecto a esto.

### Evaluación de arquitectura

1. **Facilidad de operación**:
2. **Recuperación de fallos**:
3. **Autorización**: una forma temporal de manejar el concern, es escondiendo la barra de navegación, por lo que una persona que ingresa a la página no puede acceder a las otras.