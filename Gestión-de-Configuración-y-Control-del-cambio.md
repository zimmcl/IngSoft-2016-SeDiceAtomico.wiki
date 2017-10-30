<H2 align=center>GESTIÓN DE CONFIGURACIÓN Y CONTROL DEL CAMBIO</H2>

|<h6 align=center>Índice</H6>|
|:--|
|[1. Propósito](#1)|
|[2. Alcance](#2)  |
|[3. Comité de control de cambios](#3)|
|[4. Proceso de solicitud de cambio](#4) |

---

<a name="1"></a>
### Propósito
<p align=justify>El CCB se encarga de analizar el impacto de los cambios desde un punto de vista estratégico y organizacional, más que desde el punto de vista técnico. Decide si el cambio en cuestión es económicamente rentable.</p>

---

<a name="2"></a>
### Alcance
<p align=justify>La gestión del cambio es un proceso que ocurre después que la documentación y el código fuente del producto de referencia es aprobado. Los cambios incluyen variaciones en el enfoque de la documentación original debido a la simulación o resultados de pruebas o peticiones externas de cambios en las características o funcionalidades del producto.</p>

---

<a name="3"></a>
### Comité de Control de Cambios
<p align=justify>El CCB es un comité que asegura que cada cambio se considera adecuado por todas las partes y está autorizado antes de su aplicación. El CCB es responsable de aprobar, supervisar y controlar las solicitudes de cambio, de establecer líneas de base de los elementos de configuración.
El ámbito de trabajo será la de aprobar / rechazar los cambios necesarios en los requerimientos, diseño, arquitectura, herramientas y documentación. Las decisiones se tomarán sobre las acciones que deben tomarse en base al aseguramiento de la calidad del producto y del estado del producto después de cada ciclo de pruebas.
Las decisiones tomadas en ejercicio de su función son inapelables.</p>


#### Roles y Responsabilidades

|Engineering Manager | "Nombre Titular"/"Nombre Suplente"|
| :--: | :--: |

- Analizar y debatir especificaciones de proyectos.
- Desarrollar estimaciones de costos.
- Supervisar aprobar o modificar diseño de productos.
- Analizar los recursos disponibles.
- Aprobar gastos.


|Release Manager | "Nombre Titular"/"Nombre Suplente"|
| :--: | :--: |

- Manejo de riesgos en la integridad del producto.
- Resolución de temas que afecten la calidad, alcance o cronogramas de entregas.
- Medir y monitorear el progreso para asegurar que el lanzamiento del producto sea dentro de los límites de tiempo y presupuesto, cumpliendo lo requisitos de calidad.
- Realizar reportes semanales.
- Trabajar con los release engeeniers para analizar los impactos de la gestión de ramas.


|Administrador de Riesgos | "Nombre Titular"/"Nombre Suplente"|
| :--: | :--: |

Analizar los riesgos a los cuales se expone el proyecto de acuerdo al nivel de riesgo al cual se está dispuesto a someterse.


|Documentation Manager | "Nombre Titular"/"Nombre Suplente"|
| :--: | :--: |

- Desarrollar un plan para estructurar los sistemas de documentación de la empresa.
- Garantizar el acceso a la documentación necesario.

---

<a name="4"></a>
### Proceso de solicitud de Cambios
<p align=justify>Cada vez que se realiza una solicitud de cambio mayor es necesario llenar un formulario que  quede registrado en el repositorio, toda la información necesaria debe ser diligenciada y entregada al responsable de recibir esta solicitud.</p>

|          Cambio               | Formato                         |
| ----------------------------- | ------------------------------- |
| Cambios en los Requerimientos | SCC.REQ.D.CambiosRequerimientos |
| Cambios en el Diseño          | SCC.AYD.D.CambiosDiseño         |
| Cambios en la Arquitectura    | SCC.AYD.D.CambiosArquitectura   |
| Cambios en las Herramientas   | SCC.CM.D.CambiosHerramientas    |
| Cambios en la Documentación   | SCC.CM.D.CambiosDocumentación   |
[Ver Norma de etiquetado](https://github.com/zimmcl/IngSoft-2016-SeDiceAtomico/wiki/Esquema-de-directorio-e-identificaci%C3%B3n-de-archivos)

El control de cambios se lleva a cabo de la siguiente manera:

1. Se envía un Formulario de solicitud de cambio respetando el formato ([Formulario de solicitud de cambio](https://github.com/zimmcl/IngSoft-2016-SeDiceAtomico/wiki/Formularios)).
2. La CCB evalúa la petición, contemplando el impacto que puede llegar a tener y el costo de implementarlo.
3. Si el cambio se aprueba, se planifica ([Formulario de cambio](https://github.com/zimmcl/IngSoft-2016-SeDiceAtomico/wiki/Formularios)), sino queda sujeto a una lista de priorización a futuro (los cambios no se desechan).
4. Se informa al solicitante la decisión adoptada.
5. Se implementan los cambios fijados y aprobados.
6. La QAG evalúa que la implementación se haya realizado conforme a lo establecido. Si se cumplieron las pautas, se cierra el Formulario de cambio. De lo contrario se realizan los ajustes notificados por la QAG.
7. Se informo a los integrantes del proyecto sobre el alcance de los cambios realizados. 

---

##### Consideraciones
- El IC determinará si el CR se encuentra  duplicado, en cuyo caso se remitirá a la CR original.
- El IC sólo puede rechazar una CR recién presentada si este tema fue discutido previamente en una reunión CCB y archivada.
- La implementación de los cambios se realiza bajo supervisión del QAG y CCB.
- La realización de cambios menores que no necesitan ser discutidos durante una reunión CCB, queda a criterio y bajo responsabilidad de líder del área.

---

### Mapa del proceso de solicitud de cambio

![Mapa CCB](http://s18.postimg.org/dxsmwhzg9/CCB.png)

---