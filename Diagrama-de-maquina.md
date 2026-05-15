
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

Elementos principales de un State Machine Diagram

1. Entry Point (Punto de Entrada)

    El Entry Point representa el punto donde comienza el flujo del diagrama o donde se entra a un estado específico.

    Normalmente se representa mediante el estado inicial clásico:

    un círculo negro sólido.

    Su función es indicar el inicio del ciclo de vida del objeto.

    Ejemplo:

    - pedido recién creado,
    - usuario visitante,
    - tarea pendiente.  
    El flujo siempre comienza desde este punto.

2. States (Estados)

    Los estados representan situaciones concretas en las que puede encontrarse un objeto durante su ciclo de vida.

    Se dibujan como rectángulos con bordes redondeados.

    Ejemplos:

    - Pendiente
    - Pagado
    - Enviado
    - Cancelado
    - Activo
    - Suspendido

    Un objeto solo puede estar en un estado concreto en un momento determinado.
    Un objeto solamente puede estar en un estado determinado al mismo tiempo.

    Por ejemplo:

    Un pedido no puede estar simultáneamente “Pendiente” y “Entregado”.

3. Transitions (Transiciones)

    Las transiciones indican el cambio entre estados.

    Se representan con flechas.

    Normalmente incluyen el evento que provoca el cambio.

    Ejemplo:

    - “realizar pago”
    - “cancelar pedido”
    - “aprobar solicitud”

    Una transición conecta siempre dos estados.
4. Choices (Decisiones)

    Las decisiones permiten dividir el flujo dependiendo de condiciones específicas.

    Funcionan de forma similar a los rombos de un Activity Diagram.

    Se utilizan cuando un mismo evento puede producir diferentes resultados.

    Ejemplo:

    Después de procesar un pago:

    - si el pago es válido → pedido aprobado,
    - si el pago falla → pedido rechazado.
5. Constraints / Guards (Restricciones o Condiciones)

Las constraints o guards son condiciones que deben cumplirse para que una transición pueda ejecutarse.

Se escriben normalmente entre corchetes.

Ejemplos:

- [pago aprobado]
- [stock disponible]
- [usuario válido]

Si la condición no se cumple, la transición no ocurre.

Las guards ayudan a controlar la lógica del sistema y evitar estados inválidos. 

Diferencia entre evento y transición
- El evento es la acción que provoca el cambio.
- La transición es el cambio visual entre estados.

Ejemplo:

- Evento → “realizar pago”
- Transición → cambio de “Pendiente” a “Pagado”

6. Final State (Estado Final)

    Representa el final del ciclo de vida del objeto.

    Se dibuja como un círculo negro rodeado por un borde exterior.

    Ejemplos:

    - pedido entregado,
    - cuenta eliminada,
    - sesión finalizada.

    Cuando el objeto alcanza este estado, el flujo termina.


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

---
![Diagrama de maquina de estado](assets/maquina.png)