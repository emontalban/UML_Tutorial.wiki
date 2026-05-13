Dentro de UML existen elementos cuyo objetivo no es representar estructura ni comportamiento, sino aportar información adicional al modelo. Estos elementos son conocidos como comentarios o notas (notes).

Aunque muchas veces se consideran secundarios, en sistemas reales son extremadamente importantes porque permiten documentar reglas, aclaraciones, restricciones y decisiones de diseño directamente dentro del diagrama.

Sin comentarios, muchos diagramas UML terminarían siendo ambiguos o difíciles de interpretar.

Las notas funcionan como anotaciones visuales asociadas a uno o varios elementos del modelo.

Normalmente se representan como un rectángulo con una esquina doblada.

Por ejemplo:
```plaintext
 ______________________
| Validar email antes  |
| de guardar usuario   |
|_____________________/
```
La esquina doblada es la característica visual que identifica una nota UML.

Las notas permiten añadir información que no pertenece formalmente al modelo estructural pero que sigue siendo importante para comprender el sistema.

Por ejemplo:

- reglas de negocio
- validaciones
- advertencias
- restricciones
- aclaraciones técnicas
- decisiones arquitectónicas
- observaciones temporales

Imaginemos una clase Usuario:
```plaintext
+----------------+
| Usuario        |
+----------------+
| - email        |
+----------------+
| + registrar()  |
+----------------+
```
Podemos asociarle una nota:
```plaintext
+----------------+
| Usuario        |
+----------------+
| - email        |
+----------------+
| + registrar()  |
+----------------+
         |
         |
         v

 __________________________
| El email debe ser único |
|________________________/
``` 
Aquí la nota no modifica la clase.

Simplemente documenta una regla importante del sistema.

Las notas suelen conectarse mediante líneas discontinuas al elemento al que hacen referencia.

Por ejemplo:
```plaintext
+----------------+
| Pedido         |
+----------------+
        . . . . . . . . . . . . .
                     \
                      \
               ______________________
              | Solo permitir pagos |
              | con tarjeta válida  |
              |____________________/
```
La línea discontinua indica asociación documental.

Una característica importante de las notas es que pueden asociarse a:

- clases
- métodos
- relaciones
- componentes
- actores
- casos de uso
- diagramas completos

Prácticamente cualquier elemento UML puede recibir comentarios.

Por ejemplo, en un diagrama de secuencia:
```plaintext
Usuario -> API : login()

 ____________________________
| El token expira en 24h    |
|___________________________/
```
O en un diagrama de despliegue:
```plaintext
+----------------------+
| Servidor Producción  |
+----------------------+

 ___________________________
| Linux Ubuntu 24.04 LTS  |
|_________________________/
```
Las notas también se utilizan mucho para representar restricciones.

En UML las restricciones suelen escribirse entre llaves:
```
{email debe ser único}
```
o:
```
{máximo 3 intentos}
```
Estas restricciones pueden colocarse:

- directamente sobre el elemento
- dentro de una nota
- junto a relaciones

Por ejemplo:
```plaintext
Usuario
   |
   | {1..5 pedidos activos}
   |
Pedido
```
Aquí UML está indicando una regla de cardinalidad o negocio.

Otro uso muy frecuente es documentar comportamiento temporal o técnico.

Por ejemplo:
```plaintext

 ____________________________
| TODO: Migrar a OAuth2     |
|__________________________/
```
o:
```plaintext
 ____________________________
| Pendiente optimización    |
| de consultas SQL         |
|__________________________/
```
Esto convierte el diagrama en una herramienta viva de documentación.

En proyectos grandes, las notas ayudan enormemente porque los diagramas suelen simplificar muchos detalles internos.

La nota permite añadir contexto sin sobrecargar visualmente el modelo principal.

Por eso UML separa:

- representación estructural
- documentación contextual

Sin embargo, las notas deben utilizarse con moderación.

Un error muy común consiste en llenar los diagramas de comentarios excesivos.

Cuando ocurre eso:

- el modelo pierde claridad
- el diagrama se vuelve difícil de leer
- aparece ruido visual

Las notas deben complementar el diagrama, no reemplazarlo.

Conceptualmente, una nota UML se parece mucho a:

- comentarios en código
- documentación inline
- anotaciones técnicas
- observaciones arquitectónicas

No forman parte de la lógica ejecutable del sistema, pero ayudan a comprenderlo correctamente.

También es importante entender que las notas no afectan el comportamiento UML del modelo.

Por ejemplo:
```plaintext
 ________________________
| Validar contraseña     |
|_______________________/
```
no implementa la validación.

Simplemente informa que esa validación debe existir.

La lógica real deberá implementarse posteriormente en código.

En sistemas profesionales, las notas suelen utilizarse para:

- documentar reglas complejas
- aclarar decisiones arquitectónicas
- describir limitaciones técnicas
- indicar dependencias externas
- marcar tareas pendientes
- explicar restricciones de negocio

Gracias a ellas, UML no solo modela sistemas, sino también conocimiento técnico asociado al sistema.

Podemos resumir el propósito de las notas UML en una idea sencilla:

Las notas permiten añadir contexto humano a diagramas técnicos.

Sin ellas, muchos modelos serían correctos estructuralmente, pero difíciles de interpretar completamente.

Visualmente, una nota UML suele representarse mediante:

- un rectángulo con una esquina doblada
- una línea discontinua
- un punto de conexión hacia el elemento relacionado

La línea discontinua indica que la nota está asociada al componente, pero no forma parte estructural del modelo.

--- 
![Comentarios](assets/comentarios.png)
