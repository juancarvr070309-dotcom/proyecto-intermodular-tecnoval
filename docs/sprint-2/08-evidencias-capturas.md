# 8. Índice de capturas y evidencias del Sprint 2

Este documento centraliza las capturas que deben incorporarse al repositorio. La lista se ha preparado siguiendo las tareas 2 a 7 del PDF de Sprint 2. Las capturas deben ser reales y mostrar el comando o ventana y su resultado.

**Carpeta de imágenes:** `img/sprint-2/`

**Estado:** todas las evidencias aparecen inicialmente como pendientes. Cambiaremos su estado cuando se suba la captura correspondiente.

## 8.1. Capturas generales de VirtualBox

| Archivo | Captura que debe añadirse | Estado |
|---|---|---|
| `00-virtualbox-maquinas.png` | Vista de VirtualBox donde se identifiquen las cinco máquinas virtuales. | Pendiente |
| `01-virtualbox-recursos.png` | Configuración de RAM, procesadores y disco de las cinco máquinas. Puede hacerse en varias capturas si no cabe todo. | Pendiente |
| `02-virtualbox-redes.png` | Adaptadores de red de las máquinas: NAT, TecnoVal-LAN y TecnoVal-DMZ según corresponda. | Pendiente |

## 8.2. TV-COMMS — servidor de comunicaciones Ubuntu

| Archivo | Captura que debe añadirse | Estado |
|---|---|---|
| `03-tv-comms-sesion.png` | Sesión iniciada mostrando `hostname` y `whoami`. | Pendiente |
| `04-tv-comms-interfaces.png` | Salida de `ip -br address`, identificando las interfaces exterior, LAN y DMZ. | Pendiente |
| `05-tv-comms-rutas.png` | Salida de `ip route`, mostrando las rutas LAN, DMZ y la ruta predeterminada exterior. | Pendiente |
| `06-tv-comms-forwarding.png` | Salida de `sysctl net.ipv4.ip_forward`, con valor `1`. | Pendiente |
| `07-tv-comms-forwarding-reinicio.png` | Comprobación del valor `1` después de reiniciar el servidor. | Pendiente |
| `08-tv-comms-pasarela-exterior.png` | Salida de `ip route show default` y ping a la pasarela exterior real. | Pendiente |
| `09-tv-comms-dhcp-config.png` | Archivo de configuración DHCP utilizado, mostrando red, rango, pasarela, tiempo de concesión e interfaz LAN. | Pendiente |
| `10-tv-comms-dhcp-estado.png` | Estado del servicio DHCP y comprobación de que escucha únicamente en la LAN. | Pendiente |
| `11-tv-comms-dhcp-concesiones.png` | Registro de concesiones con IP y MAC de los dos clientes y tiempo de concesión. | Pendiente |

## 8.3. TV-SRVINT — servidor interno Windows Server 2022

| Archivo | Captura que debe añadirse | Estado |
|---|---|---|
| `12-tv-srvint-sesion.png` | Sesión iniciada mostrando `hostname` y `whoami`. | Pendiente |
| `13-tv-srvint-red.png` | Salida de `ipconfig /all`, mostrando IP fija `192.168.10.10`, máscara y puerta de enlace `192.168.10.1`. | Pendiente |

**Configuración prevista:** IP fija `192.168.10.10/24`, puerta de enlace `192.168.10.1`. No instalar Active Directory ni unir equipos al dominio en este sprint.

## 8.4. TV-CLIENT-WIN — cliente Windows 11 Pro

| Archivo | Captura que debe añadirse | Estado |
|---|---|---|
| `14-tv-client-win-sesion.png` | Sesión iniciada mostrando `hostname` y `whoami`. | Pendiente |
| `15-tv-client-win-dhcp.png` | Comandos `ipconfig /release`, `ipconfig /renew` e `ipconfig /all`, mostrando la IP recibida por DHCP, máscara y puerta de enlace. | Pendiente |
| `16-tv-client-win-rutas.png` | Salida de `route print -4`, mostrando la ruta de la LAN. | Pendiente |

## 8.5. TV-CLIENT-LINUX — cliente Debian 13

| Archivo | Captura que debe añadirse | Estado |
|---|---|---|
| `17-tv-client-linux-sesion.png` | Sesión iniciada mostrando `hostnamectl` y `whoami`. | Pendiente |
| `18-tv-client-linux-dhcp.png` | Salidas de `ip -br address`, `ip route` y, si está disponible, `nmcli device show`, mostrando los datos recibidos por DHCP. | Pendiente |

## 8.6. TV-DMZ — servidor Ubuntu de la DMZ

| Archivo | Captura que debe añadirse | Estado |
|---|---|---|
| `19-tv-dmz-sesion.png` | Sesión iniciada mostrando `hostnamectl` y `whoami`. | Pendiente |
| `20-tv-dmz-red.png` | Salida de `ip -br address`, mostrando IP fija `192.168.30.10/24`. | Pendiente |
| `21-tv-dmz-rutas.png` | Salida de `ip route`, mostrando la ruta predeterminada vía `192.168.30.1`. | Pendiente |

## 8.7. Pruebas de conectividad

Las pruebas deben mostrar el equipo desde el que se ejecuta el comando, el destino y el resultado. Realizarlas cuando estén encendidos los equipos implicados.

| Archivo | Origen y prueba | Resultado esperado | Estado |
|---|---|---|---|
| `22-prueba-cliente-a-tv-srvint.png` | Un cliente LAN: ping a `192.168.10.10`. | Respuesta del servidor interno. | Pendiente |
| `23-prueba-cliente-a-tv-comms-lan.png` | Un cliente LAN: ping a `192.168.10.1`. | Respuesta de la interfaz LAN de TV-COMMS. | Pendiente |
| `24-prueba-tv-dmz-a-tv-comms.png` | TV-DMZ: ping a `192.168.30.1`. | Respuesta de la interfaz DMZ de TV-COMMS. | Pendiente |
| `25-prueba-cliente-a-tv-dmz.png` | Cliente LAN: ping a `192.168.30.10` y `tracert -d 192.168.30.10` en Windows, o `tracepath -n 192.168.30.10` en Linux si está disponible. | Conectividad por IP a través de TV-COMMS. | Pendiente |

Si un ping falla, comprobar primero la IP, la ruta y el cortafuegos. Registrar la incidencia y no presentar una prueba fallida como correcta.

## 8.8. Diagrama y seguimiento

| Archivo | Captura o recurso | Estado |
|---|---|---|
| `topologia-sprint-2.svg` | Diagrama actualizado con las cinco máquinas, redes y direcciones reales. | Revisar |
| `26-trello-final.png` | Captura final del tablero Trello con las listas Pendent, En procés y Finalitzat y el estado real de las tareas. | Pendiente |

## 8.9. Cómo insertar cada captura en Markdown

Cuando subas una imagen a `img/sprint-2/`, insértala en el apartado correspondiente de su documento con esta estructura:

```markdown
![Descripción breve de la captura](../../img/sprint-2/nombre-del-archivo.png)

*Figura X. Descripción de lo que demuestra la captura.*
```

No basta con guardar las imágenes en la carpeta: el PDF pide que estén insertadas en los documentos correspondientes y acompañadas de un pie que explique qué demuestran.

## 8.10. Reglas para las evidencias

- Mostrar el comando completo y su resultado siempre que sea una captura de consola.
- Identificar el equipo al que pertenece cada captura.
- No modificar los resultados ni crear capturas ficticias.
- No subir contraseñas, claves, discos virtuales ni imágenes ISO.
- Si una captura contiene demasiada información, dividirla en dos imágenes legibles.
- Actualizar la tabla de pruebas de `06-proves-connectivitat.md` con el resultado obtenido y el nombre del archivo de evidencia.
