# Controladores de Kubernetes
**Controlador de Replicación (ReplicaSet Controller):**

- Se encarga de garantizar que el número deseado de réplicas de un conjunto de pods esté siempre en funcionamiento. Si hay cambios en el número de réplicas especificado, el controlador de replicación ajustará automáticamente el número de pods para que coincida con la configuración deseada.

```yaml
# Codigo para una de replica generica
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: mi-replicaset
spec:
  replicas: 3
  selector:
    matchLabels:
      app: mi-aplicacion
  template:
    metadata:
      labels:
        app: mi-aplicacion
    spec:
      containers:
      - name: mi-contenedor
        image: imagen-de-contenedor:version
```

```yaml
#Codigo para un controlador de replicacion
apiVersion: v1
kind: ReplicationController
metadata:
	name: myapp-rc
	labels:
		app: myapp
		type: front-end
spec:
	template:
		metadata:
			name: myapp-pod
			labels:
				app: myapp
				type: front-end
			spec:
				containers:
				- name: nginx-controller
					image: nginx
			replicas: 3
```

**Nota**: se diferencia el primer código del segundo en el que el primero busca un conjunto de pods que pueden estar creados o el propio archivo yml te los puede crear. Se utiliza la sentencia “selector” para poder especificar una etiqueta con la que llamar a esos pods y que el controlador se encargue de trabajar con ellos

**Controlador de Estado (StatefulSet Controller):**

- Similar al controlador de replicación, pero está diseñado para aplicaciones con estado. Garantiza que los pods de una aplicación tengan identificadores únicos y persistentes, y mantiene un orden estable durante la implementación y escalado.

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mi-statefulset
spec:
  replicas: 3
  serviceName: mi-servicio
  selector:
    matchLabels:
      app: mi-aplicacion
  template:
    metadata:
      labels:
        app: mi-aplicacion
    spec:
      containers:
      - name: mi-contenedor
        image: imagen-de-contenedor:version
```

**Controlador de Despliegue (Deployment Controller):**

- Facilita la actualización de aplicaciones y la administración de sus diferentes versiones. Permite despliegues automáticos y rollbacks en caso de problemas.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mi-despliegue
spec:
  replicas: 3
  selector:
    matchLabels:
      app: mi-aplicacion
  template:
    metadata:
      labels:
        app: mi-aplicacion
    spec:
      containers:
      - name: mi-contenedor
        image: imagen-de-contenedor:version
```

### Despliegues: Actualización y Retroceder

### **Despliegue de Actualización:**

Un despliegue en Kubernetes te permite actualizar la versión de tus aplicaciones de manera controlada. A continuación, los pasos generales:

1. **Actualizar la Imagen del Contenedor:**
    - Modifica la especificación del contenedor en el archivo de configuración del despliegue para usar la nueva versión de la imagen.

**Aplicar la Actualización:**

- Utiliza el siguiente comando para aplicar la actualización:

En Kubernetes, los despliegues (Deployments) permiten realizar actualizaciones y retrocesos de manera controlada y automatizada. Aquí te doy un resumen de cómo se realizan estas operaciones:

### **Despliegue de Actualización:**

Un despliegue en Kubernetes te permite actualizar la versión de tus aplicaciones de manera controlada. A continuación, los pasos generales:

1. **Actualizar la Imagen del Contenedor:**
    - Modifica la especificación del contenedor en el archivo de configuración del despliegue para usar la nueva versión de la imagen.
2. **Aplicar la Actualización**
3. **Supervisar el Proceso**

### **Despliegue de Retroceso (Rollback):**

Si la actualización no es exitosa o deseas retroceder a una versión anterior, puedes realizar un rollback

1. **Revertir a una Revisión Anterior:**
    - Utiliza el siguiente comando para revertir a una revisión específica
    - O especifica una revisión específica:
2. **Supervisar el Proceso de Retroceso:**
    - Puedes supervisar el progreso del rollback de la misma manera que supervisaste la actualización

## Comandos de ejecución

```bash
kubectl create -f rc.definition.yml # Crea el controlador creado en el archivo yml con su contenido

kubectl get replicaset # Muestra una lista de los controladores y sus replicas 

kubectl create -f deployment.definition.yml # Crea un controlador de despliegue con su contenido

kubectl get deployments # Muestra la lista de despliegues

kubectl get all # Muestra todos los despliegues, replicas y pods
```

## Comandos de escalada

```bash
kubectl replace -f replicaset-definition.yml # Modifica los parametros del controlador en funcion de lo que le hayas añadido

kubectl scale --replicas=6 -f replicaset-definition.yml # Modifica el parametro replicas al valor indicado y lo vuelve a levantar al modificar los cambios

kubectl scale --replicas=6 replicaset myapp-replicaset # Realiza lo mismo que el comando de arriba, pero usando el nombre del controlador como salida
# Este modo no es muy fiable y puede provocar que a pesar de lanzar el comando el valor no cambie

kubectl delete replicaset myapp-replicaset # Elimina el controlador y todos sus PODs adyacentes

```

## Comandos de Updates and Rollback en Deployments

```bash
kubectl rollout status deployment/myapp-deployment # Chequear el estado de los rollout

kubectl rollout history deploy # Muestra las revisiones y la historia de nuestro despliegue

kubectl set image deployment/myapp-deployment \ nginx-container=nginx:1.9.1 # Aplica los cambios hechos en un fichero YAML

kubectl rollout undo deployment/myapp-deployment # Recupera los PODs de la anterior replica y destruye los nuevos
```