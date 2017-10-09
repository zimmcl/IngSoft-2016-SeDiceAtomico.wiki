
<H2 align=center>Esquema de directorio e identificación de archivos</H2>

<H4 align=center>Aquí detallamos la estructura del sistema de ficheros de nuestro sistema, y la nomenclatura de los artefactos bajo control de versión.</H4>
<hr>

<h3>Esquema de directorios</h3>
<p align=justify>La estructura de carpetas definida para la aplicación <b>CintaMatrix 300</b> es la siguiente:</p>

<p align="center">
<img src="http://s30.postimg.org/y0l25xdml/image.png" width="150" height="200"</p>

**Java**: Archivos en bytecode de la aplicación.

**Data**: Dedicada al almacenamiento y lectura de archivos a ser usados en la aplicación como por ejemplo archivos de parámetros o de almacenamiento temporal.
 
**Docs**: Documentación requerida para el desarrollo de la aplicación como diagrama de clases, descripción de requerimientos funcionales, requerimientos no funcionales, historial de revisiones, y cualquier otro documento necesario para la evolución del proyecto o generado a partir de él.

**Test**: Se contiene una estructura definida para la ejecución de pruebas automáticas.

<hr>
<h3>Normas de etiquetado y nombramiento de archivos</h3>
La nomenclatura para los artefactos del proyecto, ya sean estos documentos, planes, modelos, etc., seguirá el siguiente patrón, con excepción de aquellos artefactos ya construidos o que no puedan ser renombrados:
        	
> **SCC.DIS.T.NombreArtefacto-X.Y.Z**
 
En donde,
**SCC**: Sigla para identificar de manera única al proyecto SIMULADOR CINTA DE CORRER.
 
**DIS**: Sigla de máximo tres (3) caracteres para identificar la disciplina a la que pertenece el elemento que está siendo nombrado en la metodología, puede ser una de las siguientes:

- UML – Modelado del Diagramas
- REQ – Requerimientos
- IMP – Implementación
- AYD – Análisis y Diseño
- PRU – Pruebas
- CM – Administración de Cambios y Configuraciones
- SRC – Código fuente 
 
**T**: Carácter que identifica el tipo de elemento, puede ser uno de los siguientes:
- D: Documento
- P: Plan
- M: Modelo
- H: Archivo especial de herramienta.
- S: Segmento de código fuente.
 
**NombreArtefacto**: Nombre descriptivo del artefacto, no debe contener espacios y cada palabra debe empezar con su primera letra en mayúscula, debe incluir su extensión.

**X.Y.Z**: Versión del artefacto bajo control de versión.

 * X: Aplicable a la versión inicial o en el caso de que ésta sufra los cambios suficientemente significativos que modifiquen la naturaleza original del artefacto.
 * Y: Aplicable cuando se le adiciona información consistente con la naturaleza del artefacto.
 * Z: Aplicable cuando se corrigen errores o aplican cambios menores en la apariencia del artefacto.
 
Ejemplos:
> SCC.REQ.D.DocumentoVisión.docx (Documento de Visión del proyecto SCC)

> SCC.UML.H.ClaseA.uml (Archivo de Diagrama de ClaseA del proyecto SCC)

---