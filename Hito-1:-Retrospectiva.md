# Autoevaluación SEMAT

### Stakeholders (Prioritario)

El estado 3 no ha sido alcanzado (es decir, no se alcanzan todos los elementos de la lista de chequeo de dicho estado), por lo que nos encontramos en el estado 2. Los stakeholders han sido reconocidos y representados, habiendo definido las responsabilidades de estos y los grupos que serán clave. Además, se acordaron las responsabilidades de cada uno, sus representantes y la forma en que trabajarán. Por otro lado, a pesar de que los representantes han asistido al equipo y se recibió el feedback de las decisiones tomadas, falta comunicar los cambios solicitados.

Se considera este como uno de los dos alphas prioritarios: para alcanzar el siguiente estado faltaría alcanzar todos los elementos de su lista de chequeo, de los cuales falta en específico solamente uno que se mencionó anteriormente: (realizar y) comunicar los cambios realizados que surgieron tras la última presentación realizada el semestre pasado, en la cual se recibió feedback del proyecto hasta su última modificación. En concreto, el cambio realizado sería añadir al proyecto la búsqueda de insumos así como corregir ciertos errores, para posteriormente comunicar estos cambios mediante los medios de comunicación presentes con los stakeholders.

### Opportunity (Prioritario)

Nos encontramos en el estado 1 debido a que tenemos identificados a los stakeholders y su necesidad, aparte de tener claros los problemas del sistema y la necesidad que nos falta para que nuestro sistema propuesto tenga una solución consistente.

Se considera este como uno de los dos alphas prioritarios: para alcanzar el siguiente estado faltaría alcanzar todos los elementos de su lista de chequeo, es decir que necesitaríamos hacer una evaluación financiera y una de impacto, específicamente el valor que tendrá el sistema en temas de oportunidad y resultados. Para alcanzar este estado tendríamos que conocer el contexto del mercado de este tipo de software y analizar nuestro proyecto en base a un análisis comparativo con softwares parecidos para darle valor.

### Software system

Nos encontramos en el estado 0. En este caso, la arquitectura de los computadores y la plataforma de hardware que ejecutan el proyecto no fue un factor a considerar para la construcción de este, y por lo tanto no nos permiten avanzar al primer estado. Lo anterior se debe a que esto no fue solicitado durante la creación del proyecto y el plazo para la realización de este no permitió abordarlo por completo. No obstante, el proyecto sí cumple con los otros requisitos que caracterizan el primer estado, pues en su creación se tuvieron que seleccionar las distintas tecnologías que ejecutarán el programa (tales como OpenAI), delimitar el sistema, realizar decisiones tanto sobre la organización del sistema como de compra, construcción y reuso, así como también acordar riesgos técnicos claves.

### Work

Respecto al trabajo, nos encontramos en el estado 0 ya que a pesar de tener claros los resultados requeridos, las restricciones y prioridades, como también los stakeholders que aceptaron la idea, nos falta encontrar la fuente de financiamiento del proyecto. 

### Way of working

La manera de trabajar se encuentra en el estado 2, ya que se están utilizando las prácticas y herramientas definidas anteriormente, respetando los principios acordados y conociendo las diferencias entre las maneras de trabajo requeridas y las posibles a realizar. Aún nos falta un generar un mecanismo que permita obtener un feedback como también definir inspecciones que se realicen de manera regular para asegurarse que todo funciona como debería.

### Team

En el equipo, el estado actual corresponde al 0, debido a que en este nuevo semestre uno de los integrantes abandonó el proyecto y a su vez se integró uno nuevo. Por lo tanto, es necesario adaptar una nueva dinámica del equipo, en la cual por segunda vez se reconocerán y definirán restricciones, se delimitarán responsabilidades, se hará claro el nivel de compromiso, se identificarán competencias, se definirán reglas de gobernancia y se seleccionará un modelo de liderazgo, en caso de ser necesario. Los otros requisitos del primer estado “misión definida” y “mecanismos de crecimiento en lugar” se heredan del equipo anterior mientras que los requisitos “composición definida” y “tamaño determinado” se obtienen inmediatamente al formar el equipo.

### Requirements

Si es que se considera que no se ha encontrado un stakeholder que financie económicamente el proyecto, el estado actual en el que nos encontramos correspondería a 0, debido a que faltaría alcanzar dicho elemento de la lista de chequeo del primer estado. No obstante, los otros tres elementos del primer estado ("stakeholders aceptan que el sistema será producido", "usuarios identificados" y "oportunidad clara") sí fueron alcanzados.
#
# Riesgos identificados (de mayor a menor exposición)

### Estado de ocurrencia: Medio
### Impacto: Alto
Algo que conlleva un riesgo es la presencia de una interfaz complicada de entender, dado que se debe asumir que los usuarios de esta corresponden a personas sin mayores conocimientos técnicos. Esto podría afectar el objetivo de usar el sistema, por parte del cliente. Dependiendo de la complejidad por la cual se percibe la interfaz, el estado de ocurrencia es medio y el impacto es alto (en el peor caso, no permitiría usar el software para su objetivo principal). Medidas de mitigación corresponderían a simplificar la interfaz, conocer más a los usuarios y tanto recibir como aplicar el feedback entregado por ellos. El estado de este riesgo es activo y no mitigado, pues en la última presentación del proyecto realizado el semestre pasado se hizo notar de presencia de elementos en la interfaz que son complicados de entender y que por el momento, al no realizar cambios en el código del proyecto tras dicha presentación, no han sido eliminados.
#
### Estado de ocurrencia: Bajo
### Impacto: Alto
Un riesgo identificado es la incertidumbre del software OpenAI usado en el proyecto en el despliegue en producción. Su impacto es alto, ya que nuestro sistema depende del formato en que OpenAI nos da la información; si hay un leve cambio, nuestro sistema no funciona. Cabe mencionar que no es un problema concurrente, ya que en 50 pruebas nos ocurrió 1 o 2 veces, entonces la ocurrencia es baja. Pensamos que obteniendo una versión más sofisticada que la prueba gratuita de OpenAI (financiación) podría ser una medida que solucionaría este problema, por consiguiente el estado del riesgo es activo y no mitigado.
#
### Estado de ocurrencia: Bajo
### Impacto: Medio
Otro riesgo encontrado está relacionado con la manera de obtener la información a desplegar y afecta la eficiencia del sistema, ya que al realizar web scraping para recopilar los datos de los distintos talleristas hacemos un gran uso de la red, lo que en casos de tener una red inestable o de baja velocidad podría conllevar a grandes esperas para mostrar los resultados que pueden ir creciendo considerablemente según la cantidad de respuestas obtenidas. Esto tendría un impacto medio al generar espacios de tiempos muertos mientras se esperan los resultados, pero tiene un estado de ocurrencia bajo ya que son pocas las circunstancias en que se utilizará la app bajo las condiciones anteriormente descritas. Para evitar esto se limitó la cantidad de resultados a obtener antes de realizar el scrapping por lo que sería un riesgo activo pero mitigado.
#
### Estado de ocurrencia: Bajo
### Impacto: Medio
La búsqueda de talleristas presenta el riesgo de que, según lo rebuscado del taller, los resultados pueden no ser los esperados, afectando el objetivo de la aplicación al, en ocasiones, no brindar información relevante. La probabilidad de ocurrencia es baja, ya que las búsquedas generalmente se relacionan con talleres más tradicionales con los cuales el sistema no tiene problemas de identificar. En caso de presentarse, dificulta al usuario en cierta medida encontrar lo que busca, por lo que lo consideramos un impacto medio. Para subsanar este problema se podrían realizar cambios en la manera en que se procesa el texto ingresado por el usuario, como por ejemplo aplicando técnicas de ingeniería de prompts que permitan generar un prompt con mayor contexto e instrucciones mas claras al momento de hacer la consulta a la AI. Ya que estas medidas no se encuentran implementadas este es un riesgo activo y no mitigado.