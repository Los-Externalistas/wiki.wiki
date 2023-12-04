# Introdución
Kubernetes es un sistema destacado de gestión de cargas de trabajo y servicios que ofrece diferentes opciones para extender sus funcionalidades, como es el caso de Argo CD, una herramienta enfocada en la integración continua nativa de la plataforma.
# ¿Que es Argo CD?
Argo CD es una herramienta de tipo declarativa que está a cargo de la entrega continua en el sistema de Kubernetes. Así pues, esta opción de Argo CD incluye la capacidad de llevar a cabo un proceso de extracción de código actualizado de los repositorios de la plataforma de Git, con el objetivo de implementarlo de forma directa en los componentes de Kubernetes.
Además de esto, la aplicación de Argo CD contribuye a garantizar la automatización de los procesos de administración del ciclo de vida e implementación de aplicaciones, así como su fácil entendimiento.

Esta herramienta es reconocida por su funcionamiento como controlador o administración de Kubernetes, pues se encarga de las actividad de monitoreo continuo de las aplicaciones que se encuentran siendo ejecutadas, a la vez que compara su estado real con el estado deseado indicado en el repositorio de Git.

También es importante destacar que Argo CD trabaja con las etapas más recientes del proceso de GitOps, lo que permite asegurar que las configuraciones más novedosas se implementan de forma adecuada en el clúster de Kubernetes.

# Ventajas y Desventajas
## Ventajas
Como sabes, una de las ventajas de usar Argo CD frente a otros operadores para GitOps es que este tiene una gestión visual de todo lo que se despliega en tus clústeres a través de él. Por defecto, este viene configurado con un único usuario admin, pero es posible integrarlo con diferentes proveedores de identidad y delegar en estos el inicio de sesión. Es por ello que es posible usar Azure Active Directory para este cometido y mapear tus grupos de seguridad a los permisos que consideres oportuno de Argo CD. En este artículo te cuento cómo hacerlo.
## Desventajas
Hay que mencionar que no todo es oro en GitOps: el almacenamiento de objetos de tipo Secret en Git supone un problema, puesto que este valor suele codificarse (que no encriptarse) en base64, lo cual resulta muy fácil de descodificar. No obstante, algunas empresas le han dado solución a este problema, como los Sealed Secrets de Bitnami, que encriptan los Secrets para que sean seguros almacenarlos en Git.

# Arquitectura
## Descripción arquitectónica
### Componentes

**Servidor API**

El servidor API es un servidor gRPC/REST que expone la API consumida por la interfaz de usuario web, la CLI y los sistemas CI/CD. Tiene las siguientes responsabilidades:

* gestión de aplicaciones e informes de estado
* invocación de operaciones de la aplicación (por ejemplo, sincronización, reversión, acciones definidas por el usuario)
* Gestión de credenciales de repositorio y clúster (almacenadas como secretos de K8)
* autenticación y delegación de autenticación a proveedores de identidad externos
* Aplicación de la RBAC
* oyente/reenviador para eventos de webhook de Git

**Servidor de repositorio**

El servidor del repositorio es un servicio interno que mantiene un caché local del repositorio Git que contiene los manifiestos de la aplicación. Es responsable de generar y devolver los manifiestos de Kubernetes cuando se proporcionan las siguientes entradas:
* URL del repositorio
* revisión (compromiso, etiqueta, rama)
* ruta de aplicación
* configuraciones específicas de la plantilla: parámetros, valores de timón.yaml

**Controlador de aplicaciones**
El controlador de aplicaciones es un controlador de Kubernetes que monitorea continuamente las aplicaciones en ejecución y compara el estado activo actual con el estado objetivo deseado (como se especifica en el repositorio). Detecta OutOfSyncel estado de la aplicación y, opcionalmente, toma medidas correctivas. Es responsable de invocar cualquier enlace definido por el usuario para eventos del ciclo de vida (PreSync, Sync, PostSync)
