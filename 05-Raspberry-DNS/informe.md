# TP Final — Raspberry Pi como router casero

## 1. Introducción

En esta entrega transformamos la Raspberry Pi en un router casero.

La Raspberry no dispone de una conexión propia a Internet. Por eso utilizamos un celular como fuente de Internet mediante Bluetooth tethering. La Raspberry recibe esa conexión a través de Bluetooth PAN y luego la distribuye hacia la red local por Ethernet y Wi-Fi.

---

# 2. Objetivo

El objetivo fue conseguir que la Raspberry Pi:

- recibiera Internet desde un celular mediante Bluetooth;
- utilizara Bluetooth PAN como conexión de salida;
- reenviara tráfico IPv4 entre sus interfaces;
- hiciera NAT para los equipos de la red privada;
- distribuyera Internet por Ethernet;
- distribuyera Internet por Wi-Fi actuando como Access Point;
- mantuviera el servidor DHCP de la entrega anterior;
- entregara a los clientes la configuración DNS necesaria;
- pudiera resolver nombres de dominio;
- conservara las configuraciones necesarias después de reiniciar.

El objetivo no era simplemente que la Raspberry tuviera Internet, sino que funcionara como el dispositivo intermedio que conecta una red local con Internet.

---

# 3. Arquitectura de red

La Raspberry cumple simultáneamente varias funciones.

### `bnep0`

Es la interfaz de red correspondiente a la conexión Bluetooth PAN con el celular. 
Representa el lado externo de la Raspberry, es decir, el camino utilizado para llegar a Internet.

### `eth0`

Es la interfaz Ethernet utilizada para conectar la Raspberry con el switch de la red local.

### `wlan0`

Es la interfaz Wi-Fi utilizada por `hostapd` para crear una red inalámbrica propia.


# 4. Bluetooth PAN

## 4.1. ¿Qué es Bluetooth PAN?

PAN significa **Personal Area Network**.

Bluetooth no solamente permite conectar periféricos o transferir archivos. También puede transportar tráfico de red.
En nuestro caso, el celular comparte sus datos móviles mediante Bluetooth y la Raspberry se conecta a esa red.
El celular funciona como el dispositivo que proporciona la conexión de salida.


## 4.2. Emparejamiento

Primero se debe establecer la relación Bluetooth entre ambos dispositivos.

La Raspberry utiliza `bluetoothctl` para:

1. encender el adaptador;
2. activar el agente de emparejamiento;
3. buscar dispositivos;
4. identificar el celular mediante su dirección MAC;
5. emparejarlo;
6. marcarlo como confiable;
7. conectarlo.

La dirección MAC identifica al dispositivo Bluetooth.

## 4.3. Crear la interfaz de red

Emparejar Bluetooth no es suficiente.

Necesitamos crear una conexión de red sobre Bluetooth. Para eso se instala `bluez-tools` y se utiliza `bt-pan`.
Cuando la conexión PAN se establece correctamente aparece `bnep0`.
El resultado esperado es que `bnep0` obtenga una dirección IP automáticamente desde el celular.

---

# 5. IP forwarding

Una vez que la Raspberry tiene Internet, todavía no funciona automáticamente como router.
Linux debe permitir que los paquetes recibidos por una interfaz sean reenviados hacia otra.
Esto se denomina **IP forwarding**.

Se habilita mediante:

```text
net.ipv4.ip_forward=1 (desde proc/sys/net/ipv4/ )
```

No realiza NAT ni DNS. Simplemente permite que el tráfico IPv4 pueda atravesar la Raspberry entre diferentes interfaces.

---

# 6. Routing

El **routing** es el proceso mediante el cual el sistema determina por qué interfaz debe salir un paquete para llegar a su destino.

Por ejemplo, si una notebook tiene:

```text
IP:       192.168.4.123
Gateway:  192.168.4.1
```

y quiere comunicarse con:

```text
8.8.8.8
```

ese destino no pertenece a su red local.

Por eso la notebook envía el paquete a su gateway, la Raspberry.
La Raspberry analiza su información de red y determina que el paquete debe salir por `bnep0`.
Routing y forwarding están relacionados, pero no son exactamente lo mismo:

- **routing:** decide hacia dónde debe ir el paquete;
- **forwarding:** permite que el paquete sea efectivamente reenviado entre interfaces.

---

# 7. Direcciones privadas

Los equipos de la LAN utilizan direcciones privadas, por ejemplo:

```text
192.168.4.0/24
```

Una dirección como:

```text
192.168.4.123
```

es válida dentro de la red local, pero no es una dirección pública utilizable directamente como origen en Internet.

Esto genera el problema que resuelve NAT.

---

# 8. NAT

## 8.1. ¿Qué es NAT?

NAT significa **Network Address Translation**.
Es la traducción de direcciones de red que se realiza cuando los paquetes atraviesan el router.
Supongamos que una notebook genera:

```text
Origen:  192.168.4.123
Destino: 8.8.8.8
```

La Raspberry recibe ese paquete y debe enviarlo hacia Internet.
Mediante NAT, el origen se transforma para representar la dirección utilizada por la Raspberry en su conexión externa.
Cuando vuelve la respuesta, la Raspberry mantiene el estado necesario para relacionarla con la conexión original y entregarla nuevamente a `192.168.4.123`.

## 8.2. ¿Por qué necesitamos NAT?

Porque los equipos de la LAN utilizan direcciones privadas.
NAT permite que varios dispositivos internos compartan la conexión externa disponible en la Raspberry.

## 8.3. MASQUERADE

Utilizamos `MASQUERADE` como modalidad de NAT:

```text
iptables -t nat -A POSTROUTING -o bnep0 -j MASQUERADE
```

`MASQUERADE` resulta adecuado cuando la dirección de salida puede cambiar.

En nuestro caso la conexión externa proviene del celular y la dirección de `bnep0` puede ser asignada dinámicamente.

---

# 9. iptables

`iptables` permite establecer reglas de filtrado y traducción de tráfico.

En este TP nos interesan principalmente:
- la tabla `nat`;
- la cadena `POSTROUTING`;
- la cadena `FORWARD`.

## 9.1. POSTROUTING

`POSTROUTING` se aplica cuando el paquete ya está siendo preparado para salir.
La regla de NAT se aplica sobre los paquetes que salen por `bnep0`.
Por eso:

```text
-o bnep0
```

selecciona la interfaz de salida hacia Internet.

## 9.2. FORWARD

La cadena `FORWARD` se utiliza para paquetes que atraviesan la Raspberry.
No son paquetes destinados a la Raspberry misma.

Ejemplo:

```text
Notebook -> Raspberry -> Internet
```

El paquete está pasando por la Raspberry, por lo que pertenece al flujo `FORWARD`.

---

# 10. Reglas de forwarding

Para permitir que la red local salga por Bluetooth se necesitan reglas que permitan:

```text
eth0 → bnep0  y  wlan0 → bnep0
```

Esto permite que tanto los clientes Ethernet como los clientes Wi-Fi utilicen la conexión de Internet del celular.

También necesitamos permitir las respuestas:

```text
bnep0 → eth0 y bnep0 → wlan0
```
cuando esas respuestas pertenecen a conexiones iniciadas desde la red interna.
Para eso se utiliza el estado:

```text
RELATED,ESTABLISHED
```

---

# 11. RELATED y ESTABLISHED

El seguimiento de conexiones permite distinguir entre:
- tráfico que pertenece a una conexión existente;
- tráfico relacionado con una conexión existente;
- nuevas conexiones.

Si una notebook inicia una conexión:
```text
LAN → Internet
```
la respuesta debe poder volver:
```text
Internet → LAN
```

Pero no queremos abrir indiscriminadamente la red local a cualquier conexión nueva iniciada desde Internet.

Por eso las reglas de retorno permiten tráfico `RELATED,ESTABLISHED`.
La idea de seguridad es:

```text
LAN ─────► Internet       permitido

Internet ─────► respuesta
                permitido si pertenece
                a una conexión existente

Internet ─────► conexión nueva cualquiera
                no habilitada por esta regla
```

---

# 12. Persistencia de iptables

Una configuración temporal puede funcionar hasta el siguiente reinicio.

Por eso se instala:

```text
iptables-persistent
```

y se guardan las reglas con:

```text
netfilter-persistent save
```

El objetivo es que las reglas de NAT y forwarding vuelvan a estar disponibles después de reiniciar la Raspberry.

---

# 13. Wi-Fi como Access Point

La interfaz `wlan0` inicialmente no crea automáticamente una red Wi-Fi propia.

Necesitamos software que implemente el comportamiento de un **Access Point**.
Para eso utilizamos:

```text
hostapd
```

## 13.1. ¿Qué es un Access Point?

Es un dispositivo que crea una red inalámbrica a la cual otros dispositivos pueden conectarse.
La Raspberry deja de ser simplemente un cliente Wi-Fi y pasa a actuar como punto de acceso.

---

# 14. Configuración de hostapd

Se instala:
```text
hostapd
```

y se configura `/etc/hostapd/hostapd.conf`.

La configuración define, entre otras cosas:
- interfaz utilizada;
- driver;
- SSID;
- modo de radio;
- canal;
- método de seguridad;
- contraseña;
- mecanismo de autenticación;
- cifrado.

Por ejemplo:

```text
interface=wlan0
driver=nl80211
ssid=Grupo4_2026  # Es el nombre visible de la red Wi-Fi.
hw_mode=g
channel=7  # Determina el canal inalámbrico utilizado por el Access Point.
wpa=2 # Es el mecanismo utilizado para proteger el acceso a la red.
wpa_passphrase=accfm2026
wpa_key_mgmt=WPA-PSK  # PSK significa **Pre-Shared Key**.
wpa_pairwise=TKIP
rsn_pairwise=CCMP
```

---

# 15. Activación de hostapd

En el sistema se indica dónde está el archivo de configuración:

```text
DAEMON_CONF="/etc/hostapd/hostapd.conf"
```

Después se quita el bloqueo del servicio:

```text
systemctl unmask hostapd
```

Se habilita para el arranque:

```text
systemctl enable hostapd
```

Y se inicia inmediatamente:

```text
systemctl start hostapd
```

La diferencia es:

- `unmask`: permite que el servicio pueda ejecutarse;
- `enable`: hace que arranque automáticamente;
- `start`: lo arranca ahora.

---

# 16. DHCP

El DHCP ya había sido configurado en una entrega anterior y se mantiene en esta arquitectura.

DHCP significa **Dynamic Host Configuration Protocol**.
Su función es proporcionar automáticamente a los clientes la configuración necesaria para participar en la red.

Entre otros datos puede entregar:

- dirección IP;
- máscara de red;
- gateway;
- servidores DNS.

Por ejemplo:

```text
IP:
192.168.4.123

Máscara:
255.255.255.0

Gateway:
192.168.4.1

DNS:
8.8.8.8
1.1.1.1
```

Sin DHCP, cada equipo tendría que configurarse manualmente.

---

# 17. Gateway

El **gateway predeterminado** es el dispositivo al cual un equipo entrega los paquetes destinados a redes que no conoce directamente.

En nuestra arquitectura, el gateway de los clientes es la Raspberry.


Cuando la notebook quiere comunicarse con una dirección externa, utiliza la Raspberry como siguiente salto.

---

# 18. DNS

## 18.1. ¿Qué es DNS?

DNS significa **Domain Name System**.

Su función principal es traducir nombres de dominio a direcciones IP.

Por ejemplo:

```text
google.com -> DNS -> dirección IP
```

Los seres humanos utilizan nombres como:

```text
google.com
```

pero las conexiones de red necesitan direcciones IP.

DNS resuelve esa diferencia.

---

# 20. DNS en nuestra arquitectura

El DHCP informa a los clientes qué servidores DNS deben utilizar.

En la configuración planteada:

```text
option domain-name-servers 8.8.8.8, 1.1.1.1;
```

Por lo tanto, cuando un cliente recibe su configuración mediante DHCP, también conoce los servidores que puede consultar para resolver nombres.

La Raspberry también debe poder resolver nombres por sí misma, por lo que se configuran servidores DNS en:

```text
/etc/resolv.conf
```

Por ejemplo:

```text
nameserver 8.8.8.8
nameserver 1.1.1.1
```

---

# 21. ¿Por qué usamos 8.8.8.8 y 1.1.1.1?

Son servidores DNS públicos.
La idea es proporcionar servidores externos capaces de responder consultas DNS.
No son los responsables de proporcionar la conexión a Internet.
Su función es específicamente resolver nombres.
Por eso no hay que confundir:

---

# 25. Persistencia

No alcanza con que el router funcione durante una sesión.
El objetivo de una configuración completa es que después de reiniciar la Raspberry vuelva a estar disponible.
Por eso cada parte tiene su mecanismo de persistencia:

### IP forwarding
Se deja configurado en:

```text
/etc/sysctl.conf
```

con:

```text
net.ipv4.ip_forward=1
```

### iptables
Se instala:

```text
iptables-persistent
```

y se guardan las reglas.

### hostapd
Se habilita mediante:

```text
systemctl enable hostapd
```

### DHCP

Se mantiene como servicio configurado de la entrega anterior.

---

# 26. Qué instalamos y para qué

| Elemento | Función |
|---|---|
| `bluez-tools` | Herramientas necesarias para utilizar Bluetooth PAN mediante `bt-pan` |
| `hostapd` | Convierte `wlan0` en Access Point |
| `iptables` | Permite configurar reglas de firewall, forwarding y NAT |
| `iptables-persistent` | Guarda las reglas de iptables para los reinicios |
| DHCP existente | Configura automáticamente a los clientes |
| Bluetooth PAN | Transporta la conexión de Internet desde el celular |
| `bnep0` | Interfaz de red creada para la conexión Bluetooth PAN |

---