El Activity Diagram es uno de los diagramas de comportamiento más utilizados en UML. Su objetivo es representar el flujo de acciones dentro de un sistema.

Piensa en él como una versión avanzada de un diagrama de flujo tradicional. En lugar de centrarse en código o estructura interna, se centra en mostrar:

- qué ocurre,
- en qué orden ocurre,
- qué decisiones se toman,
- y qué caminos puede seguir el usuario o el sistema.

Este tipo de diagramas es especialmente útil durante la fase de planificación porque permite visualizar procesos completos antes de escribir una sola línea de código.

Por eso son muy utilizados para:

- aplicaciones web,
- procesos de negocio,
- sistemas de compra,
- registros de usuarios,
- automatizaciones,
- y workflows administrativos.  

Cómo se lee un Activity Diagram

Un Activity Diagram siempre se lee siguiendo el flujo de arriba hacia abajo.

El proceso normalmente comienza en un punto inicial, pasa por diferentes acciones y decisiones, y termina en un estado final.

La idea principal es representar el recorrido lógico de un proceso.

Por ejemplo:

- El usuario entra en una tienda online.
- Busca un producto.
- Selecciona uno.
- Decide si comprarlo o seguir navegando.
- Realiza el pago.
- Finaliza la compra.

Todo eso puede representarse visualmente mediante símbolos conectados por flechas.

Componentes principales de un Activity Diagram

Antes de crear uno, es importante entender las piezas que lo forman.

1. Initial State (Estado Inicial)

El estado inicial representa el punto donde comienza el proceso.

Visualmente se representa con un círculo negro sólido.

Solo suele existir uno por flujo principal.

Ejemplo:

- Un usuario abre una aplicación.
- Un cliente entra en la web.
- Se inicia un proceso automático.

El estado inicial no realiza acciones; únicamente marca el comienzo.

2. Activity o Action State

Las actividades representan acciones concretas dentro del flujo.

Se dibujan como rectángulos con bordes redondeados.

Cada actividad describe algo que ocurre dentro del sistema.

Ejemplos comunes:

- “Buscar producto”
- “Iniciar sesión”
- “Añadir al carrito”
- “Enviar formulario”

Estas actividades son el núcleo del diagrama, porque describen el comportamiento real del sistema.

3. Action Flow

El flujo de acciones conecta las actividades entre sí.

Se representa mediante flechas.

Las flechas indican:

- qué ocurre después,
- qué dirección sigue el proceso,
- y cómo avanza el sistema.

Sin los flujos, las actividades quedarían aisladas y no existiría lógica de navegación.

4. Decisions / Branching

Las decisiones permiten dividir el flujo en distintos caminos posibles.

Se representan mediante un rombo.

Aquí el sistema evalúa una condición y decide qué camino seguir.

Ejemplos:

- ¿El usuario está autenticado?
- ¿Existe stock?
- ¿El pago fue aprobado?

Dependiendo del resultado, el flujo continúa por rutas distintas.

5. Guards

Las guards son condiciones escritas junto a las flechas que salen de una decisión.

Funcionan como etiquetas lógicas.

Ejemplo:

- [sí]
- [no]
- [stock disponible]
- [pago rechazado]

Estas condiciones indican exactamente cuándo debe seguirse cada camino.

Sin guards, las decisiones serían ambiguas.

6. Final State (Estado Final)

El estado final representa el cierre del proceso.

Se dibuja como un círculo negro rodeado por un borde exterior.

Indica que el flujo terminó correctamente o que ya no existen más acciones por ejecutar.

Construyendo mentalmente un diagrama paso a paso

Imagina que queremos diseñar el proceso de compra de una tienda online.

El flujo podría pensarse así:
```
Inicio

El usuario entra en la web.

↓

Actividad

Busca un producto.

↓

Actividad

Selecciona un producto.

↓

Decisión

¿Quiere añadirlo al carrito?

[sí] → Añadir al carrito.
[no] → Seguir navegando.

↓

Actividad

Realizar pago.

↓

Estado final

Compra completada.
```
Qué aporta realmente este diagrama

El objetivo no es dibujar cajas bonitas.

La verdadera utilidad del Activity Diagram es:

- detectar errores en procesos,
- descubrir pasos innecesarios,
- validar flujos con clientes,
- explicar comportamiento a otros desarrolladores,
- y planificar lógica antes de programar.

Por eso son tan usados en reuniones de análisis y arquitectura.

Cuándo deberías usar un Activity Diagram

Este diagrama es ideal cuando necesitas representar procesos con flujo secuencial.

Especialmente útil para:

- procesos de compra,
- autenticación,
- registro de usuarios,
- reservas,
- workflows empresariales,
- procesos administrativos,
- automatizaciones,
- y navegación de usuarios.

No es el mejor diagrama para representar clases o arquitectura interna. Para eso existen otros diagramas UML.

El Activity Diagram se centra exclusivamente en el comportamiento y el flujo de acciones.

---
![Diagrama de actividad](assets/actividad.png)


### Swim lanes (Diagrama de flujo de procesos)
*Swim Lanes* (también llamadas partitions) son una técnica de organización dentro de los Activity Diagrams que se utiliza para dividir visualmente el proceso en “responsables” o “áreas de actuación”.

En lugar de mostrar todo el flujo como una única secuencia de acciones, el diagrama se separa en carriles horizontales o verticales. Cada carril representa un actor, sistema o departamento distinto (por ejemplo: Usuario, Sistema, Base de datos).

Su objetivo no es modificar la lógica del proceso, sino clarificar quién realiza cada acción dentro del flujo. Esto es especialmente útil en sistemas donde intervienen múltiples entidades, ya que permite identificar responsabilidades de forma inmediata y evitar ambigüedades en la ejecución del proceso.

Se usan principalmente en modelado de procesos de negocio y en análisis de sistemas distribuidos, donde varias partes interactúan en un mismo flujo de trabajo.

![Diagrama de actividad](assets/swim-lane.png)

