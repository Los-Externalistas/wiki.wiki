
### Instalación de Centreon en Debian/Ubuntu:

1. **Preparación del sistema:**
   - Asegúrate de tener una instalación limpia y actualizada de Debian o Ubuntu.
   - Instala paquetes necesarios:
     ```bash
     sudo apt-get update
     sudo apt-get install -y sudo curl
     ```

2. **Descarga e instala Centreon:**
   - Descarga el script de instalación:
     ```bash
     curl -L https://get.centreon.com/18.10.0/installer.sh -o installer.sh
     ```

   - Ejecuta el script de instalación:
     ```bash
     sudo bash installer.sh -i
     ```

   - Sigue las instrucciones en pantalla para completar la instalación.

3. **Configuración inicial:**
   - Después de la instalación, accede al portal web de Centreon.

   - Completa la configuración inicial utilizando la interfaz web. Esto incluye la configuración de la base de datos, la configuración de la interfaz web y la configuración del motor de monitoreo (Nagios).

   - Anota las credenciales que configuras, ya que las necesitarás para iniciar sesión en el portal de Centreon.

4. **Acceso al portal web:**
   - Una vez que la instalación y la configuración estén completas, puedes acceder al portal web de Centreon utilizando un navegador. El portal estará disponible en la dirección `http://<tu_dirección_ip>/centreon`.

   - Inicia sesión con las credenciales que configuraste durante la instalación.

5. **Configuración adicional:**
   - Añade hosts, servicios y configuraciones específicas de monitoreo según tus necesidades.
