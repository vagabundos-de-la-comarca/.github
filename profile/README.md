<img src="./assets/comarca.jpg" alt="Un camino de tierra atraviesa un paisaje de lomas castellanas al atardecer" width="100%">

# Vagabundos de la Comarca

Desarrollamos asistentes de IA y herramientas para trabajar con agentes. Nos interesa lo que pasa cuando la IA entra en el trabajo de verdad, con documentos internos, varios modelos disponibles y cambios que alguien tiene que revisar.

Queremos que un equipo pueda decidir **qué modelo usa, qué información sale de su entorno y quién aprueba los cambios**. Estamos explorando cómo hacer que esas decisiones sean visibles en la propia herramienta.

## Qué estamos construyendo

| Línea de trabajo | Qué estamos probando |
| --- | --- |
| **Un asistente para equipos** | Una interfaz para conversar con distintos modelos, trabajar con archivos y aplicar las reglas de cada organización antes de enviar información a un proveedor. |
| **Herramientas para supervisar agentes** | Una vista de las tareas en curso, las sesiones que abren los agentes y los cambios que proponen. El equipo puede seguir la ejecución y decidir dónde intervenir. |
| **IA que se ejecuta en local** | Prototipos para clasificar solicitudes en el propio equipo y adaptar las categorías al vocabulario de cada empresa. |

## Un caso que estamos explorando

Imagina que un equipo recibe una solicitud con un documento interno y tiene que decidir cómo tramitarla.

1. **Clasificar la solicitud en local** para identificar qué quiere hacer la persona que la envía.
2. **Elegir cómo procesarla** según qué modelos admite el equipo y si el documento puede salir de su entorno.
3. **Revisar el resultado** con el contexto original a mano antes de usarlo o aplicar un cambio.

Ese recorrido nos permite evaluar las herramientas con una tarea concreta, desde el primer mensaje hasta la decisión del equipo.

## Con qué trabajamos

Usamos **TypeScript, React y Node.js** en las interfaces, **Python** en los prototipos de procesamiento local y **OpenCode** para probar flujos de desarrollo con varios agentes.
