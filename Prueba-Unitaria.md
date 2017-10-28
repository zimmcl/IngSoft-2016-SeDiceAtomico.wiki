<H2 align=center>PRUEBA UNITARIA</H2>

<H4>Objetivo de la prueba</H4>

Ejecutar cada módulo (o unidad mínima a ser probada) promoviendo un mejor modo de manejar la integración de las unidades en componentes mayores.
Se busca asegurar que el código funciona de acuerdo con las especificaciones y que el módulo lógico es válido.

---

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

---

<H4>Técnica y criterio de completitud</H4>

 * Comparar el resultado esperado con el resultado obtenido.
 * Si existen errores, reportarlos.
 * Todas las pruebas planeadas han sido ejecutadas.
 * Todos los defectos que se identificaron han sido tenidos en cuenta.

---

<H4>Módulos bajo prueba</H4>

Se realizan pruebas unitarias sobre la clase **SccModel**, verificando el correcto funcionamiento de los siguientes métodos.

- **On**: Verificar el arranque del modelo, el valor de velocidad de inicial, y la correcta llegada a la velocidad fijada.
- **Off**: Verificar el cambió de velocidad a 0, con un cambio progresivo, y la correcta detención del modelo. Verificar que el regulador se apaga al detenerse la cinta.
- **Pause**: Chequear la correcta detención de la cinta y el guardado de la velocidad actual. Verificar que el regulador sigue en funcionamiento.
- **Resume**:Verificar el arranque del sistema desde un estado de Pausa. Chequear el alcance de la velocidad registrada.
- **ModifyCurrentSpeed**:Verificar el cambio inmediato de velocidad actual.
- **GetSpeed**:Chequear la devolución de velocidad actual.
- **GetTargetSpeed**:Chequear la devolución de velocidad objetivo.
- **GetMetros**: Verificar la obtención del campo *metros*.
- **GetRegulador**: Verificar la correcta asignación de un regulador al modelo y la correcta obtención del mismo.

![Test](https://s32.postimg.org/a6cbi6h4l/Imagen_Test.png)

![TestCoverage](https://s31.postimg.org/omjwyjc7v/Test_Coverage.png)

---

<H4>Herramienta usada</H4>

|[JUnit](http://junit.org/junit4/)|
|:--|

---