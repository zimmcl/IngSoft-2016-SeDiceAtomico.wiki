<H2 align=center>PRUEBA UNITARIA</H2>

<H4>Objetivo de la prueba</H4>

Ejecutar cada módulo (o unidad mínima a ser probada) promoviendo un mejor modo de manejar la integración de las unidades en componentes mayores.
Se busca asegurar que el código funciona de acuerdo con las especificaciones y que el módulo lógico es válido.

--
<H4>Descripción de la prueba</H4>
 * Se particionan los módulos en unidades lógicas fáciles de probar.
 * Por cada unidad se definen los casos de prueba (pruebas de caja blanca).
 * Se requiere que los casos de prueba se diseñen de forma tal que se recorran todos los caminos de ejecución posibles dentro del código bajo prueba.
 * Los aspectos a considerar son los siguientes: 
  + Rutinas de excepción, 
  + Rutinas de error,
  + Manejo de parámetros,
  + Validaciones,
  + Valores válidos,
  + Valores límites,
  + Rangos,
  + Mensajes posibles.

--
<H4>Técnica y criterio de completitud</H4>
 * Comparar el resultado esperado con el resultado obtenido.
 * Si existen errores, reportarlos.
 * Todas las pruebas planeadas han sido ejecutadas.
 * Todos los defectos que se identificaron han sido tenidos en cuenta.

--
<H4>Módulos bajo prueba</H4>
{texto}

--
<H4>Herramienta usada</H4>
|[JUnit](http://junit.org/junit4/)|
|:--|