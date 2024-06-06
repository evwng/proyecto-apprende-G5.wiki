# Modificaciones de artefactos y código

### Casos de prueba

A partir del caso de prueba del método _leer_busqueda_ en la página _Historial de búsqueda_, al ingresar como entrada inválida un punto (_"."_) y tener como salida esperada un código de estatus 400, se retornó inesperadamente el código de estatus 405 debido a que la entrada del método afecta la ruta de búsqueda de la API.

Para solucionar lo anterior, antes de enviar una solicitud a la API con la entrada ingresada, se revisa que esta no contenga caracteres distintos a letras, números o guiones, los cuales son los únicos caracteres usados por los identificadores (al ser creados con la librería _uuid_). En caso de contener caracteres distintos, se retorna un error, con el objetivo de que el usuario ingrese nuevamente un identificador.

### Evaluación de arquitectura