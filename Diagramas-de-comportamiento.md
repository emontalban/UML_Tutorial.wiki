Los diagramas de comportamiento en UML (Behavioral Diagrams) se utilizan para representar cómo se comporta un sistema. Mientras que los diagramas estructurales muestran “qué tiene” el sistema, los diagramas de comportamiento muestran:

Cómo actúa el sistema.
Cómo interactúan los usuarios con él.
Cómo se comunican los componentes internos.
Qué flujo siguen los procesos.
Qué ocurre cuando cambian los estados.

Son especialmente útiles para analizar lógica, flujos y comunicación antes de programar.

Los principales diagramas de comportamiento son:

1. Activity Diagram
2. Use Case Diagram
3. State Machine Diagram
4. Sequence Diagram




## State Machine Diagram (Diagrama de Máquina de Estados)

El State Machine Diagram se utiliza para representar cómo cambia el estado de un objeto o sistema a lo largo del tiempo.

Aquí no nos interesa tanto el flujo de acciones como en un Activity Diagram.

Lo importante es entender:

- en qué estado se encuentra algo,
- qué eventos provocan cambios,
- y a qué nuevo estado se transiciona.

Este tipo de diagrama es muy común en sistemas donde los objetos pasan constantemente por diferentes etapas.

Qué representa un State Machine Diagram

Representa:

- estados,
- cambios de estado,
- eventos,
- y transiciones.

El objetivo es modelar el ciclo de vida de algo dentro del sistema.

Ese “algo” puede ser:

- un pedido,
- un usuario,
- un documento,
- una tarea,
- una sesión,
- o incluso una conexión de red.

Cómo se lee un State Machine Diagram

El flujo comienza en un estado inicial.

A partir de ahí, diferentes eventos producen transiciones entre estados.

Cada estado representa una situación concreta del objeto en ese momento.

Componentes principales

1. Initial State (Estado Inicial)

Representa el inicio del ciclo de vida.

Se dibuja como un círculo negro.

Ejemplo:

- pedido recién creado,
- usuario visitante,
- tarea pendiente.

2. States (Estados)

Los estados representan situaciones concretas.

Se dibujan como rectángulos redondeados.

Ejemplos:

- Pendiente
- Pagado
- Enviado
- Cancelado
- Activo
- Suspendido

Un objeto solo puede estar en un estado concreto en un momento determinado.

3. Transitions (Transiciones)

Las transiciones indican el cambio entre estados.

Se representan con flechas.

Normalmente incluyen el evento que provoca el cambio.

Ejemplo:

- “realizar pago”
- “cancelar pedido”
- “aprobar solicitud”

4. Choices (Decisiones)

Permiten bifurcar el flujo dependiendo de condiciones.

Funcionan de forma similar a los rombos del Activity Diagram.

5. Constraints / Guards

Son condiciones que controlan si una transición puede ocurrir.

Ejemplos:

- [pago aprobado]
- [stock disponible]
- [usuario válido]


Construyendo mentalmente un State Machine Diagram

Imagina un pedido online.
```
Estado inicial

Pedido creado.

↓

Evento

Usuario realiza pago.

↓

Nuevo estado

Pedido pagado.

↓

Evento

Empresa envía el paquete.

↓

Nuevo estado

Pedido enviado.

↓

Evento

Cliente recibe pedido.

↓

Estado final

Pedido entregado.
```
Qué aporta realmente este diagrama

El State Machine Diagram es muy útil para:

- controlar lógica compleja,
- evitar estados inválidos,
- modelar ciclos de vida,
- y entender cómo evoluciona un objeto dentro del sistema.

Es especialmente importante en backend y arquitectura empresarial.

Cuándo deberías usar un State Machine Diagram

Es ideal para:

- pedidos,
- tickets,
- usuarios,
- sesiones,
- workflows,
- procesos automáticos,
- videojuegos,
- sistemas embebidos,
- y automatizaciones.

Diferencia respecto al Activity Diagram
| Activity Diagram      | State Machine Diagram      |
| --------------------- | -------------------------- |
| Se centra en acciones | Se centra en estados       |
| Representa procesos   | Representa ciclos de vida  |
| Importa el flujo      | Importa el estado actual   |
| Describe actividades  | Describe cambios de estado |

---
![Diagrama de maquina de estado](assets/maquina.png)


## Sequence Diagram (Diagrama de Secuencia)

El Sequence Diagram representa cómo se comunican los componentes de un sistema mediante mensajes enviados en un orden concreto.

Es uno de los diagramas más importantes en UML porque está muy cerca de la implementación real del código.

Mientras otros diagramas muestran procesos generales, este muestra:

- llamadas,
- respuestas,
- comunicación entre objetos,
- y flujo temporal.

Qué representa un Sequence Diagram

Representa:

- participantes,
- mensajes,
- tiempo,
- ejecución,
- y respuestas entre componentes.

Este diagrama permite visualizar cómo colaboran las diferentes partes de una aplicación.

Cómo se lee un Sequence Diagram

El tiempo avanza de arriba hacia abajo.

Cada participante tiene una línea vertical llamada lifeline.

Las flechas representan mensajes enviados entre participantes.

El orden vertical indica el orden temporal de ejecución.

Componentes principales
1. Participants (Participantes)

Son los elementos que intervienen en la comunicación.

Ejemplos:

- Usuario
- Frontend
- Backend
- API
- Base de datos

Aparecen en la parte superior del diagrama.

2. Lifelines

Son líneas verticales que representan la existencia del participante durante el proceso.

Indican el paso del tiempo.

3. Messages (Mensajes)

Son flechas entre participantes.

Representan llamadas o respuestas.

Ejemplos:

- solicitar datos,
- validar usuario,
- enviar respuesta,
- guardar información.
4. Activation Bars

Son rectángulos verticales sobre la lifeline.

Representan el tiempo en que un participante está ejecutando una operación.

5. Return Messages

Son respuestas devueltas después de una operación.

Suelen dibujarse con líneas discontinuas.

Construyendo mentalmente un Sequence Diagram

Imagina un login de usuario.
```
Paso 1

El usuario introduce email y contraseña.

↓

Paso 2

Frontend envía datos al backend.

↓

Paso 3

Backend consulta la base de datos.

↓

Paso 4

La base de datos devuelve el usuario.

↓

Paso 5

Backend valida contraseña.

↓

Paso 6

Backend devuelve respuesta.

↓

Paso 7

Frontend muestra “Login correcto”.
```
Qué aporta realmente este diagrama

El Sequence Diagram ayuda a entender:

- cómo colaboran los componentes,
- cómo fluye la información,
- dónde ocurren validaciones,
- y cómo se ejecuta la lógica interna.

Es extremadamente útil para:

- APIs,
- microservicios,
- arquitectura backend,
- integraciones externas,
- y diseño técnico.

Diferencia respecto a otros diagramas

| Diagrama      | Qué representa                          |
| ------------- | --------------------------------------- |
| Activity      | Flujo de acciones                       |
| Use Case      | Funcionalidades y roles                 |
| State Machine | Estados y transiciones                  |
| Sequence      | Comunicación temporal entre componentes |


![Diagrama de secuencia](assets/secuencia.png)