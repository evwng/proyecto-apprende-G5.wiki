# [Historia de usuario: registro de gestión de talleristas](https://github.com/evwng/proyecto-apprende-G5/issues/4)

En el Hito 2 se desarrolló código para implementar la Historia de Usuario "Registro de gestión de talleristas", el cual se encuentra específicamente en el archivo [/pages/gestion de talleristas.py](https://github.com/evwng/proyecto-apprende-G5/blob/main/pages/gestion%20de%20talleristas.py).

### Casos de prueba

En esta Historia de Usuario no se encontraron casos de prueba relevantes, debido a que son ingresadas a partir de elementos de despliegue de selección múltiples. Por lo tanto, todas las entradas son válidas y no requiere cambios en el código.

### Evaluación de arquitectura

1. **Facilidad de operación**: en general, la interfaz es simple y con indicaciones claras.
2. **Recuperación de fallos**: en general, al hacer uso de elementos de despliegue de selección múltiple no es posible incurrir en fallos. No obstante, de todas formas estos ya son manejados en el caso de mandar a la API un identificador de un objeto de la clase _tallerista_ no válido a través del retorno de un código de estatus 400 y un mensaje de error en la interfaz que lo indica.
3. **Autorización**: al ser una página accedida por ejecutivos de Apprende, no existe problemas de autorización.

Por lo tanto, no se realizan cambios en el código respecto a la evaluación de arquitectura.

# [Historia de usuario: Propuesta de clase](https://github.com/evwng/proyecto-apprende-G5/issues/5)

En el Hito 3 se desarrolló código para implementar la Historia de Usuario "Propuesta de Clase", el cual se encuentra específicamente en el archivo [/pages/subir propuesta de taller.py](https://github.com/evwng/proyecto-apprende-G5/blob/main/pages/subir%20propuesta%20de%20taller.py).

### Casos de prueba

En el Hito 3 se evaluó como uno de los casos de prueba el método _crear_propuesta_.

El método espera como entrada un objeto de la clase _propuesta_ y lo guarda en la base de datos para retornar:

* Código de estatus 200, en caso de ser exitoso.
* Código de estatus 400, en caso de fallar.

Cabe destacar que en el código desarrollado se hacen uso de elementos tales como despliegue de selección múltiple y controles deslizantes que abarcan solamente entradas válidas y tienen un valor por defecto. Además, hay que tener en consideración que el atríbuto _descripcion_ es un string nulificable. Por lo tanto, el único atríbuto que puede causar algún fallo es _id_tallerista_. No obstante, al ingresar entradas válidas o inválidas, los resultados son los esperados, por lo que no se realizan cambios en el código respecto a los casos de prueba.

### Evaluación de arquitectura

1. **Facilidad de operación**: en general, la interfaz es simple. Además, tiene indicaciones claras, si es accedida por las personas correctas (talleristas que han sido contactados).
2. **Recuperación de fallos**: como fue mencionado anteriormente, solamente se puede incurrir en algún fallo si se ingresa un _id_tallerista_ no válido en la base de datos, lo cual se maneja retornando código de estatus 400 y un mensaje de error en la interfaz que lo indica.
3. **Autorización**: ya que esta página es accedida por talleristas y es crucial impedir el acceso a las otras páginas, la barra de navegación se encuentra esconcida; por lo tanto, no resulta un problema la autorización.

Por lo tanto, no se realizan cambios en el código respecto a la evaluación de arquitectura.