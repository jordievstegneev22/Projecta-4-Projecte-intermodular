# DRP: Pla de còpies

## Índex

1. [Enunciat](#enunciat)
   - [Introducció al cas](#introducció-al-cas)
   - [Realització pràctica](#realització-pràctica)
2. [Fase 1: Treball individual](#fase-1-treball-individual)
   - [Què copiar? (Priorització)](#1-què-copiar-priorització)
   - [Periodicitat i tipus de còpia](#2-periodicitat-i-tipus-de-còpia)
   - [Mitjans i ubicació](#3-mitjans-i-ubicació)
3. [Fase 2: Proposta unificada](#fase-2-proposta-unificada)
4. [Proposta final](#proposta-final)
   - [Dades objecte de la còpia](#dades-objecte-de-la-còpia)
   - [Cronograma setmanal](#cronograma-setmanal)
   - [Elecció dels mitjans i ubicació (Regla 3-2-1)](#elecció-dels-mitjans-i-ubicació-regla-3-2-1)
   - [Estratègia de recuperació (Comptabilitat/Clients)](#estratègia-de-recuperació-comptabilitatclients)
5. [Materials i recursos](#materials-i-recursos)

## Enunciat

### Introducció al cas

"Muntatges i Serveis Tècnics SL" és una petita empresa dedicada a la instal·lació i manteniment d'equips industrials. L'empresa disposa de la següent infraestructura informàtica:

- **Servidor de Fitxers (Ubuntu Server):** Conté tota la documentació crítica:
  - Documents de Projectes: Plànols, especificacions tècniques (300 GB, creixement moderat).
  - Bases de Dades (Comptabilitat i Clients): Crítiques i d'ús diari (20 GB, canvi constant).
  - Carpetes Personals dels Usuaris: Per a la feina diària (100 GB).
- **10 Equips Clients (Windows 11):** Els usuaris treballen majoritàriament amb fitxers del servidor, però alguns tècnics guarden de forma temporal informes i altres arxius importants a la carpeta Documents.
- **Connexió a Internet:** Fibra òptica de 600 Mbps (simètrica).

Requisits de recuperació:

- **RTO:** Les dades de Comptabilitat/Clients han d'estar disponibles en menys de 4 hores.
- **RPO:** Es pot admetre una pèrdua màxima de 24 hores per a la majoria de dades, però les dades de Comptabilitat/Clients no poden perdre més de 4 hores de treball.
- **Retenció:** Cal guardar les dades amb un historial d'almenys un mes.

### Realització pràctica

**Fase 1 (individual):** Què copiar? (priorització), periodicitat i tipus de còpia, mitjans i ubicació (regla 3-2-1).

**Fase 2 (grup):** Comparar les respostes individuals i dissenyar una proposta unificada amb l'esquema 3-2-1.

**Proposta final:** Dades objecte de la còpia, cronograma setmanal, elecció dels mitjans i ubicació, i estratègia de recuperació (RPO i RTO de 4 hores).

---

# Fase 1: Treball individual

## 1. Què copiar? (Priorització)

| Prioritat | Dades | Per què |
|---|---|---|
| 🔴 Crítica | Bases de dades (Comptabilitat i Clients), 20 GB | S'usen cada dia i canvien constantment. Sense elles l'empresa no pot facturar ni atendre clients. |
| 🟠 Important | Documents de projectes, 300 GB | Són la feina tècnica de l'empresa (plànols). Canvien poc. |
| 🟡 Normal | Carpetes personals, 100 GB | Feina diària dels usuaris, però no aturen l'empresa si es perden unes hores. |

**Cal copiar els 10 equips clients?** No sencers. Com que gairebé tot es guarda al servidor, copiar-los complets seria malgastar espai. Però sí cal copiar la carpeta Documents dels tècnics, perquè hi guarden informes importants. La millor solució és redirigir la carpeta Documents al servidor: així es guarda allà i entra a la còpia del servidor.

## 2. Periodicitat i tipus de còpia

- **Bases de dades:** còpia completa cada nit + còpia incremental cada 4 hores en horari laboral. Així mai es perden més de 4 hores (RPO).
- **Projectes i carpetes personals:** còpia completa el diumenge + diferencial de dilluns a dissabte (RPO de 24 hores).
- **Mensual:** una còpia completa de tot l'últim diumenge del mes, que es guarda més temps.

Tipus de còpia:

- **Completa:** ho copia tot. És lenta, però restaurar-la és fàcil.
- **Incremental:** només copia el que ha canviat des de l'última còpia. És molt ràpida i ocupa poc.
- **Diferencial:** copia el que ha canviat des de l'última completa. Per restaurar només calen 2 còpies.

## 3. Mitjans i ubicació

- **NAS** a l'oficina: és ràpid per restaurar.
- **Cloud**: queda fora de l'empresa. Amb la fibra de 600 Mbps es pot pujar sense problema.
- No faria servir **cintes**: són cares i lentes per a una empresa petita.

**Regla 3-2-1:** la còpia més recent es guarda al NAS (local) per restaurar ràpid, i també al cloud (fora de l'empresa) per si hi ha un incendi, un robatori o un ransomware a l'oficina.

---

# Fase 2: Proposta unificada

| Element | Proposta Unificada | Justificació |
|---|---|---|
| Dades crítiques | BD de Comptabilitat i Clients | Ús diari i canvi constant; RPO i RTO de 4 h |
| Periodicitat | BD cada 4 h + cada nit. La resta, cada dia i setmanalment | Compleix RPO de 4 h (BD) i de 24 h (la resta) |
| Tipus de còpia | BD: completa diària + incremental. Resta: completa setmanal + diferencial | Equilibri entre rapidesa, espai i restauració fàcil |
| Mitjà 1 (local) | NAS amb 2 discos en RAID 1 | Restauració molt ràpida per la xarxa local |
| Mitjà 2 (extern) | Cloud (Backblaze B2 o Azure) xifrat | Còpia fora de lloc, protegeix contra desastres |

**Esquema 3-2-1:**

- **3 còpies:** dades originals al servidor + còpia al NAS + còpia al cloud.
- **2 mitjans:** discos del NAS + cloud.
- **1 fora de lloc:** el cloud.

---

# Proposta final

## Dades objecte de la còpia

| Dades | Crítica? | Freqüència |
|---|---|---|
| BD Comptabilitat i Clients (20 GB) | ✅ Sí | Cada 4 h (8:00, 12:00, 16:00, 20:00) + completa cada nit |
| Documents de projectes (300 GB) | ❌ No | Diària (diferencial) + setmanal (completa) |
| Carpetes personals (100 GB) | ❌ No | Diària (diferencial) + setmanal (completa) |
| Documents dels tècnics (equips Windows) | ❌ No | Redirigits al servidor, entren a la còpia de les carpetes personals |

## Cronograma setmanal

| Dia | Dades | Tipus de còpia | Mitjà |
|---|---|---|---|
| Dilluns | BD | Incremental cada 4 h + completa a les 23:00 | NAS + Cloud |
| Dilluns | Projectes i personals | Diferencial a les 00:00 | NAS + Cloud |
| Dimarts | Igual que dilluns | Igual | NAS + Cloud |
| Dimecres | Igual que dilluns | Igual | NAS + Cloud |
| Dijous | Igual que dilluns | Igual | NAS + Cloud |
| Divendres | Igual que dilluns | Igual | NAS + Cloud |
| Dissabte | BD | Completa a les 23:00 | NAS + Cloud |
| Dissabte | Projectes i personals | Diferencial | NAS + Cloud |
| Diumenge | Totes les dades | Completa a les 02:00 | NAS + Cloud |
| Últim diumenge del mes | Totes les dades | Completa mensual | NAS + Cloud |

**Retenció (mínim 1 mes):**

- Còpies diàries: es guarden 30 dies.
- Còpies setmanals: es guarden 5 setmanes.
- Còpies mensuals: es guarden 12 mesos.

## Elecció dels mitjans i ubicació (Regla 3-2-1)

- **Mitjà 1 (Local):** NAS Synology de 2 badies amb 2 discos de 8 TB en RAID 1. Va en un altre armari o sala que el servidor, per si hi ha una avaria elèctrica o un incendi petit.
- **Mitjà 2 (Extern):** Cloud, amb proveïdor Backblaze B2 o Microsoft Azure. Les còpies es pugen xifrades.
- **Ubicació fora de lloc:** al centre de dades del proveïdor cloud (a la Unió Europea, per complir el RGPD). El responsable és el tècnic informàtic de l'empresa, que revisa cada dia que les còpies s'han fet bé.

En total hi ha 420 GB. Amb la fibra de 600 Mbps, la còpia completa del diumenge puja al cloud en unes 2 hores, i les còpies diàries en minuts.

## Estratègia de recuperació (Comptabilitat/Clients)

**RPO (4 hores):** es fa una còpia incremental de la BD cada 4 hores durant la jornada i una completa cada nit. Si hi ha una fallada, com a màxim es perden 4 hores de feina.

**RTO (4 hores):**

1. La còpia més recent és al NAS, dins l'oficina. Restaurar 20 GB per la xarxa local triga uns minuts.
2. Si el NAS també falla, es baixa del cloud. Amb 600 Mbps, 20 GB tarden menys d'1 hora.
3. Hi ha un procediment escrit pas a pas perquè qualsevol tècnic ho pugui fer.
4. Es fa una prova de restauració cada mes per comprovar que les còpies funcionen i que es compleixen les 4 hores.

---

## Materials i recursos

- [NF2.AA3 Còpies de seguretat](https://github.com/SMX-0226SI/Materials/blob/main/NF2/AA3-CopiesSeguretat.md)
- [INCIBE. Copias de seguridad. Una guía de aproximación para el empresario (PDF)](https://www.incibe.es/sites/default/files/contenidos/guias/guia-copias-de-seguridad.pdf)
- [Xataka. Backup 3-2-1, el método definitivo para mantener a salvo tus datos](https://youtu.be/PM_M4Iz6I4o)
