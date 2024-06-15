## Nueva HU
Para este Hito se implemento la historia de usuario "Propuesta de clase" incorporando un formulario al sitio para que los talleristas puedan hacer ingreso de los detalles de la propuesta del taller a realizar. Esto implicó modificaciones en la base de datos, para almacenar las propuestas, y de la API para que pueda manejar estas nuevas solicitudes.

## Pruebas Unitarias
### Leer una búsqueda
En la medida que se van realizando búsquedas en el sistema, los resultados de estas se van almacenando y pueden ser accedidas posteriormente para una revisión mas detallada. Leer una búsqueda permite recuperar desde la base de datos una búsqueda en particular a partir de su ID, por lo que se espera que al ingresar un ID correcto, se retorne los resultados de la búsqueda asociada. Por otra parte, si no existe una búsqueda con el ID solicitado, deberá retornar "Búsqueda no encontrada".
### Crear propuesta
Los talleristas para subir sus propuestas de taller, deben hacerlo a través del formulario para crear la propuesta. En este es posible llenar algunos campos, siendo el mas relevante el código para la verificación de quien sube el formulario. Si se ingresa un código incorrecto se debe solicitar uno válido y no subir la información, en cambio si corresponde, se guarda la información del formulario en la base de datos e informar de que se realizó con éxito.