# Guia — Monitorització de servidors Linux

**Alumne:** Jordi Evstegneev
**Curs:** 2n SMX A — Sistemes Operatius en Xarxa (RA5)
**Data:** 10 de desembre de 2026
**Servidor:** màquina virtual `zorin` (Ubuntu 26.04.1 LTS, ARM64) a VirtualBox
**Gestor web:** Cockpit (instal·lat a l'activitat anterior), accessible a `https://192.168.56.3:9090`

---

## Índex

0. [Preparació](#0-preparació)
1. [Part 1. Característiques de les eines de monitoratge](#part-1-característiques-de-les-eines-de-monitoratge)
2. [Part 2. Monitorització i diagnòstic d'emmagatzematge](#part-2-monitorització-i-diagnòstic-demmagatzematge)
3. [Part 3. Logs del sistema](#part-3-logs-del-sistema)
4. [Part 4. Automatització de tasques de manteniment](#part-4-automatització-de-tasques-de-manteniment)
5. [Incidències trobades](#5-incidències-trobades)
6. [Conclusions](#6-conclusions)

---

## 0. Preparació

Abans de començar he instal·lat les eines que no venien per defecte:

```bash
sudo systemctl restart chrony     # sincronitzar el rellotge (vegeu incidències)
sudo apt update
sudo apt install -y btop htop sysstat ncdu openssh-server
```

- `btop` i `htop`: monitors de processos.
- `sysstat`: inclou `iostat`.
- `ncdu`: analitzador d'espai de disc.
- `openssh-server`: servidor SSH, necessari per a la Part 3.

![Instal·lació de paquets](img/00-instal-lacio-paquets.jpg)

---

## Part 1. Característiques de les eines de monitoratge

### 1.1 Recol·lecció d'informació del sistema

#### `dmidecode`

```bash
sudo dmidecode -t system
```

`dmidecode` llegeix la taula **SMBIOS/DMI** del firmware (fabricant, model, número de sèrie, BIOS...). En aquesta màquina respon `SMBIOS entry point missing`: la màquina virtual és **ARM64** (Mac amb Apple Silicon) i el seu firmware UEFI no publica taula SMBIOS, així que no hi ha informació per llegir. En un PC x86 normal sí que mostraria fabricant, model i versió de la BIOS.

![dmidecode](img/01-dmidecode.jpg)

#### `lshw`

```bash
sudo lshw -short
```

Mostra **tot el maquinari** en forma de llista. Resultats destacats:

| Component | Valor |
|---|---|
| Memòria | 4 GiB de memòria de sistema |
| Processadors | 4 (`/0/7`, `/0/b`, `/0/c`, `/0/d`) |
| Gràfics | SVGA II Adapter (VirtualBox) |
| Emmagatzematge | Controlador Virtio 1.0 SCSI, disc `/dev/sda` de 26 GB |
| Particions | `sda1` 1074 MiB (FAT, EFI) i `sda2` 23 GiB (EXT4) |
| Xarxa | 3 targetes Intel 82540EM: `enp0s8`, `enp0s9`, `enp0s10` |
| USB | Controladors xHCI, teclat i tauleta de VirtualBox |

![lshw](img/02-lshw.jpg)

#### `lscpu`

```bash
lscpu
```

Mostra informació detallada del **processador**:
- Arquitectura **aarch64** (ARM de 64 bits), fabricant **Apple**.
- **4 CPU**, 1 fil per nucli, 4 nuclis per clúster.
- BogoMIPS: 48,00.
- Llista de vulnerabilitats de CPU i si estan mitigades (Spectre, Meltdown...).

![lscpu](img/03-lscpu.jpg)

**Resum:** `lscpu` dona el detall de la CPU, `lshw` dona una visió de tot el maquinari i `dmidecode` llegeix les dades del firmware (en aquesta màquina no n'hi ha).

---

### 1.2 Comparativa d'eines de monitoratge en temps real

#### `top`

```bash
top
```

És l'eina clàssica, ve instal·lada a tots els Linux. A la part de dalt mostra el resum del sistema i a sota la llista de processos ordenats per ús de CPU.

En la captura es veu:
- **Càrrega (load average):** 0,99 · 0,52 · 0,22 (últims 1, 5 i 15 minuts).
- **233 tasques**, 2 executant-se.
- **Memòria:** 3378 MiB en total, 2234 MiB usats, 993 MiB de búfer/caché.
- **Swap:** 3890 MiB en total, només 47,8 MiB usats.
- El procés que més CPU gasta és `unattended-upgr` (100%): les actualitzacions automàtiques d'Ubuntu.

![top](img/04-top.jpg)

#### `htop`

```bash
htop
```

Fa el mateix que `top`, però és **més visual i còmode**:
- Barres de colors per a cada CPU, per a la memòria i per al swap.
- Es pot fer servir el ratolí i les tecles F (F3 cercar, F5 arbre, F9 matar un procés...).
- Mostra la comanda completa de cada procés.

En la captura: 4 CPU gairebé sense ús (0-0,7%), memòria 1,97 G de 3,30 G, swap 43,7 M de 3,80 G, 122 tasques.

![htop](img/05-htop.jpg)

#### `free -h` i `vmstat`

```bash
free -h
vmstat 1 3
```

![free i vmstat](img/06-free-vmstat.jpg)

**`free -h`** mostra la memòria RAM i el swap en un format fàcil de llegir (`-h` = *human*):

| | Total | Usat | Lliure | Búfer/caché | Disponible |
|---|---|---|---|---|---|
| Memòria | 3,3 Gi | 2,2 Gi | 340 Mi | 992 Mi | 1,1 Gi |
| Swap | 3,8 Gi | 47 Mi | 3,8 Gi | — | — |

La columna important és **disponible** (1,1 Gi): és la memòria que realment poden fer servir els programes, perquè Linux pot alliberar la caché quan cal. El swap gairebé no s'usa, així que el sistema no va curt de RAM.

**`vmstat 1 3`** mostra 3 mostres, una cada segon, amb molta més informació però en un format menys clar:
- `r` (processos esperant CPU): 1-2. `b` (bloquejats): 0.
- `swpd`: 48.928 KB de swap usat. `si`/`so` (swap in/out): **0**, és a dir, no s'està movent memòria al disc.
- `bi`/`bo`: blocs llegits i escrits al disc.
- CPU: `us` 23% (usuari), `sy` 3% (sistema), `id` 74% (inactiva), `wa` 0% (esperant disc).

**Diferències:** `free` dona una foto ràpida i clara de la memòria. `vmstat` és més complet (memòria, swap, disc, CPU i processos) i permet veure l'**evolució en el temps**, però costa més d'interpretar.

#### `btop`

```bash
btop
```

![btop](img/07-btop.jpg)

`btop` és la més moderna i completa. **Diferències amb les anteriors:**
- Tot en una sola pantalla: CPU (amb gràfic i cada nucli), memòria, **discos**, **xarxa** i processos.
- **Gràfics** de l'evolució en el temps.
- Mostra l'ús dels discos (`root` 52% usat, 12,1 GiB) i el trànsit de xarxa (`enp0s8`, 10.0.2.15), cosa que `top` i `htop` no fan.
- Es pot fer servir amb el ratolí i té menús.

| Eina | Avantatges | Inconvenients |
|---|---|---|
| `top` | Sempre instal·lada, molt lleugera | Poc visual |
| `htop` | Barres de colors, ratolí, fàcil de fer servir | No mostra disc ni xarxa |
| `free` | Molt clara per a la memòria | Només memòria |
| `vmstat` | Molta informació, evolució en el temps | Difícil de llegir |
| `btop` | Ho mostra tot amb gràfics | S'ha d'instal·lar, gasta una mica més |

#### Monitoratge des del gestor web (Cockpit)

A Cockpit: **Visió global → Veure mètriques i històric**.

![Mètriques a Cockpit](img/08-cockpit-metriques.jpg)

Funcionalitats de monitoratge que ofereix:
- **CPU:** 4 CPU, mitjana 3%, càrrega d'1, 5 i 15 minuts, i quins **serveis** gasten més CPU (packagekit, dbus, cockpit...).
- **Memòria:** RAM disponible (940 MB), swap disponible (3,99 GB) i serveis que més memòria fan servir (user@1000, gnome-shell, webmin...).
- **Discos:** lectura i escriptura en temps real i espai lliure de cada partició (`/` 13,3 GB lliures).
- **Xarxa:** trànsit d'entrada i sortida de cada interfície (`lo`, `enp0s8`, `enp0s9`, `enp0s10`).
- Avisa que **falta PCP** per guardar l'**històric**. Sense el paquet `cockpit-pcp` només es veu l'estat actual.

**Comparació amb la línia d'ordres:**

| | Línia d'ordres | Cockpit |
|---|---|---|
| Accés | Cal estar al servidor o connectar per SSH | Des de qualsevol navegador |
| Facilitat | Cal saber les comandes | Molt fàcil, tot amb clics |
| Detall | Molt alt (`vmstat`, `iostat`...) | Més resumit |
| Rendiment per servei | No directament | Sí, agrupa CPU i memòria per servei |
| Històric | Amb eines extra (sysstat) | Amb el paquet PCP |

---

### 1.3 Anàlisi de la configuració de xarxa

#### `ip addr`

```bash
ip addr
```

![ip addr](img/09-ip-addr.jpg)

| Interfície | Tipus a VirtualBox | Adreça IPv4 | Funció |
|---|---|---|---|
| `lo` | Loopback | 127.0.0.1/8 | Comunicació interna |
| `enp0s8` | Xarxa NAT | 10.0.2.15/24 | Accés a Internet |
| `enp0s9` | Xarxa interna | *(cap)* | No té configuració (vegeu incidències) |
| `enp0s10` | Només amfitrió | **192.168.56.3/24** | Accés des del Mac (Cockpit, SSH) |

Totes les interfícies estan en estat **UP**. També es veuen les adreces MAC (`link/ether`) i les adreces IPv6.

#### `ss`

```bash
ss -tuln    # ports en escolta (t=TCP, u=UDP, l=listening, n=números)
ss -tuna    # tots els sockets, també les connexions establertes
```

**Ports en escolta:**

![ss -tuln](img/10-ss-tuln.jpg)

**Taula de connexions (tots els sockets):**

![ss -tuna](img/11-ss-tuna.jpg)

**Ports identificats:**

| Port | Protocol | Adreça | Servei | Accessible des de fora? |
|---|---|---|---|---|
| **9090** | TCP | `*` | **Cockpit** | Sí |
| **10000** | TCP/UDP | `0.0.0.0` | **Webmin** | Sí |
| **22** | TCP | `0.0.0.0` | **SSH** (instal·lat després, vegeu Part 3) | Sí |
| 53 | TCP/UDP | 127.0.0.53 / 127.0.0.54 | DNS local (systemd-resolved) | No |
| 25 | TCP | 127.0.0.1 / ::1 | Correu SMTP (Postfix) | No |
| 631 | TCP | 127.0.0.1 / ::1 | Impressió (CUPS) | No |
| 61209 | TCP | 127.0.0.1 | Servei intern local | No |
| 5353 | UDP | 0.0.0.0 | mDNS (Avahi) | Xarxa local |
| 323 | UDP | 127.0.0.1 | Chrony (hora) | No |
| 546 | UDP | enp0s10 | Client DHCPv6 | — |

Els ports amb adreça `127.0.0.x` o `::1` només escolten **dins de la màquina**. Els que tenen `0.0.0.0`, `*` o `::` escolten a **totes les interfícies** i, per tant, s'hi pot accedir des d'altres equips.

A `ss -tuna` també es veuen **connexions establertes**:
- `192.168.56.3:68 ↔ 192.168.56.1:67` i `10.0.2.15:68 ↔ 10.0.2.2:67`: DHCP amb VirtualBox.
- `10.0.2.15:49602 → 91.189.91.61:80` en `TIME-WAIT`: una connexió acabada amb els servidors d'Ubuntu (per `apt`).

---

## Part 2. Monitorització i diagnòstic d'emmagatzematge

### 2.1 Anàlisi de l'espai de disc

#### `df -h`

```bash
df -h
```

![df -h](img/12-df-h.jpg)

| Sistema de fitxers | Mida | Usat | Lliure | Ús | Muntat a |
|---|---|---|---|---|---|
| `/dev/sda2` | 24 G | 12 G | 12 G | **50%** | `/` (arrel) |
| `/dev/sda1` | 1,1 G | 6,6 M | 1,1 G | 1% | `/boot/efi` |
| `tmpfs` | 1,7 G | 12 K | 1,7 G | 1% | `/tmp` |

La partició principal està a la **meitat**. No hi ha cap problema d'espai.

#### `du -sh /var/log`

```bash
sudo du -sh /var/log
```

El directori de logs ocupa **70 MB**, una mida normal. Cal `sudo` perquè alguns logs només els pot llegir root.

![du /var/log](img/13-du-var-log.jpg)

#### `ncdu`

```bash
sudo ncdu /var
```

![ncdu](img/14-ncdu.jpg)

`ncdu` escaneja un directori i mostra **què ocupa més**, ordenat de més gran a més petit i amb una barra de mida. Amb les fletxes i Enter es pot **entrar a les carpetes** per anar trobant on és l'espai, i amb `d` es pot esborrar.

A `/var` (2,1 GiB en total):
- `/var/lib`: **1,8 GiB** (paquets, bases de dades, snaps).
- `/var/cache`: 176,2 MiB (sobretot la caché d'`apt`, que es pot netejar amb `sudo apt clean`).
- `/var/log`: 70 MiB.

És molt més còmode que fer `du` carpeta per carpeta.

### 2.2 Diagnòstic de rendiment d'I/O

```bash
iostat -xz 1
```

- `-x`: estadístiques ampliades.
- `-z`: amaga els dispositius sense activitat.
- `1`: es refresca cada segon (s'atura amb Ctrl+C).

![iostat](img/15-iostat.jpg)

Mètriques observades al disc `sda`:

| Mètrica | Significat | Valor observat |
|---|---|---|
| `r/s` | Lectures per segon | 8,02 (mitjana des de l'arrencada), després 0 |
| `w/s` | Escriptures per segon | 3,88 de mitjana, 2,00 en una mostra |
| `rkB/s` | KB llegits per segon | 520,66 de mitjana |
| `wkB/s` | KB escrits per segon | 188,54 de mitjana, 60 en una mostra |
| `r_await` / `w_await` | Temps mitjà d'espera de cada operació (ms) | 0,61 ms / 0,63 ms (1 ms en una mostra) |
| `%util` | Percentatge de temps que el disc està ocupat | Per sota de l'1% (0,20%) |

**Interpretació:** el disc gairebé no treballa (`%util` molt baix) i les operacions es fan en menys d'1 ms, així que **no hi ha cap problema de rendiment**. Hi hauria un problema si `%util` s'acostés al 100% o si `await` pugés molt (desenes o centenars de ms): voldria dir que el disc no dona l'abast i que els programes esperen.

La primera mostra sempre és la **mitjana des que s'ha engegat el sistema**, i les següents són l'activitat **de cada segon**.

---

## Part 3. Logs del sistema

### 3.1 Consulta i filtre de logs amb `journalctl`

Ubuntu guarda els esdeveniments a `/var/log`, i amb systemd els gestiona el dimoni **journald**. Es consulten amb `journalctl`.

#### `journalctl`

```bash
journalctl -n 25 --no-pager
```

Mostra els últims registres (`-n 25`) sense paginar. Cada línia té **data i hora, nom de la màquina, procés[PID] i missatge**. Es veuen, per exemple, l'ús de `sudo`, `apt update` i la sincronització de l'hora amb `chronyd`.

![journalctl](img/20-journalctl.jpg)

#### Servei SSH

La màquina no tenia servidor SSH, així que l'he instal·lat (`openssh-server`). Amb `systemctl status ssh` es veu que s'activa per **socket** (`ssh.socket`): el servei s'engega automàticament quan arriba una connexió.

![Estat SSH](img/19-ssh-status.jpg)

#### `journalctl -f` i intent de connexió SSH fallit

```bash
journalctl -f
```

`-f` (*follow*) mostra els registres **en temps real**, a mesura que arriben (com `tail -f`).

Amb `journalctl -f` en marxa, des d'**un altre equip** (el meu Mac, IP host-only `192.168.56.1`) he intentat entrar per SSH amb un usuari que no existeix i contrasenyes falses:

```bash
ssh usuarifals@192.168.56.3
```

![Intent SSH fallit des del Mac](img/21-ssh-fallit-des-del-mac.jpg)

El servidor rebutja cada intent (`Permission denied`) i, després de 3, tanca la connexió.

A la pantalla de `journalctl -f` han aparegut al moment les línies de l'error:

![journalctl -f amb l'intent fallit](img/22-journalctl-f-ssh-fallit.jpg)

**Línia de registre generada:**

```
dic 10 10:10:53 jordi sshd-session[8239]: Failed password for invalid user usuarifals from 192.168.56.1 port 59596 ssh2
```

- `Failed password`: contrasenya incorrecta.
- `invalid user usuarifals`: l'usuari no existeix.
- `from 192.168.56.1`: la IP des d'on s'ha intentat (el Mac).
- `port 59596 ssh2`: port d'origen i protocol.

#### `journalctl -u ssh`

```bash
journalctl -u ssh --no-pager -n 20
```

`-u` filtra per **unitat** (servei), així que només surten les traces de SSH:
- `Server listening on 0.0.0.0 port 22`: SSH escolta al port 22.
- `Invalid user usuarifals from 192.168.56.1`: algú prova un usuari que no existeix.
- `Failed password for invalid user usuarifals ...` (diverses vegades).
- `Connection closed by invalid user usuarifals ... [preauth]`: es tanca abans d'autenticar-se.
- `PAM 2 more authentication failures`: PAM compta els intents fallits.

![journalctl -u ssh](img/24-journalctl-u-ssh.jpg)

En un servidor real, moltes línies com aquestes des d'una IP desconeguda indicarien un **atac de força bruta**. Es podria protegir amb `fail2ban` o desactivant l'accés per contrasenya.

#### `journalctl -p err`

```bash
journalctl -p err -b --no-pager -n 25
```

`-p err` mostra només els missatges de prioritat **error** o més greu (`crit`, `alert`, `emerg`). `-b` limita als de l'arrencada actual.

![journalctl -p err](img/23-journalctl-p-err.jpg)

Errors trobats:
- `PCI: OF: of_root node is NULL` i errors de `vmwgfx`: avisos del nucli per ser una màquina virtual ARM. No afecten el funcionament.
- `Failed to start NetworkManager-wait-online.service`: la targeta `enp0s9` (xarxa interna) no té configuració i aquest servei falla esperant-la. No afecta la connexió a Internet ni l'accés des del Mac.
- `gkr-pam: unable to locate daemon control file`: avís de l'anell de claus de l'escriptori. No és greu.

### 3.2 Consulta des del gestor web (Cockpit)

A Cockpit, la secció **Registres** mostra el mateix journal de manera gràfica.

**Funcionalitats per consultar i filtrar:**
- **Interval de temps:** des de l'arrencada, últimes 24 hores, últims 7 dies...
- **Prioritat:** error i superior, avís, informatiu, depuració...
- **Identificador:** filtrar per programa o servei (`sshd-session`, `sudo`, `kernel`...).
- **Cerca de text** lliure, que es pot combinar amb filtres (`priority:info usuarifals`).
- Es pot **pausar** l'arribada de registres nous i clicar una línia per veure'n tots els detalls.
- Agrupa missatges repetits (el número `3` al costat de `sshd-session`).

**Logs d'autenticació i intents fallits:** he posat **Prioritat: Informatiu i superior** i he cercat `usuarifals`. Surten tots els intents fallits des del Mac (`192.168.56.1`):

![Cockpit: intents SSH fallits](img/25-cockpit-logs-ssh-fallits.jpg)

Amb Cockpit és més fàcil trobar aquests intents que amb la terminal, perquè els filtres es trien amb clics i no cal recordar les opcions de `journalctl`.

---

## Part 4. Automatització de tasques de manteniment

**cron** és el programador de tasques de Linux: executa comandes automàticament a les hores que se li indiquen.

### Passos seguits

**1. Obrir el crontab de l'administrador (root):**

```bash
sudo crontab -e
```

El primer cop pregunta quin editor fer servir. He triat **1 (nano)**, el més fàcil.

![Triar editor](img/30-crontab-editor.jpg)

**2. Afegir la tasca al final del fitxer:**

```
0 20 * * * apt update && apt upgrade -y
```

![Crontab amb nano](img/31-crontab-nano.jpg)

Significat de cada camp:

| Camp | Valor | Significat |
|---|---|---|
| Minut | `0` | Al minut 0 |
| Hora | `20` | A les 20 h |
| Dia del mes | `*` | Cada dia |
| Mes | `*` | Cada mes |
| Dia de la setmana | `*` | Tots els dies de la setmana |
| Comanda | `apt update && apt upgrade -y` | Actualitza la llista de paquets i, si va bé (`&&`), instal·la les actualitzacions sense preguntar (`-y`) |

Com que és el crontab de **root**, no cal posar `sudo`.

**3. Desar i sortir:** `Ctrl+O`, `Enter` i `Ctrl+X`. En sortir, crontab instal·la la nova taula.

**4. Comprovar que s'ha afegit correctament:**

```bash
sudo crontab -l
```

A l'última línia apareix la tasca: `0 20 * * * apt update && apt upgrade -y`.

![crontab -l](img/32-crontab-l.jpg)

També es pot comprovar que s'executa mirant el journal després de les 20:00: `journalctl -u cron`.

---

## 5. Incidències trobades

| Incidència | Causa | Solució |
|---|---|---|
| `apt update` donava l'error *"El archivo de publicación no es válido todavía"* | La màquina virtual havia estat en pausa i el **rellotge anava endarrerit** | `sudo systemctl restart chrony` per sincronitzar l'hora i tornar a fer `apt update` |
| `apt install` es quedava *"Esperando el bloqueo de la caché"* | Les **actualitzacions automàtiques** (`unattended-upgrades`) feien servir `apt` alhora | Esperar que acabessin (es veu a `top` amb un 100% de CPU) |
| `dmidecode` no mostra informació | Màquina virtual **ARM64** sense taula SMBIOS al firmware | Fer servir `lshw` i `lscpu` per obtenir la informació del maquinari |
| No hi havia servei SSH per a la Part 3 | `openssh-server` no estava instal·lat | Instal·lar-lo amb `sudo apt install openssh-server` |
| Cockpit no mostra l'històric de mètriques | Falta el paquet **PCP** (`cockpit-pcp`) | Es documenten les mètriques en temps real. Instal·lant `cockpit-pcp` es tindria històric |
| No s'ha fet servir un Ubuntu **Server** | No tenia el fitxer .OVA de l'activitat anterior | S'ha fet servir una màquina Ubuntu 26.04 amb escriptori. Les comandes són les mateixes |

---

## 6. Conclusions

- Per veure ràpidament **què consumeix recursos**, `htop` i `btop` són les eines més pràctiques. `btop` és la més completa perquè també mostra disc i xarxa.
- `free -h` és la millor per a la **memòria** i `vmstat` per veure'n l'**evolució**.
- `ss` permet saber **quins ports estan oberts** i a quines interfícies. És important per a la seguretat: Cockpit (9090), Webmin (10000) i SSH (22) són accessibles des de fora.
- `df`, `du` i sobretot `ncdu` permeten trobar **què ocupa el disc**, i `iostat` diu si el disc **va saturat**. En aquest servidor el disc està al 50% i amb un ús molt baix.
- Amb `journalctl` i els seus filtres (`-u`, `-f`, `-p`) es poden **detectar incidències** com els intents d'accés fallits per SSH.
- **Cockpit** fa tot això més fàcil i des del navegador, però amb menys detall que la línia d'ordres. L'ideal és combinar les dues coses.
- Amb **cron** es poden automatitzar tasques de manteniment, com les actualitzacions diàries a les 20:00.
