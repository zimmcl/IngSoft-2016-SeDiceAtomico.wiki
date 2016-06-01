<H2 align=center>Programa de administración de configuración</H2>
---

### Líneas base del proyecto y etiquetado
<p align=justify>Todos los cambios autorizados deben hacerse sobre un estándar oficial en términos de líneas base (baselines) del proyecto. Estas líneas base deben ser creadas periódicamente y gestionadas durante el ciclo de vida, de tal manera, que representen configuraciones estables que se utilizan como “puntos de corte”, en los cuales se “congelan” los artefactos del proyecto en un punto de tiempo determinado.</p>
 
<p align=justify>Durante el ciclo de vida del proyecto, se deben crear líneas base cada vez que se tenga una planificación de liberación de un conjunto de requerimientos. El contenido de esta línea base son todos los artefactos que se hayan creado y modificado a lo largo del proyecto en la versión en la que se encontraban al momento de la creación de la línea base.</p> 
 
El nombramiento de la línea base se debe hacer utilizando el siguiente estándar:

> **PROYE-X.Y.Z**
 
En donde,
 
**PROYE**: Abreviación de máximo cinco (5) caracteres para identificar de manera única el proyecto o la aplicación.

**X.Y.Z**: Identificador número de la versión del producto que representa esta línea base:

**X**: Número de la versión mayor del producto que se ha revisado formalmente y que de ahí en adelante sirve como base para un desarrollo posterior.

**Y**: Representa la versión consecutiva del producto en el entorno de integración y aseguramiento de calidad. Cada línea base a la que se le aplique cualquier cambio debe tener un número consecutivo diferente.

**Z**: Número de la versión del producto cuando se libera de manera no intencionada, es decir, cuando los cambios hacen que se libere una versión correctiva o “fix pack” sobre una versión liberada previamente.

Ejemplo:
> SCC-1.0.0 “Versión 1.0.0 del proyecto SCC”

El etiquetado seguirá el mismo criterio que la creación de líneas bases, adicionándole la al final la fecha de creación:

> **PROYE-X.Y.Z_DDMMAA**

En donde,

**DDMMAA**: Día, Mes y Año de la creación de la línea base.

Ejemplo:
> SCC-1.0.0_060316     “Versión 1.0.0 del proyecto SCC – Fecha: 06/03/2016”

--

#### Consideraciones
El etiquetado deberá ser del tipo Anotado, agregándole un mensaje que identifique la versión y fecha de creación.

Ejemplo:
>Etiqueta –a SCC-1.0.0_060316 –m “Versión 1.0.0 – Fecha: 06/03/16” 

--

### Herramienta de Control de Versión
| Campo    |           Valor                                     |
| -------- | --------------------------------------------------- |
|Dirección | https://github.com/zimmcl/Grupo-Se_dice_atomico.git |

---

### Gestión de ramas y políticas de fusión
--
### Gestión de ramas
Tipos de ramas que serán utilizados:
- **Rama de integración**: el master se define como la rama principal de la integración. Se crea de forma predeterminada por Github cuando se inicializa el repositorio.
- **Ramas de codificación**: son aquellas ramas donde se codifican nuevas características/funcionalidades y se corrigen errores. 
Aquí el desarrollo de funcionalidades estará comprometido hasta que se fundan a la rama principal master o se integren a la línea base correspondiente según sea el caso.
La creación de este tipo de rama puede fundarse en 2(dos) casos. Trabajo sobre funcionalidades Oficiales, ya previstas, que serán implementadas en las próximas release; y las No oficiales que pueden llegar a integrarse en futuras versiones del software. 

El formato de identificación a utilizar en estas ramas es:  
> **PROYE-DES<#>**

En donde,

**PROYE**: Abreviación de máximo cinco (5) caracteres para identificar de manera única el proyecto o la aplicación.

**DES**: Describe el tipo de desarrollo que se realizará en la rama, pudiendo ser este OF: oficial y NOF: no oficial.

**#**: Número de la rama. Se recomienda respetar el orden creciente.

Consecutivamente cada rama de desarrollo incluirá tantas ramas como miembros del equipo de desarrollo se encuentren involucrados. La identificación será la siguiente:
>**PROYE-DES<#>-INI**

En donde,

**INI**: Inicial del nombre y apellido.

A la hora de clarificar sobre que artefacto trabajará cada miembro del equipo de desarrollo se añadirá a la nomenclatura de ramificación la extensión TIPO y la versión asociada, quedando:
>**PROYE-DES<#>-INI-TIPO-X.Y**

En donde,

**TIPO**: Artefacto sobre el cual se trabajará

|Tipo|Descripcion|
|:--|:--|
|CONF|Archivos de configuración|
|MOD|Modelo del sistema|
|VIS|Vista del sistema|
|CON|Controlador del sistema|
|TEST|Pruebas de sistema|
|FIX|Solución de errores|

**X.Y**: Identificador número de la versión del artefacto

 Ejemplo:  
> SCC-OF1-EZ-CONF-1.0      Rama 1 para el Desarrollo Oficial de Archivos de configuración del proyecto SCC, llevada a cabo por EZ.

> SCC-NOF1-AG-VIS-1.0      Rama 1 para el desarrollo de una nueva vista no oficial del proyecto SCC, llevada a cabo por AG.

|**Aclaración:**|
|:--|
|La sobrecarga en la nomenclatura tiene como fin facilitar la identificación de los artefactos que serán incluidos en las líneas base y mantener la integridad de los desarrollos de cada miembro del equipo. No obstante se permite el intercambio de información entre ramas **bajo la responsabilidad de los miembros involucrados**.|

- **Rama Release (Léase Líneas Base)**: este tipo de ramas se crean para declarar las versiones liberadas de código y que se bifurcan de la línea base correspondiente cuando el código presenta estabilidad. El nombre de la rama de salida será PROYE-<versión>, por ejemplo: la SCC-1.0.0, SCC-2.1.0, etc. En correspondencia con la rama, el etiquetado a la release lanzada se le agregara al final la fecha de publicación, quedando como sigue SCC-1.0.0_040416 y SCC-2.1.0_070416 respectivamente.
Si se realizan cambios menores en el código, la liberación de la nueva versión se realizará sobre la línea base precedente, por ejemplo: Release SCC-2.1.0_070616 se liberó en la rama SCC-2.1.0, entonces una versión 2.1.1 qué es la continuación de 2.1.0 con correcciones menores está comprometido en la misma rama  SCC-2.1.0.

--

### Gestión de la fusión
Antes de realizar una fusión desde la rama de desarrollo al master, se debe garantizar la integridad y estabilidad del código. Lo mismo debe de hacerse cuando ramificándose de una línea base a los fines de corregir un error, debe retornarse a ella con el error ya corregido.
Se debe agregar un mensaje a cada fusión, especificando las ramas intervinientes, la fecha y su motivo.

Ejemplo:
> De la rama SCC-1.1.0 se ramifica a los fines de corregir un error a la rama SCC-OF1-EZ-FIX-1.0. Corregido el error y garantizando la integridad y estabilidad se pasa a la fusión entre la rama SCC-1.1.0 y la rama SCC-OF1-EZ-FIX-1.0 de la siguiente manera:
> Desde SCC-1.1.0 -> merge --no-ff SCC-OF1-EZ-FIX-1.0 –m “SCC-OF1-EZ-FIX-1.0 -> SCC-1.1.0 – Motivo: <Descripción asociada en el gestor de cambio> – Fecha: 06/04/2016”

--

### Mapa
![Mapa de Ramas y Fusiones](http://s14.postimg.org/5qdazvvwh/Mapa_Ramas.png)

---