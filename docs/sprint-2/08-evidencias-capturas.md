# 8. Índice de capturas y evidencias del Sprint 2

Este documento centraliza las capturas que deben incorporarse al repositorio. La lista se ha preparado siguiendo las tareas 2 a 7 del PDF de Sprint 2. Las capturas deben ser reales y mostrar el comando o ventana y su resultado.

**Carpeta de imágenes:** `img/sprint-2/`

**Estado:** todas las evidencias aparecen inicialmente como pendientes. Cambiaremos su estado cuando se suba la captura correspondiente.

> **Cómo añadir imágenes sin alterar el documento:** no pegues imágenes dentro de tablas Markdown. Cada evidencia tiene su propio bloque debajo. Sube el archivo a `img/sprint-2/` y coloca el enlace de imagen en el bloque indicado, manteniendo el resto del texto y el orden.

## 8.1. Capturas generales de VirtualBox

### 00 — Máquinas virtuales
- **Archivo:** `00-virtualbox-maquinas.png`
- **Captura:** Vista de VirtualBox donde se identifiquen las cinco máquinas virtuales.
- **Estado:** Pendiente

**Imagen:**
<!-- Insertar aquí 00-virtualbox-maquinas.png -->
`![VirtualBox: cinco máquinas](../../img/sprint-2/00-virtualbox-maquinas.png)`

### 01 — Recursos de las máquinas
- **Archivo:** `01-virtualbox-recursos.png`
- **Captura:** Configuración de RAM, procesadores y disco de las cinco máquinas. Puede hacerse en varias capturas si no cabe todo.
- **Estado:** Pendiente

**Imagen:**
<!-- Insertar aquí 01-virtualbox-recursos.png -->
`![Recursos de las máquinas virtuales](../../img/sprint-2/01-virtualbox-recursos.png)`

### 02 — Adaptadores de red
- **Archivo:** `02-virtualbox-redes.png`
- **Captura:** Adaptadores de red de las máquinas: NAT, TecnoVal-LAN y TecnoVal-DMZ según corresponda.
- **Estado:** Pendiente

**Imagen:**
<!-- Insertar aquí 02-virtualbox-redes.png -->
`![Redes de VirtualBox](../../img/sprint-2/02-virtualbox-redes.png)`

## 8.2. TV-COMMS — servidor de comunicaciones Ubuntu

### 03 — Sesión e identificación
- **Archivo:** `03-tv-comms-sesion.png`
- **Captura:** Sesión iniciada mostrando `hostname` y `whoami`.
- **Estado:** Pendiente

**Imagen:**
<!-- Insertar aquí 03-tv-comms-sesion.png -->
`![TV-COMMS: identificación](../../img/sprint-2/03-tv-comms-sesion.png)`

### 04 — Interfaces de red
- **Archivo:** `04-tv-comms-interfaces.png`
- **Captura:** Salida de `ip -br address`, identificando las interfaces exterior, LAN y DMZ.
- **Estado:** Pendiente

**Imagen:**
<!-- Insertar aquí 04-tv-comms-interfaces.png -->
`![TV-COMMS: interfaces](../../img/sprint-2/04-tv-comms-interfaces.png)`

### 05 — Tabla de rutas
- **Archivo:** `05-tv-comms-rutas.png`
- **Captura:** Salida de `ip route`, mostrando las rutas LAN, DMZ y la ruta predeterminada exterior.
- **Estado:** Pendiente

**Imagen:**
<!-- Insertar aquí 05-tv-comms-rutas.png -->
`![TV-COMMS: rutas](../../img/sprint-2/05-tv-comms-rutas.png)`

### 06 — IPv4 forwarding
- **Archivo:** `06-tv-comms-forwarding.png`
- **Captura:** Salida de `sysctl net.ipv4.ip_forward`, con valor `1`.
- **Estado:** Pendiente

**Imagen:**
<!-- Insertar aquí 06-tv-comms-forwarding.png -->
`![TV-COMMS: forwarding](../../img/sprint-2/06-tv-comms-forwarding.png)`

### 07 — Forwarding después del reinicio
- **Archivo:** `07-tv-comms-forwarding-reinicio.png`
- **Captura:** Comprobación del valor `1` después de reiniciar el servidor.
- **Estado:** Pendiente

**Imagen:**
<!-- Insertar aquí 07-tv-comms-forwarding-reinicio.png -->
`![TV-COMMS: forwarding tras reinicio](../../img/sprint-2/07-tv-comms-forwarding-reinicio.png)`

### 08 — Pasarela exterior
- **Archivo:** `08-tv-comms-pasarela-exterior.png`
- **Captura:** Salida de `ip route show default` y ping a la pasarela exterior real.
- **Estado:** Pendiente

**Imagen:**
<!-- Insertar aquí 08-tv-comms-pasarela-exterior.png -->
`![TV-COMMS: pasarela exterior](../../img/sprint-2/08-tv-comms-pasarela-exterior.png)`

### 09 — Configuración DHCP
- **Archivo:** `09-tv-comms-dhcp-config.png`
- **Captura:** Archivo de configuración DHCP utilizado, mostrando red, rango, pasarela, tiempo de concesión e interfaz LAN.
- **Estado:** Pendiente

**Imagen:**
<!-- Insertar aquí 09-tv-comms-dhcp-config.png -->
`![TV-COMMS: configuración DHCP](../../img/sprint-2/09-tv-comms-dhcp-config.png)`

### 10 — Estado del servicio DHCP
- **Archivo:** `10-tv-comms-dhcp-estado.png`
- **Captura:** Estado del servicio DHCP y comprobación de que escucha únicamente en la LAN.
- **Estado:** Pendiente

**Imagen:**
<!-- Insertar aquí 10-tv-comms-dhcp-estado.png -->
`![TV-COMMS: estado DHCP](../../img/sprint-2/10-tv-comms-dhcp-estado.png)`

### 11 — Concesiones DHCP
- **Archivo:** `11-tv-comms-dhcp-concesiones.png`
- **Captura:** Registro de concesiones con IP y MAC de los dos clientes y tiempo de concesión.
- **Estado:** Pendiente

**Imagen:**
<!-- Insertar aquí 11-tv-comms-dhcp-concesiones.png -->
`![TV-COMMS: concesiones DHCP](../../img/sprint-2/11-tv-comms-dhcp-concesiones.png)`

## 8.3. TV-SRVINT — servidor interno Windows Server 2022

### 12 — Sesión e identificación
- **Archivo:** `12-tv-srvint-sesion.png`
- **Captura:** Sesión iniciada mostrando `hostname` y `whoami`.
- **Estado:** Pendiente

**Imagen:**
<!-- Insertar aquí 12-tv-srvint-sesion.png -->
`![TV-SRVINT: identificación](../../img/sprint-2/12-tv-srvint-sesion.png)`

### 13 — Configuración de red
- **Archivo:** `13-tv-srvint-red.png`
- **Captura:** Salida de `ipconfig /all`, mostrando IP fija `192.168.10.10`, máscara y puerta de enlace `192.168.10.1`.
- **Estado:** Pendiente

**Imagen:**
<!-- Insertar aquí 13-tv-srvint-red.png -->
`![TV-SRVINT: configuración de red](../../img/sprint-2/13-tv-srvint-red.png)`

**Configuración prevista:** IP fija `192.168.10.10/24`, puerta de enlace `192.168.10.1`. No instalar Active Directory ni unir equipos al dominio en este sprint.

## 8.4. TV-CLIENT-WIN — cliente Windows 11 Pro

### 14 — Sesión e identificación
- **Archivo:** `14-tv-client-win-sesion.png`
- **Captura:** Sesión iniciada mostrando `hostname` y `whoami`.
- **Estado:** Pendiente

**Imagen:**
<!-- Insertar aquí 14-tv-client-win-sesion.png -->
`![TV-CLIENT-WIN: identificación](../../img/sprint-2/14-tv-client-win-sesion.png)`

### 15 — Configuración DHCP
- **Archivo:** `15-tv-client-win-dhcp.png`
- **Captura:** Comandos `ipconfig /release`, `ipconfig /renew` e `ipconfig /all`, mostrando la IP recibida por DHCP, máscara y puerta de enlace.
- **Estado:** Pendiente

**Imagen:**
<!-- Insertar aquí 15-tv-client-win-dhcp.png -->
`![TV-CLIENT-WIN: DHCP](../../img/sprint-2/15-tv-client-win-dhcp.png)`

### 16 — Tabla de rutas
- **Archivo:** `16-tv-client-win-rutas.png`
- **Captura:** Salida de `route print -4`, mostrando la ruta de la LAN.
- **Estado:** Pendiente

**Imagen:**
<!-- Insertar aquí 16-tv-client-win-rutas.png -->
`![TV-CLIENT-WIN: rutas](../../img/sprint-2/16-tv-client-win-rutas.png)`

## 8.5. TV-CLIENT-LINUX — cliente Debian 13

### 17 — Sesión e identificación
- **Archivo:** `17-tv-client-linux-sesion.png`
- **Captura:** Sesión iniciada mostrando `hostnamectl` y `whoami`.
- **Estado:** Pendiente

**Imagen:**
<!-- Insertar aquí 17-tv-client-linux-sesion.png -->
`![TV-CLIENT-LINUX: identificación](../../img/sprint-2/17-tv-client-linux-sesion.png)`

### 18 — Configuración DHCP
- **Archivo:** `18-tv-client-linux-dhcp.png`
- **Captura:** Salidas de `ip -br address`, `ip route` y, si está disponible, `nmcli device show`, mostrando los datos recibidos por DHCP.
- **Estado:** Pendiente

**Imagen:**
<!-- Insertar aquí 18-tv-client-linux-dhcp.png -->
`![TV-CLIENT-LINUX: DHCP](../../img/sprint-2/18-tv-client-linux-dhcp.png)`

## 8.6. TV-DMZ — servidor Ubuntu de la DMZ

### 19 — Sesión e identificación
- **Archivo:** `19-tv-dmz-sesion.png`
- **Captura:** Sesión iniciada mostrando `hostnamectl` y `whoami`.
- **Estado:** Pendiente

**Imagen:**
<!-- Insertar aquí 19-tv-dmz-sesion.png -->
`![TV-DMZ: identificación](../../img/sprint-2/19-tv-dmz-sesion.png)`

### 20 — Dirección IP
- **Archivo:** `20-tv-dmz-red.png`
- **Captura:** Salida de `ip -br address`, mostrando IP fija `192.168.30.10/24`.
- **Estado:** Pendiente

**Imagen:**
<!-- Insertar aquí 20-tv-dmz-red.png -->
`![TV-DMZ: dirección IP](../../img/sprint-2/20-tv-dmz-red.png)`

### 21 — Tabla de rutas
- **Archivo:** `21-tv-dmz-rutas.png`
- **Captura:** Salida de `ip route`, mostrando la ruta predeterminada vía `192.168.30.1`.
- **Estado:** Pendiente

**Imagen:**
<!-- Insertar aquí 21-tv-dmz-rutas.png -->
`![TV-DMZ: rutas](../../img/sprint-2/21-tv-dmz-rutas.png)`

## 8.7. Pruebas de conectividad

Las pruebas deben mostrar el equipo desde el que se ejecuta el comando, el destino y el resultado. Realizarlas cuando estén encendidos los equipos implicados.

### 22 — Cliente LAN a TV-SRVINT
- **Archivo:** `22-prueba-cliente-a-tv-srvint.png`
- **Prueba:** Desde un cliente LAN, ping a `192.168.10.10`.
- **Resultado esperado:** Respuesta del servidor interno.
- **Estado:** Pendiente

**Imagen:**
<!-- Insertar aquí 22-prueba-cliente-a-tv-srvint.png -->
`![Prueba cliente a TV-SRVINT](../../img/sprint-2/22-prueba-cliente-a-tv-srvint.png)`

### 23 — Cliente LAN a TV-COMMS
- **Archivo:** `23-prueba-cliente-a-tv-comms-lan.png`
- **Prueba:** Desde un cliente LAN, ping a `192.168.10.1`.
- **Resultado esperado:** Respuesta de la interfaz LAN de TV-COMMS.
- **Estado:** Pendiente

**Imagen:**
<!-- Insertar aquí 23-prueba-cliente-a-tv-comms-lan.png -->
`![Prueba cliente a TV-COMMS LAN](../../img/sprint-2/23-prueba-cliente-a-tv-comms-lan.png)`

### 24 — TV-DMZ a TV-COMMS
- **Archivo:** `24-prueba-tv-dmz-a-tv-comms.png`
- **Prueba:** Desde TV-DMZ, ping a `192.168.30.1`.
- **Resultado esperado:** Respuesta de la interfaz DMZ de TV-COMMS.
- **Estado:** Pendiente

**Imagen:**
<!-- Insertar aquí 24-prueba-tv-dmz-a-tv-comms.png -->
`![Prueba TV-DMZ a TV-COMMS](../../img/sprint-2/24-prueba-tv-dmz-a-tv-comms.png)`

### 25 — Cliente LAN a TV-DMZ
- **Archivo:** `25-prueba-cliente-a-tv-dmz.png`
- **Prueba:** Desde un cliente LAN, ping a `192.168.30.10` y `tracert -d 192.168.30.10` en Windows, o `tracepath -n 192.168.30.10` en Linux si está disponible.
- **Resultado esperado:** Conectividad por IP a través de TV-COMMS.
- **Estado:** Pendiente

**Imagen:**
<!-- Insertar aquí 25-prueba-cliente-a-tv-dmz.png -->
`![Prueba cliente a TV-DMZ](../../img/sprint-2/25-prueba-cliente-a-tv-dmz.png)`

Si un ping falla, comprobar primero la IP, la ruta y el cortafuegos. Registrar la incidencia y no presentar una prueba fallida como correcta.

## 8.8. Diagrama y seguimiento

### Topología del Sprint 2
- **Archivo:** `topologia-sprint-2.svg`
- **Recurso:** Diagrama actualizado con las cinco máquinas, redes y direcciones reales.
- **Estado:** Revisar

### 26 — Trello final
- **Archivo:** `26-trello-final.png`
- **Captura:** Captura final del tablero Trello con las listas Pendent, En procés y Finalitzat y el estado real de las tareas.
- **Estado:** Pendiente

**Imagen:**
<!-- Insertar aquí 26-trello-final.png -->
`![Trello: estado final del Sprint 2](../../img/sprint-2/26-trello-final.png)`

## 8.9. Cómo insertar cada captura en Markdown

1. Guarda la captura con el nombre exacto indicado en este índice.
2. Súbela a la carpeta `img/sprint-2/` del repositorio.
3. En el bloque **Imagen** de la evidencia correspondiente, elimina el comentario `<!-- Insertar aquí ... -->` y los acentos graves que rodean el enlace de imagen.
4. Deja el enlace como Markdown normal, por ejemplo:

```markdown
![TV-COMMS: interfaces](../../img/sprint-2/04-tv-comms-interfaces.png)

*Figura 4. Interfaces exterior, LAN y DMZ del servidor TV-COMMS.*
```

5. No pegues la imagen dentro de una tabla ni cambies el orden de los apartados. La imagen aparecerá justo debajo de la descripción de su evidencia.

No basta con guardar las imágenes en la carpeta: el PDF pide que estén insertadas en los documentos correspondientes y acompañadas de un pie que explique qué demuestran.

## 8.10. Reglas para las evidencias

- Mostrar el comando completo y su resultado siempre que sea una captura de consola.
- Identificar el equipo al que pertenece cada captura.
- No modificar los resultados ni crear capturas ficticias.
- No subir contraseñas, claves, discos virtuales ni imágenes ISO.
- Si una captura contiene demasiada información, dividirla en dos imágenes legibles.
- Actualizar la tabla de pruebas de `06-proves-connectivitat.md` con el resultado obtenido y el nombre del archivo de evidencia.
