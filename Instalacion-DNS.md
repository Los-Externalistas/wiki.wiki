# Instalación de DNS en Linux (utilizando BIND como ejemplo):
**Paso 1: Instalar BIND (Berkeley Internet Name Domain)**

### Para distribuciones basadas en Debian (como Ubuntu):
    sudo apt-get update

    sudo apt-get install bind9

###  Para distribuciones basadas en Red Hat (como CentOS):
    sudo yum install bind


**Paso 2: Configurar BIND**

    El archivo de configuración principal de BIND es named.conf. 
    Puedes encontrarlo en diferentes ubicaciones según tu distribución. 
    Un ejemplo común es /etc/named.conf.

**Paso 3: Configurar zonas**

Edita el archivo de configuración para definir tus zonas (dominios).

Aquí hay un ejemplo de cómo se ve una entrada de zona en named.conf:

    zone "tudominio.com" {
        type master;
        file "/etc/bind/zones/tudominio.com.db";
    };

**Paso 4: Crear archivos de zona**

Crea archivos de zona para tus dominios. Aquí hay un ejemplo:

(/etc/bind/zones/tudominio.com.db):

    $TTL    86400
    @       IN      SOA     ns1.tudominio.com. admin.tudominio.com. (
                          2017010101 ; Serial
                          7200       ; Refresh
                          900        ; Retry
                          1209600    ; Expire
                          86400 )     ; Minimum

    @       IN      NS      ns1.tudominio.com.
    @       IN      A       192.168.1.1
    www     IN      A       192.168.1.2

**Paso 5: Reiniciar el servicio**

    sudo service bind9 restart   # Para distribuciones basadas en Debian/Ubuntu
    sudo systemctl restart named # Para distribuciones basadas en Red Hat/CentOS

Recuerda que estas son instrucciones generales y pueden variar según la versión específica de tu sistema operativo. Asegúrate de consultar la documentación oficial correspondiente a tu distribución de Linux o a la versión de Windows Server que estás utilizando.

# Instalación de DNS en Windows (utilizando Windows Server y DNS Manager):
**Paso 1: Instalar el rol de servidor DNS**

    Abre el "Administrador del servidor" desde el "Panel de control".

    Selecciona "Administrar" en la parte superior derecha y elige "Agregar roles y características".
    Selecciona "Servidor DNS" en la lista de roles.


**Paso 2: Configurar el servidor DNS**

    Después de instalar el rol, abre "DNS Manager".
    Configura las zonas de búsqueda directa e inversa según tus necesidades.


**Paso 3: Crear registros**

    Dentro de "DNS Manager", puedes crear nuevos registros A, CNAME, MX, etc., según tus necesidades.


**Paso 4: Reiniciar el servicio (si es necesario)**

    En la mayoría de los casos, no es necesario reiniciar el servicio DNS en Windows después de realizar cambios.


Recuerda que estas son instrucciones generales y pueden variar según la versión específica de tu sistema operativo. Asegúrate de consultar la documentación oficial correspondiente a tu distribución de Linux o a la versión de Windows Server que estás utilizando.