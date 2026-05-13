Los marcos, conocidos en UML como frames, son uno de los elementos más básicos y al mismo tiempo más ignorados dentro de los diagramas. A simple vista parecen solamente un rectángulo que rodea contenido, pero en realidad cumplen una función muy importante: definir el contexto del modelo que se está representando.

Un marco funciona como el límite oficial del diagrama. Todo lo que aparece dentro pertenece al modelo representado, y todo lo que queda fuera no forma parte de ese contexto.

Por ejemplo:
```plaintext
+---------------------------+
| class: SistemaPagos       |
+---------------------------+
```
Ese encabezado no es decorativo. Está indicando varias cosas:

- que el contenido interno pertenece a un diagrama de clases
- que el modelo se relaciona con SistemaPagos
- que el marco define el alcance del diagrama

En UML, el encabezado del frame suele dividirse en dos partes:
```plaintext
tipoDiagrama : nombre
```
Por ejemplo:
```plaintext
class : SistemaPagos
```
o:
```plaintext
sequence : LoginUsuario
```
o:
```plaintext
use case : Ecommerce
```
El primer valor indica el tipo de diagrama y el segundo identifica el modelo concreto.

En UML es habitual utilizar abreviaturas estándar dentro del encabezado del frame para identificar rápidamente el tipo de diagrama sin necesidad de leer todo el contenido.

Estas abreviaturas funcionan como un sistema de identificación visual rápida:

| Abreviatura | Significado            |
|-------------|------------------------|
| UC          | Use Case Diagram       |
| CD          | Class Diagram          |
| SD          | Sequence Diagram       |
| AD          | Activity Diagram       |
| PD          | Package Diagram        |
| DD          | Deployment Diagram     |

Ejemplo

![Marco de usuario](assets/marcos.png)


En este ejemplo, el frame comienza con la abreviatura UC, lo que indica que se trata de un diagrama de casos de uso (Use Case).

El nombre SongRequest identifica el módulo funcional del sistema.

Gracias a este encabezado, el lector puede interpretar inmediatamente:

- que el diagrama representa requisitos funcionales
- que la vista es externa (no estructural)
- que no se están mostrando clases ni arquitectura interna
- que el foco está en interacciones usuario-sistema

La función más importante de un marco es delimitar responsabilidad y contexto.

Imagina un sistema enorme con:

- autenticación
- pagos
- inventario
- notificaciones
- analytics

Sin marcos, todos los diagramas podrían mezclarse visualmente y resultar ambiguos.

El frame le dice al lector:

*“Todo lo que ves aquí pertenece únicamente a este modelo.”*

Eso es especialmente importante en sistemas empresariales grandes.

Los marcos también ayudan a organizar diagramas complejos jerárquicamente.

Por ejemplo:
```plaintext
+------------------------------------------------+
| sequence : ProcesoCompra                       |
|------------------------------------------------|
| Cliente -> Frontend : comprar()                |
| Frontend -> API : crearPedido()                |
| API -> PaymentService : procesarPago()         |
+------------------------------------------------+
```
Aquí el frame encapsula toda la secuencia relacionada con la compra.

Si existiera otra secuencia distinta, como recuperación de contraseña, tendría su propio frame independiente.

En UML el frame actúa casi como un “espacio de nombres visual”.

Ayuda a:

- separar modelos
- evitar confusión
- agrupar elementos relacionados
- identificar rápidamente el propósito del diagrama

Además, algunos diagramas UML utilizan marcos internos adicionales llamados interaction frames.

Estos aparecen mucho en diagramas de secuencia.

Por ejemplo:
```plaintext
+-----------------------------+
| loop [por cada producto]    |
|-----------------------------|
| añadirProducto()            |
+-----------------------------+
```
Aquí el frame no representa el diagrama completo, sino una estructura lógica interna.

El operador loop indica repetición.

Existen varios tipos de interaction frames:
| Operador | Significado           |
| -------- | --------------------- |
| `loop`   | repetición            |
| `alt`    | condición alternativa |
| `opt`    | condición opcional    |
| `par`    | procesos paralelos    |
| `break`  | interrupción          |
| `ref`    | referencia externa    |



Ejemplo con alt:
```plaintext
+-----------------------------------+
| alt                               |
|-----------------------------------|
| [login correcto]                  |
| mostrarDashboard()                |
|-----------------------------------|
| [login incorrecto]                |
| mostrarError()                    |
+-----------------------------------+
```
Aquí el frame define ramas condicionales dentro de la interacción.

Otra característica importante es que los marcos ayudan a mejorar la legibilidad.

En arquitectura de software existe un problema frecuente: los diagramas crecen demasiado.

Los frames permiten:

- dividir procesos
- encapsular secciones
- separar responsabilidades visualmente
- mejorar navegación del modelo

Por eso UML utiliza frames prácticamente en todos los diagramas formales.

Conceptualmente, un frame en UML se parece mucho a:

una función en programación
- un módulo
- un namespace
- un contenedor
- un bloque lógico

No contiene lógica ejecutable, pero organiza y delimita información.

Un error común es pensar que el marco es solamente el borde del dibujo.

En realidad, el frame representa formalmente:

- el contexto
- el alcance
- el tipo de representación
- la frontera conceptual del modelo

Sin frames, los diagramas perderían estructura y significado organizativo.

El primer valor indica el tipo de diagrama y el segundo identifica el modelo concreto.