* _Este problema se encuentra versionado en el archivo [inspections/inspection1/import module.png](https://github.com/evwng/proyecto-apprende-G5/blob/main/inspections/inspection1/import%20module.png)._
* _Este problema se puede visualizar completamente en [esta página](https://sonarcloud.io/project/issues?open=AZAmJtfbn5v6sAl_ps-y&id=evwng_proyecto-apprende-G5) de SonarCloud._

Este problema se encuentra en el archivo [api/main.py](https://github.com/evwng/proyecto-apprende-G5/blob/main/api/main.py) 2 veces en total, debido a que se importan los siguientes 2 módulos de la forma:

* `from crear_link import *`
* `from scraper import *`

De acuerdo a los resultados de la inspección, este es un problema de severidad alta porque puede conducir a conflictos entre nombres definidos localmente y nombres importados, reduce la legilibidad del código y desordena el espacio de nombres local.

Para arreglar el problema, se recomiendan las siguientes 2 soluciones:

* Reemplazarlo con `import nombre_modulo` y acceder a los miembros del módulos usando `nombre_modulo.miembro`.
* Listar todos los nombres importados.

Se considerará la última recomendación. Dado el contexto del código, para cada importación será solamente necesario ocupar una función de nombre único, por lo que la última recomendación reduce el número de líneas de código a modificar (solamente 2), lo que reduce la cantidad de errores.