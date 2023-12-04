# Networking -101

Kubernetes configura siempre una dirección IP para acceder al nodo que crea en el clúster (puede ser por ejemplo una dirección IP 192.168.1.2)

Cuando se trata de direcciones IP de los recursos dentro de un nodo, la dirección IP viene asignada a los PODs creados a diferencia de docker, que la dirección está asignada al contenedor creado.

Cuando kubernetes se inicializa creá una red interna que asigna las diferentes direcciones IPs a los PODs creados, ejemplo de esto, si tenemos una red interna cuya dirección es la 10.244.0.0 kubernetes se encarga de repartir las diferentes direcciones IPs en función del número de PODs. Si ponemos de ejemplo que tenemos 3 PODs, se les asignará las direcciones 10.244.0.1, .2, .3 respectivamente y así se establecería una red interna.

## ¿Qué ocurre cuando queremos comunicar 2 contenedores situados en 2 nodos distintos?

Cuando tenemos 2 nodos distintos que aún no están unidos al clúster, su comunicación puede ser trivial.

Recordemos que cada nodo crea una red interna con la dirección 10.244.0.0, eso significa que ambos contenedores estarán en 2 redes internas distintas con la misma dirección IP, por lo tanto la comunicación nunca podrá llevarse a cabo. Es aquí donde entran en juego otras herramientas de red (cisco flannel, cilium…) para poder establecer contacto entre ambos contenedores.

Lo que harán estas aplicaciones de red es asignar una IP única a cada nodo y a cada POD dentro del nodo, haciendo así que la comunicación entre ambas partes sea posible

# Servicios
En Kubernetes, un servicio es un recurso que define un conjunto lógico de pods y una política de acceso a ellos. Los servicios proporcionan una forma estable de acceder a las aplicaciones que se ejecutan en un clúster, independientemente de la ubicación o el estado de los pods individuales.

Existen 3 tipos de servicios en kubernetes:

- **ClusterIP:** Proporciona una IP interna estable para acceder al servicio dentro del clúster.
- **NodePort:** Expone el servicio en un puerto estático en cada nodo del clúster. Puede accederse al servicio utilizando la IP de cualquier nodo y el puerto asignado.
- **LoadBalancer:** Crea un balanceador de carga externo (disponible según el entorno) que dirige el tráfico al servicio. Es común en entornos de nube

Hablaremos ahora más en detalle de cada uno de los servicios.

## Nodeport

En Kubernetes, el tipo de servicio **`NodePort`** es uno de los tipos de servicios que puedes usar para exponer tus aplicaciones. Un servicio de tipo **`NodePort`** asigna un puerto estático en cada nodo del clúster y redirige el tráfico a ese puerto al servicio en cuestión. Aquí hay algunos puntos clave sobre los servicios de tipo **`NodePort`**:

1. **Puertos Asignados Estáticamente:**
    - Un servicio de tipo **`NodePort`** asigna un puerto estático en cada nodo del clúster. Este puerto es accesible desde fuera del clúster.
2. **Acceso Externo:**
    - Puedes acceder al servicio desde fuera del clúster utilizando la dirección IP de cualquier nodo y el puerto asignado.
3. **Redirección Interna:**
    - Internamente, el servicio redirige el tráfico al puerto del pod al que está apuntando.
4. **Ejemplo de Definición:**
    - Aquí tienes un ejemplo básico de cómo se vería la definición de un servicio de tipo **`NodePort`** en un archivo YAML:
        
        ```yaml
        yamlCopy code
        apiVersion: v1
        kind: Service # Pasa a llamarse Service porque es un servicio
        metadata:
          name: mi-servicio-nodeport
        spec:
         type: NodePort
          selector:
            app: mi-aplicacion # Aqui se especifican las etiquetas comunes en los pods a configurar
          ports: # Se administran los puertos que se van a usar
            - protocol: TCP
              port: 80
              nodePort: 30008
        ```
        
        Este ejemplo expone el servicio en el puerto 80 y asigna un puerto estático en cada nodo del clúster.
        
5. **Rango de Puertos:**
    - Por defecto, el rango de puertos asignado es en el rango **`30000-32767`**. Puedes especificar un puerto específico o dejar que Kubernetes lo asigne automáticamente.
6. **Seguridad:**
    - Al exponer servicios con **`NodePort`**, ten en cuenta las consideraciones de seguridad, ya que estás permitiendo el acceso desde fuera del clúster a través de los nodos.
    
    Para ejecutar el servicio se pondría el siguiente comando
    
    ```bash
    kubectl apply -f archivo-de-definicion-del-servicio.yaml
    ```
    
    Y para ver su estado se lanza el siguiente comando
    
    ```bash
    kubectl get services mi-servicio-nodeport
    ```
    ## ClusterIP
    
    En Kubernetes, el tipo de servicio **`ClusterIP`** es utilizado para exponer un conjunto de pods como un servicio interno dentro del clúster. El servicio se asigna a una dirección IP virtual interna y solo es accesible desde dentro del clúster. Aquí hay algunos puntos clave sobre los servicios de tipo **`ClusterIP`**:
    
    1. **Acceso Interno:**
        - Un servicio **`ClusterIP`** permite el acceso interno a los pods asociados desde otros objetos dentro del clúster de Kubernetes.
    2. **IP Virtual:**
        - El servicio se asocia con una dirección IP virtual que se utiliza para acceder a los pods a través de esa dirección.
    3. **Sin Acceso Externo:**
        - Este tipo de servicio no es accesible desde fuera del clúster. No tiene una dirección IP externa.
    4. **Redirección Interna:**
        - Internamente, el servicio redirige el tráfico al puerto del pod al que está apuntando.
    5. **Ejemplo de Definición:**
        - Aquí tienes un ejemplo básico de cómo se vería la definición de un servicio de tipo **`ClusterIP`** en un archivo YAML:
            
            ```yaml
            yamlCopy code
            apiVersion: v1
            kind: Service
            metadata:
              name: mi-servicio-clusterip
            spec:
              selector:
                app: mi-aplicacion
              ports:
                - protocol: TCP
                  port: 80
                  targetPort: 8080
              type: ClusterIP
            
            ```
            
            Este ejemplo crea un servicio de tipo **`ClusterIP`** que expone el servicio en el puerto 80.
            
        
        Para ejecutar el servicio se ejecutara el siguiente comando
        
        ```bash
        kubectl apply -f archivo-de-definicion-del-servicio.yaml
        ```
        
        Y para ver su estado se lanzará el siguiente comando
        
        ```bash
        kubectl get services mi-servicio-clusterip
        ```
        
    
    ## Balanceador de Carga
    
    En Kubernetes, puedes utilizar varios enfoques para implementar el balanceo de carga, dependiendo de tus necesidades específicas y del entorno en el que se esté ejecutando tu clúster. 
    
    1. **Servicio LoadBalancer:**
        - En entornos de nube que admiten servicios de tipo **`LoadBalancer`** (como AWS, GCP o Azure), puedes crear un servicio y Kubernetes provisionará automáticamente un balanceador de carga externo.
        
        ```yaml
        
        apiVersion: v1
        kind: Service
        metadata:
          name: mi-servicio-loadbalancer
        spec:
          selector:
            app: mi-aplicacion
          ports:
            - protocol: TCP
              port: 80
              targetPort: 8080
          type: LoadBalancer
        
        ```
        
        - El balanceador de carga asignará una dirección IP externa y dirigirá el tráfico a los pods asociados.