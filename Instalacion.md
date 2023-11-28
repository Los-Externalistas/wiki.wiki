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
