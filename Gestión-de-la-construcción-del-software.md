<H2 align=center>Gestión de la Construcción del Software</H2>
---
**Integración continua**: se ejecutará en aquellas ramas que exigen que el código no se corrompa durante el desarrollo. Son útiles para detectar lo antes posibles cualquier defecto en el código. 
Están configurados para que se ejecuten de forma automática en cada actualización de rama en el repositorio. Realizan  ejecución de pruebas unitarias y de sistema generando informes que contienen los resultados.
 	 
- En las ramas de desarrollo, se implementará la integración continua, ya que en este tipo de ramas se irá construyendo el código que se integrará con la rama principal para potencialmente ser liberado. 
- En las ramas de la versión (Release), la integración continúa deberá estar presente, siendo utilizada a la hora de corregir errores menores con el objeto de no corromper el resto del código.  
- En la rama principal, considerando que es la rama de integración  se tendrá siempre un acumulado de integración continua.

Se pueden realizar alternativamente y en forma paralela pruebas locales de forma manual. Esta práctica no es recomendable a la hora de testear códigos extensos, pero llegando a ser útil para segmentos acotados de código.

--

### Herramienta de Integración Continua

Travis se utiliza como herramienta de integración continua:

| Campo    |                 Valor                               |
| -------- | --------------------------------------------------- |
|Dirección | https://travis-ci.org/zimmcl/SeDiceAtomico/branches |

---