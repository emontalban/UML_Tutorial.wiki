Los estereotipos en UML son una extensión del lenguaje que permite añadir significado adicional a los elementos del diagrama.

UML tiene elementos genéricos, pero los estereotipos permiten especializarlos para representar roles concretos dentro del sistema.


Los estereotipos ayudan a describir mejor el propósito de una clase, componente o elemento dentro de un diagrama UML.

Por defecto, una clase UML solo muestra:

- nombre,
- atributos,
- métodos,
- relaciones.

Pero muchas veces necesitamos indicar qué papel cumple realmente esa clase dentro de la arquitectura.

Por ejemplo:

- controlador,
- servicio,
- entidad,
- interfaz,
- componente externo,
- base de datos.

Ahí es donde aparecen los estereotipos.

En UML los estereotipos se escriben entre dobles símbolos de menor y mayor:
```
<<stereotype>>
```
Ejemplo básico:
```
<<controller>>
UsuarioController
```
Esto indica que la clase `UsuarioController` no es simplemente una clase cualquiera, sino que actúa como controlador dentro del sistema.

Otro ejemplo:
```
<<service>>
EmailService
```
Aquí UML está especificando que `EmailService` pertenece a la capa de servicios.

Los estereotipos sirven para:

- extender UML,
- añadir contexto,
- clasificar elementos,
- mejorar la lectura de los diagramas.


Los estereotipos permiten convertir elementos UML genéricos en elementos más específicos y fáciles de interpretar dentro de una arquitectura real.

Ejemplos comunes
| Estereotipo      | Significado                     |
| ---------------- | ------------------------------- |
| `<<controller>>` | controla flujo de la aplicación |
| `<<service>>`    | contiene lógica de negocio      |
| `<<entity>>`     | representa datos o modelos      |
| `<<interface>>`  | define contratos                |
| `<<repository>>` | acceso a base de datos          |


Ejemplo visual
```
+----------------------+
| <<entity>>           |
| Usuario              |
+----------------------+
| nombre : String      |
| email : String       |
+----------------------+
```
Aquí el estereotipo indica que Usuario representa una entidad de datos.


Un estereotipo no cambia la estructura de la clase.

Solo añade significado semántico.

Es decir:

- la clase sigue siendo una clase,
- pero ahora UML entiende cuál es su rol específico.


Los estereotipos funcionan como etiquetas especializadas que ayudan a interpretar mejor los componentes del sistema.

Los estereotipos son una herramienta muy útil para enriquecer los diagramas UML. Gracias a ellos es posible representar arquitecturas reales de una manera más clara, organizada y cercana al funcionamiento del software moderno.

![estereotipos](assets/estereotipos.png)