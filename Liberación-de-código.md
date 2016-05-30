---
### Liberación de código
La versión de lanzamiento se llevará a cabo en su correspondiente rama Release, luego de la adición de las correcciones de defectos encontrados a lo largo de los ciclos de prueba del sistema. 
El proceso presenta las siguientes etapas:

1. **Información y descripción**: Se debe constatar que se cumpla lo que exige la nueva entrega, respetar los requerimientos. Paralelamente verificar las dependencias ente módulos.
Cumplido lo antes estipulado se planifica determinando los elementos necesarios y los plazos límites para la liberación del código.

2. **Release Building**: Conocidos los requerimientos, dependencias y plazos, se comienza la construcción de la nueva entrega. Las piezas de código, clases, archivos de configuración, etc son compiladas, enlazadas y finalmente armadas en un 
solo programa, un built. Se debe colocar una marca (etiqueta) en el repositorio sobre la versión que se lanzará, para posteriormente conocer el estado de avance de la versión usada por el usuario.

3. **Prueba de aceptación**: Cuando el built está listo, se enviará al departamento de control de calidad para las pruebas estándares de aceptación. El programa se revisará para verificar que cumple con los requerimientos y dependencias y que funciona correctamente. Durante esta fase, el proceso completo se documentará.

4. **Preparación de la entrega**: Cuando se tiene una entrega correcta y probada, deberá prepararse con la documentación necesaria:
      - lista de fallas que han sido corregidas,
      - nombre de la entrega (release tag),
      - especificación del entorno para el cual se ha construido la entrega,
      - documentación,
      - archivos de configuración,
La transferencia al usuario se hace según lo acordado

5. **Instalación de la entrega**: transferencia de la entrega al usuario para su implementación.

---