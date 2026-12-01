# 03-instalacion-proxmox

## Objetivo

El objetivo de esta fase es instalar Proxmox VE dentro de una máquina virtual de VirtualBox (modalidad virtualizada), configurar su red siguiendo el diseño de la fase 2 y comprobar que se puede administrar desde el navegador del equipo anfitrión.

## Procedimiento

**Equipo anfitrión (PC de prácticas):**

| Dato | Valor |
|---|---|
| VirtualBox | 7.2.4 r170995 |
| CPU | Intel (Alder Lake), con VT-x |
| RAM | 15,4 GiB |
| Disco | 428,8 GiB (unos 287 GiB libres) |

**Máquina virtual `pve-bernabeu`:**

| Opción | Valor |
|---|---|
| Tipo | Linux, Debian (64-bit) |
| CPU | 2 vCPU |
| RAM | 8 GiB |
| Disco | VDI dinámico de 80 GiB en controlador SATA (AHCI) |
| ISO | proxmox-ve_9.2-1.iso en controlador IDE |
| Adaptador 1 | NAT (Intel PRO/1000) |
| Adaptador 2 | Solo-anfitrión, red 192.168.60.1/24 sin DHCP, modo promiscuo "Permitir todo" |

Con 8 GiB para la VM, el anfitrión conserva unos 7 GiB para su sistema, VirtualBox y el navegador.

**Pasos realizados:**

1. Crear en VirtualBox la red solo-anfitrión 192.168.60.1/24 con el DHCP desactivado.
2. Crear la VM `pve-bernabeu` con los valores de la tabla.
3. Arrancar desde la ISO e instalar Proxmox VE con estos datos:
- Disco: `/dev/sda` (80 GiB), sistema de archivos ext4.
- País y zona horaria: Spain, Europe/Madrid. Teclado: Spanish.
- Interfaz de gestión: `nic0` (NAT).
- Hostname: `pve-bernabeu.lab.test`.
- IP: 10.0.2.15/24, gateway 10.0.2.2, DNS 10.0.2.3.
4. Retirar la ISO y reiniciar.
5. Configurar desde la consola del nodo el segundo bridge `vmbr1` (192.168.60.10/24) sobre `nic1`, en `/etc/network/interfaces`, y aplicarlo con `ifreload -a`.
6. Ajustar `/etc/hosts` para que `pve-bernabeu.lab.test` apunte a 192.168.60.10.
7. Abrir el panel web desde el navegador del anfitrión en `https://192.168.60.10:8006` con el usuario `root`.
**Resultado de la red del nodo:**

| Bridge | Puerto | IP | Uso |
|---|---|---|---|
| vmbr0 | nic0 (NAT) | 10.0.2.15/24, gw 10.0.2.2 | Salida a Internet |
| vmbr1 | nic1 (solo-anfitrión) | 192.168.60.10/24 | Gestión y laboratorio |

Con la opción "Pin network interface names" del instalador, las interfaces se llaman `nic0` y `nic1` en lugar de `enp0s3` y `enp0s8`. Como DNS se ha usado 10.0.2.3 (DNS del NAT de VirtualBox).

## Comandos usados

```bash
ip -br link # ver interfaces y MAC
cp /etc/network/interfaces /root/interfaces.bak # copia de seguridad de la red
nano /etc/network/interfaces # añadir nic1 y vmbr1
ifreload -a # aplicar la configuración de red
hostnamectl # nombre y sistema del nodo
ip -br addr # IPs de cada interfaz
ip route # rutas y gateway
pveversion # versión de Proxmox
df -h # espacio en disco
```

## Evidencias

**Panel web de Proxmox** abierto desde el anfitrión en `https://192.168.60.10:8006`. Se ve la versión 9.2.2, el nodo `pve-bernabeu` y los almacenamientos `local` (14,1 % usado) y `local-lvm` (0 %).

![Panel de Proxmox](../evidencias/capturas-o-salidas/comandos/s05-panel-proxmox.png)

**Salidas de comandos en el nodo:**

- `hostnamectl`: hostname `pve-bernabeu`, Debian GNU/Linux 13 (trixie), kernel 7.0.2-6-pve, virtualización oracle (VirtualBox).
- `ip -br addr`: `vmbr0` con 10.0.2.15/24 y `vmbr1` con 192.168.60.10/24, ambos UP.
- `ip route`: ruta por defecto por 10.0.2.2 en `vmbr0`, y red 192.168.60.0/24 en `vmbr1`.
- `pveversion`: pve-manager/9.2.2 (kernel 7.0.2-6-pve).
- `df -h`: la raíz `/dev/mapper/pve-root` tiene 30 GB, con 4,2 GB usados (15 %).
![Comandos del nodo](../evidencias/capturas-o-salidas/comandos/s05-comandos-nodo.png)

**Configuración de red** (`/etc/network/interfaces`) con los dos bridges:

![Configuración de red](../evidencias/capturas-o-salidas/comandos/s05-interfaces.png)

## Incidencias

**1. Pantalla negra al arrancar el instalador.**
- Síntoma: el menú de Proxmox aparecía, pero al elegir cualquier opción (gráfica o terminal) la pantalla se quedaba en negro.
- Pruebas: cambiar el controlador gráfico, desactivar la aceleración 3D y arrancar con `nomodeset`. Ninguna funcionó.
- Causa: en el log de VirtualBox (`VBoxManage showvminfo pve-bernabeu --log 0`) aparecía `Guest OS type: 'Other'` y el modo de 64 bits desactivado. La VM estaba creada como de 32 bits y no podía ejecutar el kernel de Proxmox, que es de 64 bits.
- Solución: cambiar en *Configuración → General* el tipo a Linux, Debian (64-bit).
**2. Aviso "No support for hardware-accelerated KVM virtualization detected".**
- Causa: la virtualización anidada (VT-x anidado) estaba desactivada en la VM.
- Estado: se continuó con la instalación porque no la afecta. Queda pendiente activarla con la VM apagada (`VBoxManage modifyvm "pve-bernabeu" --nested-hw-virt on`) y comprobarla con `grep -c vmx /proc/cpuinfo`. Si no funciona, `srv-aso` y `cli-linux` se desplegarán como LXC.
## Conclusion

Proxmox VE 9.2 queda instalado en la VM `pve-bernabeu` de VirtualBox, con los dos bridges del diseño de red y el panel accesible desde el anfitrión en 192.168.60.10:8006. Queda pendiente activar la virtualización anidada antes de desplegar las máquinas del laboratorio.

## Fase 4. Configuración base del nodo

### Objetivo

Comprobar que el nodo tiene una base estable antes de crear las máquinas: dónde se guardará cada cosa, que la red coincide con el diseño de la fase 2, quién puede administrar el nodo y cómo se reparten los recursos.

### Cambios respecto a la instalación de la sesión 05

La VM `pve-bernabeu` se borró y se reinstaló en la sesión 06 (10-11-2026). La instalación sigue el mismo procedimiento de arriba, con estos cambios:

| Elemento | Sesión 05 | Ahora | Motivo |
|---|---|---|---|
| vCPU de la VM | 2 | 3 | Más fluidez y mejor rendimiento, ya que el nodo ejecutará virtualización anidada y con una vCPU más va mejor |
| Disco de la VM | VDI dinámico de 80 GiB | VDI dinámico de 80 GiB (ocupa 4,3 GB) | El profesor pidió reservarlo fijo, pero VirtualBox devolvió `VERR_DISK_FULL`. Se dejó dinámico |
| Virtualización anidada | Desactivada | Activada (*Nested VT-x/AMD-V*) | Necesaria para que Proxmox pueda ejecutar VMs KVM |
| Aceleración | — | Paravirtualización KVM y *Nested Paging* | Rendimiento de la VM |
| Red en el instalador | Configurada en el instalador | Sin configurar, se hizo después a mano | Indicación del profesor |

Tras instalar, `/etc/network/interfaces` se configuró a mano con los dos bridges y `/etc/hosts` se corrigió, porque el instalador había dejado una IP de la red del aula (`10.112.7.107`). Ahora el nombre `pve-bernabeu.lab.test` apunta a `192.168.60.10`.

Configuración de la VM en VirtualBox:

![Procesador de la VM](../evidencias/capturas-o-salidas/comandos/s07-vbox-procesador.png)

![Aceleración de la VM](../evidencias/capturas-o-salidas/comandos/s07-vbox-aceleracion.png)

![Disco de la VM](../evidencias/capturas-o-salidas/comandos/s07-vbox-disco.png)

### 1. Almacenamiento

#### Discos del nodo

Para ver dónde se guarda cada cosa se han consultado los discos desde la consola del nodo (`lsblk`, `findmnt /`, `pvs`, `vgs` y `lvs`) y desde *pve-bernabeu → Discos* en el panel. Ninguna de estas consultas borra ni cambia particiones.

| Dispositivo | Tamaño | Particiones o volúmenes | Uso | VDI |
|---|---|---|---|---|
| `/dev/sda` | 80 GiB | `sda1` (BIOS boot, 1 MiB), `sda2` (EFI, 512 MiB), `sda3` (LVM, 79,5 GiB) | Disco del sistema | `pve-bernabeu_1.vdi` |
| `pve/root` | 29,93 GiB | Volumen lógico lineal en `sda3`, ext4 | Raíz `/` del nodo (almacenamiento `local`) | `pve-bernabeu_1.vdi` |
| `pve/swap` | 7,75 GiB | Volumen lógico lineal en `sda3` | Swap | `pve-bernabeu_1.vdi` |
| `pve/data` | 29,93 GiB | Thin pool en `sda3` (`data_tmeta` 1 GiB y `data_tdata`) | Discos de las VMs (almacenamiento `local-lvm`) | `pve-bernabeu_1.vdi` |
| `/dev/sdb` | 20 GiB | `sdb1`, ext4 | Destino de copias (`copias-disco`, ver "Ampliación") | `pve-datos.vdi` |

- `findmnt /` muestra que la raíz está en `/dev/mapper/pve-root` (ext4). Siguiendo el árbol de `lsblk`, `pve-root` está dentro de `sda3`, que es una partición de `/dev/sda`.
- `pvs` muestra un único volumen físico, `/dev/sda3`, en el grupo `pve`. `vgs` muestra el grupo `pve` con 79,50 GiB y 9,88 GiB sin asignar.
- `lvs` muestra `root` (29,93 GiB), `swap` (7,75 GiB) y el thin pool `data` (29,93 GiB) con `Data%` 0,00 y `Meta%` 1,58. Estos porcentajes son el uso de datos y metadatos del thin pool, no el espacio libre dentro de cada máquina.
- En el panel, `/dev/sda` aparece como `VBOX_HARDDISK` de 85,90 GB (son los mismos 80 GiB, el panel los muestra en GB).

Hay dos niveles distintos: `/dev/sda` es el VDI `pve-bernabeu_1.vdi` que ve Proxmox, y ese archivo está guardado en el disco físico del PC (`/dev/sda6` del anfitrión).

![lsblk y findmnt](../evidencias/capturas-o-salidas/comandos/s09-lsblk-findmnt.png)

![pvs, vgs y lvs](../evidencias/capturas-o-salidas/comandos/s09-pvs-vgs-lvs.png)

![Discos en el panel](../evidencias/capturas-o-salidas/comandos/s09-nodo-discos-panel.png)

#### Almacenamientos de Proxmox

| Almacenamiento | Backend | Ruta o pool real | Disco que lo sostiene | Contenido habilitado | Espacio disponible |
|---|---|---|---|---|---|
| `local` | Directory | `/var/lib/vz` | `/dev/sda` → `pve/root` | Backup, Import, ISO image, Container template | 23,6 GiB de 29,3 GiB (14,19 % usado) |
| `local-lvm` | LVM-thin | Grupo `pve`, thin pool `data` | `/dev/sda` → `pve/data` | Disk image, Container | 29,9 GiB de 29,9 GiB (0 % usado) |
| Destino de copias: `copias-disco` | Directory | `/mnt/pve/copias-disco` | `/dev/sdb1` (`pve-datos.vdi`) | Backup | 18,5 GiB de 19,5 GiB (0,01 % usado) |

Los tres almacenamientos aparecen activos en `pvesm status`. `local` y `local-lvm` son dos entradas distintas, pero las dos están en el mismo disco `/dev/sda`. No son dos discos independientes. `local` está limitado a todos los nodos y `copias-disco` solo a `pve-bernabeu`. Ninguno está marcado como compartido.

![Almacenamiento local](../evidencias/capturas-o-salidas/comandos/s09-storage-local.png)

![Almacenamiento local-lvm](../evidencias/capturas-o-salidas/comandos/s09-storage-local-lvm.png)

![Almacenamiento en el panel](../evidencias/capturas-o-salidas/comandos/s07-storage-panel.png)

![pvesm status](../evidencias/capturas-o-salidas/comandos/s07-pvesm-status.png)

![df -h del nodo](../evidencias/capturas-o-salidas/comandos/s07-df-nodo.png)

**Subida de ISO:** en *pve-bernabeu → local → Imágenes ISO → Cargar* se abre la ventana para subir una ISO. No se ha subido ninguna porque todavía no hace falta. En `local-lvm` no existe esa opción. Un pool LVM-thin guarda volúmenes de bloques (los discos de las VMs) y no tiene un sistema de archivos con carpetas, así que no se puede dejar en él un fichero `.iso`. Por eso las ISO van a `local`, que es un directorio.

![Subir ISO en local](../evidencias/capturas-o-salidas/comandos/s09-subir-iso.png)

**Destino de copias:** al principio el destino previsto era `local`, que admite *Backup*. Se comprobó la ruta con `findmnt -T /var/lib/vz` (está en `/dev/mapper/pve-root`, ext4), `df -h /var/lib/vz` (30 GB con 24 GB libres) y `pvesm status` (`local` activo). Después se añadió un segundo disco (ver "Ampliación") y las copias de la fase 9 irán a `copias-disco`. `local` queda para las ISO y las plantillas.

![Destino de copias en local](../evidencias/capturas-o-salidas/comandos/s09-destino-copias.png)

#### Ampliación: segundo disco virtual para las copias

Se ha añadido un segundo VDI al nodo para separar las copias del disco del sistema. Pasos:

1. Guardar la salida de `lsblk` antes del cambio. Solo aparece `sda` (80 GiB).
2. Apagar el nodo con `shutdown -h now` y comprobar en VirtualBox que la VM está apagada.
3. En *Configuración → Almacenamiento → Controlador SATA* añadir un disco duro nuevo. Se crea `pve-datos.vdi` en `/home/javbermar2/VirtualBox VMs/pve-bernabeu/`, de 20 GB, dinámico (sin "Reservar completamente"). El VDI del sistema `pve-bernabeu_1.vdi` se deja igual.
4. Arrancar el nodo y repetir `lsblk`. Aparece un disco nuevo `sdb` de 20 GiB sin particiones. Se identifica por el tamaño, comparando las dos salidas.
5. En *pve-bernabeu → Discos → Directorio → Crear: Directorio* elegir `/dev/sdb`, sistema de archivos `ext4`, nombre `copias-disco` y "Agregar almacenamiento" marcado. Antes de confirmar se comprobó que `/dev/sdb` era el disco de 20 GiB y no el del sistema.
6. En *Centro de datos → Almacenamiento → copias-disco → Editar* dejar el contenido en *Backup*, limitarlo al nodo `pve-bernabeu` y dejar "Compartido" desmarcado.
7. Comprobar el montaje y reiniciar el nodo para ver que se mantiene.

![lsblk antes del disco nuevo](../evidencias/capturas-o-salidas/comandos/s09-lsblk-antes.png)

![Crear el VDI pve-datos](../evidencias/capturas-o-salidas/comandos/s09-vbox-segundo-disco.png)

![Controlador SATA con los dos VDI](../evidencias/capturas-o-salidas/comandos/s09-vbox-segundo-disco-2.png)

![lsblk después del disco nuevo](../evidencias/capturas-o-salidas/comandos/s09-lsblk-despues.png)

![Crear directorio en sdb](../evidencias/capturas-o-salidas/comandos/s09-crear-directory.png)

![Almacenamiento copias-disco](../evidencias/capturas-o-salidas/comandos/s09-storage-copias-disco.png)

**Comprobación del montaje:**

- `lsblk -f`: `sdb1` es ext4 y está montado en `/mnt/pve/copias-disco`, con 18,5 GiB libres.
- `findmnt --mountpoint /mnt/pve/copias-disco`: el origen es `/dev/sdb1`, ext4.
- `df -h /mnt/pve/copias-disco`: 20 GB, 2,1 MB usados.
- `pvesm status`: `copias-disco` aparece como `dir` y `active`.

![Montaje de copias-disco](../evidencias/capturas-o-salidas/comandos/s09-montaje-copias-disco.png)

Después de reiniciar el nodo con `reboot` se repitieron los mismos comandos. `copias-disco` sigue montado sobre `/dev/sdb1` y activo, así que el montaje se mantiene tras el reinicio.

![Montaje tras reiniciar](../evidencias/capturas-o-salidas/comandos/s09-montaje-tras-reinicio.png)

**Espacio del anfitrión:** la partición `/dev/sda6` del PC tiene 198 GB, con 120 GB usados y 69 GB libres (64 %). La carpeta de la VM ocupa de momento 4,3 GB. Al ser un VDI dinámico, crece al usarse, así que hay que vigilar tanto el `df -h` del anfitrión como el almacenamiento de Proxmox. Lo mismo pasa con `pve-datos.vdi`, que también es dinámico y puede crecer hasta 20 GiB.

![Espacio del anfitrión](../evidencias/capturas-o-salidas/comandos/s07-espacio-anfitrion.png)

**Riesgo:** las copias ya no están en el mismo disco virtual que el sistema, pero `pve-bernabeu_1.vdi` y `pve-datos.vdi` están guardados en el mismo disco físico del PC. Si falla ese disco, se pierden a la vez las máquinas y sus copias. Esta separación protege frente a problemas dentro del nodo, pero no frente a la pérdida del anfitrión.

### 2. Red

| Interfaz | Adaptador de VirtualBox | Bridge | IP | Uso |
|---|---|---|---|---|
| `nic0` (MAC 08:00:27:E3:38:C7) | Adaptador 1 (NAT) | `vmbr0` | 10.0.2.15/24, gw 10.0.2.2 | Salida a Internet |
| `nic1` (MAC 08:00:27:DC:75:81) | Adaptador 2 (solo-anfitrión, `vboxnet0`) | `vmbr1` | 192.168.60.10/24 | Gestión y laboratorio |

`ip -br addr` muestra `vmbr0` con 10.0.2.15/24 y `vmbr1` con 192.168.60.10/24, ambos UP. `ip route` muestra la ruta por defecto por 10.0.2.2 en `vmbr0` y la red 192.168.60.0/24 en `vmbr1`. Cada interfaz se ha relacionado con su adaptador por la dirección MAC. Los dos adaptadores tienen el modo promiscuo en "Permitir todo". Coincide con el diseño de [02-diagrama-red.md](02-diagrama-red.md).

Se usa el adaptador NAT de VirtualBox (gateway 10.0.2.2) en lugar de NatNetwork (gateway 10.0.2.1), y la red solo-anfitrión 192.168.60.0/24 indicada por el profesor en lugar de 192.168.56.0/24.

![Red en el panel](../evidencias/capturas-o-salidas/comandos/s07-network-panel.png)

![Adaptador 1 de VirtualBox](../evidencias/capturas-o-salidas/comandos/s07-vbox-adaptador1.png)

![Adaptador 2 de VirtualBox](../evidencias/capturas-o-salidas/comandos/s07-vbox-adaptador2.png)

![ip -br addr](../evidencias/capturas-o-salidas/comandos/s07-ip-addr.png)

![ip route](../evidencias/capturas-o-salidas/comandos/s07-ip-route.png)

**Conectividad:** el `ping` está bloqueado por el filtrado del centro, así que no sirve como prueba. El DNS resuelve (`getent hosts google.com`) y el nodo accede por HTTPS al repositorio de Debian (`curl -sI https://deb.debian.org` → `HTTP/2 200`).

![ping bloqueado](../evidencias/capturas-o-salidas/comandos/s07-ping.png)

![Conectividad](../evidencias/capturas-o-salidas/comandos/s07-conectividad.png)

**Repositorios:** `apt update` descarga correctamente los repositorios de Debian (`trixie`, `trixie-updates` y `trixie-security`). Los repositorios `enterprise` de Proxmox devolvían `401 Unauthorized` porque no hay suscripción. Se corrigió en la sesión 08 (ver "Correcciones", punto 2).

![apt update](../evidencias/capturas-o-salidas/comandos/s07-apt-update.png)

**Virtualización anidada:** `grep -Ec '(vmx|svm)' /proc/cpuinfo` devuelve 6, por lo que Proxmox ve las extensiones de virtualización. Queda probar el arranque de una VM KVM en la fase 6.

![Virtualización anidada](../evidencias/capturas-o-salidas/comandos/s07-vmx.png)

### 3. Accesos administrativos

Se han revisado *Centro de datos → Permisos → Usuarios*, *Permisos*, *Grupos* y *Roles*.

| Cuenta | Dónde se utiliza | Rol o permisos | Ámbito | Para qué la necesitas |
|---|---|---|---|---|
| `root@pam` | Panel y consola del nodo | Administración completa (superusuario) | Todo el nodo (`/`) | Instalación, preparación y recuperación del nodo |
| `demo-lectura@pve` | Panel de Proxmox | `Aula-Lectura` (`Sys.Audit`, `Sys.Syslog`) | `/nodes/pve-bernabeu`, con propagación | Prueba en clase con el profesor para explicar los roles |
| `demo2-lectura@pve` | Panel de Proxmox | `arquitectura2` (`Sys.Audit`) | `/nodes/pve-bernabeu`, sin propagación | Prueba en clase con el profesor para explicar los roles |
| `alumno-lectura@pve` | Panel de Proxmox | Ninguno (se le retiró `AulaLectura` al acabar la prueba) | — | Ejercicio de acceso limitado |

- `root@pam` no es una cuenta limitada, tiene control total sobre el nodo. No necesita ninguna asignación en *Permisos* porque es el superusuario de Proxmox.
- Con propagación, el permiso también se aplica a lo que cuelga del nodo (VMs, almacenamientos). Sin propagación, solo se aplica al nodo.
- No hay grupos creados, así que no hay permisos heredados por grupo.
- `Aula-Lectura` y `arquitectura2` son de la prueba de clase. El rol del ejercicio de acceso limitado es `AulaLectura` (sin guion), que solo tiene `Sys.Audit`.
- Las contraseñas no aparecen en las capturas ni en el repositorio.

Usuarios en la sesión 07, cuando solo existía `root`:

![Usuarios en la sesión 07](../evidencias/capturas-o-salidas/comandos/s07-usuarios.png)

Usuarios ahora, con las cuentas de la prueba de clase:

![Usuarios](../evidencias/capturas-o-salidas/comandos/s09-usuarios.png)

![Permisos](../evidencias/capturas-o-salidas/comandos/s09-permisos.png)

![Grupos](../evidencias/capturas-o-salidas/comandos/s09-grupos.png)

![Roles](../evidencias/capturas-o-salidas/comandos/s09-roles.png)

#### Ejercicio guiado: acceso limitado

Se ha creado una cuenta de solo lectura para comprobar que un rol limitado deja consultar el estado del nodo pero no el registro del sistema. Durante la prueba se mantuvo abierta la sesión de `root` y la cuenta de prueba se usó en una ventana de incógnito.

1. **Crear la cuenta.** En *Permisos → Usuarios → Agregar* se creó `alumno-lectura` con el dominio *Proxmox VE authentication server* (`pve`), activada y sin grupos. Su identificador es `alumno-lectura@pve`.
2. **Entrar sin rol.** Con la cuenta sin ninguna asignación se puede iniciar sesión, pero en el nodo solo aparecen *Buscar*, *Historial de tareas* y *Suscripción*. No se puede ver el estado del nodo.
3. **Crear el rol.** En *Permisos → Roles → Crear* se creó `AulaLectura` solo con `Sys.Audit`, sin privilegios de modificación, consola ni apagado.
4. **Asignarlo al nodo.** En *Permisos → Agregar → Permisos de usuario*: ruta `/nodes/pve-bernabeu`, usuario `alumno-lectura@pve`, rol `AulaLectura` y "Propagar" desmarcado.
5. **Probar una consulta permitida y otra denegada.** Después de volver a iniciar sesión se abrieron dos direcciones de la API:
   - `https://192.168.60.10:8006/api2/json/nodes/pve-bernabeu/status` devuelve el estado del nodo en JSON (`uptime`, `cpu`, `memory`...).
   - `https://192.168.60.10:8006/api2/json/nodes/pve-bernabeu/syslog?limit=1` devuelve `Permission check failed (/nodes/pve-bernabeu, Sys.Syslog)` con código HTTP 403, visto en F12 → Red.
6. **Retirar el permiso.** Con `root` se eliminó solo la asignación de `AulaLectura` a `alumno-lectura@pve`. La cuenta sigue existiendo y puede iniciar sesión, pero al recargar `status` se rechaza con 403.

| Cuenta y situación | Prueba | Resultado previsto | Resultado obtenido y explicación |
|---|---|---|---|
| `alumno-lectura@pve`, sin ACL | Iniciar sesión | Permitido, sin acceso al estado del nodo | Permitido. Entra en el panel pero en el nodo solo ve *Buscar*, *Historial de tareas* y *Suscripción* |
| Con `AulaLectura` en el nodo | Consultar `status` | Permitido | Permitido. Devuelve el JSON con `uptime`, `memory` y `cpu` porque el rol tiene `Sys.Audit` |
| Con `AulaLectura` en el nodo | Consultar `syslog` | Denegado, HTTP 403 | Denegado con 403. El rol no tiene `Sys.Syslog`. En el primer intento sí se pudo leer (ver incidencia 7) |
| Tras retirar la asignación | Consultar `status` | Denegado, HTTP 403 | Denegado con 403. La cuenta existe pero ya no tiene permiso sobre el nodo |

![Crear alumno-lectura](../evidencias/capturas-o-salidas/comandos/s09-usuario-alumno.png)

![Login sin permisos](../evidencias/capturas-o-salidas/comandos/s09-login-sin-acl.png)

![Rol AulaLectura](../evidencias/capturas-o-salidas/comandos/s09-rol-aulalectura.png)

![Permiso en el nodo](../evidencias/capturas-o-salidas/comandos/s09-permiso-nodo.png)

![status permitido](../evidencias/capturas-o-salidas/comandos/s09-api-status-ok.png)

![syslog denegado](../evidencias/capturas-o-salidas/comandos/s09-api-syslog-403.png)

![status denegado tras retirar el permiso](../evidencias/capturas-o-salidas/comandos/s09-api-status-403.png)

**Estado final:** la cuenta `alumno-lectura@pve` y el rol `AulaLectura` se dejan creados, pero la cuenta no tiene ninguna asignación, así que no puede consultar el nodo.

#### Firewall y aislamiento

El firewall de Proxmox queda **desactivado**, porque no es obligatorio en esta práctica. Medidas de aislamiento del laboratorio:

- La red del laboratorio (192.168.60.0/24) es solo-anfitrión, separada de la red del aula.
- Los invitados solo saldrán a Internet a través del nodo (reenvío y NAT, que se configurarán en la fase 6).
- El panel solo es accesible desde el anfitrión por la red solo-anfitrión.

### 4. Reparto de recursos

**Anfitrión:** 15,4 GiB de RAM. La VM usa 8 GiB, así que quedan unos 7 GiB para el sistema, VirtualBox y el navegador.

**VM Proxmox:** 3 vCPU, 8 GiB de RAM.

| Elemento | CPU/vCPU | RAM | Disco o almacenamiento | Motivo del reparto |
|---|---|---|---|---|
| Nodo Proxmox | Comparte las 3 vCPU | 2 GiB | 30 GB (`pve-root`) | Hipervisor y servicios de Proxmox |
| `srv-aso` | 2 vCPU | 2 GiB | 12 GiB en `local-lvm` | Ubuntu Server sin interfaz gráfica con Samba |
| `cli-linux` | 1 vCPU | 1 GiB | 8 GiB en `local-lvm` | Ubuntu Server sin interfaz gráfica, solo pruebas |
| Plantilla Ubuntu Server | — | — (no se enciende) | 8 GiB en `local-lvm` | Base para clonar `srv-aso` y `cli-linux` |
| ISO, copias y margen | — | 3 GiB de margen | `local` (23,6 GiB libres) para la ISO y `copias-disco` (18,5 GiB libres) para las copias | ISO de Ubuntu Server (~3 GB) y copias de la fase 9 |

Las vCPU se pueden sobreasignar porque la carga del laboratorio es baja. Con 5 GiB repartidos quedan 3 GiB de margen, de modo que el nodo se puede administrar con el servidor y el cliente encendidos. Los discos de `local-lvm` son *thin*: solo ocupan lo que se usa.

### Comandos usados en la fase 4

```bash
pvesm status # almacenamientos y espacio libre
df -h # espacio del nodo
df -h /home/javbermar2 # espacio del anfitrión (en el PC)
du -sh ~/VirtualBox\ VMs/pve-bernabeu # tamaño de la VM (en el PC)
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS # discos, particiones y volúmenes
findmnt / # dispositivo de la raíz
pvs # volúmenes físicos de LVM
vgs # grupo de volúmenes
lvs -o lv_name,vg_name,lv_size,segtype,data_percent,metadata_percent # volúmenes lógicos y thin pool
findmnt -T /var/lib/vz # sistema de archivos de local
df -h /var/lib/vz # espacio libre de local
lsblk # comparar discos antes y después del VDI nuevo
lsblk -f # sistemas de archivos y montajes
findmnt --mountpoint /mnt/pve/copias-disco # montaje del disco de copias
df -h /mnt/pve/copias-disco # espacio del disco de copias
shutdown -h now # apagar el nodo para añadir el disco
reboot # reiniciar para comprobar el montaje
ip -br addr # IPs de cada interfaz
ip route # rutas y gateway
getent hosts google.com # resolución DNS
curl -sI https://deb.debian.org | head -n 1 # salida a Internet por HTTPS
apt update # acceso a los repositorios
grep -Ec '(vmx|svm)' /proc/cpuinfo # virtualización anidada
```

### Incidencias de la fase 4

**3. VM borrada.**
- Síntoma: la VM `pve-bernabeu` desapareció de VirtualBox.
- Solución: reinstalación completa siguiendo el procedimiento de la sesión 05, con los cambios de la tabla anterior.

**4. Error `VERR_DISK_FULL` al crear el disco fijo.**
- Síntoma: VirtualBox no pudo crear el VDI fijo de 80 GB (`VBOX_E_FILE_ERROR`).
- Causa: no había espacio suficiente para reservar el disco completo en `/home/javbermar2`.
- Solución: crear el disco como dinámico.

**5. `ping` bloqueado.**
- Causa: el filtrado de la red del centro bloquea ICMP.
- Solución: comprobar la conectividad con `getent hosts` y `curl`.

**6. `apt update` con error `401 Unauthorized`.**
- Causa: los repositorios `enterprise` de Proxmox requieren suscripción.
- Estado: resuelta en la sesión 08. Se desactivaron los repositorios `enterprise` y se añadió el repositorio No-Subscription (ver "Correcciones", punto 2).

**7. `alumno-lectura` podía leer el `syslog`.**
- Síntoma: en el primer intento la consulta a `syslog?limit=1` devolvía una línea del registro en vez de un 403.
- Causa: se había asignado el rol `Aula-Lectura` de la prueba de clase, que además de `Sys.Audit` tiene `Sys.Syslog`, en vez de `AulaLectura`.
- Solución: asignar `AulaLectura` (solo `Sys.Audit`), cerrar sesión y volver a entrar. Después la consulta se rechaza con 403.

### Conclusión de la fase 4

El panel es accesible desde el anfitrión, el nodo tiene la conectividad prevista (DNS y salida por HTTPS), los almacenamientos están disponibles y el reparto de recursos deja margen para continuar. Se han identificado los discos y volúmenes del nodo, se ha preparado `copias-disco` en un segundo VDI como destino de las copias y se ha comprobado que sigue montado tras reiniciar. Se han revisado las cuentas y sus ámbitos y se ha probado un acceso limitado con una consulta permitida y otra denegada. Los repositorios quedan sin errores (ver "Correcciones", punto 2). Queda pendiente la prueba de una VM KVM en la fase 6 y la primera copia real en la fase 9.

## Correcciones tras la revisión del 19-11-2026

En la revisión del trabajo publicado hasta la fase 4 se indicaron tres puntos a corregir: la mezcla de redes en el diseño, los errores `401` de los repositorios y el cálculo del espacio para la plantilla y las dos máquinas. Se corrigen en la sesión 08 (24-11-2026).

### 1. Red del diseño (192.168.56.0/24 → 192.168.60.0/24)

- Problema: en [02-diagrama-red.md](02-diagrama-red.md) quedaban direcciones de la red 192.168.56.0/24, que es la red solo-anfitrión por defecto de VirtualBox. La red que se usa de verdad es 192.168.60.0/24, la indicada por el profesor y configurada en `vboxnet0`.
- Corrección: se cambian a 192.168.60.0/24 la IP de gestión del nodo (`vmbr1` 192.168.60.10), las IPs de `srv-aso` (192.168.60.20) y `cli-linux` (192.168.60.30), el gateway de las VMs (192.168.60.10), la regla del panel (solo desde 192.168.60.1) y la tabla de direccionamiento.
- Además se han actualizado en el diseño los nombres de interfaz (`nic0` y `nic1`), el DNS (10.0.2.3) y los recursos de cada máquina, para que coincidan con el nodo instalado.
- Comprobación: `/etc/network/interfaces` del nodo tiene `vmbr1` con 192.168.60.10/24 sobre `nic1` (captura `s05-interfaces.png`), igual que el diseño.

### 2. Errores `401 Unauthorized` en `apt update`

- Síntoma: `apt update` daba `401 Unauthorized` en los repositorios `enterprise` de Proxmox (`pve` y `ceph`).
- Causa: los repositorios `enterprise` solo funcionan con una suscripción de pago, y el nodo no la tiene.
- Solución: en *pve-bernabeu → Updates → Repositories* se desactivaron los repositorios `enterprise` de `pve` y `ceph` y se añadió el repositorio `No-Subscription`. Este repositorio no se recomienda para producción, pero es el adecuado para un laboratorio sin suscripción.
- Comprobación: `pve-enterprise.sources` y `ceph.sources` quedan con `Enabled: false`, `proxmox.sources` usa `pve-no-subscription` y `apt update` termina sin errores. No se han instalado las actualizaciones pendientes.

Antes de la corrección:

![apt update con error 401](../evidencias/capturas-o-salidas/comandos/s08-apt-401-antes.png)

Después de la corrección:

![Repositorios en el panel](../evidencias/capturas-o-salidas/comandos/s08-repositorios-panel.png)

![Repositorios y apt update sin errores](../evidencias/capturas-o-salidas/comandos/s08-apt-update-ok.png)

### 3. Espacio para la plantilla y las dos máquinas

#### Cálculo en `local-lvm`

`pvesm status` y `lvs` muestran que `local-lvm` (thin pool `data`) tiene 29,93 GiB y está vacío. La plantilla y las dos máquinas guardarán su disco ahí, porque `local-lvm` es el almacenamiento para discos de VM. `local` (23,6 GiB libres) queda para la ISO de Ubuntu Server y `copias-disco` para las copias.

| Disco | Tamaño asignado | Almacenamiento |
|---|---|---|
| Plantilla Ubuntu Server | 8 GiB | `local-lvm` |
| `srv-aso` | 12 GiB | `local-lvm` |
| `cli-linux` | 8 GiB | `local-lvm` |
| **Total** | **28 GiB de 29,93 GiB** | Margen de 1,93 GiB |

Con los tamaños de antes (plantilla, 15 GiB y 10 GiB) los discos no cabían si se llenaban. Se han reducido para que quepan incluso en ese caso. Como `local-lvm` es *thin*, en la práctica cada disco solo ocupa lo que usa (una instalación de Ubuntu Server sin interfaz gráfica ocupa unos 4-5 GiB).

![pvesm status y lvs](../evidencias/capturas-o-salidas/comandos/s08-pvesm-lvs.png)

#### Crecimiento del disco virtual en el anfitrión

El VDI de la VM es dinámico: ahora ocupa 4,5 GiB (`du -sh`) y puede crecer hasta 80 GiB. El anfitrión tiene 65 GiB libres (`df -h`), 4 GiB menos que en la sesión 07 porque el PC también se usa para otras prácticas.

- Peor caso: si el VDI llegara a 80 GiB necesitaría unos 75,5 GiB más, y solo hay 65 GiB libres. No cabría.
- Caso previsto: raíz del nodo con ISO y copias (unos 12 GiB) más los discos de las tres máquinas en uso real (unos 13 GiB) dan un VDI de unos 25-30 GiB. Quedarían unos 35 GiB libres en el anfitrión.

Medidas para que no se repita el error de disco lleno:
- Revisar `df -h` en el anfitrión y `du -sh` de la VM antes de crear cada máquina y antes de cada copia.
- Si en el anfitrión quedan menos de 10 GiB libres, no crear más máquinas ni copias y borrar copias antiguas.
- Limitación: el VDI dinámico no se reduce solo al borrar datos dentro de la VM.

![Espacio del anfitrión](../evidencias/capturas-o-salidas/comandos/s08-espacio-anfitrion.png)

[Volver al indice](../README.md)
