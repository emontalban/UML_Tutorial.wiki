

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

**Componentes principales**
1. Class Roles or Participants (Roles de clasese o Participantes)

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

    Son flechas intercambiadas entre participantes.

    Representan comunicación entre componentes.
    Pueden indicar:

    - llamadas a funciones,
    - peticiones,
    - respuestas,
    - validaciones,
    - consultas,
    - o transferencia de datos.

    El orden vertical de los mensajes representa el orden temporal de ejecución.
    Ejemplos:

    - solicitar datos,
    - validar usuario,
    - enviar respuesta,
    - guardar información.

    *Return Messages*  
    Son respuestas devueltas después de una operación.

    Las respuestas suelen representarse con líneas discontinuas.

    Indican que una operación ha terminado y devuelve información al participante anterior.


4. Activation or Execution Occurrences (Incidencia de activacion o ejecucion)
    También llamadas Activation Bars.

    Son rectángulos verticales sobre la lifeline.

    Representan el período de tiempo en el que un participante está ejecutando una operación o procesando una acción.

    Permiten visualizar cuándo un componente está activo dentro del flujo de ejecución.

Ejemplo

login de usuario.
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

---
![Diagrama de secuencia](assets/secuencia.png)