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
   - [6.2 Reparación del servidor DHCP](#62-reparación-del-servidor-dhcp)
   - [6.3 DHCP para la red cableada](#63-dhcp-para-la-red-cableada)
   - [6.4 Reenvío de paquetes (IP forwarding)](#64-reenvío-de-paquetes-ip-forwarding)
   - [6.5 NAT con iptables](#65-nat-con-iptables)
   - [6.6 DNS con dnsmasq](#66-dns-con-dnsmasq)
   - [6.7 Persistencia: que todo sobreviva un reinicio](#67-persistencia-que-todo-sobreviva-un-reinicio)
7. [Explicación de los comandos y archivos](#7-explicación-de-los-comandos-y-archivos)
8. [Problemas encontrados y cómo se resolvieron](#8-problemas-encontrados-y-cómo-se-resolvieron)
9. [Pruebas de funcionamiento](#9-pruebas-de-funcionamiento)
10. [Conclusión](#10-conclusión)
11. [Anexo: archivos de configuración completos](#11-anexo-archivos-de-configuración-completos)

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

> Si un día el enlace no aparece, se vuelve a conectar a mano desde `bluetoothctl` con `connect 00:FA:DE:A0:27:0C` y se levanta la conexión con `nmcli connection up "motorola edge 50 fusion Network"`.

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
After=network-online.target NetworkManager-wait-online.service
Wants=network-online.target

[Service]
Restart=on-failure
RestartSec=10
```

`After=` define el orden (esperar a que la red esté conectada), `Wants=` pide expresamente que ese objetivo se cumpla, y `Restart=on-failure` hace que si el servicio falla se reintente a los 10 segundos en lugar de quedar caído. Después:

```bash
sudo systemctl daemon-reload
sudo systemctl restart isc-dhcp-server
```

### 6.3 DHCP para la red cableada

Se mantiene `isc-dhcp-server` como servidor DHCP (no se usa el DHCP de `dnsmasq` para no tener dos servidores compitiendo). El archivo `/etc/dhcp/dhcpd.conf` declara la red del cable:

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

El punto clave respecto de la entrega anterior es `option domain-name-servers`: ahora el primer DNS que se reparte es **la propia Raspberry** (`192.168.4.1`), que es quien reenvía las consultas a Internet. Así el DNS queda siempre correctamente indicado a los clientes sin depender de que el celular les dé un DNS válido.

También se indicó al servicio que atienda la interfaz del cable, en `/etc/default/isc-dhcp-server`:

```conf
INTERFACESv4="eth0"
INTERFACESv6=""
```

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

Reglas resultantes:

```
-A POSTROUTING -o bnep0 -j MASQUERADE
-A FORWARD -i eth0  -o bnep0 -j ACCEPT
-A FORWARD -i bnep0 -o eth0  -m state --state RELATED,ESTABLISHED -j ACCEPT
-A FORWARD -p tcp -m tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu
```

La última regla ajusta el tamaño máximo de segmento de las conexiones TCP al que soporta el enlace de salida, que en Bluetooth es más chico que en Ethernet.

### 6.6 DNS con dnsmasq

Se configura `dnsmasq` como reenviador de DNS, escuchando en la red del cable. Archivo `/etc/dnsmasq.d/router-tp5.conf`:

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

- `interface=` limita las respuestas a la red propia (no queda abierto hacia afuera).
- `bind-dynamic` hace que `dnsmasq` escuche en la dirección de esa interfaz *a medida que aparece*, en lugar de exigirla presente al arrancar. Esto evita el mismo problema de carrera que tenía el DHCP.
- `no-resolv` hace que no lea `/etc/resolv.conf`, y los `server=` fijan a quién preguntar. Así el DNS de los clientes **no depende** del DNS que el celular entregue por Bluetooth.
- `domain-needed` y `bogus-priv` evitan reenviar consultas de nombres locales o inválidos.

Después de aplicar los cambios, la verificación de puertos muestra a `dnsmasq` atendiendo en la red del cable:

```
UNCONN  0  0  192.168.4.1:53  0.0.0.0:*   users:(("dnsmasq",...))
```

### 6.7 Persistencia: que todo sobreviva un reinicio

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
| `isc-dhcp-server` | Reparte IP en la red del cable |
| `dnsmasq` | Resuelve nombres para la red del cable |
| `router-nat` | Activa `ip_forward` y las reglas de NAT/forwarding |

## 7. Explicación de los comandos y archivos

- `bluetoothctl`: consola de control de Bluetooth. `agent on` y `default-agent` activan el agente que maneja la autenticación; `scan on` busca dispositivos cercanos; `pair` empareja; `trust` marca el dispositivo como de confianza; `connect` establece la conexión.
- `nmcli connection modify ... ipv4.route-metric 100`: define la "prioridad" de la ruta por defecto. Menor métrica = más prioridad. Se usa para que el tráfico de Internet salga por `bnep0` y no por otra interfaz.
- `ip -br a`: muestra todas las interfaces con su estado y su dirección IP, en formato compacto (`-br` = *brief*). Sirve para confirmar que `bnep0` apareció con la IP que le dio el celular.
- `isc-dhcp-server` + `dhcpd.conf`: el servidor DHCP atiende la `subnet` declarada. `option routers` le dice al cliente cuál es su puerta de enlace, y `option domain-name-servers` qué DNS debe usar. `authoritative` indica que este servidor es la autoridad de la red y puede negar pedidos de IP inválidas.
- `/etc/default/isc-dhcp-server` (`INTERFACESv4`): lista de interfaces en las que el servidor DHCP debe atender.
- Drop-in de systemd (`.service.d/*.conf`): archivo que **agrega o modifica** opciones de una unidad sin tocar el archivo original del paquete. `After=` ordena, `Wants=` agrega dependencias no obligatorias, `Restart=on-failure` reintenta si falla.
- `echo 1 > /proc/sys/net/ipv4/ip_forward`: activa el reenvío de paquetes en el kernel. `1` = habilitado. Sin esto la Raspberry recibe el paquete pero no lo reenvía, y la red queda sin salida a Internet.
- `iptables -t nat -A POSTROUTING -o bnep0 -j MASQUERADE`: `-t nat` trabaja sobre la tabla de traducción de direcciones; `-A POSTROUTING` agrega la regla en el momento justo antes de que el paquete salga del equipo; `-o bnep0` limita la regla a lo que sale por esa interfaz; `-j MASQUERADE` reemplaza la IP de origen por la IP que la Raspberry tenga en esa interfaz. Así todos los equipos de la red local comparten una sola salida a Internet.
- `iptables -A FORWARD ...`: la cadena `FORWARD` decide qué paquetes se dejan pasar **entre** interfaces. La regla con `--state RELATED,ESTABLISHED` permite las **respuestas** de conexiones ya iniciadas, y la regla sin estado permite que salga tráfico nuevo desde la red local hacia Internet.
- `iptables -t mangle -A FORWARD -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu`: sobre los paquetes TCP que abren conexión, ajusta el campo MSS para que no supere el tamaño que soporta el enlace de salida.
- `dnsmasq.conf`: `interface=` acota las interfaces donde escucha; `server=` fija los DNS de confianza a los que reenvía lo que no puede resolver por sí mismo; `bind-dynamic` lo hace tolerante al orden en que aparecen las interfaces; `no-resolv` evita depender de `/etc/resolv.conf`.
- `systemctl enable / restart / status`: `enable` hace que el servicio arranque solo con el equipo; `restart` lo reinicia para aplicar la configuración nueva; `status` muestra si está activo y sus últimas líneas de registro.

## 8. Problemas encontrados y cómo se resolvieron

Esta sección documenta los problemas reales que aparecieron, porque resultaron la parte más formativa del trabajo.

### Problema 1: el servidor DHCP no arrancaba

**Síntoma:** `isc-dhcp-server` quedaba en estado `failed` y ningún equipo de la red cableada recibía IP.

**Causa:** la consola del servicio mostraba `No subnet declaration for eth0 (no IPv4 addresses)`. El servicio arrancaba antes de que Network Manager le asignara la dirección `192.168.4.1` a `eth0`, y al no ver ninguna interfaz con IP conocida se negaba a iniciar.

**Solución:** el drop-in `10-wait-network.conf` que hace esperar al servicio a `network-online.target` y `NetworkManager-wait-online.service`, más `Restart=on-failure` para que reintente si falla.

**Comprobación:** `systemctl status isc-dhcp-server` queda en `active (running)` y la notebook recibe `192.168.4.123` al conectarla al switch.

### Problema 2: si se corta el enlace de Bluetooth, hay que reconectarlo a mano

**Síntoma:** el tethering funciona, pero si el celular se aleja, se apaga la pantalla o se desactiva el anclaje, `bnep0` desaparece y la Raspberry queda sin ruta por defecto (`Network is unreachable`).

**Causa:** el enlace lo sostiene el celular. Cuando Android corta el perfil NAP, el sistema operativo da de baja la interfaz virtual y no hay nada del lado de la Raspberry que lo impida.

**Solución:** la reconexión se hace a mano, en dos pasos, desde la consola:

```bash
bluetoothctl connect 00:FA:DE:A0:27:0C
nmcli connection up "motorola edge 50 fusion Network"
```

Y se confirma que la interfaz volvió y que hay salida:

```bash
ip -br a | grep bnep0
ping -c 3 8.8.8.8
```

Es el procedimiento que usamos durante las pruebas y el que conviene tener a mano en la demostración: es un corte de enlace, no un problema de configuración.

### Problema 3: la salida por Bluetooth es lenta

**Observación:** la navegación a través del enlace Bluetooth es notoriamente lenta (del orden de 1 a 2 Mbps, con latencias medidas entre 80 y 640 ms).

**Aclaración:** no es un error de configuración, es la limitación física del medio. Bluetooth PAN comparte una radio de bajo consumo y está pensado para tráfico liviano, muy lejos del ancho de banda de un router conectado a fibra. Todas las pruebas de conectividad, resolución de DNS y reenvío de paquetes resultaron correctas; lo único limitado es la velocidad.

También hay que tener en cuenta que, al ser un router real, **todo el tráfico de los equipos de la red local sale por los datos móviles del celular**.

### Recomendación de uso

Lo que da resultados confiables en la demostración:

1. **Reiniciar la Raspberry antes de la demostración.** Un arranque limpio deja el enlace de Bluetooth funcionando en unos 30 segundos, sin intervención manual.
2. **El celular sólo comparte Internet por Bluetooth**, con los datos móviles activos (sin conectarlo a otra red inalámbrica mientras dura la prueba).
3. **Un equipo por vez y tráfico liviano** (abrir una página, resolver un nombre). El enlace de Bluetooth es el cuello de botella de toda la red: si tres notebooks descargan a la vez, todas van lentas.
4. **Avisar quién paga el tráfico:** todo lo que naveguen los equipos conectados al switch consume los datos móviles del celular.

## 9. Pruebas de funcionamiento

Todas las pruebas se hicieron con la Raspberry en funcionamiento y se registraron las salidas reales de los comandos.

**1. Interfaz de Internet por Bluetooth activa**

```bash
$ ip -br a
eth0    UP    192.168.4.1/24
bnep0   UNKNOWN  10.28.75.134/24

$ ip r
default via 10.28.75.30 dev bnep0 proto dhcp src 10.28.75.134 metric 100
192.168.4.0/24 dev eth0 proto kernel scope link src 192.168.4.1 metric 100
```

La ruta por defecto sale por `bnep0`, es decir que la salida a Internet es la del celular.

**2. Salida a Internet desde la Raspberry**

```bash
$ ping -c 3 -I bnep0 8.8.8.8
3 packets transmitted, 3 received, 0% packet loss
rtt min/avg/max = 83.9 / 311.2 / 637.2 ms
```

**3. Cliente por cable: IP y salida a Internet**

La notebook conectada al switch recibió `192.168.4.123` por DHCP. Se forzó el ping para que saliera por la interfaz del cable:

```bash
C:\> ping -n 12 -S 192.168.4.123 8.8.8.8
Paquetes: enviados = 12, recibidos = 12, perdidos = 0 (0% perdidos)
Minimo = 62ms, Maximo = 178ms, Media = 95ms
```

El contador de la regla `eth0 -> bnep0` subió de 110 a 125 paquetes durante la prueba, confirmando que esos paquetes se enrutaron y enmascararon hacia el celular.

Se repitió la medición con un solo equipo conectado:

```bash
C:\> ping -n 15 -S 192.168.4.123 8.8.8.8
Paquetes: enviados = 15, recibidos = 15, perdidos = 0 (0% perdidos)
Minimo = 37ms, Maximo = 155ms, Media = 75ms
```

```bash
# contadores en la Raspberry
eth0 -> bnep0 : 2103 paquetes,  688 KB
bnep0 -> eth0 : 1369 paquetes,  776 KB
MASQUERADE    :  389 paquetes,   61 KB

# estado del enlace
bnep0  RX: 1485 paquetes, 0 errores, 0 descartes
bnep0  TX: 1539 paquetes, 0 errores, 0 descartes
```

**4. Resolución de nombres (DNS)**

```bash
$ nslookup google.com 192.168.4.1
Nombre:  google.com
Addresses:  142.251.134.206
            2800:3f0:4002:814::200e
```

El cliente le preguntó a la Raspberry (no a un DNS externo) y obtuvo la dirección IP correcta.

**5. Reglas de NAT activas**

```bash
$ iptables -t nat -L POSTROUTING -v -n
 333  82243  MASQUERADE  all  --  *  bnep0  0.0.0.0/0  0.0.0.0/0
```

**6. Descarga sostenida por el enlace de Bluetooth**

Para verificar que el enlace aguanta tráfico real y no sólo pings, se descargaron **3 MB** de Internet a través de `bnep0`:

```bash
$ curl -o /dev/null --max-time 240 \
    -w '%{http_code} %{size_download} %{speed_download} %{time_total}\n' \
    'https://speed.cloudflare.com/__down?bytes=3000000'
200  3000000  73843 B/s  40.626 s
```

Estado del enlace inmediatamente después de la descarga:

```bash
$ ip -br a | grep bnep0
bnep0            UNKNOWN        10.28.75.134/24

$ ping -c 3 10.28.75.30
3 packets transmitted, 3 received, 0% packet loss
rtt min/avg/max = 10.1 / 16.2 / 26.0 ms

$ ping -c 3 8.8.8.8
3 packets transmitted, 3 received, 0% packet loss
rtt min/avg/max = 66.1 / 67.3 / 68.7 ms

$ ip -s link show bnep0
    RX:  3148169 bytes  2388 packets  errors 0  dropped 0
    TX:    86952 bytes  1463 packets  errors 0  dropped 0
```

Es decir: **3 MB a 74 KB/s (~590 kbps), sin un solo error ni descarte, y el enlace intacto**.

**7. Prueba de reinicio (persistencia)**

Se reinició la Raspberry y, sin intervención manual, todo volvió a funcionar:

```bash
$ uptime
 10:32:17 up 0 min, 1 user, load average: 0.66, 0.22, 0.08

$ ip -br a
eth0   192.168.4.1/24
bnep0  10.28.75.134/24

$ systemctl is-active isc-dhcp-server dnsmasq router-nat bluetooth
active
active
active
active
```

El celular volvió a conectarse por Bluetooth solo, el DHCP y el DNS quedaron atendiendo la red, el NAT se reaplicó, y hubo Internet y resolución de nombres inmediatamente después del arranque.

**8. Navegación desde el cliente**

Se navegó desde la notebook conectada al switch. Las páginas cargan correctamente, incluyendo las que se piden por nombre de dominio. La velocidad es baja, como se explicó en el problema 3, pero funcional.

### Resumen de las pruebas

| Prueba | Resultado |
|---|---|
| `bnep0` con IP asignada por el celular | Correcto (`10.28.75.134/24`) |
| Salida a Internet desde la Raspberry | Correcto (3/3 paquetes) |
| Cliente por cable recibe IP por DHCP | Correcto (`192.168.4.123`) |
| Tráfico del cliente por cable hacia Internet | Correcto (12/12 y 15/15 paquetes, 0% de pérdida) |
| DNS resolviendo nombres externos | Correcto (`google.com` → `142.251.134.206`) |
| Reglas de NAT aplicadas | Correcto (`MASQUERADE` por `bnep0`) |
| Descarga sostenida de 3 MB por `bnep0` | Correcta: 3 MB a 74 KB/s, 0 errores, 0 descartes |
| Servicios tras reiniciar la Raspberry | Correcto (todo arranca solo) |
| Reconexión del enlace a mano | Correcta con `bluetoothctl connect` + `nmcli connection up` |
| Velocidad del enlace de Bluetooth | ~590 kbps medidos (74 KB/s sostenidos) |

## 10. Conclusión

Con esta entrega la Raspberry Pi dejó de ser un servidor dentro de una red aislada y pasó a funcionar como un router hogareño: recibe Internet por Bluetooth desde un celular y lo reparte por el cable a los equipos del grupo, mientras sigue atendiendo el DHCP y el DNS.

En el camino se trabajaron conceptos que antes eran sólo teóricos y que acá se vieron aparecer en problemas concretos: el reenvío de paquetes del kernel, el NAT con `MASQUERADE` para que varios equipos compartan una sola salida, el papel del DNS y su relación con el DHCP, y la administración de servicios en systemd.

El problema más instructivo fue el del DHCP, que no arrancaba porque el servicio se lanzaba antes de que la interfaz tuviera dirección IP: entender el orden de arranque de systemd y resolverlo con un archivo de extensión fue lo que dejó la red funcionando sin intervención manual después de cada reinicio.

El resultado es un router que funciona de forma automática y persistente ante reinicios, con una única limitación que no es de configuración sino del medio: **el ancho de banda del enlace Bluetooth**. La medición lo deja claro: el enlace sostiene 3 MB seguidos a 74 KB/s sin un solo error, suficiente para navegar y resolver nombres, pero lejos de la velocidad de un router comercial. Por eso la recomendación de uso es un equipo por vez, tráfico liviano y tener presente que todo lo que navegue la red local consume los datos móviles del celular.

## 11. Anexo: archivos de configuración completos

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
# dhcpd fallaba al arrancar porque eth0 todavia no tenia IP asignada
# por NetworkManager. Lo hacemos esperar a que la red este lista.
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
