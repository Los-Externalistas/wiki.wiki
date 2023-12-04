# Networking -101

Kubernetes configura siempre una dirección IP para acceder al nodo que crea en el clúster (puede ser por ejemplo una dirección IP 192.168.1.2)

Cuando se trata de direcciones IP de los recursos dentro de un nodo, la dirección IP viene asignada a los PODs creados a diferencia de docker, que la dirección está asignada al contenedor creado.

Cuando kubernetes se inicializa creá una red interna que asigna las diferentes direcciones IPs a los PODs creados, ejemplo de esto, si tenemos una red interna cuya dirección es la 10.244.0.0 kubernetes se encarga de repartir las diferentes direcciones IPs en función del número de PODs. Si ponemos de ejemplo que tenemos 3 PODs, se les asignará las direcciones 10.244.0.1, .2, .3 respectivamente y así se establecería una red interna.

## ¿Qué ocurre cuando queremos comunicar 2 contenedores situados en 2 nodos distintos?

Cuando tenemos 2 nodos distintos que aún no están unidos al clúster, su comunicación puede ser trivial.

Recordemos que cada nodo crea una red interna con la dirección 10.244.0.0, eso significa que ambos contenedores estarán en 2 redes internas distintas con la misma dirección IP, por lo tanto la comunicación nunca podrá llevarse a cabo. Es aquí donde entran en juego otras herramientas de red (cisco flannel, cilium…) para poder establecer contacto entre ambos contenedores.

Lo que harán estas aplicaciones de red es asignar una IP única a cada nodo y a cada POD dentro del nodo, haciendo así que la comunicación entre ambas partes sea posible