En UML las propiedades o features son los elementos internos que describen qué tiene y qué puede hacer una clase.

Cuando ves una clase UML, normalmente está dividida en tres secciones:
```
+------------------+
|      Usuario     |
+------------------+
| nombre : String  |
| edad : Integer   |
+------------------+
| login()          |
| logout()         |
+------------------+
```
Cada parte tiene un propósito:

Parte superior → nombre de la clase  
Parte central → propiedades o atributos  
Parte inferior → métodos u operaciones  

En muchos tutoriales UML, el término “features” engloba:

- atributos
- propiedades
- operaciones
- métodos

Es decir, todas las características internas de una clase.


Las propiedades representan la información que un objeto almacena sobre sí mismo.

Por ejemplo, un usuario necesita guardar:

- nombre
- email
- contraseña
- edad

Toda esa información forma parte del estado interno del objeto.

En UML, estas propiedades se escriben dentro de la sección central de la clase.

Ejemplo:
```
+----------------------+
|       Usuario        |
+----------------------+
| nombre : String      |
| email : String       |
| edad : Integer       |
+----------------------+
```
Aquí UML nos está diciendo:

Existe una clase llamada Usuario
Cada objeto usuario tendrá:
- un nombre
- un email
- una edad

Las propiedades son básicamente variables pertenecientes a la clase.

También puedes explicar que UML intenta describir la estructura del sistema antes de programarlo.

Es decir:

Las propiedades permiten modelar qué datos necesita una entidad para existir y funcionar.

La sintaxis más común es:
```
visibilidad nombre : tipo
```
Ejemplo:
```
- password : String
+ edad : Integer
```
Símbolos de visibilidad:

| Símbolo | Significado |
| ------- | ----------- |
| `+`     | público     |
| `-`     | privado     |
| `#`     | protegido   |



Ejemplo narrativo:
```
- password : String
``` 
Esto significa:

- la propiedad se llama password
- es de tipo String
- es privada
- solo puede ser utilizada internamente por la clase

También puedes explicar que UML usa encapsulación igual que la programación orientada a objetos.

Por eso muchas propiedades suelen ser privadas.

Diferencia entre propiedades y métodos

Las propiedades almacenan datos.

Los métodos realizan acciones.

Ejemplo:
```
+--------------------------+
|         Cuenta           |
+--------------------------+
| saldo : Decimal          |
| numeroCuenta : String    |
+--------------------------+
| depositar()              |
| retirar()                |
+--------------------------+
```
Aquí:

Propiedades:

- saldo
- numeroCuenta

Métodos:

- depositar()
- retirar()

Las propiedades describen qué es un objeto.
Los métodos describen qué puede hacer.

En UML, las propiedades ayudan a representar la estructura interna de una clase. Gracias a ellas podemos entender qué información manejará cada objeto incluso antes de escribir código real.

![Propiedades y metodos](assets/propiedades.png)