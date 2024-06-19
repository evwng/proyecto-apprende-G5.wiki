# Resultados de la inspección de código

Al inspeccionar el código realizado hasta el Hito 4 haciendo uso de Sonarqube, se encontraron en total 14 problemas asociados a solamente un atributo de calidad: mantenibilidad. En particular:

* 2 problemas de severidad alta, que corresponden a importar sólo nombres necesarios o importar módulo y luego usar sus miembros.
* 6 problemas de severidad media, que corresponden a remover código comentado.
* 6 problemas de severidad baja, que corresponden a renombrar clases para que coincidan con la convención de nombres de clases.

A continuación, se abordarán los primeros 2 ítems, debido a que poseen mayor severidad.

### Issue 1: importar sólo nombres necesarios o importar módulo y luego usar sus miembros

* _Este problema se encuentra versionado en el archivo [inspections/issue1.png](https://github.com/evwng/proyecto-apprende-G5/blob/main/inspections/issue1.png)._
* _Este problema se puede visualizar completamente en [esta página](https://sonarcloud.io/project/issues?open=AZAmJtfbn5v6sAl_ps-y&id=evwng_proyecto-apprende-G5) de SonarCloud._

Este problema se encuentra en el archivo [api/main.py](https://github.com/evwng/proyecto-apprende-G5/blob/main/api/main.py) 2 veces, debido a que se importan 2 módulos de la siguiente manera:
* `from crear_link import *`
* `from scraper import *`

### Issue 2: remover código comentado