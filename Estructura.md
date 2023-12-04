# ¿Qué es un POD?

En Kubernetes, un **Pod** es la unidad más pequeña y básica en el modelo de implementación. Representa un entorno de ejecución para un conjunto de uno o más contenedores relacionados que comparten el mismo espacio de red y recursos, y que son gestionados de manera conjunta por Kubernetes. Es importante destacar que los contenedores dentro de un Pod comparten el mismo contexto y comparten la misma dirección IP y puerto del host.

Algunas características clave de los Pods en Kubernetes:

1. **Co-localización:** Los contenedores dentro de un Pod comparten el mismo espacio de red y recursos, permitiendo la comunicación directa y el uso compartido de almacenamiento.
2. **Atomicidad:** Los contenedores dentro de un Pod se despliegan y escalan de manera conjunta, lo que significa que son tratados como una unidad única durante las operaciones de implementación y escala.
3. **Compartición de recursos:** Los Pods pueden compartir volúmenes de almacenamiento y otros recursos, facilitando la colaboración entre los contenedores.
4. **Aislamiento de red:** Aunque los contenedores dentro de un Pod comparten una dirección IP y puertos, están aislados del resto del clúster. Esto significa que los Pods pueden comunicarse entre sí de manera eficiente, pero están aislados de otros Pods.

Los Pods son la abstracción más básica y fundamental en Kubernetes, y son esenciales para la implementación y operación de aplicaciones contenerizadas. Un Pod puede contener un solo contenedor o varios contenedores que trabajan juntos como una aplicación coherente. La elección de utilizar múltiples contenedores en un Pod depende de la naturaleza de la aplicación y la necesidad de compartir recursos y contextos.

## Algunos comandos de PODs
```bash
kubectl run nginx --image nginx # Kubernetes descarga la imagen de nuestro servicio desde el repositorio de 
# Docker Hub y la ejecuta cuando esta descargada

kubectl get pods # Obtiene una lista de los PODs creados

kubectl describe pod nginx # Muestra una descripcion mas detallada sobre el pod especificado

kubectl get pods -o wide # Muestra algo mas de informacion de los pods listados
```