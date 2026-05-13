Uno de los conceptos fundamentales dentro de UML es el de los clasificadores, conocidos en inglés como* *classifier*s. Aunque al principio pueden parecer similares a las clases tradicionales de programación orientada a objetos, en realidad representan una categoría mucho más amplia y abstracta dentro del modelado UML.

Un classifier es cualquier elemento capaz de identificar, describir y clasificar un conjunto de instancias que comparten características comunes.

Dicho de otra manera, UML utiliza *classifiers* para representar entidades reconocibles dentro del sistema.

Estas entidades pueden definir:

- estructura
- comportamiento
- responsabilidades
- relaciones
- interacción

Por eso los *classifiers* aparecen prácticamente en todos los diagramas UML.

Uno de los errores más comunes cuando alguien comienza a estudiar UML es pensar que una clase y un *classifier* son exactamente lo mismo. Sin embargo, una clase es solamente un tipo específico de* *classifier*.

El* *classifier* es la categoría general.

La clase es una implementación concreta dentro de esa categoría.

Podemos imaginarlo así:
```
Classifier
   |
   ├── Clase
   ├── Interface
   ├── Actor
   ├── Componente
   └── Caso de uso
```
Un ejemplo sencillo sería una clase llamada Usuario:


```plaintext
+----------------+
| Usuario         |
+----------------+
| - nombre        |
| - email         |
+----------------+
| + login()       |
+----------------+
```

Aquí el clasificador es:

`Usuario`

En este caso la clase define atributos y comportamientos. Los atributos representan información interna del objeto, mientras que las funciones o métodos representan acciones que dicho objeto puede realizar.

Usuario es una clase y al mismo tiempo actúa como classifier.

Las propiedades suelen escribirse indicando visibilidad, nombre y tipo.

```plaintext
- nombre : String
- edad : int
```

Las funciones incluyen parámetros y tipo de retorno.

```plaintext
+ login(usuario, password) : boolean
```

En UML existen símbolos específicos para representar visibilidad:

| Símbolo | Significado |
|---|---|
| + | Público |
| - | Privado |
| # | Protegido |
| ~ | Paquete |

Estas convenciones ayudan a mantener una representación estandarizada dentro de los diagramas.

Sin embargo, los classifiers no aparecen únicamente en diagramas de clases.

Por ejemplo, en un diagrama de casos de uso:
```
Cliente -------> (Comprar producto)
```

Aquí:

- `Cliente` es un actor  
- `(Comprar producto)` es un caso de uso

Y aun así ambos siguen siendo classifiers.

¿Por qué?

Porque representan elementos identificables con responsabilidades definidas dentro del sistema.

Otro ejemplo aparece en diagramas de componentes:
```
+------------------+
| PaymentService   |
+------------------+
```
Aquí PaymentService representa un componente arquitectónico del sistema.

No es una clase tradicional, pero UML sigue tratándolo como *classifier* porque identifica una entidad con responsabilidades específicas.

Esto demuestra que UML utiliza classifiers prácticamente en todos sus diagramas.

Su función principal es proporcionar una manera estandarizada de identificar y organizar componentes dentro del modelo.

Gracias a los classifiers, los desarrolladores pueden interpretar rápidamente:

- qué representa cada elemento
- qué responsabilidad tiene
- cómo se relaciona con otros componentes

---

![Clasificadores](assets/classifier.png)