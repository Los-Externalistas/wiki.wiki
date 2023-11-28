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
