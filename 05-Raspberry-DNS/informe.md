# La Raspberry Pi como router casero: Internet por Bluetooth, NAT y DNS

**Materia:** Telecomunicaciones
**Trabajo integrador**
**Integrantes:** Alladio - Conejero - Corti - Ferrazzuolo - Manfredini

---

## Índice

1. [Introducción](#1-introducción)
2. [Objetivo](#2-objetivo)
3. [Marco teórico](#3-marco-teórico)
4. [Materiales y datos de la red](#4-materiales-y-datos-de-la-red)
5. [Esquema de la red](#5-esquema-de-la-red)
6. [Configuración paso a paso](#6-configuración-paso-a-paso)
   - [6.1 Conexión a Internet por Bluetooth (tethering)](#61-conexión-a-internet-por-bluetooth-tethering)
   - [6.2 Reparación del servidor DHCP](#62-reparación-del-servidor-dhcp)
   - [6.3 DHCP con dos subredes](#63-dhcp-con-dos-subredes)
   - [6.4 Reenvío de paquetes (IP forwarding)](#64-reenvío-de-paquetes-ip-forwarding)
   - [6.5 NAT con iptables](#65-nat-con-iptables)
   - [6.6 Punto de acceso WiFi con hostapd](#66-punto-de-acceso-wifi-con-hostapd)
   - [6.7 DNS con dnsmasq](#67-dns-con-dnsmasq)
   - [6.8 Persistencia: que todo sobreviva un reinicio](#68-persistencia-que-todo-sobreviva-un-reinicio)
7. [Explicación de los comandos y archivos](#7-explicación-de-los-comandos-y-archivos)
8. [Problemas encontrados y cómo se resolvieron](#8-problemas-encontrados-y-cómo-se-resolvieron)
9. [Pruebas de funcionamiento](#9-pruebas-de-funcionamiento)
10. [Conclusión](#10-conclusión)
11. [Anexo: archivos de configuración completos](#11-anexo-archivos-de-configuración-completos)

---

## 1. Introducción

Hasta la entrega anterior la Raspberry Pi del grupo funcionaba como servidor DHCP y servidor FTP dentro de la red local del grupo (`192.168.4.0/24`), pero esa red estaba aislada: no tenía salida a Internet.

En esta quinta entrega le agregamos esa función: la Raspberry Pi pasa a comportarse como un router hogareño. La conexión a Internet entra desde un celular por **Bluetooth** (anclaje a red / tethering) y la Raspberry la reparte **tanto por el cable** (interfaz `eth0`, conectada al switch) **como por WiFi** (interfaz `wlan0`, configurada como punto de acceso propio). Además se incorpora un servidor **DNS** que permite navegar por nombre de dominio, no sólo por dirección IP.

El trabajo se hizo sobre la misma Raspberry Pi de las entregas anteriores, manteniendo activo el servidor DHCP existente.

## 2. Objetivo

Configurar la Raspberry Pi para que:

- Reciba Internet desde un celular a través del perfil Bluetooth PAN (*tethering*).
- Reenvíe ese tráfico hacia la red cableada (`eth0` → switch) y hacia la red inalámbrica (`wlan0` → punto de acceso), como lo haría un router hogareño.
- Mantenga el servicio DHCP de la entrega anterior, ahora atendiendo las dos redes.
- Resuelva nombres de dominio externos (DNS), tanto para la propia Raspberry como para los clientes.
- Todo lo anterior debe quedar configurado de forma **permanente**: al reiniciar la Raspberry, la red debe volver a funcionar sola.

## 3. Marco teórico

**Bluetooth PAN (*Personal Area Network*) y BNEP:** Bluetooth permite crear redes entre dispositivos mediante el perfil PAN. Cuando un celular activa "compartir Internet por Bluetooth", se comporta como servidor **NAP** (*Network Access Point*) y la Raspberry se conecta como **PANU** (*PAN User*). El tráfico Ethernet viaja encapsulado dentro de Bluetooth usando **BNEP** (*Bluetooth Network Encapsulation Protocol*), y en Linux aparece como una interfaz de red virtual llamada `bnep0`.

**IP forwarding (reenvío de paquetes):** por defecto el kernel de Linux no deja pasar paquetes de una interfaz a otra, porque un equipo normal no es un router. Para que la Raspberry enrute hay que activar el parámetro `net.ipv4.ip_forward`, que le dice al kernel que puede recibir un paquete por una interfaz y enviarlo por otra.

**NAT (*Network Address Translation*) y MASQUERADE:** la Raspberry tiene una sola dirección IP hacia afuera (la que le da el celular en `bnep0`), pero detrás de ella hay varios equipos con direcciones privadas. El NAT reescribe la dirección de origen de los paquetes salientes para que todos "aparezcan" con la dirección de la Raspberry, y guarda la traducción para poder devolver las respuestas a cada equipo. La variante `MASQUERADE` hace NAT dinámico usando la dirección que la interfaz tenga en ese momento, algo ideal cuando la IP de salida la asigna otro equipo por DHCP.

**DNS (*Domain Name System*):** traduce nombres de dominio (`google.com`) a direcciones IP. Tener salida a Internet no alcanza: si los clientes no saben a qué servidor DNS preguntar, sólo pueden navegar escribiendo direcciones IP. La solución implementada tiene dos partes: `dnsmasq` actúa como **reenviador** (recibe las consultas de la red local y las reenvía a los DNS públicos de Google), y el servidor DHCP le informa a cada cliente que el DNS de la red es la propia Raspberry.

**Punto de acceso (*Access Point* / WAP):** `wlan0` se configura con `hostapd` para emitir su propia red inalámbrica. El servicio `hostapd` (*Host Access Point Daemon*) toma el control de la placa WiFi y la hace funcionar como AP con seguridad WPA2-PSK, en lugar de usarla como cliente de otra red.

## 4. Materiales y datos de la red

**Materiales y herramientas utilizados:**

- Raspberry Pi 3 Model B Rev 1.2 (la misma de las entregas anteriores).
- Celular Motorola Edge 50 Fusion, con datos móviles y anclaje a red por Bluetooth.
- Switch del grupo para la red cableada.
- Notebook para las pruebas como cliente de las dos redes.
- Cables Ethernet (UTP).
- Acceso SSH para administrar la Raspberry de forma remota.
- Software: `hostapd`, `dnsmasq`, `iptables`, `bluez` / `bluez-tools`, `isc-dhcp-server` (ya instalado de la entrega anterior).

**Parámetros de la implementación:**

| Elemento | Dato |
|---|---|
| Modelo de Raspberry Pi | Raspberry Pi 3 Model B Rev. 1.2 |
| Sistema operativo | Raspberry Pi OS Lite (base Debian 13 «trixie»), kernel 6.18.60 |
| Nombre del equipo | `RP-003` |
| Chip WiFi/Bluetooth | Broadcom BCM43438 (una sola radio compartida) |
| Red cableada (LAN del grupo) | `192.168.4.0/24` |
| IP de la Raspberry en el cable | `192.168.4.1/24` (fija, entrega anterior) |
| Rango DHCP del cable | `192.168.4.100` a `192.168.4.200` |
| Red inalámbrica (nueva) | `192.168.5.0/24` |
| IP de la Raspberry en el WiFi | `192.168.5.1/24` |
| Rango DHCP del WiFi | `192.168.5.100` a `192.168.5.200` |
| SSID del punto de acceso | `Grupo4_2026` |
| Seguridad del WiFi | WPA2-PSK (CCMP), canal 6 (2.4 GHz) |
| Interfaz de Internet | `bnep0` → `10.28.75.134/24`, puerta de enlace `10.28.75.30` (asignada por el celular) |
| MAC Bluetooth del celular | `00:FA:DE:A0:27:0C` |
| Servidor DNS de la red | `dnsmasq` en la Raspberry, reenviando a `8.8.8.8` y `8.8.4.4` |
| Único servicio DHCP | `isc-dhcp-server` (se mantiene el de la entrega anterior) |

## 5. Esquema de la red

```
                 INTERNET
                     |
              (datos moviles)
                     |
           +---------+---------+
           |  Celular Motorola |   anclaje a red por Bluetooth
           |  Edge 50 Fusion   |
           +---------+---------+
                     | Bluetooth (PAN / BNEP)
                     | interfaz bnep0  10.28.75.134
           +---------+-----------------------------+
           |        Raspberry Pi 3 (router)        |
           |                                       |
           |   eth0 192.168.4.1    wlan0 192.168.5.1
           |   (servidor DHCP)     (punto de acceso)
           |   NAT + IP forwarding + dnsmasq (DNS) |
           +----+--------------------------+-------+
                | cable (switch)           | WiFi  SSID: Grupo4_2026
        +-------+--------+        +--------+---------+
        | Notebook       |        | Dispositivos     |
        | 192.168.4.123  |        | 192.168.5.100... |
        +----------------+        +------------------+
```

## 6. Configuración paso a paso

### 6.1 Conexión a Internet por Bluetooth (tethering)

**1. Emparejar el celular.** El emparejamiento se hace desde la consola de Bluetooth:

```bash
sudo bluetoothctl
```

Dentro de la consola:

```
agent on
default-agent
scan on
pair 00:FA:DE:A0:27:0C
trust 00:FA:DE:A0:27:0C
connect 00:FA:DE:A0:27:0C
```

El `trust` es importante: marca al celular como dispositivo de confianza para que la Raspberry pueda reconectarse sin pedir autorización cada vez.

**2. Activar el anclaje en el celular.** En Android: *Ajustes → Conexiones → Zona Wi-Fi portátil y anclaje → Anclaje a red por Bluetooth*.

**3. Verificar que aparece la interfaz.** Cuando el celular ofrece el servicio, Linux crea una interfaz nueva:

```bash
ip -br a
```

```
bnep0            UNKNOWN        10.28.75.134/24
```

**4. Dejar la conexión automática y con prioridad.** La conexión de Bluetooth la administra Network Manager, que ya había detectado el celular (`motorola edge 50 fusion Network`). Se ajustó para que se conecte sola y para que su ruta por defecto tenga prioridad sobre cualquier otra interfaz:

```bash
nmcli connection modify "motorola edge 50 fusion Network" \
  connection.autoconnect yes \
  ipv4.route-metric 100 \
  ipv4.ignore-auto-dns yes \
  ipv4.dns "8.8.8.8 8.8.4.4"
```

`route-metric 100` hace que la ruta por defecto que se crea a través de `bnep0` tenga menor métrica (y por lo tanto prioridad) que las demás. Con `ignore-auto-dns` se ignora el DNS que propone el celular y se usan siempre los DNS públicos.

### 6.2 Reparación del servidor DHCP

El servidor DHCP de la entrega anterior **no arrancaba**. El registro del servicio mostraba:

```
No subnet declaration for eth0 (no IPv4 addresses).
Not configured to listen on any interfaces!
```

La causa era una carrera en el arranque: `isc-dhcp-server` intentaba iniciarse **antes** de que Network Manager le asignara la dirección IP a `eth0`, y al no encontrar ninguna interfaz con IP conocida se negaba a arrancar.

La solución fue hacer que el servicio espere a que la red esté realmente disponible, mediante un archivo de extensión (*drop-in*) en `/etc/systemd/system/isc-dhcp-server.service.d/10-wait-network.conf`:

```ini
[Unit]
After=network-online.target NetworkManager-wait-online.service wlan0-ap-ip.service
Wants=network-online.target wlan0-ap-ip.service

[Service]
Restart=on-failure
RestartSec=10
```

`After=` define el orden (esperar a la red), `Wants=` hace que se intente levantar también esos servicios, y `Restart=on-failure` hace que si el servicio falla se reintente a los 10 segundos en lugar de quedar caído. Después:

```bash
sudo systemctl daemon-reload
sudo systemctl restart isc-dhcp-server
```

### 6.3 DHCP con dos subredes

Se mantiene `isc-dhcp-server` como único servidor DHCP (no se usa el DHCP de `dnsmasq` para no tener dos servidores compitiendo). El archivo `/etc/dhcp/dhcpd.conf` quedó declarando las dos subredes: la del cable y la del WiFi.

```conf
default-lease-time 600;
max-lease-time 7200;
authoritative;

# ---- Red cableada: eth0 -> switch (192.168.4.0/24) ----
subnet 192.168.4.0 netmask 255.255.255.0 {
    range 192.168.4.100 192.168.4.200;
    option routers 192.168.4.1;
    option subnet-mask 255.255.255.0;
    option broadcast-address 192.168.4.255;
    option domain-name-servers 192.168.4.1, 8.8.8.8;
}

# ---- Red WiFi: wlan0 -> punto de acceso (192.168.5.0/24) ----
subnet 192.168.5.0 netmask 255.255.255.0 {
    range 192.168.5.100 192.168.5.200;
    option routers 192.168.5.1;
    option subnet-mask 255.255.255.0;
    option broadcast-address 192.168.5.255;
    option domain-name-servers 192.168.5.1, 8.8.8.8;
}
```

El punto clave respecto de la entrega anterior es `option domain-name-servers`: ahora el primer DNS que se reparte es **la propia Raspberry** en esa red (`192.168.4.1` o `192.168.5.1`), que es quien reenvía las consultas a Internet. Así el DNS queda siempre correctamente indicado a los clientes sin depender de que el celular les dé un DNS válido.

También se indicó al servicio que atienda las dos interfaces, en `/etc/default/isc-dhcp-server`:

```conf
INTERFACESv4="eth0 wlan0"
INTERFACESv6=""
```

**Por qué dos subredes y no una sola:** en un router hogareño el cable y el WiFi suelen estar puenteados (una sola red). Acá se optó por mantener dos subredes enrutadas por la Raspberry. El motivo es técnico: el controlador `brcmfmac` de la placa WiFi de la Raspberry Pi 3 no soporta bien el modo de 4 direcciones que necesita un puente (*bridge*) con una interfaz inalámbrica, y el puente no reenvía tráfico de forma confiable. Enrutando entre dos subredes todo el tráfico pasa por el kernel de la Raspberry y el NAT funciona sin depender del driver.

### 6.4 Reenvío de paquetes (IP forwarding)

En este sistema el reenvío ya venía activado desde un archivo de la propia distribución (`/etc/sysctl.d/98-rpi.conf`), y se verifica así:

```bash
cat /proc/sys/net/ipv4/ip_forward
# 1
```

De todas formas, el script de NAT que se describe a continuación lo vuelve a activar explícitamente, para que la configuración no dependa de un archivo externo:

```bash
echo 1 > /proc/sys/net/ipv4/ip_forward
```

### 6.5 NAT con iptables

Se creó el script `/usr/local/sbin/router-nat.sh`, que aplica todas las reglas de enrutamiento. Es **idempotente**: antes de agregar cada regla borra la anterior, así se puede ejecutar muchas veces sin duplicarlas.

```bash
#!/bin/bash
set -e
WAN=bnep0

# Limpiamos reglas viejas nuestras
iptables -t nat -D POSTROUTING -o "$WAN" -j MASQUERADE 2>/dev/null || true
iptables -D FORWARD -i "$WAN" -o eth0 -m state --state RELATED,ESTABLISHED -j ACCEPT 2>/dev/null || true
iptables -D FORWARD -i eth0 -o "$WAN" -j ACCEPT 2>/dev/null || true
iptables -D FORWARD -i "$WAN" -o wlan0 -m state --state RELATED,ESTABLISHED -j ACCEPT 2>/dev/null || true
iptables -D FORWARD -i wlan0 -o "$WAN" -j ACCEPT 2>/dev/null || true
iptables -t mangle -D FORWARD -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu 2>/dev/null || true

# Reenvio de paquetes en el kernel
echo 1 > /proc/sys/net/ipv4/ip_forward

# NAT de salida: lo que sale hacia el celular se enmascara con nuestra IP
iptables -t nat -A POSTROUTING -o "$WAN" -j MASQUERADE

# Permitir el trafico entre las redes locales y la salida a Internet
iptables -A FORWARD -i eth0  -o "$WAN" -j ACCEPT
iptables -A FORWARD -i "$WAN" -o eth0  -m state --state RELATED,ESTABLISHED -j ACCEPT
iptables -A FORWARD -i wlan0 -o "$WAN" -j ACCEPT
iptables -A FORWARD -i "$WAN" -o wlan0 -m state --state RELATED,ESTABLISHED -j ACCEPT

# El Bluetooth tiene MTU chico: ajustamos el MSS de TCP para que no se corte
iptables -t mangle -A FORWARD -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu
```

Reglas resultantes:

```
-A POSTROUTING -o bnep0 -j MASQUERADE
-A FORWARD -i eth0  -o bnep0 -j ACCEPT
-A FORWARD -i bnep0 -o eth0  -m state --state RELATED,ESTABLISHED -j ACCEPT
-A FORWARD -i wlan0 -o bnep0 -j ACCEPT
-A FORWARD -i bnep0 -o wlan0 -m state --state RELATED,ESTABLISHED -j ACCEPT
-A FORWARD -p tcp -m tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu
```

La regla de `TCPMSS --clamp-mss-to-pmtu` no estaba en el plan original y resultó necesaria: los enlaces Bluetooth tienen una MTU más chica y poco estable que Ethernet, y un paquete TCP grande puede fragmentarse o perderse y colgar la conexión. Esta regla hace que la Raspberry ajuste el tamaño máximo de segmento anunciado a lo que realmente soporta el enlace.

### 6.6 Punto de acceso WiFi con hostapd

**1. Instalación y desbloqueo.** `hostapd` viene instalado pero **enmascarado** en Raspberry Pi OS, porque por defecto puede entrar en conflicto con el gestor de red:

```bash
sudo systemctl unmask hostapd
sudo systemctl enable hostapd
```

**2. Configuración.** Archivo `/etc/hostapd/hostapd.conf`:

```conf
interface=wlan0
driver=nl80211
ssid=Grupo4_2026
country_code=AR
hw_mode=g
channel=6
ieee80211n=1
wmm_enabled=1
macaddr_acl=0
auth_algs=1
ignore_broadcast_ssid=0
wpa=2
wpa_passphrase=accfm2026
wpa_key_mgmt=WPA-PSK
wpa_pairwise=CCMP
rsn_pairwise=CCMP
ctrl_interface=/var/run/hostapd
ctrl_interface_group=0
```

**3. Indicar el archivo de configuración.** En `/etc/default/hostapd`:

```conf
DAEMON_CONF="/etc/hostapd/hostapd.conf"
```

**4. Sacar `wlan0` de Network Manager.** Si Network Manager sigue administrando `wlan0`, intenta conectarse a la red de la facultad y pelea con `hostapd` por el control de la placa. Se lo marca como no administrado en `/etc/NetworkManager/conf.d/99-unmanaged-wlan0.conf`:

```conf
[keyfile]
unmanaged-devices=interface-name:wlan0
```

**5. Darle a `wlan0` la dirección IP del punto de acceso.** Como Network Manager ya no la maneja, se asigna la IP con un servicio propio de systemd (`wlan0-ap-ip.service`) que ejecuta:

```bash
#!/bin/bash
set -e
ip link set wlan0 down
ip addr flush dev wlan0
ip addr add 192.168.5.1/24 brd 192.168.5.255 dev wlan0
ip link set wlan0 up
```

Y para garantizar el orden, `hostapd` arranca **después** de que `wlan0` tenga su IP, mediante un drop-in en `/etc/systemd/system/hostapd.service.d/10-after-wlan0-ip.conf`:

```ini
[Unit]
After=wlan0-ap-ip.service
Wants=wlan0-ap-ip.service
```

### 6.7 DNS con dnsmasq

Se configura `dnsmasq` como reenviador de DNS, escuchando en las dos redes de la Raspberry. Archivo `/etc/dnsmasq.d/router-tp5.conf`:

```conf
interface=eth0
interface=wlan0
bind-dynamic
no-resolv
server=8.8.8.8
server=8.8.4.4
cache-size=1000
domain-needed
bogus-priv
```

- `interface=` limita las respuestas a las redes propias (no queda abierto hacia afuera).
- `bind-dynamic` hace que `dnsmasq` escuche en las direcciones de esas interfaces *a medida que aparecen*, en lugar de exigirlas presentes al arrancar. Esto evita el mismo problema de carrera que tenía el DHCP.
- `no-resolv` hace que no lea `/etc/resolv.conf`, y los `server=` fijan a quién preguntar. Así el DNS de los clientes **no depende** del DNS que el celular entregue por Bluetooth.
- `domain-needed` y `bogus-priv` evitan reenviar consultas de nombres locales o inválidos.

Después de aplicar los cambios, la verificación de puertos muestra a `dnsmasq` atendiendo en las dos redes:

```
UNCONN  0  0  192.168.4.1:53  0.0.0.0:*   users:(("dnsmasq",...))
UNCONN  0  0  192.168.5.1:53  0.0.0.0:*   users:(("dnsmasq",...))
```

### 6.8 Persistencia: que todo sobreviva un reinicio

En lugar de usar `iptables-persistent` (que guarda reglas pero no resuelve el orden de arranque), se creó un servicio propio que vuelve a aplicar el NAT cada vez que arranca la Raspberry. El archivo `/etc/systemd/system/router-nat.service`:

```ini
[Unit]
Description=TP5 - NAT y forwarding de la Raspberry router
After=network.target
Wants=network.target

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/local/sbin/router-nat.sh

[Install]
WantedBy=multi-user.target
```

Al final, los servicios que quedaron habilitados para arrancar solos son:

| Servicio | Función |
|---|---|
| `bluetooth` | Stack de Bluetooth (lo maneja Network Manager para el tethering) |
| `NetworkManager` | Maneja `eth0` (IP fija) y la conexión Bluetooth `bnep0` |
| `wlan0-ap-ip` | Asigna `192.168.5.1/24` a `wlan0` |
| `wlan0-nopowersave` | Apaga el ahorro de energía del WiFi (ver problema 4) |
| `hostapd` | Emite el punto de acceso `Grupo4_2026` |
| `isc-dhcp-server` | Reparte IP en las dos redes |
| `dnsmasq` | Resuelve nombres para las dos redes |
| `router-nat` | Activa `ip_forward` y las reglas de NAT/forwarding |

## 7. Explicación de los comandos y archivos

- `bluetoothctl`: consola de control de Bluetooth. `agent on` y `default-agent` activan el agente que maneja la autenticación; `scan on` busca dispositivos cercanos; `pair` empareja; `trust` marca el dispositivo como de confianza; `connect` establece la conexión.
- `nmcli connection modify ... ipv4.route-metric 100`: define la "prioridad" de la ruta por defecto. Menor métrica = más prioridad. Se usa para que el tráfico de Internet salga por `bnep0` y no por otra interfaz.
- `ip -br a`: muestra todas las interfaces con su estado y su dirección IP, en formato compacto (`-br` = *brief*). Sirve para confirmar que `bnep0` apareció con la IP que le dio el celular.
- `isc-dhcp-server` + `dhcpd.conf`: el servidor DHCP atiende una `subnet` por cada red declarada. `option routers` le dice al cliente cuál es su puerta de enlace, y `option domain-name-servers` qué DNS debe usar. `authoritative` indica que este servidor es la autoridad de la red y puede negar pedidos de IP inválidas.
- `/etc/default/isc-dhcp-server` (`INTERFACESv4`): lista de interfaces en las que el servidor DHCP debe atender.
- Drop-in de systemd (`.service.d/*.conf`): archivo que **agrega o modifica** opciones de una unidad sin tocar el archivo original del paquete. `After=` ordena, `Wants=` agrega dependencias no obligatorias, `Restart=on-failure` reintenta si falla.
- `echo 1 > /proc/sys/net/ipv4/ip_forward`: activa el reenvío de paquetes en el kernel. `1` = habilitado. Sin esto la Raspberry recibe el paquete pero no lo reenvía, y la red queda sin salida a Internet.
- `iptables -t nat -A POSTROUTING -o bnep0 -j MASQUERADE`: `-t nat` trabaja sobre la tabla de traducción de direcciones; `-A POSTROUTING` agrega la regla en el momento justo antes de que el paquete salga del equipo; `-o bnep0` limita la regla a lo que sale por esa interfaz; `-j MASQUERADE` reemplaza la IP de origen por la IP que la Raspberry tenga en esa interfaz. Así todos los equipos de la red local comparten una sola salida a Internet.
- `iptables -A FORWARD ...`: la cadena `FORWARD` decide qué paquetes se dejan pasar **entre** interfaces. Las reglas con `--state RELATED,ESTABLISHED` permiten las **respuestas** de conexiones ya iniciadas, y las reglas sin estado permiten que salga tráfico nuevo desde la red local hacia Internet.
- `iptables -t mangle -A FORWARD -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu`: sobre los paquetes TCP que abren conexión, ajusta el campo MSS para que no supere el tamaño que realmente soporta el enlace de salida. Evita que se cuelguen las páginas por paquetes demasiado grandes para el Bluetooth.
- `hostapd.conf`: `interface` indica qué placa funciona como punto de acceso; `ssid` es el nombre de la red; `hw_mode=g` y `channel=6` fijan la banda de 2,4 GHz y el canal; `wpa=2` con `wpa_key_mgmt=WPA-PSK` y `rsn_pairwise=CCMP` configuran WPA2 con clave compartida y cifrado AES; `country_code` permite que el driver aplique correctamente los límites de potencia y canales; `ctrl_interface` habilita la consola `hostapd_cli` para consultar el estado del AP.
- `nmcli device` / `unmanaged-devices`: indican qué interfaces administra (y no administra) Network Manager.
- `dnsmasq.conf`: `interface=` acota las interfaces donde escucha; `server=` fija los DNS de confianza a los que reenvía lo que no puede resolver por sí mismo; `bind-dynamic` lo hace tolerante al orden en que aparecen las interfaces; `no-resolv` evita depender de `/etc/resolv.conf`.
- `systemctl unmask / enable / restart`: `unmask` quita el bloqueo que impide arrancar un servicio; `enable` hace que arranque solo con el equipo; `restart` lo reinicia para aplicar la configuración nueva.
- `hostapd_cli status` y `hostapd_cli all_sta`: consultan el estado del punto de acceso y la lista de clientes conectados, con la cantidad de bytes transmitidos y recibidos por cliente. Fue la herramienta que usamos para verificar la prueba de WiFi.

## 8. Problemas encontrados y cómo se resolvieron

Esta sección documenta los problemas reales que aparecieron, porque resultaron la parte más formativa del trabajo.

### Problema 1: el servidor DHCP no arrancaba

**Síntoma:** `isc-dhcp-server` quedaba en estado `failed` y ningún equipo de la red cableada recibía IP.

**Causa:** la consola del servicio mostraba `No subnet declaration for eth0 (no IPv4 addresses)`. El servicio arrancaba antes de que Network Manager le asignara la dirección `192.168.4.1` a `eth0`, y al no ver ninguna interfaz con IP conocida se negaba a iniciar.

**Solución:** el drop-in `10-wait-network.conf` que hace esperar al servicio a `network-online.target` y `NetworkManager-wait-online.service`, más `Restart=on-failure` para que reintente si falla.

### Problema 2: dos gestores peleando por la placa WiFi

**Síntoma:** `hostapd` no arrancaba (aparecía enmascarado), y aunque se desbloqueara, Network Manager seguía intentando conectarse a la red de la facultad con `wlan0`.

**Solución:** `systemctl unmask hostapd`, marcar `wlan0` como interfaz no administrada por Network Manager, y darle la IP del punto de acceso con un servicio propio que se ejecuta antes que `hostapd`.

### Problema 3: la contraseña del WiFi era demasiado corta

**Síntoma:** el enunciado indicaba la contraseña `accfm`, y `hostapd` no arrancaba.

**Causa:** el estándar WPA2-PSK exige contraseñas de **entre 8 y 63 caracteres**. Con 5 caracteres `hostapd` rechaza la configuración.

**Solución:** se definió la contraseña `accfm2026` (8 caracteres, manteniendo la base original).

### Problema 4: la interfaz `bnep0` se caía sola (el problema principal)

**Síntoma:** el tethering funcionaba un rato y después se cortaba. `bnep0` desaparecía, la Raspberry quedaba sin ruta por defecto (`Network is unreachable`) y en la consola se veía el ciclo:

```
bluetoothd: bnep0 connected
bluetoothd: bnep0 disconnected
bluetoothd: bnep0 connected
bluetoothd: bnep0 disconnected
bluetoothd: profiles/network/bnep.c:bnep_if_up() bnep: Could not bring up bnep0: No such device(19)
```

**Diagnóstico:** el registro del kernel (`dmesg`) dio la pista decisiva:

```
bluetooth hci0:12 bnep0: NETDEV WATCHDOG: CPU: 1: transmit queue 0 timed out 2100 ms
brcmfmac: brcmf_cfg80211_set_power_mgmt: power save enabled
```

*NETDEV WATCHDOG: transmit queue timed out* significa que el kernel intentó enviar paquetes por `bnep0` y el enlace nunca los entregó: la cola de transmisión se cuelga. La causa de fondo es que la **Raspberry Pi 3 tiene una sola radio para WiFi y Bluetooth** (chip BCM43438): los dos servicios comparten el mismo hardware y se turnan el aire. Con el **ahorro de energía del WiFi activado**, la radio "se duerme" para ahorrar energía y deja al Bluetooth sin tiempo de transmisión, hasta que el enlace se cuelga y el driver da de baja la interfaz.

**Solución:** apagar el ahorro de energía de la interfaz inalámbrica:

```bash
sudo iw dev wlan0 set power_save off
```

Y hacerlo permanente con el servicio `wlan0-nopowersave.service`, que lo aplica cada vez que arranca el punto de acceso. Verificación:

```
$ iw dev wlan0 get power_save
Power save: off
```

Con esto el enlace de Bluetooth dejó de caerse y la conexión se mantuvo estable durante el resto de las pruebas.

### Problema 5: el celular no puede ser cliente del WiFi y salida a Internet a la vez

**Síntoma:** al conectarse el celular a la red `Grupo4_2026`, el tethering dejaba de funcionar inmediatamente, con el error:

```
Failed to connect: org.bluez.Error.Failed br-connection-profile-unavailable
```

y el registro de Network Manager: `state change: ip-config -> failed (reason 'bluetooth-failed')`.

**Causa:** `br-connection-profile-unavailable` significa que el celular dejó de ofrecer el servicio de anclaje. Cuando el celular se conecta a la red WiFi de la Raspberry, Android pasa a usar el WiFi como su vía de datos y ya no tiene datos móviles que compartir por Bluetooth, así que apaga el perfil NAP. Además se producía un **bucle**: el tráfico del celular salía por el punto de acceso de la Raspberry, que lo mandaba de vuelta al celular por Bluetooth, que lo reenviaba otra vez al punto de acceso.

**Solución:** el celular se usa **sólo como salida a Internet** (datos móviles + anclaje por Bluetooth, sin conectarse a ninguna red WiFi). Los clientes de la red inalámbrica son **otros dispositivos** (notebook, tablet u otro celular). Si en algún momento el celular se conecta al WiFi de la Raspberry, hay que desconectarlo y volver a activar el anclaje por Bluetooth.

### Problema 6: el puente entre cable y WiFi no era viable

**Alternativa descartada:** replicar exactamente un router hogareño uniendo `eth0` y `wlan0` en un puente (*bridge*) con una única red.

**Motivo del descarte:** el controlador `brcmfmac` de la Raspberry Pi 3 no implementa correctamente el modo de 4 direcciones que necesita un puente con una interfaz inalámbrica en modo AP, así que el puente no reenvía el tráfico de los clientes WiFi. Se optó por la solución estándar en Linux: **dos subredes enrutadas** por la Raspberry (`192.168.4.0/24` por cable y `192.168.5.0/24` por WiFi), con NAT hacia `bnep0`.

### Problema 7: la salida por Bluetooth es lenta

**Observación:** la navegación a través del enlace Bluetooth es notoriamente lenta (del orden de 1 a 2 Mbps, con latencias medidas entre 80 y 640 ms).

**Aclaración:** no es un error de configuración, es la limitación física del medio. Bluetooth PAN comparte una radio de bajo consumo y está pensado para tráfico liviano, muy lejos del ancho de banda de un router conectado a fibra. Todas las pruebas de conectividad, resolución de DNS y reenvío de paquetes resultaron correctas; lo único limitado es la velocidad. También hay que tener en cuenta que, al ser un router real, **todo el tráfico de los equipos de la red local sale por los datos móviles del celular**.

## 9. Pruebas de funcionamiento

Todas las pruebas se hicieron con la Raspberry en funcionamiento y se registraron las salidas reales de los comandos.

**1. Interfaz de Internet por Bluetooth activa**

```bash
$ ip -br a
eth0    UP    192.168.4.1/24
wlan0   UP    192.168.5.1/24
bnep0   UNKNOWN  10.28.75.134/24

$ ip r
default via 10.28.75.30 dev bnep0 proto dhcp src 10.28.75.134 metric 100
192.168.4.0/24 dev eth0 proto kernel scope link src 192.168.4.1 metric 100
192.168.5.0/24 dev wlan0 proto kernel scope link src 192.168.5.1
```

La ruta por defecto sale por `bnep0`, es decir que la salida a Internet es la del celular.

**2. Salida a Internet desde la Raspberry**

```bash
$ ping -c 3 -I bnep0 8.8.8.8
3 packets transmitted, 3 received, 0% packet loss
rtt min/avg/max = 83.9 / 311.2 / 637.2 ms
```

**3. Punto de acceso funcionando**

```bash
$ iw dev wlan0 info
        ssid Grupo4_2026
        type AP
        channel 6 (2437 MHz), width: 20 MHz

$ iw dev wlan0 get power_save
Power save: off

$ hostapd_cli status
state=ENABLED
num_sta[0]=1
```

**4. Cliente por WiFi**

Se conectó un cliente a la red `Grupo4_2026`. Se asoció correctamente con WPA2:

```
wlan0: STA 2a:15:23:bf:10:a4 IEEE 802.11: associated
wlan0: STA 2a:15:23:bf:10:a4 WPA: pairwise key handshake completed (RSN)
```

```bash
$ hostapd_cli all_sta
2a:15:23:bf:10:a4
flags=[AUTH][ASSOC][AUTHORIZED]
rx_bytes=2911857
tx_bytes=514763
```

Recibió dirección IP automáticamente por DHCP:

```
lease 192.168.5.100 { ... }        # /var/lib/dhcp/dhcpd.leases
192.168.5.100 lladdr 2a:15:23:bf:10:a4
```

Y el tráfico efectivamente salió a Internet y volvió (contadores de las reglas de reenvío):

```
wlan0 -> bnep0 : 1704 paquetes,  562 KB
bnep0 -> wlan0 : 1215 paquetes,  633 KB
```

**5. Cliente por cable**

La notebook conectada al switch recibió `192.168.4.123` por DHCP. Se forzó el ping para que saliera por la interfaz del cable:

```bash
C:\> ping -n 12 -S 192.168.4.123 8.8.8.8
Paquetes: enviados = 12, recibidos = 12, perdidos = 0 (0% perdidos)
Minimo = 62ms, Maximo = 178ms, Media = 95ms
```

El contador de la regla `eth0 -> bnep0` subió de 110 a 125 paquetes durante la prueba, confirmando que esos paquetes se enrutaron y enmascararon hacia el celular.

**6. Resolución de nombres (DNS)**

```bash
$ nslookup google.com 192.168.4.1
Nombre:  google.com
Addresses:  142.251.134.206
            2800:3f0:4002:814::200e
```

El cliente le preguntó a la Raspberry (no a un DNS externo) y obtuvo la dirección IP correcta.

**7. Reglas de NAT activas**

```bash
$ iptables -t nat -L POSTROUTING -v -n
 333  82243  MASQUERADE  all  --  *  bnep0  0.0.0.0/0  0.0.0.0/0
```

**8. Prueba de reinicio (persistencia)**

Se reinició la Raspberry y, sin intervención manual, todo volvió a funcionar:

```bash
$ uptime
 10:32:17 up 0 min, 1 user, load average: 0.66, 0.22, 0.08

$ ip -br a
eth0   192.168.4.1/24
wlan0  192.168.5.1/24
bnep0  10.28.75.134/24

$ systemctl is-active hostapd wlan0-ap-ip wlan0-nopowersave \
                       isc-dhcp-server dnsmasq router-nat bluetooth
active   (todos)
```

El punto de acceso se volvió a emitir, el celular volvió a conectarse por Bluetooth solo, el DHCP y el DNS quedaron atendiendo las dos redes, el NAT se reaplicó, y hubo Internet y resolución de nombres inmediatamente después del arranque.

**9. Navegación desde los clientes**

Se navegó desde los dispositivos conectados a `Grupo4_2026` y desde la notebook por cable. Las páginas cargan correctamente, incluyendo las que se piden por nombre de dominio. La velocidad es baja, como se explicó en el problema 7, pero funcional.

### Resumen de las pruebas

| Prueba | Resultado |
|---|---|
| `bnep0` con IP asignada por el celular | Correcto (`10.28.75.134/24`) |
| Salida a Internet desde la Raspberry | Correcto (3/3 paquetes) |
| Punto de acceso `Grupo4_2026` emitiendo | Correcto (canal 6, WPA2) |
| Cliente WiFi asociado con WPA2 | Correcto (handshake completado) |
| Cliente WiFi recibe IP por DHCP | Correcto (`192.168.5.100`) |
| Tráfico del cliente WiFi hacia Internet | Correcto (562 KB salida / 633 KB respuesta) |
| Cliente por cable recibe IP por DHCP | Correcto (`192.168.4.123`) |
| Tráfico del cliente por cable hacia Internet | Correcto (12/12 paquetes, 0% de pérdida) |
| DNS resolviendo nombres externos | Correcto (`google.com` → `142.251.134.206`) |
| Reglas de NAT aplicadas | Correcto (`MASQUERADE` por `bnep0`) |
| Servicios tras reiniciar la Raspberry | Correcto (todo arranca solo) |
| Velocidad de navegación | Limitada por el Bluetooth (~1-2 Mbps) |

## 10. Conclusión

Con esta entrega la Raspberry Pi dejó de ser un servidor dentro de una red aislada y pasó a funcionar como un router hogareño completo: recibe Internet por Bluetooth desde un celular y lo reparte a las dos redes del grupo, la cableada y la inalámbrica, mientras sigue atendiendo el DHCP y el DNS.

En el camino se trabajaron conceptos que antes eran sólo teóricos y que acá se vieron aparecer en problemas concretos: el reenvío de paquetes del kernel, el NAT con `MASQUERADE` para que varios equipos compartan una sola salida, el papel del DNS y su relación con el DHCP, el funcionamiento de un punto de acceso con WPA2 y la administración de servicios en systemd.

El aporte más importante del trabajo fue entender una limitación del hardware: la Raspberry Pi 3 tiene **una sola radio** compartida entre WiFi y Bluetooth. Eso obligó a diagnosticar por qué se caía la interfaz `bnep0` (la cola de transmisión de Bluetooth se colgaba por el ahorro de energía del WiFi) y a apagar ese ahorro de energía para poder tener el punto de acceso y el tethering funcionando al mismo tiempo. También fue clave comprender que un mismo celular no puede ser a la vez cliente de nuestra red inalámbrica y proveedor de Internet, porque Android prioriza el WiFi y deja de compartir los datos móviles.

Por último, se descartó la idea de puentear el cable y el WiFi en una sola red, como hace un router comercial, porque el controlador inalámbrico de la Raspberry Pi 3 no lo soporta bien; se resolvió enrutando entre dos subredes, que es una solución igualmente válida y más transparente para entender cómo viaja cada paquete.

En conclusión, la Raspberry Pi quedó funcionando como router con salida a Internet por Bluetooth, con reenvío de tráfico hacia el cable y el WiFi, con DHCP en las dos redes y con resolución de nombres de dominio, de forma automática y permanente ante reinicios.

## 11. Anexo: archivos de configuración completos

### `/etc/hostapd/hostapd.conf`

```conf
interface=wlan0
driver=nl80211
ssid=Grupo4_2026
country_code=AR
hw_mode=g
channel=6
ieee80211n=1
wmm_enabled=1
macaddr_acl=0
auth_algs=1
ignore_broadcast_ssid=0
wpa=2
wpa_passphrase=accfm2026
wpa_key_mgmt=WPA-PSK
wpa_pairwise=CCMP
rsn_pairwise=CCMP
ctrl_interface=/var/run/hostapd
ctrl_interface_group=0
```

### `/etc/default/hostapd`

```conf
DAEMON_CONF="/etc/hostapd/hostapd.conf"
```

### `/etc/dhcp/dhcpd.conf`

```conf
default-lease-time 600;
max-lease-time 7200;
authoritative;

subnet 192.168.4.0 netmask 255.255.255.0 {
    range 192.168.4.100 192.168.4.200;
    option routers 192.168.4.1;
    option subnet-mask 255.255.255.0;
    option broadcast-address 192.168.4.255;
    option domain-name-servers 192.168.4.1, 8.8.8.8;
}

subnet 192.168.5.0 netmask 255.255.255.0 {
    range 192.168.5.100 192.168.5.200;
    option routers 192.168.5.1;
    option subnet-mask 255.255.255.0;
    option broadcast-address 192.168.5.255;
    option domain-name-servers 192.168.5.1, 8.8.8.8;
}
```

### `/etc/default/isc-dhcp-server`

```conf
INTERFACESv4="eth0 wlan0"
INTERFACESv6=""
```

### `/etc/dnsmasq.d/router-tp5.conf`

```conf
interface=eth0
interface=wlan0
bind-dynamic
no-resolv
server=8.8.8.8
server=8.8.4.4
cache-size=1000
domain-needed
bogus-priv
```

### `/usr/local/sbin/router-nat.sh`

```bash
#!/bin/bash
# Reglas de NAT del TP5: lo que sale hacia el celular por bnep0 se enmascara
# con la IP de la Raspberry, y se permite el paso entre las redes locales y bnep0.
set -e
WAN=bnep0

# Limpiamos reglas viejas nuestras (asi se puede correr muchas veces)
iptables -t nat -D POSTROUTING -o "$WAN" -j MASQUERADE 2>/dev/null || true
iptables -D FORWARD -i "$WAN" -o eth0 -m state --state RELATED,ESTABLISHED -j ACCEPT 2>/dev/null || true
iptables -D FORWARD -i eth0 -o "$WAN" -j ACCEPT 2>/dev/null || true
iptables -D FORWARD -i "$WAN" -o wlan0 -m state --state RELATED,ESTABLISHED -j ACCEPT 2>/dev/null || true
iptables -D FORWARD -i wlan0 -o "$WAN" -j ACCEPT 2>/dev/null || true
iptables -t mangle -D FORWARD -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu 2>/dev/null || true

# Reenvio de paquetes en el kernel
echo 1 > /proc/sys/net/ipv4/ip_forward

# NAT de salida
iptables -t nat -A POSTROUTING -o "$WAN" -j MASQUERADE

# Permitir el trafico entre la LAN y la salida a internet
iptables -A FORWARD -i eth0  -o "$WAN" -j ACCEPT
iptables -A FORWARD -i "$WAN" -o eth0  -m state --state RELATED,ESTABLISHED -j ACCEPT
iptables -A FORWARD -i wlan0 -o "$WAN" -j ACCEPT
iptables -A FORWARD -i "$WAN" -o wlan0 -m state --state RELATED,ESTABLISHED -j ACCEPT

# El Bluetooth tiene MTU chico: ajustamos el MSS de TCP para que no se corte
iptables -t mangle -A FORWARD -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu
```

### `/etc/systemd/system/router-nat.service`

```ini
[Unit]
Description=TP5 - NAT y forwarding de la Raspberry router
After=network.target
Wants=network.target

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/local/sbin/router-nat.sh

[Install]
WantedBy=multi-user.target
```

### `/usr/local/sbin/wlan0-ap-ip.sh`

```bash
#!/bin/bash
# Le damos a wlan0 la IP fija del punto de acceso (red WiFi 192.168.5.0/24)
set -e
ip link set wlan0 down
ip addr flush dev wlan0
ip addr add 192.168.5.1/24 brd 192.168.5.255 dev wlan0
ip link set wlan0 up
```

### `/usr/local/sbin/wlan0-nopowersave.sh`

```bash
#!/bin/bash
# El ahorro de energia del WiFi hace que la radio compartida (WiFi+BT)
# se duerma y se cuelgue el tethering por Bluetooth. Lo apagamos.
/sbin/iw dev wlan0 set power_save off
```

### `/etc/NetworkManager/conf.d/99-unmanaged-wlan0.conf`

```conf
# wlan0 la maneja hostapd (punto de acceso), no NetworkManager
[keyfile]
unmanaged-devices=interface-name:wlan0
```

### `/etc/systemd/system/isc-dhcp-server.service.d/10-wait-network.conf`

```ini
# dhcpd fallaba al arrancar porque eth0 todavia no tenia IP asignada
# por NetworkManager. Lo hacemos esperar a que la red este lista.
[Unit]
After=network-online.target NetworkManager-wait-online.service wlan0-ap-ip.service
Wants=network-online.target wlan0-ap-ip.service

[Service]
Restart=on-failure
RestartSec=10
```

### `/etc/systemd/system/hostapd.service.d/10-after-wlan0-ip.conf`

```ini
# hostapd arranca despues de que wlan0 tenga su IP fija
[Unit]
After=wlan0-ap-ip.service
Wants=wlan0-ap-ip.service
```

### Perfil de Network Manager para el tethering

```bash
nmcli connection modify "motorola edge 50 fusion Network" \
  connection.autoconnect yes \
  ipv4.route-metric 100 \
  ipv4.ignore-auto-dns yes \
  ipv4.dns "8.8.8.8 8.8.4.4"
```

### Script de vuelta atrás (por si hay que devolver `wlan0` a cliente WiFi)

```bash
#!/bin/bash
# Deshace el punto de acceso y vuelve a dejar wlan0 como cliente del lab.
systemctl stop hostapd
systemctl disable hostapd
systemctl stop wlan0-ap-ip.service
rm -f /etc/NetworkManager/conf.d/99-unmanaged-wlan0.conf
systemctl reload NetworkManager
sleep 3
nmcli device set wlan0 managed yes
sleep 3
nmcli connection up PROGRAMACION-LAB2
ip -br a
```
