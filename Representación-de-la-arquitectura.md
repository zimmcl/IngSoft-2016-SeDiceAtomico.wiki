<H3 align=center>Representación de la arquitectura</H3>
--
|<h6 align=center>Índice</H6>|
|:--|
|[1. Vistas de Arquitectura](#1)|
|[2. Patrón de diseño de arquitectura](#2)|
|[3. Estilo de la arquitectura](#3)|
|[4. Proceso de arquitectura](#4)|

---

<a name="1"></a>
<H4>Vistas de Arquitectura</H4>
Modelar, implementar y documentar un sistema requiere que el sistema se ve desde diferentes perspectivas. Debido a esto, la arquitectura del SCC estará representada por el modelo de vistas de arquitectura "4+1"
 
1. **_Vista lógica_**: enfocada en la descripción de la estructura y funcionalidad del sistema. Los diagramas UML que se utilizan son: 
 * [Diagrama de Clase]()
 * [Diagrama de Secuencia](https://github.com/zimmcl/IngSoft-2016-SeDiceAtomico/wiki/Diagramas-de-Secuencia)
2. **_Vista de desarrollo_**: enfocada en la administración de los artefactos de software. Los diagramas UML que se utilizan son:
 * [Diagrama de Componentes]()
 * [Diagrama de Paquetes]() 
3. **_Vista de proceso_**: enfocada en el comportamiento del sistema en tiempo de ejecución. El diagrama UML a utilizar es:
 * [Diagrama de Actividad]() 
4. **_Vista física_**: relacionada con la topología de componentes de software en la capa física, así como las conexiones físicas entre los componentes. El diagrama UML a utilizar es:
 * [Diagrama de despliegue]()
5. **Escenario**: describir secuencias de interacciones entre objetos, y entre procesos. El diagrama UML a utilizar es:
 * [Casos de uso](https://github.com/zimmcl/IngSoft-2016-SeDiceAtomico/wiki/Descripci%C3%B3n-general#diagrama-de-casos-de-uso)  

<p align="center">
<img src="http://s33.postimg.org/a6rwgq2rj/4_1_Arquitectura.png" width="400" height="300"</p>


<a name="2"></a>
<H4>Patrón de diseño de arquitectura</H4>
El patrón de diseño utilizado para crear el SCC es el patrón de diseño MVC (Modelo Vista Controlador). El patrón de diseño MVC separa claramente el comportamiento, la presentación y el control de la aplicación. La modularidad de este patrón de diseño permite una fácil reutilización de código, un control más centralizado, errores más fáciles de localizar y código más fácil de modificar.

En el proyecto la Vista implementará el patrón de diseño **Composite**, el Controlador el patrón **Strategy** y el Modelo hará uso del patrón **Observer**
 
--
<a name="3"></a>
<H4>Estilo de la arquitectura</H4>
El SCC, sigue el estilo arquitectónico de tres capas: **capa de presentación**, **capa de negocio**, y el **capa de datos**. La siguiente es una descripción sencilla de lo que se incluirá en cada uno de los niveles:

{AGREGAR IMAGEN}

• **Nivel de presentación**: se utiliza para dar formato y presentar la información al usuario.

• **Nivel de negocio**: utilizado para implementar la lógica que impulsará el sistema y la razón por la que existe el sistema.

• **Nivel de datos**: es la encargada de almacenar los datos que el sistema puede utilizar.

--
<a name="4"></a>
<H4>Proceso de arquitectura</H4>
<p align=justify>SCC sigue el Rational Unified Process (RUP), cuyo objetivo es permitir la producción de software de alta calidad que satisfaga las necesidades del usuario final dentro del tiempo establecido. El RUP es un proceso iterativo dividido en cuatro fases: <b>inicio</b> (establecimiento y modelado del proyecto y de los requisitos), <b>elaboración</b> (establecimiento del plan del proyecto y la arquitectura del sistema), la <b>construcción</b> (la implementación del sistema), y la <b>transición</b> (garantizar que se tiene un producto preparado para su entrega a la comunidad).
</p>

{AGREGAR IMAGEN}

Durante la <b>fase inicial</b>,se definirán el modelo de negocio, [documento de visión](), [especificación de requerimientos]() y [diagrama de requerimientos](). Además se incluyen los criterios necesarios para el buen desarrollo del sistema, una estimación de los recursos necesarios para completar el sistema, y ​​un calendario de los principales hitos. El [documento de visión]() define el alcance y el objetivo de alto nivel del proyecto ayudando a establecer expectativas, reducir riesgo e identificar principales grupos de interés del proyecto.

Durante la <b>fase de elaboración</b>, se seleccionan los [caso de uso]() que permiten definir la arquitectura base del sistema. Se trabaja con [diagrama de clase]() y [diagrama de secuencia]().

Durante la <b>fase de construcción</b>, el SCC será desarrollado y probado de forma incremental e iterativa. El desarrollo implica la cobertura completa de los requisitos de software siguiendo los diferentes diagramas UML definidos anteriormente. Contempla la adición de requerimientos faltantes. 
Al final de esta fase, el SCC debe ser un sistema completamente diseñado, implementado y probado que está listo para ser desplegado para su uso.

El despliegue del SCC tendrá lugar durante la <b>fase de transición</b>. Una vez que la versión beta del SCC ha sido puesto en libertad, los problemas en el sistema que se presenten serán registrados y corregidos, y una nueva versión del sistema será liberada. 
Se continúa este proceso hasta que se hayan satisfecho todos los requerimientos nuevos y heredados del sistema.

---