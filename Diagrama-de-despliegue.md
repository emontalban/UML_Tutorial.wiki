
Los Deployment Diagrams representan cómo se despliega físicamente una aplicación dentro de una infraestructura real.

A diferencia de otros diagramas UML, no se centran en clases o lógica interna del programa, sino en:

- servidores,
- máquinas,
- redes,
- contenedores,
- procesos,
- aplicaciones desplegadas,
- comunicación entre sistemas.

Su objetivo principal es mostrar dónde se ejecuta cada parte del sistema y cómo se conectan entre sí los distintos entornos.

Se utilizan para visualizar la arquitectura física de una aplicación.

Permiten entender:

- dónde se ejecuta el software,
- cómo viajan los datos,
- cómo están conectados los servidores,
- y cómo pasa una aplicación desde desarrollo hasta producción.

Son especialmente útiles en:

- arquitecturas distribuidas,
- aplicaciones cloud,
- microservicios,
- DevOps,
- pipelines CI/CD,
- sistemas empresariales.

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

### Elementos principales de un Deployment Diagram
1. Nodes (Nodos)

    Los nodos representan elementos físicos o entornos donde se ejecuta el software.

    Pueden representar:

    - servidores,
    - máquinas virtuales,
    - contenedores Docker,
    - dispositivos,
    - entornos cloud,
    - sistemas operativos.

    Se representan como cajas tridimensionales.

    Son importante porque muestran la infraestructura real donde vive la aplicación.

    Ejemplo:
    ```
    [Web Server]
    [Database Server]
    [Production Environment]
    ```

2. Components (Componentes)

    Son partes funcionales del sistema que realizan una tarea específica.

    Por ejemplo:

    - API,
    - frontend,
    - servicio de autenticación,
    - módulo de pagos.

    Se colocan dentro de los nodos para indicar dónde se ejecuta cada componente.

    Conectan la arquitectura lógica con la infraestructura física.

3. Artifacts (Artefactos)

    Son archivos físicos generados por el desarrollo y desplegados en el sistema.

    Ejemplos:
    ```
    archivos .jar,
    .war,
    .exe,
    librerías,
    builds compiladas.
    ```
    Se muestran dentro de componentes o nodos.

    Representan exactamente qué software se despliega en cada entorno.

    Ejemplo:
    ```bash
    shopping-app.jar
    frontend-build.zip
    ```
4. Links (Communication Paths)

    Son conexiones entre nodos.

    Representan:

    - red,
    - comunicación,
    - transferencia de datos,
    - APIs,
    - conexiones TCP/IP.

    Se representan mediante líneas que unen nodos.

    Muestran cómo se comunican los distintos sistemas.

    Ejemplo:
    ```
    Web Server ---- Database Server
    ```
5. Dependencias

    Indican que un elemento necesita de otro para funcionar.

    Se respresenta con flechas discontinuas.

    Muestran relaciones críticas entre servicios o aplicaciones.

    Ejemplo:
    Una API depende de una base de datos para recuperar información.

6. Asociaciones

    Son relaciones generales entre elementos que colaboran entre sí.

    Se representa con líneas continuas.

    Permiten visualizar conexiones estables entre partes del sistema.

### Diferencia importante: Component vs Artifact

Un error muy común es confundir componentes con artefactos.

Componente:  
Representa funcionalidad lógica.

Artefacto:  
Representa el archivo físico desplegado.

Ejemplo:

- Component: Payment Service
- Artifact: payment-service.jar
### Importancia de los Deployment Diagrams

Los deployment diagrams son importantes porque permiten:

- visualizar infraestructuras complejas,
- documentar arquitecturas reales,
- entender despliegues cloud,
- planificar escalabilidad,
- detectar puntos críticos del sistema,
- mejorar mantenimiento y DevOps.

Son uno de los diagramas UML más utilizados cuando un proyecto pasa de desarrollo a infraestructura real.




---

![Diagrama de Despliegue](assets/despliegue.png)