<H2 align=center>Gestión de la Construcción del Software</H2>

###Integración continua
Se ejecutará en aquellas ramas que exigen que el código no se corrompa durante el desarrollo. Son útiles para detectar lo antes posibles cualquier defecto en el código. 
Están configurados para que se ejecuten de forma automática en cada actualización de rama en el repositorio. Realizan  ejecución de pruebas unitarias y de sistema generando informes que contienen los resultados.
 	 
- En las ramas de desarrollo, se implementará la integración continua, ya que en este tipo de ramas se irá construyendo el código que se integrará con la rama principal para potencialmente ser liberado. 
- En las ramas de la versión (Baseline), la integración continúa deberá estar presente, siendo utilizada a la hora de corregir errores menores con el objeto de no corromper el resto del código.  
- En la rama principal, considerando que es la rama de integración  se tendrá siempre un acumulado de integración continua.

Se pueden realizar alternativamente y en forma paralela pruebas locales de forma manual. Esta práctica no es recomendable a la hora de testear códigos extensos, pero llegando a ser útil para segmentos acotados de código.

Para más información sobre los test aplicados al proyecto acceder a: <sup>1</sup>
 <p align=center>[Prueba Unitaria](https://github.com/zimmcl/IngSoft-2016-SeDiceAtomico/wiki/Prueba-Unitaria)</p>
 <p align=center>[Prueba de Sistema](https://github.com/zimmcl/IngSoft-2016-SeDiceAtomico/wiki/Prueba-de-sistema)</p>
 <p align=center>[Prueba Beta](https://github.com/zimmcl/IngSoft-2016-SeDiceAtomico/wiki/Prueba-Beta)</p>
 <p align=center>[Prueba de Instalación y Configuración](https://github.com/zimmcl/IngSoft-2016-SeDiceAtomico/wiki/Prueba-de-Instalaci%C3%B3n-y-Configuraci%C3%B3n)</p>
 <p align=center>[Prueba Funcional](https://github.com/zimmcl/IngSoft-2016-SeDiceAtomico/wiki/Prueba-Funcional)</p>

--

####Herramienta de Integración Continua

Travis se utiliza como herramienta de integración continua:

| Campo    |                 Valor                               |
| -------- | --------------------------------------------------- |
|Dirección | https://travis-ci.org/zimmcl/IngSoft-2016-SeDiceAtomico |

---

1. Se editaron enlaces a pruebas del proyecto.</a>