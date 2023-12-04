
### Instalación en sistemas basados en Debian/Ubuntu:

1. **Añadir el repositorio de Grafana:**
   ```bash
   sudo apt-get install -y software-properties-common
   sudo add-apt-repository "deb https://packages.grafana.com/oss/deb stable main"
   ```

2. **Actualizar los repositorios e instalar Grafana:**
   ```bash
   sudo apt-get update
   sudo apt-get install grafana
   ```

3. **Iniciar el servicio de Grafana y configurarlo para que se ejecute en el arranque:**
   ```bash
   sudo systemctl start grafana-server
   sudo systemctl enable grafana-server
   ```

4. **Acceder al panel de control de Grafana:**
   Grafana estará disponible en `http://localhost:3000`. Puedes acceder al panel de control utilizando un navegador web. El nombre de usuario y la contraseña predeterminados son ambos "admin". Se te pedirá que cambies la contraseña después del primer inicio de sesión.

