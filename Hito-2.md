# Objetivos y criterios de éxito

* Entregar una descripción de talleristas ideales y su contacto, junto a insumos necesarios para el taller.
* Registrar el histórico de búsquedas, resultados y gestiones.
* Reducir los tiempos de planificación de talleres.
* Mostrar insumos económicos para abaratar costos.
* Filtrar talleristas con mejores evaluaciones que el resto.
* Permitir actualizar el estado de contacto de cada tallerista en la búsqueda.
* Mejorar el historial de búsquedas añadiendo filtros para localizar rápidamente talleristas específicos.

# Actores relevantes

* Trabajadores de Apprende.
* Talleristas.
* Fuentes de talleristas.
* Fuentes de insumos.
* Motores de búsqueda (OpenAI).

# [Diagrama de contexto](https://github.com/evwng/proyecto-apprende-G5/wiki/Diagrama-de-Contexto)

# [Modelo de dominio](https://github.com/evwng/proyecto-apprende-G5/wiki/Modelo-de-Dominio)

# Proceso descrito por el cliente

El proceso principal implementado en Análisis y Diseño de Software 2023-2 corresponde a una aplicación web que mediante el uso de inteligencia artificial y web scrapping permite al usuario ingresar una descripción del taller que se desea realizar y retornar una lista de posibles talleristas e insumos que cumplan con su descripción. Adicionalmente, es complementado con un historial de búsquedas.

La aplicación web se extiende en Ingeniería de Software 2024-1 en un proceso de tres partes:
1. Registro de gestión al tallerista buscado, que permita identificar si la fuente de contacto ha sido visitada y es válida.
2. Sistema que permita al tallerista subir una propuesta de taller, que deberían ser direcciones accedidas a través de un enlace único.
3. Sistema para que un ejecutivo evalúe la propuesta de los talleristas.

# Historias de usuario

1. [Historia de usuario: Registro de gestión de talleristas](https://github.com/evwng/proyecto-apprende-G5/issues/4)
2. [Historia de usuario: Filtro de historial de búsquedas por gestión de talleristas](https://github.com/evwng/proyecto-apprende-G5/issues/5)

El registro de gestión de talleristas fue elegida como la historia de usuario adicional de mayor prioridad debido a que la segunda historia de usuario depende de ella. Además, corresponde a uno de los procesos a extender en el sistema mencionados por el cliente.