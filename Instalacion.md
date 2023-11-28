# Pasos a seguir

Para instalar Kubernetes nos vamos a dirigir primeramente a la página oficial de Kubernetes 

[[Kubernetes Oficial Website](https://kubernetes.io/)]

Una vez ahí iremos a la sección de documentación > Tareas > Instalar Herramientas 

Y elegiremos el sistema operativo en el que queremos instalar kubernetes

### Paso 1

Instalamos la ultima versión con el siguiente comando

```
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
```
### Paso 2

Instalamos Kubectl con el siguiente comando

```
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
```

No mostrara mensajes de comprobación ni nada por pantalla

### Paso 3

Comprobamos que se instalo correctamente ejecutando el siguiente comando

```
kubectl version --client
```
### Paso 4

Para asegurarnos de que Kubernetes funcione tenemos que configurar uno de los nodos como nodo maestro, para ellos instalaremos un minikube y trabajaremos sobre él.

Primero nos dirigiremos a la página oficial de minikube

[[Minikube | Instalacion](https://minikube.sigs.k8s.io/docs/start/)]

Una vez en la página de minikube especificamos el sistema operativo sobre el que queremos instalar el minikube (en mi caso Linux)


```
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/77218da4-3de5-48be-a40b-2f8992a89e4b/669ff097-a115-48a7-89c0-96403892bd65/Untitled.png)