# Guia gestió d'espais d'emmagatzematge a Windows

## Índex

1. [Introducció](#introducció)
2. [Conceptes bàsics](#conceptes-bàsics)
3. [Exemple pràctic sobre VM](#exemple-pràctic-sobre-vm)
   - [Creació del grup d'emmagatzematge](#creació-del-grup-demmagatzematge)
   - [Creació d'un espai d'emmagatzematge simple](#creació-dun-espai-demmagatzematge-simple)
   - [Creació d'un espai d'emmagatzematge mirall doble](#creació-dun-espai-demmagatzematge-mirall-doble)
   - [Espai d'emmagatzematge amb paritat](#espai-demmagatzematge-amb-paritat)
   - [Espai d'emmagatzematge mirall triple](#espai-demmagatzematge-mirall-triple)
4. [Enllaços d'interès](#enllaços-dinterès)


## Introducció

Els espais d'emmagatzematge van aparèixer a partir de Windows 8 i Windows Server 2012, i permeten crear volums virtuals amb redundància i tolerància a fallades. Aquests espais d'emmagatzematge poden ser configurats amb diferents nivells de redundància i són molt més flexibles que els sistemes RAID tradicionals, ja que per exemple, permeten anar afegint emmagzetmatge addicional a mesura que les necessitats de l'organització creixen.

## Conceptes bàsics

- **Grup emmagatzematge**: és un conjunt de discs durs físics que s'utilitzen per crear espais d'emmagatzematge, el podem entendre com un contenidor de discos.

- **Espai d'emmagatzematge**: és un volum virtual creat a partir d'un grup d'emmagatzematge, el podem entendre com un disc dur virtual que inclou algun tipus de redundància. Un grup d'emmagatzematge pot contenir diversos espais d'emmagatzematge, i un espai d'emmagatzematge pot utilitzar diversos discs durs físics.

Els espais d'emmagatzematge permeten crear volums virtuals amb diferents nivells de redundància, com ara:

- **Simple**: sense redundància, similar a un RAID 0. El principal avantatge és disposar d'un volum que pot ser més gran que qualsevol dels discs durs físics que el componen. El principal inconvenient és que si un disc dur falla, es perd tota la informació.
- **Mirall doble**: amb redundància, similar a un RAID 1.
- **Paritat**: amb redundància, similar a un RAID 5, ja que utilitza un disc dur per emmagatzemar la informació de paritat. Requereix de tres discos.
- **Mirall triple**: amb redundància, similar a un RAID 1, però amb més tolerància a fallades, ja que manté tres còpies de la informació. Requereix de cinc discos i es basa a la tecnologia de "cluster quantum" [2](https://www.techtarget.com/whatis/definition/cluster-quorum-disk)

## Exemple pràctic sobre VM

### Creació del grup d'emmagatzematge

El primer pas és crear tants discos com siguin necessaris a la màquina virtual. En aquest cas, a VirtualBox, a la màquina **Windows11-StorageSpaces** s'afegeixen 3 discos de 10 GB: `disco1`, `disco2` i `disco3`.

![Creació de discos](img/ss01.png)

Un cop iniciada la màquina, cal anar a **Administración de discos** i inicialitzar els tres discos nous. En aquest cas, s'inicialitzen com a **MBR**.

![Inicialització de discos](img/ss02.png)

> 💡**Alternativa**: es poden crear els discos virtuals directament des la màquina Windows, per fer-ho cal obrir un terminal PowerShell com administrador i per cada disc, executar la comanda: `New-VHD -Path ".ruta\nom_disc.vhdx" -SizeBytes 10GB -Dynamic` on "ruta" és la carpeta on es vol tenir els discos i "nom_disc" és el nom de cadascun dels discos.
>
> A continuació, cal executar la comanda `Mount-VHD -Path ".ruta\nom_disc.vhdx"` per muntar cadascun del disc virtual, amb `$disk = Get-Disk | Where-Object PartitionStyle -eq 'RAW` tenim un objecte amb tots els discos no inicialitzats i amb `$disk | Initialize-Disk -PartitionStyle MBR` inicialitzem tots els discos.

Un cop inicialitzats els discos, s'obre **Configuración > Sistema > Almacenamiento > Espacios de almacenamiento** per crear un grup d'emmagatzematge.

![Espais d'emmagatzematge](img/ss03.png)

Es prem **Agregar** per crear un nou grup d'emmagatzematge. Apareixen els discos disponibles per afegir al grup.

![Crear grup d'emmagatzematge](img/ss04.png)

Al grup se li posa el nom **GrupJordi** i, de moment, se seleccionen només dos dels tres discos (Disco 1 i Disco 2). Més endavant es poden afegir més discos al grup en qualsevol moment.

![Grup GrupJordi amb 2 discos](img/ss05.png)

En crear el grup ja apareix l'opció de crear un espai d'emmagatzematge a dins del grup, tot i que si es dona "cancel·lar" es pot crear més endavant.

A la pàgina de **GrupJordi** es veuen les opcions de gestió del grup: canviar el nom, afegir un espai d'emmagatzematge (**Agregar un espacio**), afegir més discos (**Agregar un disco**) i **Optimizar**, que serveix per repartir les dades entre els discos del grup. També es veu l'estat del grup i la capacitat utilitzada.

![Opcions de GrupJordi](img/ss06.png)

> 💡**Nota**: També es pot accedir a les mateixes funcions des del **Panel de control**, amb un menú d'estètica Windows clàssica, però progressivament Microsoft està substituint-lo per les opcions de **Configuració**.

### Creació d'un espai d'emmagatzematge simple

Aquest espai permet tenir un volum virtual que pot ser més gran que qualsevol dels discs físics que el componen, però no ofereix cap tipus de redundància. En cas de fallada d'un dels discs, es perd tota la informació.

Es crea l'espai **EspaiSimple**, de **15 GB**, amb la resistència **Simple (sin resistencia)**.

![Crear espai simple](img/ss07.png)

La mida del volum pot ser més gran que la capacitat dels discos del grup, perquè més endavant es poden afegir més discos. En crear-lo, Windows li dona format i ja apareix a l'explorador de fitxers com a **EspaiSimple (E:)**.

![Explorador de fitxers amb EspaiSimple (E:)](img/ss08.png)

Per eliminar l'espai d'emmagatzematge, cal anar a **Configuración > Sistema > Almacenamiento > Espacios de almacenamiento**, entrar a **GrupJordi**, seleccionar l'espai i donar-li a **Eliminar**. Aquesta acció no elimina el grup d'emmagatzematge ni els discs físics que el componen.

### Creació d'un espai d'emmagatzematge mirall doble

Aquesta estructura es comporta com un RAID 1, ja que manté una còpia de la informació en un altre disc. En cas de fallada d'un dels discs, la informació es manté intacta. Es crea l'espai **EspaiMirall**, de **8 GB**, amb la resistència **Reflejo doble**.

![Crear espai mirall doble](img/ss09.png)

Per comprovar la redundància, es copien fitxers al volum. Després s'apaga la màquina virtual i es treu un dels dos discos del grup. En tornar a iniciar la màquina, els fitxers continuen sent accessibles, però **GrupJordi** apareix amb l'estat **Advertencia, Degradado**.

![GrupJordi en estat degradat](img/ss10.png)

Si s'afegeix ara el tercer disc al grup d'emmagatzematge, el sistema començarà a reconstruir la informació que s'ha perdut. Un cop finalitzada la reconstrucció, es pot comprovar que la informació és accessible i que el sistema indica que tots els discs estan correctes.

Finalment, es pot eliminar l'espai d'emmagatzematge mirall doble i comprovar que el volum ja no és accessible.

### Espai d'emmagatzematge amb paritat

Aquest model és similar a un RAID 5, ja que utilitza un disc per emmagatzemar la informació de paritat. Requereix de tres discs físics i permet que un d'ells falli sense perdre la informació. En cas de fallada d'un disc, el sistema indica que hi ha un disc amb problemes i comença a reconstruir la informació quan s'afegeix un nou disc al grup.

Abans de crear-lo, cal tornar a connectar el disc que s'havia tret. En aquest cas, a més, s'afegeixen més discos a la màquina virtual fins a tenir **5 discos** al grup **GrupJordi** (així també serveix per al mirall triple). Després es crea l'espai **EspaiParitat**, de **15 GB**, amb la resistència **Paridad**.

![Crear espai amb paritat](img/ss11.png)

### Espai d'emmagatzematge mirall triple

Aquest model és similar a un RAID 1, però amb més tolerància a fallades ja que suporta errors en dos discos, ja que manté tres còpies de la informació. Requereix de **cinc discos** físics i es basa en la tecnologia de "cluster quantum". En cas de fallada d'un disc, el sistema indica que hi ha un disc amb problemes i comença a reconstruir la informació quan s'afegeix un nou disc al grup.

Com que **GrupJordi** ja té 5 discos, es pot crear l'espai **EspaiTriple**, de **5 GB**, amb la resistència **Reflejo triple**.

![Crear espai mirall triple](img/ss12.png)

## Enllaços d'interès

- [Xataka - Storage Spaces en Windows 10](https://www.xatakawindows.com/windows/asi-funciona-la-aplicacion-de-uso-de-almacenamiento-de-windows-10)

- [Microsoft Learn - Espais d'emmagatzematge a Microsoft](https://learn.microsoft.com/en-us/windows-server/storage/storage-spaces/overview)

- [TechTarget - Cluster Quorum Disk](https://www.techtarget.com/whatis/definition/cluster-quorum-disk)
