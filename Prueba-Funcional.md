<H2 align=center>PRUEBA FUNCIONAL</H2>

<H4>Objetivo de la Prueba</H4>
Se asegura la cumplimentación de los requisitos funcionales, incluyendo la navegación, entrada de datos, procesamiento y obtención de resultados.

--
<H4>Descripción de la Prueba</H4>
Deben enfocarse en los requisitos funcionales, las pruebas pueden estar basadas directamente en los Casos de Uso. Las metas de estas pruebas son:
 * Verificar la apropiada aceptación de datos,
 * Verificar el procesamiento y la implementación adecuada de las reglas del negocio (funcionamiento del modelo).

Las pruebas estarán basadas en técnicas de caja negra, verificar la aplicación (y sus procesos internos) mediante la interacción con la aplicación vía GUI y analizar la salida (resultados).

--
<H4>Técnica y criterio de completitud</H4>
Se ejecuta cada caso de uso, flujo de caso de uso, o función, usando datos válidos e inválidos, para verificar lo siguiente:
* Que los resultados esperados ocurran cuando se usen datos válidos.
* Que sean desplegados los mensajes apropiados de error y precaución cuando se usan datos inválidos.
* Que la accesibilidad de determinadas funciones estén disponibles para el perfil de usuario correspondiente.
* Que se aplique apropiadamente cada regla de negocio.


--
<H4>Plan de pruebas de requisitos</H4>
A continuacion, se nombran que requerimientos funcionales seran sometidos a pruebas, y cual sera el plan para probar dichos requisitos:

* Permite a los usuarios del sistema acceder a ella: 
	-1. Se hace doble click o boton derecho y 	selecciona "abrir" sobre el archivo ejecutable.
	-2. Se comprueba que se abra la vista principal.

* Permite al usuario darse de alta en el sistema:
	-1. Se abre la aplicacion.
	-2. Se selecciona "Inicio->Nueva Persona".
	-3. Se introducen los datos correspondientes a los campos nombre, edad y peso. Luego se presiona aceptar.
	-4. A continuacion, se selecciona el escritorio como direccion a guardar el archivo.
	-5. Se selecciona "Inicio->Cargar".
	-6. Se selecciona el archivo guardado previamente.
	-7. Por ultimo, se hace click sobre el boton azul "iniciar" de la interfaz, y se comprueba que los datos mostrados  en los campos usuario, nombre y edad correspondan con los ingresados anteriormente.

* Permite al usuario iniciar la cinta de correr:
	-1. Se carga un usuario creado previamente.
	-2. Se presiona el boton azul "Iniciar".
	-3. Paso seguido, se presiona el boton "on" de la ventana "Visualizacion".
	-4. La animacion debe empezar a correr.

* Permite al usuario cerrar la aplicación:
	-1. Se abre la aplicacion.
	-2. Se oprime el boton "salir" estandar en la ventana principal.
	-3. Abrir el administrador de tareas en Windows.
	-4. En la pestaña "procesos", verificar que no se encuentre el proceso "javaw.exe".
	-5. Se repite la misma prueba, pero cerrandose la aplicacion dede "Inicio->Salir".

* Permite al usuario ver la velocidad actual:
	-1. Se inicia la aplicacion.
	-2. Se carga un usuario creado previamente.
	-3. Se da inicio apretando el boton "Iniciar".
	-4. Desde la ventana "Visualizacion, se oprime el boton "on".
	-5. Se comprueba que a medida que pasa el tiempo, el valor mostrado en el campo "velocidad" varie hasta mostrar  40mtr/min.
	-6. Se ingresa el valor "100" en el cuadro correspondiente al seteo de velocidad.
	-7. Se verifica que la velocidad que ahora alcanza sea de 100mtr/min.

--
<H4>Matriz de trazabilidad</H4>
[Matriz](https://docs.google.com/spreadsheets/d/1GRN4i4Lqr70bGlzy9i2Y3qCrhR-DygccMF3qnDtPUmU/edit#gid=0)
