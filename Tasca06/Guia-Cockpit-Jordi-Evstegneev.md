# Guia bàsica de Cockpit

**Alumne:** Jordi Evstegneev
**Grup:** Jordi Evstegneev i Sergi Novell (2n SMX A)
**Gestor gràfic assignat:** Cockpit
**Data:** 8 de desembre de 2026

---

## 1. Què és Cockpit?

[Cockpit](https://cockpit-project.org/) és un gestor gràfic web per administrar servidors Linux. S'instal·la al servidor i s'hi accedeix des de qualsevol navegador, sense instal·lar res al PC client.

Permet veure l'estat del sistema (CPU, memòria, disc), gestionar serveis, consultar els logs, administrar usuaris i grups, configurar la xarxa i obrir un terminal web. És lleuger i fàcil d'utilitzar, perquè fa servir les eines del sistema (systemd, journald...) i no afegeix gaires dependències.

- **Port per defecte:** 9090 (HTTPS)
- **Accés:** `https://IP_del_servidor:9090`
- **Inici de sessió:** amb un usuari del sistema

---

## 2. Entorn de treball

| Element | Valor |
|---|---|
| Virtualització | VirtualBox (Mac amb processador Apple, ARM64) |
| Màquina virtual | `zorin`, amb Ubuntu 26.04.1 LTS |
| Recursos | 4 CPU, 3,3 GiB de RAM, disc de 24 GB |
| Adaptador 1 | Xarxa NAT (`enp0s8`, 10.0.2.15): accés a Internet |
| Adaptador 2 | Xarxa interna (`enp0s9`) |
| Adaptador 3 | **Només amfitrió / host-only** (`enp0s10`, **192.168.56.3**): accés des del Mac |

> No tenia el fitxer .OVA de l'Ubuntu Server de l'activitat anterior, així que he fet servir una màquina Ubuntu 26.04 amb escriptori. Cockpit s'instal·la i funciona igual (vegeu l'apartat d'incidències).

---

## 3. Instal·lació

### 3.1 Comandes utilitzades

```bash
# Actualitzar la llista de paquets
sudo apt update

# Instal·lar Cockpit des dels repositoris oficials d'Ubuntu
sudo apt install cockpit

# Comprovar que el servei està actiu
systemctl is-active cockpit.socket

# Comprovar que el port 9090 està escoltant
ss -tln

# Veure les IP de la màquina (per saber la IP host-only)
ip -br a
```

La instal·lació és molt senzilla: Cockpit és als repositoris oficials d'Ubuntu, així que n'hi ha prou amb un `apt install`. El servei s'activa sol (`cockpit.socket`).

### 3.2 Comprovar que Cockpit escolta al port 9090

Amb `ss -tln` es veu una línia `*:9090` en estat `LISTEN`. Vol dir que Cockpit està esperant connexions.

![Port 9090 escoltant](img/03-port-9090-escoltant.jpg)

### 3.3 Configurar la xarxa host-only

Per entrar des del navegador del Mac (l'amfitrió) cal una targeta de xarxa **només amfitrió**. Amb la màquina apagada, a VirtualBox: **Configuració → Xarxa → Adaptador 3 → Habilitar → Connectar a: Xarxa només amfitrió (HostNetwork)**.

![Adaptador host-only a VirtualBox](img/01-adaptador-host-only.jpg)

En tornar a engegar la màquina, amb `ip -br a` es veu la nova interfície `enp0s10` amb la IP **192.168.56.3**.

![IP host-only](img/02-ip-host-only.jpg)

---

## 4. Accés inicial

### 4.1 Accés des del mateix servidor

Primer he comprovat que funcionava des del Firefox de la màquina virtual, a `https://localhost:9090`. El navegador avisa que el certificat no és de confiança (és autosignat) i cal acceptar el risc. Després s'entra amb l'usuari `jordi`.

![Cockpit en local](img/04-cockpit-acces-local.jpg)

### 4.2 Accés des del PC amfitrió (Mac)

Des del Safari del Mac he entrat a **`https://192.168.56.3:9090`**. A la barra d'adreces es veu "No seguro — 192.168.56.3" per culpa del certificat autosignat. Després d'acceptar l'avís i iniciar sessió, apareix la **Visió global** del servidor.

![Cockpit des del Mac](img/05-cockpit-des-del-mac.jpg)

---

## 5. Funcionament i funcionalitats

En entrar, Cockpit està en **mode d'accés limitat**: només es pot mirar. Per fer canvis cal prémer **"Habilitar l'accés administratiu"** i tornar a escriure la contrasenya (com fer `sudo`).

El menú de l'esquerra té aquests apartats:

| Apartat | Per a què serveix |
|---|---|
| **Visió global** | Estat general: salut, ús de CPU i memòria, informació del sistema |
| **Registres** | Logs del sistema (journald) amb filtres |
| **Emmagatzematge** | Discos, particions i ús |
| **Xarxes** | Interfícies de xarxa i tallafocs |
| **Comptes** | Usuaris i grups |
| **Serveis** | Serveis de systemd: iniciar, aturar, habilitar |
| **Actualitzacions de programari** | Actualitzar paquets |
| **Terminal** | Terminal web dins del navegador |

### 5.1 Serveis

Mostra tots els serveis i el seu estat (en execució, aturat, ha fallat). Des d'aquí es poden iniciar, aturar o reiniciar.

![Serveis](img/06-cockpit-serveis.jpg)

### 5.2 Registres

Mostra els logs del sistema ordenats per data. És el mateix que `journalctl`, però en format gràfic.

![Registres](img/07-cockpit-registres.jpg)

### 5.3 Terminal web

Un terminal complet dins del navegador, per executar comandes sense obrir una connexió SSH.

![Terminal](img/08-cockpit-terminal.jpg)

---

## 6. Proves de funcionalitats

Totes les proves s'han fet **des del Safari del Mac**, després d'habilitar l'accés administratiu.

### 6.1 Crear un usuari

**Comptes → Crear un compte**. He omplert:
- Nom complet: `Usuari Prova`
- Nom d'usuari: `prova`
- Contrasenya i confirmació

En prémer **Crear**, l'usuari surt a la llista amb l'ID **1001** i el seu grup propi `prova`.

![Usuari prova creat](img/09-usuari-prova-creat.jpg)

Equivalent per terminal: `sudo adduser prova`

### 6.2 Crear un grup

**Comptes → Crear nou grup**, amb el nom `suport`. El grup apareix a la llista amb l'ID **1003** i 0 usuaris.

![Grup suport creat](img/10-grup-suport-creat.jpg)

Equivalent per terminal: `sudo groupadd suport`

### 6.3 Canviar la contrasenya d'un usuari

Clic a l'usuari **prova → Establir contrasenya**. S'escriu la contrasenya nova dues vegades i es prem **Establir contrasenya**. Cockpit avisa si la contrasenya és feble.

![Canviar contrasenya](img/11-canviar-contrasenya.jpg)

Equivalent per terminal: `sudo passwd prova`

---

## 7. Incidències trobades i com s'han resolt

| Incidència | Solució |
|---|---|
| No tenia el fitxer .OVA de l'Ubuntu Server | He fet servir una màquina Ubuntu 26.04 amb escriptori. Cockpit funciona igual. |
| La màquina no tenia targeta host-only i no s'hi podia entrar des del Mac | He afegit l'**Adaptador 3** en mode "Xarxa només amfitrió" (HostNetwork). La màquina ha rebut la IP 192.168.56.3. |
| El navegador avisa que la connexió no és segura | El certificat de Cockpit és autosignat. Com que és el nostre servidor, s'accepta l'avís i es continua. |
| No es podien crear usuaris ni grups | Cockpit comença en mode d'accés limitat. S'ha resolt amb **"Habilitar l'accés administratiu"**. |
| Cockpit mostra "1 servei ha fallat" (`NetworkManager-wait-online`) | La segona targeta (`enp0s9`, xarxa interna) no té configuració, i el servei que espera que totes les xarxes estiguin llestes falla. No afecta Cockpit ni la connexió a Internet. També es veu amb `journalctl -p err -b`. |

![Errors a journalctl](img/12-journalctl-errors.jpg)

---

## 8. Valoració personal

- **Instal·lació:** molt fàcil, una sola comanda des dels repositoris oficials.
- **Dependències:** poques, fa servir les eines del sistema.
- **Port:** 9090.
- **Facilitat d'ús:** molt alta. La interfície és moderna, clara i es pot posar en castellà.
- **Funcionalitats:** les bàsiques d'administració (serveis, logs, usuaris, xarxa, disc, terminal). Per a serveis concrets (Apache, DNS...) té menys opcions que Webmin.

Cockpit és una bona opció per supervisar servidors i fer tasques habituals de manera senzilla, sense haver de recordar totes les comandes.
