# Proyecto Intermodular: Nodo Proxmox individual

Esta memoria presenta el resultado técnico del laboratorio por temas: cómo está construido, por qué se tomaron las decisiones y con qué pruebas se ha comprobado. El detalle de cada fase está en su documento enlazado y la cronología completa, con intentos y errores, en la [bitácora](00-bitacora.md). Se completa cada semana a medida que avanza el proyecto.

## 1. Resumen

Se construye un laboratorio de virtualización con Proxmox VE 9.2 instalado dentro de una máquina virtual de VirtualBox (`pve-bernabeu`) en el PC de prácticas. En el nodo se desplegarán un servidor `srv-aso` con Samba y un cliente `cli-linux` para probarlo, a partir de una plantilla de Ubuntu Server. El laboratorio está pensado para practicar la administración de un nodo y de un servicio de red, con automatización, copias y pruebas de seguridad, sin coste de licencias y sin tocar la red del centro. El resultado esperado es un nodo accesible desde el anfitrión, dos máquinas con un servicio funcionando, sus copias restaurables y la documentación necesaria para que otra persona pueda reconstruirlo.

Estado actual: fases 0 a 4 terminadas (inventario, diseño de red, instalación y configuración base del nodo). Este resumen se revisará al cerrar el proyecto.

## 2. Necesidad y objetivos

**Necesidad que atiende el laboratorio:** un alumno de ASIR necesita un entorno propio donde instalar y administrar un hipervisor, desplegar máquinas y ofrecer un servicio de red sin depender del Proxmox del centro y sin riesgo de romper la red del aula. Además tiene que poder demostrar cada paso con evidencias y recuperar el servicio si algo falla.

**Objetivos comprobables:**

- Objetivo 1: nodo Proxmox `pve-bernabeu` instalado y administrable desde el navegador del anfitrión en `https://192.168.60.10:8006`. **Cumplido** (fases 3 y 4).
- Objetivo 2: plantilla de Ubuntu Server y dos máquinas (`srv-aso` 192.168.60.20 y `cli-linux` 192.168.60.30) con IP, hostname y conectividad propios. Pendiente (fases 5 y 6).
- Objetivo 3: servicio Samba en `srv-aso` con la carpeta `/srv/grupo_asir` accesible solo para el grupo `grupo_asir`, probado desde `cli-linux`. Pendiente (fase 7).
- Objetivo 4: scripts Bash y playbook Ansible obligatorios creados y ejecutados. Pendiente (fase 8).
- Objetivo 5: copias de `srv-aso`, `cli-linux` y del servicio en `copias-disco`, con la recuperación de un fichero de prueba y el tiempo registrado. Pendiente (fase 9).
- Objetivo 6: pruebas de rendimiento y de seguridad dentro del laboratorio. Pendiente (fases 10 y 11).

### Alcance y criterios de aceptación

**Incluye:** un nodo Proxmox virtualizado, su red con dos bridges, una plantilla Linux, dos máquinas (servidor y cliente), el servicio Samba, los scripts Bash y el playbook Ansible, las copias y su restauración, y las pruebas de rendimiento y seguridad.

**Queda fuera:** la instalación sobre un equipo físico, el clúster y la alta disponibilidad, la suscripción de Proxmox, las VLAN y cualquier cambio en la red del centro. Tampoco se usa el Proxmox del centro como recurso.

| Resultado | Prueba de aceptación |
|---|---|
| Nodo Proxmox | El panel abre en `https://192.168.60.10:8006` desde el anfitrión y `pvesm status` muestra los almacenamientos activos |
| Red | `ip -br addr` e `ip route` coinciden con el diagrama, y los invitados salen a Internet solo a través del nodo |
| Plantilla y máquinas | Un clon de ensayo arranca con identidad propia, y `srv-aso` y `cli-linux` responden con su IP y hostname |
| Servicio ASO | Desde `cli-linux` un usuario de `grupo_asir` accede a la carpeta compartida y otro usuario no |
| Automatización | Los scripts y el playbook se ejecutan sin errores y su salida queda guardada como evidencia |
| Copias | Existen las copias de `srv-aso`, `cli-linux` y del servicio, y se recupera un fichero de prueba midiendo el tiempo |
| Rendimiento y seguridad | Las pruebas se hacen dentro del laboratorio y sus resultados quedan medidos y explicados |

## 3. Modalidad utilizada

**Virtualizada.** Proxmox VE 9.2 está instalado en la VM `pve-bernabeu` de VirtualBox 7.2.4, en el PC de prácticas.

- **Por qué:** no hay un equipo físico libre para formatear, el PC de prácticas tiene más RAM (15,4 GiB) que el equipo del inventario (8 GB) y el laboratorio queda aislado en una red solo-anfitrión sin tocar la red del aula.
- **Configuración final de la VM:** Linux Debian (64-bit), 3 vCPU, 8 GiB de RAM, virtualización anidada (*Nested VT-x/AMD-V*), paravirtualización KVM y *Nested Paging*. Disco del sistema `pve-bernabeu_1.vdi` (80 GiB dinámico) y disco de copias `pve-datos.vdi` (20 GiB dinámico), los dos en el controlador SATA. Adaptador 1 en NAT y adaptador 2 solo-anfitrión (`vboxnet0`, 192.168.60.1/24 sin DHCP).
- **Cómo se comprobó:** la API del nodo indica 3 CPU de un Intel Core i3-12100 y `grep -Ec '(vmx|svm)' /proc/cpuinfo` devuelve 6, así que Proxmox ve las extensiones de virtualización.
- **Limitaciones:** la virtualización anidada hace las máquinas más lentas que en un equipo físico. Los VDI son dinámicos y crecen en el disco del PC, que también se usa para otras prácticas.

Detalle: [Instalación de Proxmox](03-instalacion-proxmox.md) y [Ficha inicial](00-ficha-inicial.md).

## 4. Inventario de hardware

Se investigaron dos niveles: el equipo físico de la fase 1 y el PC de prácticas donde corre la VM.

| Equipo | CPU | RAM | Disco | Red |
|---|---|---|---|---|
| Equipo de la fase 1 | Intel Pentium G4560, 2 núcleos / 4 hilos, VT-x y EPT | 8 GB DDR4 (2x4 GB, 2 slots libres) | SSD Crucial MX500 de 250 GB | Realtek Gigabit |
| PC de prácticas (anfitrión) | Intel Core i3-12100 (Alder Lake), con VT-x | 15,4 GiB | 428,8 GiB, partición `/dev/sda6` de 198 GB con 65 GiB libres | NAT y solo-anfitrión de VirtualBox |
| VM `pve-bernabeu` | 3 vCPU | 8 GiB | 80 GiB + 20 GiB | `nic0` (NAT) y `nic1` (solo-anfitrión) |

- **Dictamen:** el equipo de la fase 1 cumple los requisitos de Proxmox, pero con 8 GB la RAM es el cuello de botella. El PC de prácticas permite dar 8 GiB a la VM y conservar unos 7 GiB para el anfitrión.
- **Componentes críticos:** RAM (limita cuántas máquinas pueden estar encendidas a la vez), disco (único, sin redundancia) y red (un solo enlace).
- **Limitación:** todo el laboratorio y sus copias dependen del disco físico del PC.

Detalle y fuentes: [Inventario y viabilidad](01-inventario-hardware.md).

## 5. Diseño de red

| Bridge | Puerto | IP | Uso |
|---|---|---|---|
| `vmbr0` | `nic0` (NAT) | 10.0.2.15/24, gw 10.0.2.2 | Salida a Internet |
| `vmbr1` | `nic1` (solo-anfitrión) | 192.168.60.10/24 | Gestión y laboratorio |

| Elemento | IP | Función |
|---|---|---|
| `pve-bernabeu` | 192.168.60.10 y 10.0.2.15 | Hipervisor |
| `srv-aso` | 192.168.60.20 | Servidor Samba |
| `cli-linux` | 192.168.60.30 | Cliente de pruebas |

- **Por qué:** dos bridges para separar la salida a Internet de la red del laboratorio. La red 192.168.60.0/24 es la indicada por el profesor. No se usan VLAN porque no son obligatorias y no se toca la red del centro. DNS 10.0.2.3 (DNS del NAT de VirtualBox).
- **Aislamiento:** el laboratorio está en una red solo-anfitrión, separada del aula. Los invitados saldrán a Internet solo a través del nodo, con reenvío y NAT (fase 6). El panel (8006/TCP) solo es accesible desde el anfitrión.
- **Cómo se comprobó:** `ip -br addr` e `ip route` coinciden con el diseño, cada interfaz se relacionó con su adaptador por la MAC, el DNS resuelve y `curl` a `deb.debian.org` devuelve `HTTP/2 200`. El `ping` no sirve porque el centro bloquea ICMP.
- **Limitación:** se usa NAT de VirtualBox (gateway 10.0.2.2) en lugar de NatNetwork. Los puertos de Samba se añadirán al diseño en la fase 7.

Detalle y diagrama: [Diagrama de red](02-diagrama-red.md).

## 6. Instalación y configuración de Proxmox

**Instalación:** Proxmox VE 9.2.2 (kernel 7.0.2-6-pve, Debian 13) sobre ext4 con LVM, hostname `pve-bernabeu.lab.test`. La red no se configuró en el instalador: `vmbr0` y `vmbr1` se configuraron a mano en `/etc/network/interfaces` y se aplicaron con `ifreload -a`. Se corrigió `/etc/hosts` para que el nombre apunte a 192.168.60.10.

**Almacenamiento:**

| Almacenamiento | Tipo | Disco | Uso |
|---|---|---|---|
| `local` | Directorio (`/var/lib/vz`) | `/dev/sda` → `pve/root` | ISO y plantillas |
| `local-lvm` | LVM-thin (`pve/data`, 29,93 GiB) | `/dev/sda` → `pve/data` | Discos de las máquinas |
| `copias-disco` | Directorio (`/mnt/pve/copias-disco`) | `/dev/sdb1` (`pve-datos.vdi`, 20 GiB) | Copias de la fase 9 |

- **Por qué:** ext4 en vez de ZFS para no consumir RAM extra. Las copias van a un segundo VDI para separarlas del disco del sistema. Los discos de la plantilla y de las máquinas (8, 12 y 8 GiB) suman 28 GiB y caben en `local-lvm` aunque se llenen.
- **Repositorios:** se desactivaron los `enterprise` (daban `401 Unauthorized` sin suscripción) y se añadió `No-Subscription`. `apt update` termina sin errores.
- **Accesos:** `root@pam` es el único administrador. Existen `demo-lectura@pve` y `demo2-lectura@pve`, de la prueba de clase sobre roles, y `alumno-lectura@pve`, sin permisos. Con el rol `AulaLectura` (solo `Sys.Audit`) se comprobó que la cuenta podía consultar el estado del nodo (`status`) pero no el registro (`syslog`, 403), y que al retirar la asignación también se le deniega `status`.
- **Recursos:** nodo 2 GiB, `srv-aso` 2 vCPU y 2 GiB, `cli-linux` 1 vCPU y 1 GiB. Quedan 3 GiB de margen dentro de la VM.
- **Cómo se comprobó:** panel accesible, `pvesm status` con los tres almacenamientos activos, `copias-disco` montado también después de reiniciar, y las pruebas de la API con F12 → Red.
- **Limitaciones:** el firewall de Proxmox está desactivado (no es obligatorio). El VDI dinámico podría llegar a 80 GiB y solo hay 65 GiB libres en el PC, así que hay que revisar `df -h` antes de crear máquinas o copias. Queda por probar el arranque de una VM KVM (fase 6).

Detalle: [Instalación y configuración de Proxmox](03-instalacion-proxmox.md).

## 7. Plantilla Linux

Pendiente (fase 5). Está previsto crear una plantilla de Ubuntu Server sin interfaz gráfica con un disco de 8 GiB en `local-lvm`, y validar un clon de ensayo con identidad propia.

Detalle: [Plantilla Linux](04-plantilla-linux.md).

## 8. VMs y contenedores desplegados

Pendiente (fase 6). Está previsto clonar `srv-aso` (2 vCPU, 2 GiB, 12 GiB) y `cli-linux` (1 vCPU, 1 GiB, 8 GiB) desde la plantilla, con las IPs 192.168.60.20 y 192.168.60.30 y el gateway 192.168.60.10, y configurar el reenvío y el NAT en el nodo.

Detalle: [VMs y LXC](05-vms-lxc.md).

## 9. Servicio ASO

Pendiente (fase 7). Está previsto Samba en `srv-aso` con la carpeta compartida `/srv/grupo_asir` solo para el grupo `grupo_asir`, probada desde `cli-linux`.

Detalle: [Servicio ASO](06-servicio-aso.md).

## 10. Automatización

Pendiente (fase 8).

Detalle: [Automatización Bash y Ansible](07-automatizacion.md).

## 11. Copias y restauración

Pendiente (fase 9). El destino ya está preparado: `copias-disco` (18,5 GiB libres, contenido *Backup*).

Detalle: [Copias y restauración](08-copias-restauracion.md).

## 12. Pruebas de rendimiento

Pendiente (fase 10).

Detalle: [Rendimiento y seguridad](09-rendimiento-seguridad.md).

## 13. Pruebas de seguridad

Pendiente (fase 11).

Detalle: [Rendimiento y seguridad](09-rendimiento-seguridad.md).

## 14. Incidencias y decisiones

Principales decisiones técnicas hasta ahora:

| Decisión | Motivo |
|---|---|
| Modalidad virtualizada en VirtualBox | No hay equipo físico libre y el PC de prácticas tiene más RAM |
| 3 vCPU y 8 GiB para la VM | Más fluidez con la virtualización anidada y unos 7 GiB libres para el anfitrión |
| Disco dinámico en vez de fijo | El disco fijo de 80 GB dio `VERR_DISK_FULL` por falta de espacio |
| ext4 con LVM-thin | No consume RAM extra como ZFS y los discos thin solo ocupan lo que usan |
| Repositorio No-Subscription | El nodo no tiene suscripción y es un laboratorio |
| Copias en un segundo VDI (`copias-disco`) | Separar las copias del disco del sistema |

Incidencias más importantes y cómo se resolvieron:

| Incidencia | Solución |
|---|---|
| Pantalla negra en el instalador | La VM estaba creada como de 32 bits, se cambió a Debian (64-bit) |
| Proxmox no detectaba KVM | Se activó la virtualización anidada en VirtualBox |
| La VM se borró | Reinstalación completa con los cambios documentados |
| `VERR_DISK_FULL` al crear el disco fijo | Se creó el disco como dinámico |
| `ping` bloqueado | Se comprobó la conectividad con `getent hosts` y `curl` |
| `401 Unauthorized` en `apt update` | Se cambiaron los repositorios `enterprise` por `No-Subscription` |
| `alumno-lectura` podía leer el `syslog` | Se le había asignado `Aula-Lectura`, que tiene `Sys.Syslog`, y se cambió por `AulaLectura` |

La cronología completa está en la [bitácora](00-bitacora.md).

## 15. Presupuesto y sostenibilidad

- **Software:** coste 0 €. Proxmox VE se usa sin suscripción, y VirtualBox, Ubuntu Server y Samba son gratuitos.
- **Hardware:** se reutiliza el PC de prácticas del centro, sin comprar equipos nuevos.
- **Sostenibilidad:** al ir todo virtualizado en un solo PC, no hace falta tener otro equipo encendido para el laboratorio. Los discos dinámicos y thin solo ocupan el espacio que se usa.

Pendiente: valorar el consumo eléctrico y el coste de una mejora (por ejemplo más RAM o un disco externo para las copias).

## 16. Conclusiones

Pendiente al cerrar el proyecto. Hasta la fase 4, el nodo es accesible desde el anfitrión, tiene la conectividad prevista, sus almacenamientos están activos, el destino de copias está preparado y el reparto de recursos deja margen para crear la plantilla y las dos máquinas. La principal limitación que sigue abierta es que todo el laboratorio y sus copias dependen del disco físico del PC.

## 17. Anexos

- [Ficha inicial](00-ficha-inicial.md)
- [Bitácora de sesiones](00-bitacora.md)
- [Inventario y viabilidad](01-inventario-hardware.md)
- [Diagrama de red](02-diagrama-red.md)
- [Instalación y configuración de Proxmox](03-instalacion-proxmox.md)
- [Plantilla Linux](04-plantilla-linux.md)
- [VMs y LXC](05-vms-lxc.md)
- [Servicio ASO](06-servicio-aso.md)
- [Automatización Bash y Ansible](07-automatizacion.md)
- [Copias y restauración](08-copias-restauracion.md)
- [Rendimiento y seguridad](09-rendimiento-seguridad.md)
- [Evidencias](../evidencias/README.md)

[Volver al indice](../README.md)
