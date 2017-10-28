<H2 align=center>PRUEBA DE SEGURIDAD Y CONTROLES</H4>

<H4>Objetivo de la Prueba</H4>	
Verificar que un actor solo pueda acceder a las funciones y datos que su usuario tiene permitido.

---

<H4>Descripción de la Prueba</H4>
Las pruebas de seguridad de la aplicación garantizan que, con base en la seguridad deseada, los usuarios están restringidos a funciones específicas o su acceso está limitado únicamente a los datos que está autorizado a acceder. 
El objetivo de esta prueba es evaluar el funcionamiento correcto de los controles de seguridad del sistema para asegurar la integridad de los datos.

---

<H4>Técnica y criterio de completitud</H4>
Funciones / Seguridad de Datos: Identificar cada tipo de usuario y las funciones y datos a los que se debe autorizar.

 * Crear pruebas para cada tipo de usuario y verificar cada permiso, creando transacciones específicas para cada tipo de usuario.
 * Para cada tipo de usuario conocido, las funciones, datos apropiados y todas las transacciones funcionan como se esperaba.

---

<H4>Pruebas</H4>

||<p align=center>Especificación de la prueba</p>|
|:--|:--|
|Descripción|Cargar estado|   
|Objetivo|Comprobar la correcta recuperación de toda la información del usuario asociada al archivo de guardado.|
|Pruebas a realizar|1. Seleccionar un usuario que se haya registrado previamente y cargar su estado.|
||2. Comprobar que el estado de usuario cargado presente todos los datos.|


||<p align=center>Especificación de la prueba</p>|
|:--|:--|
|Descripción|Acceso del usuario a la opción CintaMatrix Skin|   
|Objetivo|Comprobar que sólo los usuarios autorizados, no anónimos, tienen acceso a la opción CintaMatrix Skin|
|Pruebas a realizar|1. Comprobar que un usuario autorizado tiene acceso a la opción CintaMatrix Skin|
||2. Comprobar que un usuario no autorizado tiene desactivada la opción CintaMatrix Skin|

---