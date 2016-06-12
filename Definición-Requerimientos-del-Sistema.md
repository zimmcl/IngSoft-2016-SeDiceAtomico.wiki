<H3 align=center>Definición de Requerimientos del Sistema</H3>
<H5 align=center>En este apartado se presentarán los requerimientos funcionales y no funcionales que deberán ser satisfechos por el sistema.</H5>

--
|<H6 align=center>Índice</H6>
|:--|
|[Requisitos Funcionales](#1)|
|[Requisitos No Funcionales](#2)|

--
<a name="1"></a>
<H4>Requisitos Funcionales</H4>
En la siguiente tabla se muestra la lista de requerimientos funcionales del sistema SCC. Cada requisito contiene un identificador donde las dos primeras letras identifican que es un requisito funcional y un número que corresponde a la secuencia de los requisitos. Las columnas nombre y descripción definen el requisito.

|ID. Requerimiento|Nombre del Requerimiento|Descripción del Requerimiento|
|:--|:--|:--|
|RF-01|Acceso a la aplicación|Permite a los usuarios del sistema acceder a ella|
|RF-02|Alta de Persona|Permite al usuario darse de alta en el sistema|
|RF-03|Carga de Persona|Permite al usuario cargar su estado guardado en el sistema|
|RF-04|Modificación de datos personales|Permite al usuario modificar sus datos personales en el sistema|
|RF-05|Eliminación de Persona|Permite al usuario darse de baja del sistema|
|RF-06|Inicio Actividad|Permite al usuario iniciar la cinta de correr|
|RF-07|Modificar velocidad|Permite al usuario modificar la velocidad de la cinta de correr|
|RF-08|Pausar Actividad|Permite al usuario pausar la cinta de correr|
|RF-09|Finalizar Actividad|Permite al usuario finalizar su actividad en la cinta de correr|
|RF-10|Encender música|Permite al usuario encender la música de ambiente|
|RF-11|Elegir tema|Permite al usuario elegir la música de ambiente a reproducir|
|RF-12|Apagar música|Permite al usuario apagar la música de ambiente|
|RF-13|Finalizar aplicación|Permite al usuario cerrar la aplicación|
|RF-14|Ayuda|Permite al usuario ver la ayuda que brinda el sistema|
|RF-15|Pausa|Permite al usuario pausar y reanudar el funcionamiento|
|RF-16|Cierre de ventana|Permite al usuario cerrar las ventanas individuales|
|RF-17|Visualizacion de velocidad|Permite al usuario ver la velocidad actual|
|RF-18|Barra de progreso|Una barra muestra el progreso de la cantidad de metros recorridos en la vuelta|
|RF-19|Animacion|Una animacion permite al usuario tener una idea general de la velocidad actual|






--
<a name="2"></a>
<H4>Requisitos No Funcionales</H4>
En la siguiente tabla se muestra la lista de requerimientos no funcionales que condicionan el desarrollo del sistema SCC. Cada requisito contiene un identificador donde las tres primeras letras identifican que es un requisito funcional y un número que corresponde a la secuencia de los requisitos. La columna descripción define el requerimiento.

|ID. Requerimiento|Descripción del Requerimiento|
|:--|:--|
|RNF-01|La interfaz de usuario debe ser implementada como una aplicación de escritorio|
|RNF-02|La organización, manipulación, consulta y almacenamiento de los datos estará bajo la responsabilidad del sistema|
|RNF-03|El sistema deberá ser desarrollado bajo software propietario, utilizando IDE Eclipse|
|RNF-04|El sistema deberá ser diseñado según el patrón de arquitectura MVC|
|RNF-05|El tiempo de respuesta de cualquier interacción del usuario con la interfaz no debe superar el segundo|
|RNF-06|El sistema deberá tener una interfaz gráfica sencilla y amigable, basada en menús, ventanas y botones de acción|
|RNF-07|El sistema debe ser capaz de procesar 4 vistas a la vez, cada una con su propio modelo y controlador|
|RNF-08|El tiempo maximo de respuesta al apretar un boton debe ser menor a 500ms|
|RNF-09|El tiempo de activacion del producto (obtencion de licensia) no debe superar la hora
|RNF-10|El sistema debe bloquear las funcionalidades completas hasta que se adquiera una licencia
|RNF-11|El uso simultaneo de varias vistas, modelos y controladores no debe ser fuente de conflictos de funcionamiento


