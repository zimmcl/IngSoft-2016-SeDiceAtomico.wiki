<H3 align=center>Representación de la arquitectura</H3>

---

|<h6 align=center>Índice</H6>|
|:--|
|[1. Vistas de Arquitectura](#1)|
|[2. Patrón de diseño de arquitectura](#2)|
|[3. Proceso de arquitectura](#3)|
|[4. Descomposición vista arquitectónica](#4)|

---

<a name="1"></a>

<H4>Vistas de Arquitectura</H4>
Modelar, implementar y documentar un sistema requiere que el sistema se ve desde diferentes perspectivas. Debido a esto, la arquitectura del SCC estará representada por el modelo de vistas de arquitectura "4+1"

1. **Escenario**: describir secuencias de interacciones entre objetos, y entre procesos. El diagrama UML a utilizar es:
   * [Casos de uso](#CU1) 
2. **_Vista lógica_**: enfocada en la descripción de la estructura y funcionalidad del sistema. Los diagramas UML que se utilizan son:
   * [Diagrama de paquetes arquitectónicos](#D0) 
   * [Diagrama de Clase](#D1)
   * [Diagrama de Secuencia](https://github.com/zimmcl/IngSoft-2016-SeDiceAtomico/wiki/Diagramas-de-Secuencia)
3. **_Vista de desarrollo_**: enfocada en la administración de los artefactos de software. Los diagramas UML que se utilizan son:
   * [Diagrama de Componentes](#D2)
   * [Diagrama de Paquetes](#D3) 
4. **_Vista de proceso_**: enfocada en el comportamiento del sistema en tiempo de ejecución. El diagrama UML a utilizar es:
   * [Diagrama de Actividad](#D4) 
5. **_Vista física_**: relacionada con la topología de componentes de software en la capa física, así como las conexiones físicas entre los componentes. El diagrama UML a utilizar es:
   * [[Diagrama de despliegue]]

![Arquitectura](http://s33.postimg.org/a6rwgq2rj/4_1_Arquitectura.png)

---

<a name="2"></a>

<H4>Patrón de diseño de arquitectura</H4>
El patrón de diseño utilizado para crear el SCC es el patrón de diseño MVC (Modelo Vista Controlador). El patrón de diseño MVC separa claramente el comportamiento, la presentación y el control de la aplicación. La modularidad de este patrón de diseño permite una fácil reutilización de código, un control más centralizado, errores más fáciles de localizar y código más fácil de modificar.

En el proyecto la Vista implementará el patrón de diseño **Composite**, el Controlador el patrón [**Strategy**](#C2) y el Modelo hará uso del patrón [**Observer**](#C1)

![](https://s32.postimg.org/nbn2iu3t1/Diagrama_MVC.png)
 
##### Mención al patrón de diseño [_TemplateMethod_](#C4)
Fue utilizado para implementar la funcionalidad de los Skin. Cada Skin redefine el comportamiento del Regulador (Tiempo que tarda el modelo en alcanzar la velocidad seteada) a partir de un factor particular de cada clase.
La funcionalidad principal del modelo sigue estando en la clase "Padre" SccModel.

---

<a name="3"></a>
<H4>Proceso de arquitectura</H4>
<p align=justify>SCC sigue el Rational Unified Process (RUP), cuyo objetivo es permitir la producción de software de alta calidad que satisfaga las necesidades del usuario final dentro del tiempo establecido. El RUP es un proceso iterativo dividido en cuatro fases: <b>inicio</b> (establecimiento y modelado del proyecto y de los requisitos), <b>elaboración</b> (establecimiento del plan del proyecto y la arquitectura del sistema), la <b>construcción</b> (la implementación del sistema), y la <b>transición</b> (garantizar que se tiene un producto preparado para su entrega a la comunidad).
</p>

![DiagramaRUP](https://s32.postimg.org/j0r0h39dh/RUPDiagrama.png)

Durante la <b>fase inicial</b>,se definirán el modelo de negocio, [[documento de visión]], [especificación de requerimientos](https://github.com/zimmcl/IngSoft-2016-SeDiceAtomico/wiki/Definici%C3%B3n-Requerimientos-del-Sistema) y [[diagrama de requerimientos]]. Además se incluyen los criterios necesarios para el buen desarrollo del sistema, una estimación de los recursos necesarios para completar el sistema, y ​​un calendario de los principales hitos. El [[documento de visión]] define el alcance y el objetivo de alto nivel del proyecto ayudando a establecer expectativas, reducir riesgo e identificar principales grupos de interés del proyecto.

Durante la <b>fase de elaboración</b>, se seleccionan los [caso de uso](#CU1) que permiten definir la arquitectura base del sistema. Se trabaja con [diagrama de clase](#D1) y [diagrama de secuencia](https://github.com/zimmcl/IngSoft-2016-SeDiceAtomico/wiki/Diagramas-de-Secuencia).

Durante la <b>fase de construcción</b>, el SCC será desarrollado y probado de forma incremental e iterativa. El desarrollo implica la cobertura completa de los requisitos de software siguiendo los diferentes diagramas UML definidos anteriormente. Contempla la adición de requerimientos faltantes. 
Al final de esta fase, el SCC debe ser un sistema completamente diseñado, implementado y probado que está listo para ser desplegado para su uso.

El despliegue del SCC tendrá lugar durante la <b>fase de transición</b>. Una vez que la versión beta del SCC ha sido puesto en libertad, los problemas en el sistema que se presenten serán registrados y corregidos, y una nueva versión del sistema será liberada. 
Se continúa este proceso hasta que se hayan satisfecho todos los requerimientos nuevos y heredados del sistema.

---

<a name="4"></a>
<H4>Descomposición vista arquitectónica</H4>

<a name="CU1"></a>
<H4>Escenario - Vista de Casos de Uso</H4>
<a href="https://s32.postimg.org/ock7kjaet/Diagrama_De_Casos_Uso.png"><img width="600" src="https://s32.postimg.org/ock7kjaet/Diagrama_De_Casos_Uso.png"></a>


<H5>Descripción de los Casos de Uso más relevantes</H5>

 1. _Nueva Persona_: El usuario crea un registro con sus datos.
 2. _Cargar_: El usuario carga su registro al sistema.
 3. _Guardar_: El usuario guarda su progreso.
 4. _Selección de modelos_: Se produce cuando el usuario accede al menú `MODELOS` y elije una de las opciones desplegadas.
 5. _Usuario anónimo_: Permite un uso restringido de las funcionalidades del sistema.
 6. _Hacer uso de CintaMatrix_: Se produce cuando el usuario anónimo o autentificado interacciona con los elementos existentes en la interfaz interna Visualización.
 7. _Cambiar Skin_: Permite al usuario alternar entre diferentes Skin de uso. 
 8. _Cambiar modelo en tiempo de ejecución_: Se produce cuando el usuario previa selección de la opción `MultiplesView` dentro del menú `MODELOS`, interactua con la interfaz cambiando el modelo.

---

<H4>Vista lógica</H4>
<a name="D0"></a>

<H5>Diagrama de paquetes arquitectónicos</H5>

![](https://s31.postimg.org/n4mxci1kr/Diagrama_Paquete_Arquitectonico.png)

* _Vista_: Los usuario accederán al sistema mediante una ejecutable .jar, desde allí podrán ejecutar las opciones disponibles en la aplicación.
* _Modelos_: Representa la lógica de la aplicación individualizada para cada modelo en particular.
* _Datos_: Se almacenan en el equipo del usuario.

---

<a name="D1"></a>
<H5>Diagramas de clase</H5>
<a name="C1"></a>
<H5><i>Patrón Observer</i></H5>
<a href="https://s31.postimg.org/xibutkdkb/Patron_Observer.png"><img width="700" src="https://s31.postimg.org/xibutkdkb/Patron_Observer.png"></a>

<a name="C2"></a>
<H5><i>Patrón Strategy</i></H5>
<a href="https://s31.postimg.org/7e5itw4or/Patron_Strategy.png"><img width="700" src="https://s31.postimg.org/7e5itw4or/Patron_Strategy.png"></a>

<a name="C3"></a>
<H5><i>Patrón TemplateMethod</i></H5>
<a href="https://s31.postimg.org/ue0qdp5mz/Patron_Template.png"><img width="700" src="https://s31.postimg.org/ue0qdp5mz/Patron_Template.png"></a>

<a name="C4"></a>
<H5><i>SCC MODEL</i></H5>
<a href="https://s31.postimg.org/n3czjcmyz/Scc_exclusivo.png"><img width="700" src="https://s31.postimg.org/n3czjcmyz/Scc_exclusivo.png"></a>

---

<H4>Vista de desarrollo</H4>
<a name="D2"></a>
<H5>Diagrama de Componentes</H5>
<a href="https://s31.postimg.org/ig8cr6lrf/Componentes.png"><img width="700" src="https://s31.postimg.org/ig8cr6lrf/Componentes.png"></a>

<a name="D3"></a>
<H5>Diagrama de Paquetes</H5>
<a href="https://s32.postimg.org/g25smnahh/Diagrama_De_Paquetes.png"><img width="700" src="https://s32.postimg.org/g25smnahh/Diagrama_De_Paquetes.png"></a>

---

<H4>Vista de proceso</H4>
<a name="D4"></a>
<H5>Diagrama de Actividad</H5>
<a href="https://s31.postimg.org/52wy01i3f/Actividades.png"><img width="500" src="https://s31.postimg.org/52wy01i3f/Actividades.png"></a>

---