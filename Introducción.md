---
<H2 align=center>Plan de Gestión de las Configuraciones</H2>

<H3 align=center>PROYECTO: SIMULADOR CINTA DE CORRER</H3>

<p align="center">
<img src="http://todofitness.blogs.elle.es/files/2015/07/corriedo-en-cinta.jpg"</p>

---

<H2 align=left>Introducción</H2>

<H4 align=center>El objetivo de este documento es presentar la estrategia general para la Administración de Configuraciones de la aplicación SIMULADOR CINTA DE CORRER, comercialmente conocida como CintaMatrix 300</H4>

---
|<h6 align=center>Índice</H6>|
|:--|
|[1. Propósito](#1)|
|[2. Alcance](#2)  |
|[3. Terminología](#3)|
|[4. Referencia](#4) |
|[5. Herramientas](#5)| 

<a name="1"></a>
<H3 align=left>Propósito</H3>
<p align: justify>Este documento describe las actividades de gestión de configuración de software que deben ser llevadas a cabo durante el proceso de desarrollo del proyecto. Aquí se definen tanto los artefactos que se pondrán bajo control de configuración como los procedimientos que deben ser seguidos por los integrantes del equipo de trabajo.</p>

<hr>

<a name="2"></a>
<H3 align=left>Alcance</H3>
<p align: justify>El tiempo de duración del proyecto está limitado a 6 semanas, por lo tanto se busca una rápida respuesta a los cambios.
El Modelo de Proceso se basa en un desarrollo iterativo e incremental, buscando en cada iteración la evolución de los componentes, agregando más opciones de requerimientos y logrando así un producto más completo y acorde a las necesidades del cliente.
Resulta importante tener control sobre cada una de las instancias de los artefactos generados y de los cambios surgidos, evaluados y aprobados.
Se  deben incluir al control de configuración la mayor cantidad de artefactos posibles, tomando en cuenta siempre las restricciones dadas por la duración del proyecto y por la capacidad organizativa del grupo.</p>

Ateniéndose a las condiciones fijadas, se propone:
- Garantizar la coherencia en la práctica de actividades fijadas en el plan.
- Definir los organismos competentes para apoyar las prácticas de SCM.
- Mantener la integridad del producto durante todo el ciclo de vida.
- Informar a los individuos afectados al proyecto sobre su estado.
- Crear un historial verificable de los estados actuales y anteriores de los productos de trabajo.
- La mejora continua de procesos de trabajo.</p>

<hr>

<a name="3"></a>
<H3 align=left>Terminología</H3>

- SCC	Simulador de cinta de correr.
- CCB 	(Change Control Board) Comité de Control de Cambios.
- CI/ARTEFACTO (Configuration Item) elemento bajo gestión de Configuración.
- SCA 	(Software Change Authorization) Autorización de Cambio en el Software.
- CM   (Configuration Management) Gestión de Configuración.
- PCM (Proyect Configuration Management) Proyecto de Gestión de Configuración.
- GPCM (Global Project Configuration Management).
- TPCM (Team Project Configuration Management).
- DEV (Developer) Desarrollador.
- SCM 	(Software Configuration Management) Gestión de Configuración del Software.
- QAG (Quality Assurance Group) Grupo de  aseguramiento de la calidad.
- IC (Issue Coordinator) Coordinador de solicitudes.
- SCMR   (SCM Responsable) Responsable de SCM.
- SCR 	(System/Software Change Request) Petición de Cambio en el Sistema/Software.
- CR (Change Request) Petición de Cambio.
- SQA 	(Software Quality Assurance) Aseguramiento de la Calidad del Software.
- SQAR   (SQA Responsable) Responsable de SQA.
- EM (Engeniering Manager) Gerente de ingeniería.

<hr>

<a name="4"></a>
<H3 align=left>Referencia</H3>
[1] ANSI/IEEE Std 828-1990, IEEE Standard for Software Configuration Management Plans.

<hr>

<a name="5"></a>
<H3 align=left>Herramientas</H3>

| <H5 align=center>NOMBRE</H5> | <H5 align=center>USO</H5> |
|:------ |:---|
|[Microsoft Word](https://office.live.com/start/Word.aspx?omkt=es-ES) / [PDF](https://get.adobe.com/es/reader/)  | Informes de estado del proyecto. Gestión y control de versiones de documentos. |
|[Harropad](http://pad.haroopress.com/) | Edición del sitio [Web](http://zimmcl.github.io/IngSoft-2016-SeDiceAtomico). Complemento al editor de github, durante el desarrollo de la documentación en formato Markdown. |
|[Github](https://github.com/) | Registro de la documentación en la [Wiki](https://github.com/zimmcl/IngSoft-2016-SeDiceAtomico/wiki). Alojar y gestionar el proyecto. |
|[Visual Paradigm](https://www.visual-paradigm.com/) | Construcción, especificación, documentación y visualización del proyecto en forma gráfica. |
|[Travis](https://travis-ci.org/zimmcl/IngSoft-2016-SeDiceAtomico) | Integración continua y monitoreo del [estado de cada rama](https://github.com/zimmcl/IngSoft-2016-SeDiceAtomico/wiki/Reportes-del-sistema). |
|[HuBoard](https://huboard.com/)| Gestión de defectos. Solicitudes de cambio. |
|[Smart Install Maker](http://es.sminstall.com/)| Creación del instalador. |
|[Eclipse](https://eclipse.org/)| IDE para codificar el proyecto. |
|[WindowBuilder](https://eclipse.org/windowbuilder/)|Apoyo en la creación de la interfaz gráfica.|

---