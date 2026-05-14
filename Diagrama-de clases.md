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

---
![Elementos de clase](assets/Elementos-clase.png)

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
![Diagrama de Clase](assets/diagrama-clase.png)

## Association

Una association representa una relación entre dos clases.

Indica que los objetos de una clase pueden conectarse o interactuar con objetos de otra clase.

Ejemplo:
```
+---------+        +----------+
|  User   | ------ |  Topic   |
+---------+        +----------+
```
Aquí la relación significa:

un `User` puede crear o administrar `Topic`
ambas clases tienen algún tipo de conexión lógica

Las asociaciones son la base de las relaciones en UML.

Normalmente se representan con una línea continua.

Ejemplo más realista:
```
+---------+        +----------+
|  Author | ------ |   Post   |
+---------+        +----------+
```
Esto podría significar:

- un autor escribe posts
- un post pertenece a un autor

Las asociaciones ayudan a modelar cómo colaboran las entidades dentro del sistema.

Multiplicity

La multiplicity define cuántos objetos pueden participar en una relación.

Se coloca en los extremos de la asociación.

Ejemplo:
```
+---------+      1      *      +----------+
|  Author | ------------------ |   Post   |
+---------+                    +----------+
```
Interpretación:

un Author puede tener muchos Post
cada Post pertenece a un único Author

Símbolos más comunes:
| Multiplicity | Significado     |
| ------------ | --------------- |
| `1`          | exactamente uno |
| `0..1`       | cero o uno      |
| `*`          | muchos          |
| `1..*`       | uno o muchos    |
| `0..*`       | cero o muchos   |

Ejemplo práctico:
```
+---------+    1     1..*    +----------+
|  Order  | ---------------- | Product  |
+---------+                  +----------+
```

Esto significa:

- un pedido contiene uno o muchos productos
- un producto participa en la relación del pedido

La multiplicidad es muy importante porque define restricciones estructurales del sistema y suele trasladarse directamente a relaciones de base de datos.

## Navigability

La navigability indica hacia dónde puede acceder o “navegar” una relación.

Se representa mediante flechas.

Ejemplo:
```
+---------+  ------->  +----------+
|  Order  |            | Customer |
+---------+            +----------+
```
Esto significa:

Order conoce a Customer
pero Customer no necesariamente conoce a Order

La navegación puede ser:

| Tipo           | Significado                     |
| -------------- | ------------------------------- |
| Unidireccional | solo una clase conoce a la otra |
| Bidireccional  | ambas clases se conocen         |


Ejemplo bidireccional:
```
+---------+ <-------> +----------+
| Student |           | Course   |
+---------+           +----------+
``` 
Aquí:

Student puede acceder a Course
Course puede acceder a Student

En programación esto suele reflejarse mediante referencias internas entre objetos.

Ejemplo conceptual:
```javaScript
class Order {
  customer
}
```
El objeto Order tiene acceso al Customer.

La navegabilidad ayuda a definir dependencias y dirección de comunicación dentro del sistema.

Ejemplo Completo
```
+---------+     1      *     +----------+
|  User   | ---------------- |  Topic   |
+---------+                  +----------+
       \____________________________/
                Association

1 -> Multiplicity del lado User
* -> Multiplicity del lado Topic
```
Si añadimos navegabilidad:
```
+---------+ ----->  +----------+
|  User   |         |  Topic   |
+---------+         +----------+
```
Significa que:

- User conoce sus Topic
- Topic no necesariamente conoce al User
- Relación con Bases de Datos

Estos conceptos suelen traducirse directamente al diseño relacional.

Ejemplo UML:
```
Author 1 ----- * Post
```
Posible implementación SQL:
```
authors
- id
- name

posts
- id
- title
- author_id
```
`author_id` representa la asociación y la multiplicidad entre ambas entidades.

Ejemplo de como seria el diagrama de clase de Twitter.

![Diagrama de clase de twitter](assets/twitter.png)