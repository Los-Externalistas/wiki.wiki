# Diferencia entre Terraform y Ansible
Ansible y Terraform son dos herramientas populares en el ámbito de la automatización de infraestructuras y la gestión de la configuración, pero tienen enfoques y usos ligeramente diferentes.

**Ansible:**

1. **Modelo de Configuración:** Ansible sigue un modelo de configuración, lo que significa que describe el estado deseado de un sistema y luego se encarga de llevar el sistema a ese estado.
   
2. **Lenguaje Declarativo:** Ansible utiliza un enfoque declarativo, donde defines el estado final del sistema y Ansible se encarga de llegar a ese estado, independientemente de su estado actual.

3. **Agentless:** Ansible es "agentless", lo que significa que no requiere la instalación de un agente en los nodos de destino. Se comunica a través de SSH y utiliza módulos para realizar tareas en los nodos.

4. **Multiplataforma:** Ansible es compatible con una amplia variedad de sistemas operativos y plataformas.

5. **Uso Amplio:** Ansible no solo se utiliza para la configuración de servidores, sino también para la automatización de tareas en la nube, redes y otros entornos.

**Terraform:**

1. **Modelo de Orquestación de Infraestructura:** Terraform se centra en la orquestación de infraestructura. Proporciona un lenguaje específico para describir y provisionar infraestructura en la nube.

2. **Lenguaje Imperativo:** Terraform utiliza un enfoque imperativo, lo que significa que defines una serie de pasos para llegar al resultado deseado.

3. **Proveedor de Infraestructura:** Terraform es un orquestador multi-nube, lo que significa que puedes usarlo para gestionar recursos en diferentes proveedores de servicios en la nube como AWS, Azure, Google Cloud, etc.

4. **State Management:** Terraform mantiene un estado (state) que guarda información sobre la infraestructura creada. Este estado es importante para realizar cambios de manera segura y consistente.

5. **Enfocado en la Infraestructura:** Aunque Terraform puede ejecutar scripts para configurar software en instancias de servidor, su enfoque principal es la gestión de la infraestructura.

En resumen, Ansible es más versátil y puede usarse para una amplia variedad de tareas de automatización, mientras que Terraform se especializa en la orquestación y provisión de infraestructura en la nube. A menudo, se utilizan de manera complementaria, donde Ansible se encarga de la configuración interna de las máquinas virtuales y Terraform se encarga de la infraestructura que aloja esas máquinas.