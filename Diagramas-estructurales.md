En UML, los diagramas estructurales se utilizan para representar cómo está construido un sistema. Estos diagramas muestran la arquitectura interna del software, las relaciones entre sus componentes y la manera en la que las distintas partes se organizan.

A diferencia de los diagramas de comportamiento, que describen acciones y flujos, los diagramas estructurales se enfocan en la composición del sistema.

La idea principal es responder preguntas como:

¿Qué clases existen?
¿Cómo se relacionan?
¿Qué atributos contienen?
¿Qué componentes forman parte de la arquitectura?
¿Cómo se organiza el sistema?

Dentro de UML existen varios diagramas estructurales, pero los más importantes son:

- Class Diagram
- Deployment Diagram
- Package Diagram

## Class Diagram

El Class Diagram es probablemente el diagrama más popular de UML.

Se utiliza para modelar:

- clases,
- atributos,
- métodos,
- relaciones,
- y estructura de datos del sistema.

Muchas empresas utilizan únicamente diagramas de clases porque permiten comprender rápidamente cómo está construido el software.


Un `class diagram ` funciona como el plano arquitectónico del sistema.

Estructura de un Class Diagram

Un diagrama de clases normalmente se divide en tres secciones:
```
+----------------------+
|        Topic         |
+----------------------+
| title : String       |
| slug : String        |
| createdAt : DateTime |
+----------------------+
| topTen()             |
| featured()           |
+----------------------+
```
Cada sección tiene una función específica:

| Sección        | Propósito               |
| -------------- | ----------------------- |
| Parte superior | nombre de la clase      |
| Parte central  | atributos o propiedades |
| Parte inferior | operaciones o métodos   |


Los atributos representan los datos que almacenará la clase.

Ejemplo:
```
title : String
slug : String
createdAt : DateTime
```
Esto indica:

- el nombre del atributo,
- y el tipo de dato que utiliza.

Los atributos describen el estado interno de un objeto.


La parte inferior contiene las operaciones o funciones que la clase puede ejecutar.

Ejemplo:
```
topTen()
featured()
```
Estas operaciones representan comportamiento.


UML utiliza símbolos para indicar quién puede acceder a propiedades y métodos.
| Símbolo | Significado |
| ------- | ----------- |
| `+`     | público     |
| `-`     | privado     |
| `#`     | protegido   |


Ejemplo:
```
+ topTen()
- calculateRanking()
```
Aquí:

- `topTen()` puede ser utilizado desde otras clases.
- `calculateRanking()` solo puede utilizarse internamente.


La visibilidad permite controlar el acceso a los elementos internos de una clase, aplicando encapsulación igual que en programación orientada a objetos.


Los diagramas de clases encajan muy bien con el modelado de bases de datos.

Por ejemplo:
```
Topic
- title
- slug
- createdAt
```
Podría convertirse fácilmente en una tabla SQL:
```
topics
- title
- slug
- created_at
```
Por eso los class diagrams son muy utilizados en:

- diseño backend,
- bases de datos,
- APIs,
- arquitecturas empresariales.
---
![Diagrama de Clase](assets/diagrama%20de%20clase.png)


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