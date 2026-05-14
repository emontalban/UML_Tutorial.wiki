El Use Case Diagram es un diagrama de comportamiento que se utiliza para representar qué funcionalidades ofrece un sistema y quién puede utilizarlas.

Los Elementos son:
- Casos de uso
- Actores
- Subsistemas
- Relaciones


A diferencia del Activity Diagram, aquí no nos interesa el flujo paso a paso de un proceso.

Lo importante es identificar:

- qué puede hacer cada usuario,
- qué permisos tiene,
- y cómo interactúa con el sistema.

Este diagrama se utiliza muchísimo en fases de análisis porque permite definir claramente los roles y responsabilidades dentro de una aplicación.

Qué representa un Use Case Diagram

Un Use Case Diagram representa la relación entre:

- actores,
- funcionalidades,
- y módulos del sistema.

Su objetivo principal es responder preguntas como:

- ¿Qué puede hacer un cliente?
- ¿Qué puede hacer un administrador?
- ¿Qué funciones están disponibles?
- ¿Qué usuarios tienen acceso a cada operación?

Es un diagrama muy utilizado para diseñar sistemas de autenticación, permisos y autorización.

Cómo se lee un Use Case Diagram

El diagrama se organiza normalmente así:

- Los actores aparecen fuera del sistema.
- Las funcionalidades aparecen dentro del sistema.
- Las líneas indican qué actor puede usar cada funcionalidad.

No muestra lógica interna ni implementación.

Solo muestra acceso e interacción.

Componentes principales de un Use Case Diagram
1. Actors (Actores)

Los actores representan entidades externas que interactúan con el sistema.

Normalmente son usuarios, aunque también pueden ser:

- APIs,
- otros sistemas,
- servicios externos,
- hardware,
- o procesos automáticos.

Se representan con figuras humanas simples.

Ejemplos:

- Cliente
- Administrador
- Empleado
- Proveedor
- Sistema de pagos

2. Use Cases (Casos de uso)

Los casos de uso representan funcionalidades del sistema.

Se dibujan como óvalos.

Cada uno describe algo que el sistema permite hacer.

Ejemplos:

- Iniciar sesión
- Comprar producto
- Generar informe
- Aprobar solicitud
- Enviar mensaje

Un caso de uso no explica cómo funciona internamente. Solo indica que esa funcionalidad existe.

3. Relationships (Relaciones)

Las relaciones conectan actores con casos de uso.

Representan interacción o acceso.

Por ejemplo:

- un cliente puede “realizar compra”,
- un administrador puede “gestionar usuarios”.

Estas conexiones permiten visualizar rápidamente permisos y responsabilidades.

4. System Boundary (Límite del sistema)

El sistema suele dibujarse dentro de un rectángulo.

Todo lo que está dentro pertenece a la aplicación.

Todo lo que está fuera son actores externos.

Esto ayuda a separar claramente:

- qué pertenece al sistema,
- y qué pertenece al entorno externo.
Construyendo mentalmente un Use Case Diagram

Imagina una aplicación de gestión de empleados.

Tenemos dos actores:

Empleado

Puede:

- iniciar sesión,
- enviar horas trabajadas,
- consultar historial.
- Administrador

Puede:

- aprobar horas,
- rechazar solicitudes,
- gestionar empleados,
- generar reportes.

Ambos interactúan con el mismo sistema, pero tienen permisos diferentes.

Eso es exactamente lo que representa un Use Case Diagram.

Qué aporta realmente este diagrama

Este diagrama es extremadamente útil porque ayuda a:

- definir permisos,
- organizar roles,
- detectar funcionalidades faltantes,
- planificar autenticación,
- y explicar el sistema a clientes o managers.

También es muy común usarlo antes de desarrollar APIs o paneles administrativos.

Cuándo deberías usar un Use Case Diagram

Es ideal para:

- sistemas de autenticación,
- paneles de administración,
- aplicaciones con roles,
- ERPs,
- CRMs,
- plataformas educativas,
- sistemas empresariales,
- y cualquier aplicación con distintos tipos de usuarios.

Diferencia respecto al Activity Diagram

| Activity Diagram          | Use Case Diagram               |
| ------------------------- | ------------------------------ |
| Muestra flujo de acciones | Muestra funcionalidades        |
| Se centra en procesos     | Se centra en permisos          |
| Explica comportamiento    | Explica acceso                 |
| Tiene lógica secuencial   | Tiene relaciones entre actores |


--- 
![Diagrama de casos de uso](assets/uso.png)