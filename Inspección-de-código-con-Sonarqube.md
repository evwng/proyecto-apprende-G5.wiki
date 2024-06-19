Al inspeccionar el código realizado hasta el Hito 4 haciendo uso de Sonarqube, se encontraron en total 14 problemas asociados a solamente un atributo de calidad: mantenibilidad. En particular:

* 2 problemas de severidad alta, que corresponden a importar sólo nombres necesarios o importar módulo y luego usar sus miembros.
* 6 problemas de severidad media, que corresponden a remover código comentado.
* 6 problemas de severidad baja, que corresponden a renombrar clases para que coincidan con la convención de nombres de clases.

A continuación se abordarán los primeros 2 ítems, debido a que poseen mayor severidad.

# Issue 2: remover código comentado

* _Este problema se encuentra versionado en el archivo [inspections/issue2.png](https://github.com/evwng/proyecto-apprende-G5/blob/main/inspections/issue2.png)._
* _Este problema se puede visualizar completamente en [esta página](https://sonarcloud.io/project/issues?open=AZAmJtfbn5v6sAl_ps-0&id=evwng_proyecto-apprende-G5) de SonarCloud._

Este problema se encuentra en los archivos [api/main,py](https://github.com/evwng/proyecto-apprende-G5/blob/main/api/main.py), [api/models.py](https://github.com/evwng/proyecto-apprende-G5/blob/main/api/models.py) y [crear_link.py](https://github.com/evwng/proyecto-apprende-G5/blob/main/crear_link.py) 6 veces en total. Corresponde a código relacionado a la [Historia de Usuario: Listado de insumos](https://github.com/evwng/proyecto-apprende-G5/issues/1), solicitado por última vez en el proyecto de Análisis y Diseño de Software en el semestre anterior, pero nunca presentado.

De acuerdo a los resultados de la inspección, este es un problema de severidad media debido a que distrae el foco del código ejecutado. Crea ruido que incrementa el código de mantenimiento. Y porque nunca es ejecutado, rápidamente se vuelve desactualizado e inválido.

La única recomendación para resolver este problema es remover el código.