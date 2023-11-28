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

Una vez instalado, ejecutaremos el siguiente comando

```bash
minikube start
```

Deberá mostrar el siguiente mensaje al final para verificar que todo esta correcto

Una vez muestra este mensaje, ejecutaremos los siguientes comandos:

```bash
kubectl get po -A
```

Verificando que todos los servicios están funcionando, levantaremos el clúster

Abriremos el puerto 8080

```bash
kubectl create deployment hello-minikube --image=kicbase/echo-server:1.0
kubectl expose deployment hello-minikube --type=NodePort --port=8080
```

Ahora verificaremos que el contenedor está corriendo

```bash
kubectl get services hello-minikube
```

Ejecutaremos el servicio

```
minikube service hello-minikube
```

Si todo funciona debería redirigirnos a una página web

Una vez hecho eso, el servicio estará configurado para poder levantar servicios en el clúster