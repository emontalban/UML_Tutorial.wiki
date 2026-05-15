
Una dependencia en UML representa una relación de necesidad entre dos elementos del sistema. Significa que un elemento utiliza, conoce o requiere a otro para poder realizar alguna tarea. Cuando existe una dependencia, cualquier cambio en el elemento del que se depende puede provocar efectos en el elemento dependiente.

En el ejemplo:
```plaintext
Usuario ------> EmailService
```
la clase Usuario depende de EmailService.

Eso no significa necesariamente que Usuario “contenga” un EmailService, sino que en algún momento lo utiliza para realizar una acción.

Por ejemplo, imaginemos este escenario conceptual:
```plaintext
Usuario:
- registrarse()
- recuperarPassword()

EmailService:
- enviarCorreo()
```
Cuando un usuario se registra, el sistema necesita enviar un correo de confirmación. Para hacerlo, Usuario utiliza funcionalidades de EmailService.

La dependencia aparece porque una clase necesita apoyarse temporalmente en otra.

Es importante entender que una dependencia normalmente representa una relación más débil y menos permanente que otras relaciones UML como asociación o composición.

Por ejemplo:
```plaintext
Usuario ------> EmailService
```
indica:

uso temporal
colaboración puntual
necesidad funcional

Mientras que algo como:
```plaintext
Usuario -------- Perfil
```
podría representar una relación estructural más fuerte.

Las dependencias suelen aparecer cuando una clase:

- llama métodos de otra
- recibe objetos como parámetros
- utiliza servicios externos
- importa módulos
- accede a APIs
- consume librerías

Por ejemplo:
```plaintext
Pedido ------> PaymentGateway
```
El pedido depende del sistema de pagos para completar una compra.

Si la API de pagos cambia:

- nombres de métodos
- parámetros
- autenticación

entonces Pedido probablemente también deberá modificarse.

Ahí se observa claramente el impacto de la dependencia.

En UML las dependencias normalmente se representan con:

línea discontinua
flecha abierta

Conceptualmente:
```plaintext
Usuario - - - - -> EmailService
```
La dirección de la flecha es importante.

La flecha apunta hacia el elemento del que se depende.

Las dependencias son fundamentales en arquitectura de software porque ayudan a detectar:

- acoplamiento excesivo
- módulos demasiado conectados
- diseño poco mantenible
- riesgo de cambios en cascada

Si una clase depende de demasiadas cosas, se vuelve frágil.

Por ejemplo:
```plaintext
Usuario ------> EmailService
Usuario ------> Logger
Usuario ------> Database
Usuario ------> PaymentService
Usuario ------> Analytics
Usuario ------> NotificationService
```
Aquí Usuario está demasiado acoplado.

Cualquier cambio en múltiples sistemas podría romperlo.

En arquitecturas modernas se intenta reducir dependencias directas utilizando patrones como:

- inyección de dependencias
- interfaces
- eventos
- colas de mensajes
- arquitectura hexagonal
- microservicios

Por ejemplo:
```plaintext
Usuario ------> IEmailService
```
Ahora Usuario no depende de una implementación concreta, sino de una abstracción.

Eso hace el sistema más flexible.

Una buena forma de entender una dependencia es pensar en herramientas.

Un carpintero depende de un martillo para trabajar, pero el martillo no forma parte del carpintero.

El carpintero simplemente lo utiliza cuando lo necesita.

Eso es exactamente una dependencia en UML.

---
![Dependencias de Uml](assets/dependencias.png)