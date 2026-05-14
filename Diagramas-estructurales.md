En UML, los diagramas estructurales se utilizan para representar cómo está construido un sistema. Estos diagramas muestran la arquitectura interna del software, las relaciones entre sus componentes y la manera en la que las distintas partes se organizan.

A diferencia de los diagramas de comportamiento, que describen acciones y flujos, los diagramas estructurales se enfocan en la composición del sistema.

La idea principal es responder preguntas como:

¿Qué clases existen?  
¿Cómo se relacionan?  
¿Qué atributos contienen?  
¿Qué componentes forman parte de la arquitectura?  
¿Cómo se organiza el sistema?

Los diagramas estructurales suelen utilizarse durante las fases de diseño y arquitectura del software, ya que permiten visualizar el sistema antes de implementarlo en código.

Gracias a estos diagramas, los equipos pueden:

- planificar la arquitectura,
- detectar dependencias,
- organizar responsabilidades,
- documentar sistemas complejos,
- y mejorar la comunicación entre desarrolladores.

En muchos proyectos empresariales, UML se utiliza como documentación técnica para representar cómo está construido el sistema incluso antes de comenzar el desarrollo.

Dentro de UML existen varios diagramas estructurales, pero los más importantes son:

- Class Diagram
- Deployment Diagram
- Package Diagram

Cada diagrama estructural tiene un propósito diferente:

- algunos modelan código y objetos (Class Diagram),
- otros representan infraestructura (Deployment Diagram),
- y otros organizan módulos o dependencias (Package Diagram).

Todos trabajan juntos para ofrecer una visión completa de la estructura del sistema.




## Deployment Diagram

Los Deployment Diagrams representan cómo se despliega físicamente una aplicación.

No muestran clases.
Muestran infraestructura.

Por ejemplo:

- servidores,
- entornos,
- procesos,
- aplicaciones,
- conexiones entre sistemas.


Los deployment diagrams permiten visualizar cómo se organiza una arquitectura real en producción.


Un deployment diagram puede mostrar:

- servidor CI/CD,
- entorno staging,
- preproducción,
- producción,
- servidores de aplicaciones,
- bases de datos,
- pipelines de despliegue.

Ejemplo conceptual:
```
CI Server
   |
   v
Staging
   |
   v
Production
```

En UML, las cajas grandes de un deployment diagram se llaman nodos.

Un nodo representa:

- un servidor,
- una máquina,
- un contenedor,
- o un entorno de ejecución.

Dentro de los nodos pueden existir:

- aplicaciones,
- procesos,
- servicios,
- componentes.


Antes de enviar una aplicación a producción, normalmente pasa por múltiples entornos de validación y pruebas. Los deployment diagrams permiten representar visualmente ese flujo de infraestructura.  

---

![Diagrama de Despliegue](assets/diagrama%20de%20despliegue.png)
## Package Diagram


Los Package Diagrams sirven para organizar módulos o paquetes dentro de un sistema.

Son especialmente útiles en:

- librerías,
- frameworks,
- proyectos grandes,
- arquitecturas modulares.


Un package diagram ayuda a dividir sistemas complejos en bloques organizados y fáciles de entender.

Un paquete puede contener:

- clases,
- submódulos,
- dependencias,
- operaciones,
- colecciones de datos.

Ejemplo conceptual:
```
<<package>>
PhoneParser
```
Dentro del paquete pueden existir módulos internos:
```
- Number
- CountryCode
- Validator
```

Los package diagrams suelen utilizar dependencias.

La dependencia se representa con:

- línea discontinua,
- flecha abierta.

Ejemplo:
```
PhoneParser - - - -> CountryCodes
```
Esto significa:

`PhoneParser` necesita `CountryCodes` para funcionar.


Cuando un sistema crece demasiado, puede ser difícil comprender todas sus partes leyendo únicamente código.

Los package diagrams ayudan a:

- organizar arquitectura,
- visualizar módulos,
- detectar dependencias,
- comprender relaciones,
- reducir complejidad mental.


Los package diagrams permiten encapsular partes importantes del sistema y visualizar rápidamente cómo se conectan entre sí.

![Diagrama de paquete](assets/diagrama%20de%20paquete.png)


Los diagramas estructurales representan la arquitectura del sistema.

Cada tipo tiene un propósito distinto:
 | Diagrama           | Función                                  |
| ------------------ | ---------------------------------------- |
| Class Diagram      | modelar clases, atributos y métodos      |
| Deployment Diagram | representar infraestructura y despliegue |
| Package Diagram    | organizar módulos y dependencias         |




Todos ellos ayudan a planificar sistemas complejos antes de escribir código real.