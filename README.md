# -Ataque-DCHP-Spoofing

<img width="654" height="276" alt="image" src="https://github.com/user-attachments/assets/be0099db-ab2b-4715-9a78-80a0ec8f7b6b" />


**LABORATORIO DE SEGURIDAD DE REDES**

**DHCP SPOOFING**

_Documentación Técnica Profesional_

**Estudiante:**

**Heldry Terrero**

Matrícula: 2025-0719

Materia: Seguridad de Redes

Fecha: Junio 2026

  
  

# Aviso de Uso Responsable

|   |
|---|
|**⚠  AVISO IMPORTANTE — LEA ANTES DE UTILIZAR ESTE MATERIAL**<br><br>Este proyecto fue desarrollado únicamente con fines educativos, académicos<br><br>y de laboratorio controlado, en el marco de la asignatura Seguridad de Redes.<br><br>Los scripts, comandos y técnicas incluidos en este repositorio deben ejecutarse<br><br>SOLAMENTE en entornos propios o autorizados, tales como:<br><br>   • Simuladores: PNetLab, GNS3, EVE-NG<br><br>   • Laboratorios internos de práctica académica<br><br>   • Redes virtuales de prueba bajo supervisión docente<br><br>QUEDA ESTRICTAMENTE PROHIBIDO:<br><br>   • Utilizar este material en redes públicas, corporativas o de terceros<br><br>     sin autorización explícita y por escrito.<br><br>   • Interceptar, alterar o interrumpir comunicaciones ajenas.<br><br>   • Aplicar estas técnicas con fines maliciosos o fraudulentos.<br><br>El uso indebido de estas herramientas puede constituir un delito tipificado<br><br>en las leyes de ciberseguridad y delitos informáticos vigentes.<br><br>El autor de este material no se hace responsable del uso indebido del mismo.|

# Documentación Técnica — Ataque DHCP Spoofing

|**Campo**|**Valor**|
|---|---|
|Estudiante|Heldry Terrero|
|Matrícula|2025-0719|
|Materia|Seguridad de Redes|
|Script|dhcp_spoofing.py|
|Fecha|Junio 2026|
|Plataforma|PNetLab — Kali Linux|

# 1. Objetivo del Laboratorio

Demostrar cómo un servidor DHCP malicioso puede suplantar al servidor legítimo y asignar parámetros de red falsos a los clientes, redirigiendo todo su tráfico hacia el atacante.

# 2. Objetivo del Script

Levantar un servidor DHCP falso que responda a solicitudes DHCP DISCOVER y REQUEST antes que el servidor legítimo, entregando a los clientes una dirección IP del pool del atacante junto con un gateway y DNS maliciosos que apuntan al equipo del atacante.

# 3. Requisitos

## 3.1 Software

•        Python 3.7 o superior

•        Scapy 2.4.3: sudo apt install python3-scapy

•        Kali Linux con interfaz eth1 conectada al switch

•        Privilegios de root (sudo)

## 3.2 Red

•        Atacante: 20.25.7.100/24 en eth1

•        Víctima: 20.25.7.10/24

•        Gateway/Router: 20.25.7.1/24

•        Red: 20.25.7.0/24

# 4. Parámetros del Script

|**Parámetro**|**Descripción**|**Default**|
|---|---|---|
|-i / --iface|Interfaz de red|Requerido|
|--pool-start|Inicio del pool de IPs|20.25.7.210|
|--pool-end|Fin del pool de IPs|20.25.7.250|
|--server-ip|IP del servidor DHCP falso|20.25.7.100|
|--gateway|Gateway malicioso a entregar|20.25.7.100|
|--dns|DNS malicioso a entregar|20.25.7.100|
|--subnet|Máscara de subred|255.255.255.0|
|--lease-time|Tiempo de lease en segundos|3600|

# 5. Cómo se Ejecutó el Script

**Comando utilizado durante la demostración:**

Router(config)# no service dhcp

(Windows) ipconfig /release

sudo python3 dhcp_spoofing.py -i eth1 --pool-start 20.25.7.210 --pool-end 20.25.7.250

(Windows) ipconfig /renew

|   |
|---|
|**Resultado esperado en pantalla**<br><br>[+] Servidor DHCP falso activo:<br><br>    Gateway : 20.25.7.100  <-- MALICIOSO<br><br>    DNS     : 20.25.7.100  <-- MALICIOSO<br><br>[DISCOVER] Cliente: 50:18:67:00:05:00<br><br>  [OFFER x3] -> 50:18:67:00:05:00 \| IP: 20.25.7.210 \| GW: 20.25.7.100<br><br>  [ACK x3 #1] -> IP: 20.25.7.210 \| GW: 20.25.7.100|

# 6. Funcionamiento del Ataque

El script escucha paquetes UDP en los puertos 67/68 (DHCP). Al recibir un DISCOVER, asigna una IP del pool y envía un OFFER con el gateway y DNS maliciosos. Al recibir el REQUEST, confirma con un ACK. Los paquetes se envían 3 veces para garantizar que lleguen antes que el servidor legítimo. El cliente obtiene conectividad pero todo su tráfico pasa por el atacante.

•        Paso 1: Se deshabilita el servidor DHCP legítimo del router (no service dhcp).

•        Paso 2: El cliente Windows libera su IP actual (ipconfig /release).

•        Paso 3: El script inicia y escucha solicitudes DHCP en el puerto 67.

•        Paso 4: Al llegar DHCP DISCOVER: se asigna IP del pool y se envía OFFER x3.

•        Paso 5: Al llegar DHCP REQUEST: se confirma con ACK x3 con GW=20.25.7.100.

•        Paso 6: El cliente configura su red con los parámetros maliciosos.

# 7. Verificación del Ataque

**Para confirmar que el ataque fue exitoso, se ejecutaron los siguientes comandos:**

(Windows) ipconfig /all

Verificar: Default Gateway = 20.25.7.100

Verificar: DHCP Server = 20.25.7.100

Verificar: IP en rango 20.25.7.210-250

|   |
|---|
|**¿Qué se debe observar?**<br><br>Default Gateway cambia de 20.25.7.1 a 20.25.7.100 (atacante).<br><br>DHCP Server muestra 20.25.7.100 en vez de 20.25.7.1.<br><br>La IP asignada está en el rango 210-250 definido por el atacante.|

# 8. Contramedidas

DHCP Snooping actúa como firewall para mensajes DHCP. Solo permite respuestas DHCP desde puertos marcados como 'trusted' (el uplink hacia el router legítimo). Cualquier servidor DHCP conectado a un puerto untrusted es bloqueado automáticamente.

Switch(config)# ip dhcp snooping

Switch(config)# ip dhcp snooping vlan 1

Switch(config)# no ip dhcp snooping information option

Switch(config-if)# ip dhcp snooping trust         ! Solo en uplink al router

Switch(config-if)# ip dhcp snooping limit rate 15 ! En puertos de usuario

# 9. Conclusión

El DHCP Spoofing es uno de los ataques más efectivos en redes locales porque compromete la configuración de red completa del cliente de forma transparente. DHCP Snooping, disponible en todos los switches Cisco gestionados, es la contramedida estándar y debe activarse en toda red corporativa.  
  
Link de GitHub: https://github.com/HeldryRoot/-Ataque-DCHP-Spoofing.git

Link del Video de Youtube: https://youtu.be/3qdY6MZp_2Q?si=jQU-hClxuFCtpr1Z

**Heldry Terrero — Matrícula 2025-0719 — Seguridad de Redes — Junio 2026**
