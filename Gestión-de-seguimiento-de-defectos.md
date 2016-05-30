---
### Gestión de seguimiento de defecto
El uso del sistema de gestión de defectos se implementa a los fines de notificar la existencia de errores en el producto. Se recomiendo que se presenten para tal cometido  los siguientes ítems:
- descripción detallada del fallo, 
- severidad del evento:
      - Bloqueador: inhibe la continuidad de desarrollo o pruebas del programa.
      - Crítico: Crash de la aplicación, pérdida de datos o fuga de memoria severa.
      - Mayor: pérdida mayor de funcionalidad, como datos de salida extremadamente incorrectos.
      - Normal: una parte menor del producto no es funcional.
      - Menor: pérdida menor de funcionalidad.
      - Trivial: problema cosmético.
      - Mejora: solicitud de nuevas características o funcionalidades. 
- forma de reproducirlo

--

#### Ciclo de gestión de defectos
1. Se crea una entrada. Ofrece una descripción incluyendo los puntos fijados en el inciso anterior. Si le es imposible cumplimentar algún ítem, dar motivos
2. Una vez enviada, la entrada entra en un estado llamado abierto porque ninguna acción ha sido tomada aun. Los gestores etiquetan las nuevas entradas como sin verificar o como sin iniciar. No está asignada a nadie. Llegado a este punto, la entrada se encuentra en el área de espera: ha sido registrada, pero aun no ha sido integrada en la conciencia del proyecto.
3. Se leen las entradas, se añaden comentarios y permite solicitar el esclarecimiento de algunos puntos a quien realizo la entrada.
4. Se reproduce el fallo. Si se constata el hecho de que alguien haya podido reproducirlo además de quien creó la entrada se prueba que  genuino y, no menos importante, confirma al creador de la entrada que ha contribuido al proyecto reportando un fallo real.
5. El fallo es diagnosticado, se identifica su causa, y si es posible, es estimado el esfuerzo requerido para repararlo. Todo queda asentado en el registro de entrada, con fin de facilitar información a quien la precise.
6. La entrada se programada para su resolución. Esto no implica fijar una fecha para cuando debe ser resuelta.
7. El fallo es reparado. El cambio o conjunto de cambios que arreglan el fallo deben ser registrados en un comentario en la entrada, después de lo cual ésta es cerrada o marcada como resuelta.

--

#### Herramienta de Gestión de defectos

Se utilizará el issues del github para gestionar defectos

| Campo    |                               Valor            |
| -------- | ---------------------------------------------- |
|Dirección | https://github.com/zimmcl/SeDiceAtomico/issues |

---