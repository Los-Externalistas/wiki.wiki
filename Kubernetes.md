# Introducción

# ¿Qué es Kubernetes?

Kubernetes es una plataforma de código abierto diseñada para automatizar, escalar y gestionar la implementación de aplicaciones en contenedores. Permite orquestar y coordinar la ejecución de contenedores, facilitando la administración eficiente de aplicaciones distribuidas en entornos de computación en la nube o locales. Kubernetes proporciona herramientas para la implementación, escalado automático, gestión de recursos, actualizaciones sin tiempo de inactividad y manejo de la recuperación ante fallos, simplificando así la administración de aplicaciones en entornos complejos.

# ¿Qué es la orquestación de contenedores?

- ¿Qué ocurre si tu aplicación necesita de muchos recursos para poder funcionar?
- ¿Qué pasa si tienes una alta carga de trabajo en tu aplicación?
- ¿Y si necesitas escalar tu aplicación por el gran número de usuarios?

La orquestación de contenedores se refiere al proceso de gestionar y coordinar la implementación, escala, y operación de múltiples contenedores en un entorno de manera automatizada. Este enfoque es esencial para entornos complejos y dinámicos donde se ejecutan numerosos contenedores que forman parte de una aplicación distribuida.

En el contexto de la tecnología de contenedores, como Docker, la orquestación se encarga de tareas como la planificación de la distribución de contenedores en diferentes nodos, la gestión de la escalabilidad, el equilibrio de carga, la recuperación ante fallos, y la actualización de aplicaciones sin interrupciones. Herramientas populares de orquestación de contenedores incluyen Kubernetes, Docker Swarm y Apache Mesos. Estas plataformas permiten automatizar procesos complejos, mejorar la eficiencia operativa y garantizar un despliegue coherente y confiable de aplicaciones en entornos contenerizados.

# Ventajas y desventajas
## **Ventajas de Kubernetes:**

1. **Orquestación eficiente:** Kubernetes facilita la gestión y coordinación automatizada de contenedores, permitiendo a los usuarios desplegar y escalar aplicaciones de manera eficiente.
2. **Escalabilidad:** Permite escalar aplicaciones de manera sencilla y automática, ya sea verticalmente (añadiendo más recursos a un nodo) o horizontalmente (añadiendo más nodos al clúster).
3. **Manejo de recursos:** Kubernetes gestiona de forma inteligente los recursos de hardware, asignando automáticamente los contenedores a nodos disponibles según las necesidades de recursos.
4. **Actualizaciones sin tiempo de inactividad:** Facilita la actualización de aplicaciones sin interrupciones mediante estrategias como despliegues canarios o azules, lo que minimiza el impacto en la disponibilidad del servicio.
5. **Autoreparación:** Kubernetes supervisa constantemente el estado de las aplicaciones y los nodos, reiniciando automáticamente los contenedores o reprogramando tareas en caso de fallos.
6. **Compatibilidad con múltiples entornos:** Puede desplegarse en una variedad de entornos, incluyendo nubes públicas, privadas e híbridas, lo que proporciona flexibilidad en la implementación.
7. **Ecosistema robusto:** Kubernetes cuenta con un amplio ecosistema de herramientas y servicios adicionales que facilitan la gestión y monitoreo de aplicaciones.

## **Desventajas de Kubernetes:**

1. **Complejidad inicial:** La curva de aprendizaje de Kubernetes puede ser pronunciada, especialmente para aquellos que son nuevos en el mundo de la orquestación de contenedores.
2. **Requisitos de recursos:** Kubernetes puede ser demandante en términos de recursos, tanto en el clúster como en la infraestructura subyacente, lo que puede afectar el rendimiento.
3. **Configuración inicial compleja:** La configuración y el despliegue inicial de un clúster de Kubernetes pueden ser complicados y propensos a errores.
4. **Gestión de almacenamiento:** Aunque Kubernetes ofrece capacidades de gestión de almacenamiento, configurar y administrar el almacenamiento persistente puede ser desafiante.
5. **Necesidad de monitoreo y mantenimiento continuo:** Para garantizar un rendimiento óptimo y la disponibilidad de las aplicaciones, se requiere un monitoreo y mantenimiento constante del clúster y sus componentes.
6. **Posibles problemas de red:** Configurar y mantener la red en un clúster de Kubernetes puede ser complejo, y los problemas de red pueden afectar la comunicación entre los contenedores y nodos.

# Arquitectura
# ¿Qué son los nodos?

Un nodo es una máquina virtual, física o virtual en la que está instalado Kubernetes. Un nodo es una máquina de trabajo y ahí es donde Kubernetes lanzará los contenedores.

Tener todo en un solo nodo, puede llevar a qué la aplicación tenga diversas caídas. Por ello se crean diferentes nodos dentro de un clúster.

Un clúster es un conjunto de nodos agrupados. De esta manera se evita que si tu aplicación se cae en uno de tus nodos, sigue estando disponible en cualquiera de los otros nodos del clúster. Además de que ayuda con el balanceo de carga.

Pero, ¿ como sabe kubernetes que un nodo está caído y que tiene que desviar su carga hacia otro? ¿ como se pueden monitorizar los distintos nodos ? ¿ Y como se tiene un control de los permisos de usuarios de los nodos?

Es ahí donde entra la función del **“Nodo Maestro”.** El maestro es otro nodo con Kubernetes instalado en él y que está configurado como maestro. El maestro vigila los nodos en el clúster y es responsable de la orquestación real de los contenedores en los nodos de trabajo.

## ¿Qué componentes instalamos al obtener Kubernetes?

Cuando se instala Kubernetes en realidad estás instalando los siguientes componentes:

1. **API Server (kube-apiserver):**
    - El kube-apiserver es el componente del maestro que expone la API de Kubernetes. Es el punto de entrada para las operaciones en el clúster y sirve como interfaz para la gestión y control del mismo. Recibe solicitudes, validalas y actualiza el estado del clúster en consecuencia.
2. **etcd:**
    - etcd es un almacén de datos distribuido consistente y altamente disponible que se utiliza para almacenar la configuración del clúster y su estado. Almacena información crítica como la configuración del nodo, la información del pod y el estado del clúster.
3. **Kubelet:**
    - El kubelet es un agente que se ejecuta en cada nodo del clúster y gestiona los contenedores. Se comunica con el componente maestro del clúster (kube-apiserver) y se asegura de que los contenedores estén en un estado saludable, de acuerdo con las definiciones de los pods.
4. **Container Runtime:**
    - Es el software responsable de ejecutar los contenedores. Docker es una opción común, pero Kubernetes también es compatible con otros runtimes como containerd y CRI-O. La container runtime interactúa con el kubelet para iniciar y gestionar los contenedores.
5. **Controlador (Controller):**
    - En el contexto de Kubernetes, un controlador es un componente que regula y gestiona el estado de los recursos en el clúster. Hay varios controladores incorporados, como el controlador de replicación, que garantiza que el número deseado de réplicas de un pod esté siempre en ejecución.
6. **Scheduler (kube-scheduler):**
    - El kube-scheduler es responsable de asignar pods a nodos en el clúster. Evalúa los recursos disponibles en los nodos, las restricciones y las preferencias definidas para programar pods de manera eficiente. Su objetivo es distribuir las cargas de trabajo de manera equitativa y garantizar el mejor rendimiento posible.

En resumen, estos componentes trabajan juntos para permitir la implementación, gestión y orquestación eficientes de aplicaciones en contenedores en un clúster de Kubernetes.

## Kubectl

**`kubectl`** es una herramienta de línea de comandos (CLI) que se utiliza para interactuar con clústeres de Kubernetes. Su nombre proviene de "Kube control" o "Kubernetes control". Con **`kubectl`**, los usuarios pueden ejecutar comandos para administrar y controlar recursos en un clúster de Kubernetes. Algunas de las acciones comunes que se pueden realizar con **`kubectl`** incluyen:

1. **Despliegue de aplicaciones:** Crear, actualizar y gestionar aplicaciones y servicios en un clúster de Kubernetes.
2. **Escalado:** Ajustar el número de réplicas de un conjunto de pods para escalar una aplicación hacia arriba o hacia abajo.
3. **Obtención de información del clúster:** Consultar el estado del clúster, obtener detalles sobre los nodos, pods, servicios, y otros recursos.
4. **Registros y seguimiento:** Visualizar los registros de los contenedores y realizar un seguimiento de los eventos en el clúster.
5. **Acceso a pods y contenedores:** Ejecutar comandos dentro de los pods o acceder a un terminal interactivo en un contenedor.
6. **Aplicación de actualizaciones:** Realizar actualizaciones de aplicaciones sin tiempo de inactividad y gestionar cambios en las configuraciones.