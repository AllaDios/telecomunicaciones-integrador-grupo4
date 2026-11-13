# La Raspberry Pi como router casero: compartiendo Internet por Bluetooth

## Índice

1. [Introducción](#introducción)
2. [Objetivo del informe](#objetivo-del-informe)
3. [Desarrollo teórico](#desarrollo-teórico)
4. [Instalación y configuración](#instalación-y-configuración)
5. [Explicación detallada de los comandos](#explicación-detallada-de-los-comandos)
6. [Pruebas de funcionamiento](#pruebas-de-funcionamiento)
7. [Conclusión](#conclusión)

---

## Introducción

Hasta ahora la Raspberry Pi del grupo venía funcionando como servidor DHCP y como servidor FTP dentro de la red local, pero esa red no tenía salida a Internet. En esta etapa del proyecto le agregamos esa función: que la Raspberry actúe como un router casero, de esos que todos tenemos en nuestra casa.

La idea es simple: un celular comparte su conexión a Internet (los datos móviles) a través de Bluetooth, la Raspberry recibe esa conexión y la reparte tanto a las PCs conectadas por cable al switch (interfaz `eth0`) como a los dispositivos que se conecten por WiFi (interfaz `wlan0`). Además, hay que asegurarse de que los nombres de dominio (como `google.com`) se puedan resolver correctamente, es decir, que el DNS funcione.

## Objetivo del informe

Documentar cómo configuramos la Raspberry Pi para que:

- Reciba Internet desde un celular por Bluetooth (tethering).
- Reenvíe (enrute) ese tráfico hacia la interfaz Ethernet y la interfaz WiFi.
- Mantenga funcionando el servidor DHCP de la entrega anterior, para que los equipos sigan recibiendo IP automáticamente.
- Resuelva correctamente los nombres de dominio externos (DNS), para que se pueda navegar normalmente.

## Desarrollo teórico

Para que la Raspberry pueda cumplir el rol de router necesitamos varios conceptos trabajando juntos:

**Bluetooth PAN (Personal Area Network):** es un perfil de Bluetooth que permite crear una red entre dos dispositivos, en este caso entre el celular y la Raspberry. El celular, al activar "compartir Internet por Bluetooth" (tethering), expone una interfaz de red virtual que en Linux aparece como `bnep0` (Bluetooth Network Encapsulation Protocol). Por esa interfaz va a entrar todo el tráfico de Internet.

**IP forwarding (reenvío de paquetes):** por defecto, Linux no deja pasar paquetes de una interfaz de red a otra; cada interfaz está aislada. Para que la Raspberry actúe como router hay que habilitar el reenvío de paquetes a nivel de kernel, para que lo que entra por `bnep0` pueda salir por `eth0` o `wlan0`, y viceversa.

**NAT (Network Address Translation) y enmascaramiento (MASQUERADE):** la Raspberry tiene una sola IP pública "de hecho" (la que le asigna el celular por Bluetooth), pero detrás de ella hay varios equipos con IPs privadas (192.168.x.x). El NAT permite que todos esos equipos salgan a Internet usando esa única conexión, reescribiendo las direcciones de origen de los paquetes salientes. Esto se implementa con `iptables` y la tabla `nat`.

**DNS (Domain Name System):** es el sistema que traduce nombres de dominio (`google.com`) a direcciones IP (`142.250.x.x`). Aunque la Raspberry tenga salida a Internet, si los clientes no tienen configurado un servidor DNS que funcione, no van a poder navegar por nombre, solo por IP. Por eso hay que indicarle a los clientes (vía DHCP) qué servidor DNS usar, y asegurarse de que ese servidor DNS efectivamente pueda resolver nombres externos (reenviando las consultas a un DNS público como el 8.8.8.8 de Google).

**Access Point (WAP):** la interfaz `wlan0` de la Raspberry se configura para funcionar como punto de acceso inalámbrico, con un nombre de red (SSID) propio, para que los dispositivos se puedan conectar por WiFi en lugar de por cable.

## Instalación y configuración

### 1. Vincular el celular por Bluetooth

```bash
sudo bluetoothctl
```

Dentro de `bluetoothctl`:

```
agent on
default-agent
scan on
pair XX:XX:XX:XX:XX:XX
trust XX:XX:XX:XX:XX:XX
connect XX:XX:XX:XX:XX:XX
```

(reemplazando `XX:XX:XX:XX:XX:XX` por la dirección MAC Bluetooth del celular). Desde el celular hay que activar la opción "Compartir Internet por Bluetooth" (en Android: Ajustes → Conexiones → Zona Wi-Fi portátil y anclaje → Anclaje a red por Bluetooth).

### 2. Instalar las herramientas necesarias

```bash
sudo apt update
sudo apt install bluez bluez-tools iptables hostapd dnsmasq -y
```

### 3. Verificar que aparece la interfaz `bnep0`

```bash
ip a
```

Una vez conectado el celular, debería aparecer una interfaz nueva llamada `bnep0` con una IP asignada.

### 4. Habilitar el reenvío de paquetes (IP forwarding)

```bash
sudo nano /etc/sysctl.conf
```

Buscar la línea `#net.ipv4.ip_forward=1` y descomentarla (sacarle el `#`). Luego aplicar el cambio sin reiniciar:

```bash
sudo sysctl -p
```

### 5. Configurar NAT con iptables

```bash
sudo iptables -t nat -A POSTROUTING -o bnep0 -j MASQUERADE
sudo iptables -A FORWARD -i bnep0 -o eth0 -m state --state RELATED,ESTABLISHED -j ACCEPT
sudo iptables -A FORWARD -i eth0 -o bnep0 -j ACCEPT
sudo iptables -A FORWARD -i bnep0 -o wlan0 -m state --state RELATED,ESTABLISHED -j ACCEPT
sudo iptables -A FORWARD -i wlan0 -o bnep0 -j ACCEPT
```

Para que estas reglas no se pierdan al reiniciar la Raspberry:

```bash
sudo apt install iptables-persistent -y
sudo netfilter-persistent save
```

### 6. Configurar `wlan0` como punto de acceso (hostapd)

```bash
sudo nano /etc/hostapd/hostapd.conf
```

Contenido del archivo:

```
interface=wlan0
driver=nl80211
ssid=Grupo#_2026
hw_mode=g
channel=7
wmm_enabled=0
auth_algs=1
wpa=2
wpa_passphrase=contraseña
wpa_key_mgmt=WPA-PSK
rsn_pairwise=CCMP
```

Indicarle al sistema dónde está este archivo de configuración:

```bash
sudo nano /etc/default/hostapd
```

Y agregar la línea:

```
DAEMON_CONF="/etc/hostapd/hostapd.conf"
```

### 7. Configurar el DNS con dnsmasq

El servidor DHCP (isc-dhcp-server) de la entrega anterior sigue funcionando igual, pero ahora además necesitamos que el DNS resuelva nombres externos. Para eso usamos `dnsmasq` como reenviador de DNS (DNS forwarder):

```bash
sudo nano /etc/dnsmasq.conf
```

Agregar al final del archivo:

```
interface=wlan0
interface=eth0
server=8.8.8.8
server=8.8.4.4
```

Reiniciar el servicio:

```bash
sudo systemctl restart dnsmasq
```

### 8. Indicar el DNS en el servidor DHCP

```bash
sudo nano /etc/dhcp/dhcpd.conf
```

Dentro de la configuración de la subred correspondiente, agregar o modificar la línea:

```
option domain-name-servers 192.168.1.1, 8.8.8.8;
```

(usando como primer valor la IP de la propia Raspberry en esa red, para que los clientes consulten primero a `dnsmasq`).

### 9. Reiniciar los servicios y la Raspberry

```bash
sudo systemctl restart dhcpd
sudo systemctl unmask hostapd
sudo systemctl enable hostapd
sudo systemctl restart hostapd
sudo reboot
```

## Explicación detallada de los comandos

- `sudo bluetoothctl`: abre la consola de control de Bluetooth del sistema, desde donde se emparejan y conectan dispositivos. `agent on` activa un "agente" que maneja los pedidos de autenticación (PIN) y `scan on` busca dispositivos cercanos.
- `sudo apt install bluez bluez-tools iptables hostapd dnsmasq -y`: `apt` es el gestor de paquetes de Debian/Raspberry Pi OS; `install` descarga e instala los programas indicados; `-y` responde "sí" automáticamente a las confirmaciones. `bluez` y `bluez-tools` son el stack de Bluetooth de Linux, `iptables` administra las reglas de firewall/NAT, `hostapd` convierte una placa WiFi en punto de acceso y `dnsmasq` es un servidor liviano de DNS (y DHCP, aunque acá lo usamos solo para DNS).
- `ip a`: muestra todas las interfaces de red del sistema y sus direcciones IP; se usa para confirmar que `bnep0` apareció correctamente.
- `sysctl -p`: vuelve a leer el archivo `/etc/sysctl.conf` y aplica los parámetros del kernel ahí definidos sin necesidad de reiniciar el equipo. Lo usamos para activar `net.ipv4.ip_forward`, que es el parámetro que le dice al kernel de Linux que puede reenviar paquetes entre interfaces de red.
- `iptables -t nat -A POSTROUTING -o bnep0 -j MASQUERADE`: `-t nat` indica que se trabaja sobre la tabla NAT; `-A POSTROUTING` agrega una regla que se aplica justo antes de que el paquete salga de la Raspberry; `-o bnep0` dice que aplica a los paquetes que salen por esa interfaz; `-j MASQUERADE` reemplaza la IP de origen del paquete por la IP pública de la Raspberry en esa interfaz, que es lo que permite que varios equipos "compartan" una sola salida a Internet.
- `iptables -A FORWARD ...`: la cadena `FORWARD` controla qué paquetes se dejan pasar de una interfaz a otra. Las reglas con `--state RELATED,ESTABLISHED` permiten las respuestas de conexiones ya iniciadas, y las otras permiten que salga tráfico nuevo desde la LAN hacia Internet.
- `netfilter-persistent save`: guarda las reglas de `iptables` actuales en disco para que se vuelvan a cargar automáticamente después de un reinicio (sin esto, las reglas se pierden al apagar la Raspberry).
- `hostapd.conf`: `interface=wlan0` indica qué placa de red va a actuar como punto de acceso; `ssid` es el nombre de la red WiFi que van a ver los demás dispositivos; `wpa=2` y `wpa_key_mgmt=WPA-PSK` configuran el tipo de seguridad (WPA2 con clave compartida); `wpa_passphrase` es la contraseña de la red.
- `dnsmasq.conf`: las líneas `interface=` indican en qué interfaces va a escuchar consultas DNS, y las líneas `server=` son los servidores DNS "de confianza" a los que dnsmasq les reenvía las consultas que no puede resolver por sí mismo (en este caso, los DNS públicos de Google).
- `option domain-name-servers ...;` en `dhcpd.conf`: le dice al cliente DHCP, junto con la IP, qué servidor(es) DNS usar.
- `systemctl restart/enable/unmask`: `restart` reinicia un servicio para que tome la configuración nueva; `enable` hace que el servicio arranque solo cuando la Raspberry se prenda; `unmask` saca una restricción que por defecto impide iniciar `hostapd` en Raspberry Pi OS (viene bloqueado porque puede entrar en conflicto con el gestor de red por defecto).

## Pruebas de funcionamiento

1. **Conexión Bluetooth activa:** con `ip a` se verificó que la interfaz `bnep0` tenía una IP asignada por el celular luego de activar el anclaje por Bluetooth.
2. **Salida a Internet desde la Raspberry:** se probó hacer ping a un servidor externo por IP:
   ```bash
   ping -c 4 8.8.8.8
   ```
   y se obtuvieron respuestas correctas, confirmando que la Raspberry tenía salida a Internet.
3. **Resolución de nombres desde la Raspberry:**
   ```bash
   ping -c 4 google.com
   ```
   al resolver correctamente el nombre y obtener respuesta, se confirmó que el DNS funcionaba.
4. **Clientes por WiFi:** se conectó una notebook a la red `Grupo#_2026`, se verificó que recibía una IP automáticamente (DHCP) y que podía navegar por Internet sin problemas, incluyendo páginas por nombre de dominio.
5. **Clientes por Ethernet:** se conectó otra PC al switch y se repitió la misma prueba, confirmando que también tenía salida a Internet y resolución de DNS correcta.

## Conclusión

Con esta entrega completamos el recorrido del proyecto: la Raspberry Pi pasó de ser simplemente un servidor dentro de una red aislada a cumplir el rol de un router hogareño completo, dando salida a Internet a toda la red del grupo a partir de una única conexión por Bluetooth. Esto nos permitió entender en la práctica conceptos que antes eran solo teóricos, como el NAT, el reenvío de paquetes y el funcionamiento del DNS, y ver cómo todos los servicios que fuimos armando entrega a entrega (DHCP, FTP, y ahora el routing con DNS) terminan funcionando juntos en un mismo equipo, tal como pasa en un router casero real.
