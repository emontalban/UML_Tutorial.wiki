
UML, conocido como Unified Modeling Language o Lenguaje Unificado de Modelado, es uno de los estándares más importantes dentro de la ingeniería de software moderna. Aunque muchas personas lo descubren cuando comienzan a estudiar arquitectura o análisis de sistemas, UML está presente desde hace décadas en proyectos profesionales de todos los tamaños.

Su objetivo principal es permitir que un sistema pueda representarse visualmente antes de ser construido. De la misma manera que un arquitecto diseña planos antes de levantar un edificio, los ingenieros de software utilizan UML para representar estructuras, relaciones, comportamientos y flujos internos de una aplicación.

UML no es un lenguaje de programación. No ejecuta código ni crea aplicaciones por sí mismo. Su función es servir como lenguaje visual para organizar ideas complejas y transformar conceptos abstractos en modelos comprensibles.

Antes de UML existían muchos métodos distintos de modelado. Cada empresa utilizaba sus propias reglas y notaciones, lo que generaba incompatibilidades constantes entre equipos y organizaciones. Durante los años noventa, tres ingenieros conocidos como “Los Tres Amigos” —Grady Booch, James Rumbaugh e Ivar Jacobson— unificaron distintas metodologías en un único estándar. Trabajaban en Rational Software y posteriormente el lenguaje fue adoptado oficialmente por la Object Management Group (OMG) en 1997.

Desde entonces UML se convirtió en una herramienta fundamental para diseñar software profesionalmente.

Su importancia radica en varios aspectos. UML mejora la comunicación entre equipos, facilita la documentación técnica, permite detectar errores de arquitectura antes de programar y ayuda enormemente en el mantenimiento de sistemas complejos. Cuando un proyecto crece y comienza a involucrar múltiples módulos, servicios o equipos de desarrollo, trabajar únicamente con código suele generar caos. UML aporta orden.

Elementos Pricipales de UML
- Marcos(Frames)
- Clasificadores (Classifiers)
- Estereotipos (Stereotypes)
- Comentarios (Notes / Comments)
- Dependencias (Dependencies)
- Propiedades y Funciones

La idea principal es esta:

Antes de crear un diagrama UML, primero decides si quieres representar la estructura del sistema o el comportamiento del sistema.

Y a partir de ahí eliges el tipo de diagrama adecuado.


Cuando trabajas con UML existen muchos diagramas distintos, pero no están mezclados al azar. UML los organiza en dos familias principales:

- Diagramas estructurales
- Diagramas de comportamiento

## Diagramas estructurales

Los diagramas estructurales muestran cómo está construido el sistema.

Es decir:

- qué clases existen,
- qué atributos tienen,
- qué métodos contienen,
- cómo se relacionan entre sí.

No muestran acciones ni procesos.
Muestran la arquitectura del sistema.

Ejemplo conceptual:
```
Usuario
- nombre
- email

Producto
- precio
- stock
```
Aquí no vemos acciones.
Solo vemos la estructura interna del sistema.

Por eso se llaman “structural diagrams”.

Los diagramas estructurales se utilizan para representar la arquitectura del sistema. Su objetivo es mostrar cómo están organizadas las clases, objetos y componentes antes de que el programa sea ejecutado.

## Diagramas de comportamiento
Los diagramas de comportamiento muestran cómo actúa el sistema.

Aquí ya no importa tanto:

- qué tiene una clase,

sino:

- qué hace,
- cómo interactúa,
- qué mensajes envía,
- qué flujo sigue una acción.

Ejemplo conceptual:
```
Usuario inicia sesión
→ el sistema valida contraseña
→ el sistema responde con acceso permitido
```
Eso describe comportamiento.

No habla de estructura interna.
Habla de acciones y flujo.

Los diagramas de comportamiento se enfocan en representar cómo funciona el sistema durante la ejecución. Permiten modelar interacciones, flujos de trabajo, eventos y comunicación entre distintos elementos.


Antes de crear el diagrama, el desarrollador decide:

- mostrar cómo está construido el sistema o quiero mostrar cómo se comporta

Esa decisión reduce muchísimo la complejidad.
| Tipo                | Qué representa                  |
| ------------------- | ------------------------------- |
| Structural Diagrams | cómo está construido el sistema |
| Behavioral Diagrams | cómo actúa el sistema           |


UML separa los diagramas en estructura y comportamiento para facilitar el modelado de sistemas complejos. Algunos diagramas describen la arquitectura del software, mientras que otros muestran cómo interactúan sus componentes durante la ejecución.