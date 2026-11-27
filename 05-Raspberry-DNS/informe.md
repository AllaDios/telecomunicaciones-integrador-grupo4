# La Raspberry Pi como router: Internet por Bluetooth, NAT y DNS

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
   - [6.2 Servidor DHCP para la red cableada](#62-servidor-dhcp-para-la-red-cableada)
   - [6.3 Reenvío de paquetes (IP forwarding)](#63-reenvío-de-paquetes-ip-forwarding)
   - [6.4 NAT con iptables](#64-nat-con-iptables)
   - [6.5 DNS con dnsmasq](#65-dns-con-dnsmasq)
   - [6.6 Arranque automático](#66-arranque-automático)
7. [Explicación de los comandos y archivos](#7-explicación-de-los-comandos-y-archivos)
8. [Pruebas de funcionamiento](#8-pruebas-de-funcionamiento)
9. [Conclusión](#9-conclusión)
10. [Anexo: archivos de configuración completos](#10-anexo-archivos-de-configuración-completos)

---

## 1. Introducción

Hasta la entrega anterior la Raspberry Pi del grupo funcionaba como servidor DHCP y servidor FTP dentro de la red cableada del grupo (`192.168.4.0/24`), pero esa red estaba aislada: no tenía salida a Internet.

En esta quinta entrega le agregamos esa salida. La Raspberry Pi pasa a comportarse como un router hogareño: la conexión a Internet entra desde un celular por **Bluetooth** (anclaje a red / *tethering*) y la Raspberry la reparte por el **cable** (interfaz `eth0`, conectada al switch). Además se incorpora un servidor **DNS** que permite navegar por nombre de dominio, no sólo por dirección IP.

El trabajo se hizo sobre la misma Raspberry Pi de las entregas anteriores, conservando el servidor DHCP que ya estaba configurado.

## 2. Objetivo

Configurar la Raspberry Pi para que:

- Reciba Internet desde un celular a través del perfil Bluetooth PAN (*tethering*).
- Reenvíe ese tráfico hacia la red cableada (`eth0` → switch), como lo haría un router hogareño.
- Mantenga el servicio DHCP de la entrega anterior, repartiendo además la puerta de enlace y el DNS correctos.
- Resuelva nombres de dominio externos (DNS), tanto para la propia Raspberry como para los equipos de la red.
- Todo lo anterior debe quedar configurado de forma **permanente**: al reiniciar la Raspberry, la red debe volver a funcionar sola.

## 3. Marco teórico

**Bluetooth PAN (*Personal Area Network*) y BNEP:** Bluetooth permite crear redes entre dispositivos mediante el perfil PAN. Cuando un celular activa "compartir Internet por Bluetooth", se comporta como servidor **NAP** (*Network Access Point*) y la Raspberry se conecta como **PANU** (*PAN User*). El tráfico Ethernet viaja encapsulado dentro de Bluetooth usando **BNEP** (*Bluetooth Network Encapsulation Protocol*), y en Linux aparece como una interfaz de red virtual llamada `bnep0`.

**IP forwarding (reenvío de paquetes):** por defecto el kernel de Linux no deja pasar paquetes de una interfaz a otra, porque un equipo normal no es un router. Para que la Raspberry enrute hay que activar el parámetro `net.ipv4.ip_forward`, que le dice al kernel que puede recibir un paquete por una interfaz y enviarlo por otra.

**NAT (*Network Address Translation*) y MASQUERADE:** la Raspberry tiene una sola dirección IP hacia afuera (la que le da el celular en `bnep0`), pero detrás de ella hay varios equipos con direcciones privadas. El NAT reescribe la dirección de origen de los paquetes salientes para que todos "aparezcan" con la dirección de la Raspberry, y guarda la traducción para poder devolver las respuestas a cada equipo. La variante `MASQUERADE` hace NAT dinámico usando la dirección que la interfaz tenga en ese momento, algo ideal cuando la IP de salida la asigna otro equipo por DHCP.

**DNS (*Domain Name System*):** traduce nombres de dominio (`google.com`) a direcciones IP. Tener salida a Internet no alcanza: si los clientes no saben a qué servidor DNS preguntar, sólo pueden navegar escribiendo direcciones IP. La solución implementada tiene dos partes: `dnsmasq` actúa como **reenviador** (recibe las consultas de la red local y las reenvía a los DNS públicos de Google), y el servidor DHCP le informa a cada cliente que el DNS de la red es la propia Raspberry.

## 4. Materiales y datos de la red

**Materiales y herramientas utilizados:**

- Raspberry Pi 3 Model B Rev. 1.2 (la misma de las entregas anteriores).
- Celular Motorola Edge 50 Fusion, con datos móviles y anclaje a red por Bluetooth.
- Switch del grupo para la red cableada.
- Notebooks para las pruebas como clientes de la red.
- Cables Ethernet (UTP).
- Acceso SSH para administrar la Raspberry de forma remota.
- Software: `dnsmasq`, `iptables`, `bluez` / `bluez-tools`, `isc-dhcp-server` (ya instalado de la entrega anterior).

**Parámetros de la implementación:**

| Elemento | Dato |
|---|---|
| Modelo de Raspberry Pi | Raspberry Pi 3 Model B Rev. 1.2 |
| Sistema operativo | Raspberry Pi OS Lite (base Debian 13 «trixie»), kernel 6.18.60 |
| Nombre del equipo | `RP-003` |
| Chip Bluetooth | Broadcom BCM43438 (integrado en la placa) |
| Red cableada (LAN del grupo) | `192.168.4.0/24` |
| IP de la Raspberry en el cable | `192.168.4.1/24` (fija, entrega anterior) |
| Rango DHCP del cable | `192.168.4.100` a `192.168.4.200` |
| Interfaz de Internet | `bnep0` → `10.28.75.134/24`, puerta de enlace `10.28.75.30` (asignada por el celular) |
| MAC Bluetooth del celular | `00:FA:DE:A0:27:0C` |
| Servidor DNS de la red | `dnsmasq` en la Raspberry, reenviando a `8.8.8.8` y `8.8.4.4` |
| Servidor DHCP | `isc-dhcp-server` (el de la entrega anterior) |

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
           +---------+----------------------------+
           |       Raspberry Pi 3 (router)      |
           |                                    |
           |   eth0 192.168.4.1/24              |
           |   (servidor DHCP y DNS)            |
           |   NAT + IP forwarding + dnsmasq    |
           +----------------+-------------------+
                            | cable Ethernet
                    +-------+--------+
                    |  Switch del    |
                    |  grupo         |
                    +--+----+----+---+
                       |    |    |
                  +----+ +----+ +----+
                  | NB | | NB | | NB |   192.168.4.100 .104 .105
                  +----+ +----+ +----+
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

**2. Activar el anclaje en el celular.** En Android: *Ajustes → Conexiones → Anclaje a red → Anclaje a red por Bluetooth*.

**3. Verificar que aparece la interfaz.** Cuando el celular ofrece el servicio, Linux crea una interfaz nueva:

```bash
ip -br a
```

```
bnep0            UNKNOWN        10.28.75.134/24
```

**4. Dejar la conexión automática y con prioridad.** La conexión de Bluetooth la administra Network Manager, que ya había detectado el celular (`motorola edge 50 fusion Network`). Se ajustó con:

```bash
nmcli connection modify "motorola edge 50 fusion Network" \
  connection.autoconnect yes \
  ipv4.route-metric 100 \
  ipv4.ignore-auto-dns yes \
  ipv4.dns "8.8.8.8 8.8.4.4"
```

- `autoconnect yes`: se conecta sola cuando el celular está disponible.
- `route-metric 100`: le da prioridad a la ruta por defecto que se crea por `bnep0` (menor métrica = más prioridad). Así el tráfico de Internet sale por el celular y no por otra interfaz.
- `ignore-auto-dns` + `dns`: ignora el DNS que propone el celular y usa siempre los DNS públicos.

> Si el enlace se corta (el celular se aleja o se apaga el anclaje), se reconecta a mano con `bluetoothctl connect 00:FA:DE:A0:27:0C` y `nmcli connection up "motorola edge 50 fusion Network"`.

### 6.2 Servidor DHCP para la red cableada

Se mantiene `isc-dhcp-server` como servidor DHCP (no se usa el DHCP de `dnsmasq`, para no tener dos servidores compitiendo en la misma red). Se tocan tres archivos.

**a) `/etc/dhcp/dhcpd.conf`** — declara la red del cable y qué se le entrega a cada cliente:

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
```

- `default-lease-time` / `max-lease-time`: cuánto dura una IP prestada (10 minutos, con un máximo de 2 horas).
- `authoritative`: este servidor es la autoridad de la red.
- `range`: el rango de direcciones que puede repartir.
- `option routers`: la puerta de enlace que reciben los clientes, que es la Raspberry.
- `option domain-name-servers`: el DNS que reciben los clientes. El primero es **la propia Raspberry** (`192.168.4.1`), que es quien reenvía las consultas a Internet. Así el DNS queda siempre bien indicado, sin depender del DNS que entregue el celular.

**b) `/etc/default/isc-dhcp-server`** — en qué interfaz atiende:

```conf
INTERFACESv4="eth0"
INTERFACESv6=""
```

**c) `/etc/systemd/system/isc-dhcp-server.service.d/10-wait-network.conf`** — hace que el servicio arranque recién cuando la red está disponible:

```ini
[Unit]
After=network-online.target NetworkManager-wait-online.service
Wants=network-online.target

[Service]
Restart=on-failure
RestartSec=10
```

- `After=` define el orden de arranque: primero la red, después el DHCP.
- `Wants=` pide expresamente que se cumpla ese objetivo de red.
- `Restart=on-failure` con `RestartSec=10`: si el servicio falla, se reintenta a los 10 segundos en vez de quedar caído.

Aplicado el cambio, se recarga systemd y se reinicia el servicio:

```bash
sudo systemctl daemon-reload
sudo systemctl restart isc-dhcp-server
```

### 6.3 Reenvío de paquetes (IP forwarding)

El kernel sólo reenvía paquetes entre interfaces si se lo habilitamos. En este sistema ya venía activado por la distribución (`/etc/sysctl.d/98-rpi.conf`), y se verifica así:

```bash
cat /proc/sys/net/ipv4/ip_forward
# 1
```

Igual, el script de NAT de la sección siguiente lo vuelve a activar explícitamente, para que la configuración no dependa de un archivo externo:

```bash
echo 1 > /proc/sys/net/ipv4/ip_forward
```

### 6.4 NAT con iptables

Se creó el script `/usr/local/sbin/router-nat.sh`, que junta todo lo que hay que aplicar en la parte de red:

```bash
#!/bin/bash
# Lo que sale hacia el celular por bnep0 se enmascara con la IP de la
# Raspberry, y se permite el paso entre la red del cable y esa salida.
set -e
WAN=bnep0
LAN=eth0

# Limpiamos reglas viejas nuestras (asi se puede correr muchas veces)
iptables -t nat -D POSTROUTING -o "$WAN" -j MASQUERADE 2>/dev/null || true
iptables -D FORWARD -i "$WAN" -o "$LAN" -m state --state RELATED,ESTABLISHED -j ACCEPT 2>/dev/null || true
iptables -D FORWARD -i "$LAN" -o "$WAN" -j ACCEPT 2>/dev/null || true
iptables -t mangle -D FORWARD -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu 2>/dev/null || true

# Reenvio de paquetes en el kernel
echo 1 > /proc/sys/net/ipv4/ip_forward

# NAT de salida: lo que sale hacia el celular se enmascara con nuestra IP
iptables -t nat -A POSTROUTING -o "$WAN" -j MASQUERADE

# Permitir la salida a Internet y la vuelta de las respuestas
iptables -A FORWARD -i "$LAN" -o "$WAN" -j ACCEPT
iptables -A FORWARD -i "$WAN" -o "$LAN" -m state --state RELATED,ESTABLISHED -j ACCEPT

# El enlace de Bluetooth tiene un MTU mas chico que el cable: ajustamos el
# tamano de segmento de TCP para que los paquetes entren en el enlace.
iptables -t mangle -A FORWARD -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu
```

El script está pensado para poder ejecutarse varias veces sin consecuencias: antes de agregar cada regla borra la anterior (las líneas `-D` con `|| true`), así no se duplican.

Las cuatro reglas que quedan activas son:

```
-A POSTROUTING -o bnep0 -j MASQUERADE
-A FORWARD -i eth0  -o bnep0 -j ACCEPT
-A FORWARD -i bnep0 -o eth0  -m state --state RELATED,ESTABLISHED -j ACCEPT
-A FORWARD -p tcp -m tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu
```

Se le da permiso de ejecución:

```bash
sudo chmod +x /usr/local/sbin/router-nat.sh
```

### 6.5 DNS con dnsmasq

`dnsmasq` es el que atiende las consultas de la red y las reenvía a los DNS públicos. Se configura en `/etc/dnsmasq.d/router-tp5.conf`:

```conf
interface=eth0
bind-dynamic
no-resolv
server=8.8.8.8
server=8.8.4.4
cache-size=1000
domain-needed
bogus-priv
```

- `interface=eth0`: atiende sólo la red del cable, no queda abierto hacia afuera.
- `bind-dynamic`: escucha en la dirección de la interfaz apenas ésta aparece, sin exigir que ya esté configurada al arrancar.
- `no-resolv`: no lee `/etc/resolv.conf`; los servidores se fijan a mano abajo.
- `server=8.8.8.8` y `server=8.8.4.4`: los DNS de Google a los que reenvía.
- `cache-size=1000`: guarda hasta 1000 respuestas en memoria, para responder más rápido las consultas repetidas.
- `domain-needed` y `bogus-priv`: evitan reenviar afuera consultas de nombres locales o inválidos.

La verificación es que `dnsmasq` quede escuchando en el puerto 53 de la red del cable:

```
UNCONN  0  0  192.168.4.1:53  0.0.0.0:*   users:(("dnsmasq",...))
```

### 6.6 Arranque automático

Para que todo esto se aplique solo en cada arranque, se creó un servicio de systemd que ejecuta el script de NAT: `/etc/systemd/system/router-nat.service`.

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

`Type=oneshot` + `RemainAfterExit=yes` es para un script que hace su trabajo y termina: systemd lo ejecuta una vez y lo da por "activo" aunque el script ya haya salido.

Se habilita junto con los demás servicios:

```bash
sudo systemctl daemon-reload
sudo systemctl enable isc-dhcp-server dnsmasq router-nat
```

Los servicios que quedan habilitados son:

| Servicio | Función |
|---|---|
| `bluetooth` | Stack de Bluetooth (lo usa Network Manager para el tethering) |
| `NetworkManager` | Maneja `eth0` (IP fija) y la conexión Bluetooth `bnep0` |
| `isc-dhcp-server` | Reparte IP en la red del cable |
| `dnsmasq` | Resuelve nombres para la red del cable |
| `router-nat` | Activa `ip_forward` y las reglas de NAT/forwarding |

## 7. Explicación de los comandos y archivos

Los comandos y archivos que se usaron, y qué hace cada parte:

- `bluetoothctl`: consola de control de Bluetooth. `agent on` y `default-agent` activan el agente que maneja la autenticación; `scan on` busca dispositivos cercanos; `pair` empareja; `trust` marca el dispositivo como de confianza; `connect` establece la conexión.
- `nmcli connection modify`: cambia parámetros de una conexión ya guardada por Network Manager. `ipv4.route-metric` define la prioridad de la ruta por defecto (menor número = más prioridad), y `ipv4.dns` / `ipv4.ignore-auto-dns` fijan qué DNS usar.
- `ip -br a`: muestra todas las interfaces con su estado y su dirección IP, en formato compacto (`-br` = *brief*). Sirve para confirmar que `bnep0` apareció con la IP que le dio el celular.
- `ip r`: muestra la tabla de rutas. La línea `default via ...` indica por dónde sale el tráfico hacia Internet.
- `isc-dhcp-server` + `dhcpd.conf`: el servidor DHCP atiende la `subnet` declarada. `option routers` le dice al cliente cuál es su puerta de enlace y `option domain-name-servers` qué DNS debe usar.
- `/etc/default/isc-dhcp-server` (`INTERFACESv4`): lista de interfaces en las que el servidor DHCP debe atender.
- Drop-in de systemd (`.service.d/*.conf`): archivo que **agrega o modifica** opciones de una unidad sin tocar el archivo original del paquete. `After=` ordena, `Wants=` agrega dependencias no obligatorias, `Restart=on-failure` reintenta si falla.
- `echo 1 > /proc/sys/net/ipv4/ip_forward`: activa el reenvío de paquetes en el kernel. `1` = habilitado. Sin esto la Raspberry recibe el paquete pero no lo reenvía, y la red queda sin salida a Internet.
- `iptables -t nat -A POSTROUTING -o bnep0 -j MASQUERADE`: `-t nat` trabaja sobre la tabla de traducción de direcciones; `-A POSTROUTING` agrega la regla en el momento justo antes de que el paquete salga del equipo; `-o bnep0` limita la regla a lo que sale por esa interfaz; `-j MASQUERADE` reemplaza la IP de origen por la IP que la Raspberry tenga en esa interfaz. Así todos los equipos de la red local comparten una sola salida a Internet.
- `iptables -A FORWARD ...`: la cadena `FORWARD` decide qué paquetes se dejan pasar **entre** interfaces. La regla con `--state RELATED,ESTABLISHED` permite las **respuestas** de conexiones ya iniciadas; la regla sin estado permite que salga tráfico nuevo desde la red local hacia Internet.
- `iptables -t mangle -A FORWARD -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu`: sobre los paquetes TCP que abren conexión, ajusta el campo MSS para que no supere el tamaño que soporta el enlace de salida.
- `dnsmasq`: `interface=` acota las interfaces donde escucha; `server=` fija los DNS de confianza a los que reenvía lo que no puede resolver por sí mismo; `bind-dynamic` lo hace tolerante al orden en que aparecen las interfaces; `no-resolv` evita depender de `/etc/resolv.conf`; `cache-size` define cuántas respuestas guarda.
- `systemctl enable / restart / status`: `enable` hace que el servicio arranque solo con el equipo; `restart` lo reinicia para aplicar la configuración nueva; `status` muestra si está activo y sus últimas líneas de registro.

## 8. Pruebas de funcionamiento

Las pruebas se hicieron con la Raspberry, el celular y una notebook conectada al switch.

**1. La Raspberry tiene Internet por el celular**

```bash
$ ip -br a
eth0    UP       192.168.4.1/24
bnep0   UNKNOWN  10.28.75.134/24

$ ping -c 3 -I bnep0 8.8.8.8
3 packets transmitted, 3 received, 0% packet loss
```

**2. La notebook recibe IP por DHCP**

Al conectarla al switch, la notebook recibió `192.168.4.123`, con puerta de enlace `192.168.4.1` y DNS `192.168.4.1`.

**3. La notebook navega por la red del grupo**

```bash
C:\> ping -n 12 8.8.8.8
Paquetes: enviados = 12, recibidos = 12, perdidos = 0 (0% perdidos)
```

**4. El DNS resuelve nombres**

```bash
C:\> nslookup google.com
Nombre:  google.com
Addresses:  142.251.134.206
```

La consulta la responde la Raspberry (`192.168.4.1`), que es el DNS que reparte el DHCP.

**5. Navegación desde la notebook**

Se abrieron páginas por nombre de dominio (no por IP) desde la notebook conectada al switch, y cargaron correctamente.

**6. Después de reiniciar la Raspberry**

Se reinició el equipo y, sin tocar nada, la red volvió a funcionar: el celular se reconectó solo por Bluetooth y los servicios arrancaron.

```bash
$ systemctl is-active isc-dhcp-server dnsmasq router-nat bluetooth
active
active
active
active
```

### Resumen de las pruebas

| Prueba | Resultado |
|---|---|
| Salida a Internet desde la Raspberry | Correcto |
| La notebook recibe IP por DHCP | Correcto (`192.168.4.123`) |
| La notebook llega a Internet por el cable | Correcto (12/12 paquetes, 0% de pérdida) |
| El DNS resuelve nombres externos | Correcto (`google.com` → `142.251.134.206`) |
| Navegación por nombre de dominio | Correcta |
| Servicios y enlace después de reiniciar | Correcto (todo vuelve solo) |

## 9. Conclusión

Con esta entrega la Raspberry Pi dejó de ser un servidor dentro de una red aislada y pasó a funcionar como un router hogareño: recibe Internet por Bluetooth desde un celular y lo reparte por el cable a los equipos del grupo, mientras sigue atendiendo el DHCP y el DNS.

Se trabajaron conceptos que antes eran sólo teóricos y que acá se vieron en la práctica: el reenvío de paquetes del kernel, el NAT con `MASQUERADE` para que varios equipos compartan una sola salida, el papel del DNS y su relación con el DHCP, y el orden de arranque de los servicios en systemd.

El resultado es un router que funciona de forma automática y persistente ante reinicios. Su única limitación no es de configuración sino del medio: **el ancho de banda del enlace Bluetooth**. Alcanza para navegar, resolver nombres y trabajar con una notebook, pero no para varias descargas al mismo tiempo. Por eso conviene usarlo con un equipo por vez y con tráfico liviano, y tener presente que todo lo que navegue la red local consume los datos móviles del celular.

## 10. Anexo: archivos de configuración completos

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
```

### `/etc/default/isc-dhcp-server`

```conf
INTERFACESv4="eth0"
INTERFACESv6=""
```

### `/etc/systemd/system/isc-dhcp-server.service.d/10-wait-network.conf`

```ini
# El DHCP arranca despues de que NetworkManager configuro eth0.
[Unit]
After=network-online.target NetworkManager-wait-online.service
Wants=network-online.target

[Service]
Restart=on-failure
RestartSec=10
```

### `/etc/dnsmasq.d/router-tp5.conf`

```conf
interface=eth0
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
# con la IP de la Raspberry, y se permite el paso entre la LAN y bnep0.
set -e
WAN=bnep0
LAN=eth0

# Limpiamos reglas viejas nuestras (asi se puede correr muchas veces)
iptables -t nat -D POSTROUTING -o "$WAN" -j MASQUERADE 2>/dev/null || true
iptables -D FORWARD -i "$WAN" -o "$LAN" -m state --state RELATED,ESTABLISHED -j ACCEPT 2>/dev/null || true
iptables -D FORWARD -i "$LAN" -o "$WAN" -j ACCEPT 2>/dev/null || true
iptables -t mangle -D FORWARD -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu 2>/dev/null || true

# Reenvio de paquetes en el kernel
echo 1 > /proc/sys/net/ipv4/ip_forward

# NAT de salida
iptables -t nat -A POSTROUTING -o "$WAN" -j MASQUERADE

# Permitir la salida a Internet y la vuelta de las respuestas
iptables -A FORWARD -i "$LAN" -o "$WAN" -j ACCEPT
iptables -A FORWARD -i "$WAN" -o "$LAN" -m state --state RELATED,ESTABLISHED -j ACCEPT

# El enlace de Bluetooth tiene un MTU mas chico: ajustamos el MSS de TCP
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

### Perfil de Network Manager para el tethering

```bash
nmcli connection modify "motorola edge 50 fusion Network" \
  connection.autoconnect yes \
  ipv4.route-metric 100 \
  ipv4.ignore-auto-dns yes \
  ipv4.dns "8.8.8.8 8.8.4.4"
```
