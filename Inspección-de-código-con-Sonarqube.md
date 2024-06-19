# Resultados de la inspección de código

Al inspeccionar el código realizado hasta el Hito 4 haciendo uso de Sonarqube, se encontraron en total 14 problemas asociados a solamente un atributo de calidad: mantenibilidad. En particular:

* 2 problemas de severidad alta, que corresponden a importar sólo nombres necesarios o importar módulo y luego usar sus miembros.
* 6 problemas de severidad media, que corresponden a remover código comentado.
* 6 problemas de severidad baja, que corresponden a renombrar clases para que coincidan con la convención de nombres de clases.

A continuación, se abordarán los primeros 2 ítems, debido a que poseen mayor severidad.

### Issue 1: importar sólo nombres necesarios o importar módulo y luego usar sus miembros

* _Este problema se encuentra versionado en el archivo [inspections/issue1.png](https://github.com/evwng/proyecto-apprende-G5/blob/main/inspections/issue1.png)._
* _Este problema se puede visualizar completamente en [esta página](https://sonarcloud.io/project/issues?open=AZAmJtfbn5v6sAl_ps-y&id=evwng_proyecto-apprende-G5) de SonarCloud._

Este problema se encuentra en el archivo [api/main.py](https://github.com/evwng/proyecto-apprende-G5/blob/main/api/main.py) 2 veces, debido a que se importan los siguientes 2 módulos de la forma:

* `from crear_link import *`
* `from scraper import *`

De acuerdo a los resultados de la inspección, este es un problema de severidad alta porque puede conducir a conflictos entre nombres definidos localmente y nombres importados, reduce la legilibidad del código y desordena el espacio de nombres local.

Para arreglar el problema, se recomiendan las siguientes 2 soluciones:

* Reemplazarlo con `import nombre_modulo` y acceder a los miembros del módulos usando `nombre_modulo.miembro`.
* Listar todos los nombres importados.

### Issue 2: remover código comentado