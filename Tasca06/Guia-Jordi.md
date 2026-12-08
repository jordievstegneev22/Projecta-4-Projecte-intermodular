# Guia: administració avançada del servidor Linux (Webmin i Cockpit)

Alumne: Jordi Evstegneev

Mòdul: SOX · NF1 · UD5 Administració avançada

> Enunciat i materials: <https://github.com/SMX-SOX/Materials/tree/main/NF1_SOX_Linux/UD5-Administració_Avançada>

## Índex

1. [Introducció](#1-introducció)
2. [Entorn de treball](#2-entorn-de-treball)
3. [Instal·lació de Cockpit i Webmin](#3-installació-de-cockpit-i-webmin)
4. [Informació del maquinari](#4-informació-del-maquinari)
5. [Monitorització del sistema](#5-monitorització-del-sistema)
6. [Registres (logs)](#6-registres-logs)
7. [Webmin](#7-webmin)
8. [Cockpit](#8-cockpit)
9. [Incidències](#9-incidències)
10. [Conclusió](#10-conclusió)

---

## 1. Introducció

Un servidor Linux normalment s'administra des de la línia d'ordres. Hi ha eines que ho fan més fàcil.

### Panells web vs escriptori complet

- **Escriptori complet** (GNOME, KDE...): consumeix molta RAM i CPU, i només el pots fer servir davant de la màquina o amb escriptori remot. En un servidor no és el més habitual.
- **Panell web** (Cockpit, Webmin): és un servei petit que s'executa al servidor i s'obre des del navegador de qualsevol ordinador de la xarxa. Gasta pocs recursos i permet veure l'estat del sistema, els serveis, els registres i fins i tot obrir una terminal.

### Eines generals vs eines específiques

- **Generals**: un sol panell per administrar moltes coses (usuaris, discos, xarxa, serveis...). Exemples: Cockpit i Webmin.
- **Específiques**: serveixen per a una sola tasca i normalment la fan millor. Exemples: `htop` o `btop` per als processos, `journalctl` per als registres, Logwatch per als resums de logs.

### Automatització: Ansible i Puppet

Quan hi ha molts servidors, no es poden configurar un per un. Per això existeixen eines d'automatització:

- **Ansible**: es connecta per SSH als servidors i no cal instal·lar-hi res (no fa servir agent). Les tasques s'escriuen en fitxers YAML anomenats *playbooks*.
- **Puppet**: cada servidor té instal·lat un agent que demana la configuració a un servidor central (*Puppet server*) i l'aplica. Es descriu l'estat que ha de tenir el sistema i Puppet el manté.

---

## 2. Entorn de treball

| Element | Valor |
|---|---|
| Virtualització | VirtualBox |
| Màquina virtual | `zorin` |
| Sistema operatiu | Ubuntu 26.04.1 (ARM64 / aarch64) |
| Nom de l'equip | `jordi` |
| CPU | 4 nuclis |
| RAM | 3,3 GiB |
| Disc | 24 GB (`/dev/sda2`, EXT4) |
| IP | 10.0.2.15 (`enp0s8`) |
| Segona targeta de xarxa | `enp0s9` (xarxa interna, sense configurar) |

---

## 3. Instal·lació de Cockpit i Webmin

### Cockpit (port 9090)

Cockpit és als repositoris d'Ubuntu, així que s'instal·la directament amb `apt`:

```bash
sudo apt update
sudo apt install cockpit
```

Després s'hi accedeix des del navegador a `https://localhost:9090`. El certificat és autosignat, per això Firefox mostra l'avís **Warning: Security Risk** i cal acceptar-lo.

### Webmin (port 10000)

Webmin no és als repositoris d'Ubuntu. Primer es descarrega l'script oficial que afegeix el seu repositori i s'executa:

```bash
wget https://raw.githubusercontent.com/webmin/webmin/master/webmin-setup-repo.sh
sudo sh webmin-setup-repo.sh
```

L'script descarrega i instal·la la clau del repositori, afegeix el repositori estable i n'actualitza les metadades. Al final indica com instal·lar Webmin.

![Script del repositori de Webmin i Cockpit obert al navegador](img/01-repositorio-webmin.jpg)

Després s'instal·la Webmin:

```bash
sudo apt install --install-recommends webmin
```

S'instal·la la versió **2.680** amb totes les dependències de Perl que necessita.

![Instal·lació de Webmin 2.680](img/02-instalacion-webmin.jpg)

S'hi accedeix des del navegador a `https://localhost:10000`.

---

## 4. Informació del maquinari

### lscpu

Mostra la informació del processador.

```bash
lscpu
```

Es veu que l'arquitectura és **aarch64** (ARM de 64 bits), que hi ha **4 CPU** (0-3) i que el fabricant és **Apple**, perquè la màquina virtual s'executa en un Mac.

![Sortida de lscpu](img/03-lscpu.jpg)

### lshw -short

Mostra un resum de tot el maquinari detectat. Cal executar-la amb `sudo` perquè surti tota la informació.

```bash
sudo lshw -short
```

Es veu la memòria (4 GiB de memòria del sistema), el disc `/dev/sda` de 26 GB amb les particions `sda1` (FAT, EFI) i `sda2` (EXT4), i les dues targetes de xarxa: **`enp0s8`** i **`enp0s9`**.

![Sortida de lshw -short](img/04-lshw.jpg)

### Altres ordres útils

```bash
sudo dmidecode   # informació de la BIOS/placa base
lsusb            # dispositius USB connectats
lspci            # dispositius connectats al bus PCI
```

---

## 5. Monitorització del sistema

Primer s'instal·len les eines que no venen per defecte:

```bash
sudo apt install htop glances btop
```

### htop

Mostra els processos en temps real, l'ús de cada CPU, la memòria i la swap. Amb les tecles F es pot ordenar, filtrar o matar processos.

```bash
htop
```

Es veuen els 4 nuclis (0-3), la memòria (1,96G de 3,30G) i la swap (301M de 3,80G).

![htop](img/08-htop.jpg)

### free, df i ss

```bash
free -h && df -h && ss -tln
```

- `free -h`: memòria RAM i swap. Hi ha 3,3 Gi de RAM en total i 3,8 Gi de swap.
- `df -h`: espai dels discos. La partició `/dev/sda2` (`/`) té 24G i n'està ocupat el 50%.
- `ss -tln`: ports TCP que estan escoltant. Es veuen el **9090** (Cockpit), el **10000** (Webmin) i el **25** només a `127.0.0.1` (Postfix, correu local).

![free, df i ss](img/07-free-df-ss.jpg)

### glances

És un monitor més complet: CPU, memòria, swap, càrrega, xarxa (`enp0s8` i `enp0s9`), disc i processos, tot en una sola pantalla. Mostra que és Ubuntu 26.04 de 64 bits amb el nucli Linux 7.0.0-44-generic.

```bash
glances
```

![glances](img/06-glances.jpg)

### btop

Semblant a `htop` però més visual, amb gràfics. Es veu la CPU per nucli, la memòria (3,29 GiB), els discos (`root` 23,4 GiB), la xarxa amb la IP **10.0.2.15** a `enp0s8` i la llista de processos.

```bash
btop
```

![btop](img/05-btop.jpg)

---

## 6. Registres (logs)

### /var/log

La majoria de registres del sistema es guarden a la carpeta `/var/log`:

```bash
ls /var/log
```

### journalctl

`journalctl` llegeix els registres de systemd. Opcions útils:

```bash
journalctl -u webmin              # només els registres d'un servei
journalctl -f                     # seguir els registres en directe
journalctl --since "1 hour ago"   # registres des d'un moment concret
journalctl -p err                 # només els errors
```

Per veure els errors de l'arrencada actual:

```bash
journalctl -p err -b -n 25 --no-pager
```

- `-p err`: només errors.
- `-b`: només de l'arrencada actual.
- `-n 25`: les últimes 25 línies.
- `--no-pager`: ho mostra tot de cop, sense paginar.

Hi surt l'error **Failed to start NetworkManager-wait-online.service** (vegeu l'apartat [Incidències](#9-incidències)).

![Errors amb journalctl](img/09-journalctl-errores.jpg)

### Logwatch

Logwatch llegeix els registres i en fa un resum fàcil de llegir. Necessita un servidor de correu per enviar els informes, per això també s'instal·la Postfix (vegeu [Incidències](#9-incidències)).

```bash
sudo apt install logwatch
sudo logwatch --range today
```

Al resum es veuen, per exemple, l'arrencada de Webmin, les ordres executades amb `sudo` (`apt`, `lshw`, `sh`, `logwatch`) i l'espai dels discos.

![Resum de Logwatch](img/10-logwatch.jpg)

---

## 7. Webmin

### Panell (Dashboard)

En entrar a `https://localhost:10000` es veu el **Dashboard** amb l'ús de CPU, memòria, memòria virtual i disc. També es veu el nom de l'equip (`jordi`), el sistema (**Ubuntu Linux 26.04.1**), la versió de **Webmin (2.680)**, el nucli (Linux 7.0.0-44-generic on aarch64) i que hi ha **224 actualitzacions** pendents, **16** de les quals són de seguretat.

![Panell de Webmin](img/11-webmin-panel.jpg)

### Servers

Al menú **Servers** apareixen els mòduls dels serveis instal·lats: Kea DHCP Server, Nginx Webserver, Postfix Mail Server, Read User Mail i SQLite Database Browser.

Com a exemple s'obre **Postfix Mail Server** (versió 3.10.6), perquè SSH no està instal·lat a la màquina. Des d'aquí es pot configurar tot Postfix amb icones (opcions generals, àlies, cua de correu, etc.) i també aturar-lo amb **Stop Postfix**.

![Webmin: Servers > Postfix](img/12-webmin-servers-postfix.jpg)

### Un-used Modules

A **Un-used Modules** hi ha els mòduls de programes que Webmin coneix però que no estan instal·lats al sistema, com Apache Webserver, BIND DNS Server, DHCP Server, Dovecot, Fail2Ban o FirewallD. Si s'instal·la algun d'aquests programes, el mòdul passa a la seva categoria.

![Webmin: Un-used Modules](img/13-webmin-unused-modules.jpg)

---

## 8. Cockpit

### Visió global

En entrar a `https://localhost:9090` amb l'usuari del sistema es veu la **Visió global**: `jordi` executant **Ubuntu 26.04.1 LTS**, l'ús de CPU (13% de 4 nuclis) i de memòria (2,2 / 3,3 GiB). A **Salut** avisa que **1 servei ha fallat**.

La sessió està en **Acceso limitado**. Per fer canvis d'administrador cal prémer **Habilitar el acceso administrativo**.

![Cockpit: visió global](img/14-cockpit-vision-global.jpg)

### Serveis

A **Servicios** surten tots els serveis de systemd i el seu estat. El primer és **NetworkManager-wait-online**, marcat en vermell amb **Falló al iniciar**.

![Cockpit: serveis](img/15-cockpit-servicios.jpg)

### Registres

A **Registros** es veuen els mateixos errors que amb `journalctl -p err -b`, però en format gràfic i amb filtres.

![Cockpit: registres](img/16-cockpit-registros.jpg)

### Terminal

Cockpit porta una **Terminal** dins del navegador. Permet executar ordres al servidor sense obrir cap altre programa.

![Cockpit: terminal](img/17-cockpit-terminal.jpg)

---

## 9. Incidències

### NetworkManager-wait-online falla

**Què passa:** el servei `NetworkManager-wait-online.service` no arrenca. Aquest servei espera que totes les connexions de xarxa estiguin actives. La màquina té una segona targeta de xarxa, **`enp0s9`** (xarxa interna), que no està configurada, i el servei es queda esperant fins que falla.

**On es veu:**

- Amb `journalctl -p err -b` (captura de l'apartat 6).
- A Cockpit, a **Salut** ("1 servicio ha fallado"), a **Servicios** i a **Registros** (captures de l'apartat 8).

No afecta el funcionament normal, perquè la targeta principal (`enp0s8`, 10.0.2.15) funciona bé.

### Postfix per a Logwatch

Logwatch necessita un servidor de correu per enviar els informes. En instal·lar-lo s'instal·la també **Postfix**, i en l'assistent de configuració es tria l'opció **Solo correo local**. Així Postfix només escolta a `127.0.0.1:25` i no envia ni rep correu de fora.

---

## 10. Conclusió

- **Webmin** té moltíssims mòduls i permet configurar gairebé qualsevol servei (com Postfix) des del navegador. La interfície està en anglès i pot ser una mica atapeïda.
- **Cockpit** és més senzill i modern. Mostra ràpidament l'estat del sistema, els serveis que fallen i els registres, i té una terminal integrada. Té menys opcions de configuració de serveis que Webmin.
- Les **eines de terminal** (`htop`, `btop`, `glances`, `free`, `df`, `ss`, `journalctl`, Logwatch) són lleugeres i molt útils per trobar problemes ràpidament.
- Gràcies a aquestes eines s'ha detectat l'error de `NetworkManager-wait-online` causat per la targeta `enp0s9` sense configurar.

Els panells web són una bona ajuda per supervisar el servidor, però no substitueixen la línia d'ordres. El millor és combinar-los.
