# Activitat 2.5 — Actualització del sistema ERP-CRM

## MÒDUL: Desenvolupament d'aplicacions multiplataforma

RA2: Implanta sistemes ERP-CRM interpretant la documentació tècnica i identificant les diferents opcions i mòduls.

## RECURSOS

- Teoria RA2

## CONDICIONS DE TREBALL

- Treball individual.
- Entregar al Moodle l'enllaç del GitHub.
- GitHub:
  - Treballar en el mateix repositori de la RA1.
  - Treballar en la branca **ra2**.
  - En acabar l'activitat, fusionar la branca **ra2** a la branca **main** del GitHub.

## AVALUACIÓ

- Activitat avaluable amb **A** (Apte) o **NA** (No Apte).
- Condicions per a Apte:
  - 100% de l'activitat demanada.
  - Entregar l'activitat a la data indicada.
  - Treballar amb branca i l'ús de commits.
- Entregar en format **.md** (Markdown) amb la mateixa nomenclatura que el de l'activitat actual.

## ENUNCIAT

Utilitzeu una de les instal·lacions d'Odoo que ja teniu (per exemple, la de l'activitat 2.4).

### 1. Backup previ

1. Feu una còpia de seguretat de la base de dades abans de fer cap canvi, seguint el procediment de `pg_dump` ja vist a la teoria del RA2.

Abans de començar l'actualització, he fet una còpia de seguretat de la base de dades d'Odoo amb `pg_dump`, per tenir les dades guardades en cas que hi hagués algun problema durant el procés.

He utilitzat la comanda següent des de la carpeta de la instal·lació d'Odoo:

`docker compose exec db pg_dump -U odoo -d [nom_base_de_dades] -Fc -f /tmp/backup_activitat_2_5.dump`

Després he copiat el fitxer de backup al meu ordinador.

**Resultat obtingut:**   nahuw@Nahuel MINGW64 ~/Desktop/prebaOdoo
$ docker compose cp db:/tmp/backup_activitat_2_5.dump ./backup_activitat_2_5.dump
[+] copy 1/1
 ✔ prebaodoo-db-1 Copied prebaodoo-db-1:/tmp/backup_activitat_2_5.dump to ./backup_activitat_2_5...  0.0s

nahuw@Nahuel MINGW64 ~/Desktop/prebaOdoo
$ ls -lh ./backup_activitat_2_5.dump
-rw-r--r-- 1 nahuw 197609 5.3M Nov 29 18:46 ./backup_activitat_2_5.dump 

**Captura de pantalla:** ![](/RA2/imatges/Captura%20de%20pantalla%202026-11-29%20185132.png)

### 2. Actualitzar un mòdul ja instal·lat

1. Abans d'actualitzar, creeu algunes dades en un mòdul que ja tingueu instal·lat (per exemple, dos contactes al mòdul Contactes o una comanda a Vendes).

Abans d'actualitzar el mòdul, he entrat a l'aplicació **Contactes** i he creat dos contactes de prova:

- Contacte 1: Marc
- Contacte 2: Laura

He comprovat que els dos contactes apareixien correctament a la llista.

**Captura de pantalla:** ![](/RA2/imatges/Captura%20de%20pantalla%202026-11-29%20185726.png)

2. Actualitzeu el mòdul des d'Apps: obriu el mòdul i feu servir l'opció Actualitzar (Upgrade). Si no us apareix, activeu el mode desenvolupador (Settings, al final de la pàgina, «Activar el mode desenvolupador»).

He entrat a **Apps**, he buscat el mòdul **Contactes** i he seleccionat l'opció **Actualitzar (Upgrade)** per actualitzar el mòdul.







3. Comproveu que el mòdul continua funcionant i que no s'ha perdut cap de les dades que havíeu creat.

Després de l'actualització, he tornat a entrar a **Contactes** i he comprovat que els dos contactes que havia creat abans continuaven apareixent.

També he comprovat que podia obrir els contactes i consultar-ne les dades sense cap problema.



**IMPORTANT!!** L'opció «Actualitzar llista d'aplicacions» no actualitza cap mòdul: només refresca la llista de mòduls disponibles (per exemple, quan s'afegeix un mòdul nou a la carpeta d'addons).

### 3. Instal·lar un mòdul nou

1. Instal·leu un mòdul que encara no tinguéssiu (p. ex. Projectes, si no el teníeu).

He entrat a **Apps** i he buscat el mòdul **Calendari**. Com que no el tenia instal·lat, he seleccionat l'opció **Instal·lar**.



**Captura de pantalla:** ![](/RA2/imatges/Captura%20de%20pantalla%202026-11-29%20190820.png)

2. Comproveu que no ha trencat cap funcionalitat existent (proveu algun procés que ja funcionava abans, com crear una comanda de venda).

Després d'instal·lar Calendari, he tornat a comprovar que Odoo continuava funcionant correctament.

He entrat a Contactes i he comprovat que els contactes de prova continuaven guardats. També he provat de crear un contacte nou i desar-lo.



### 4. Reflexió

**Quina diferència hi ha entre actualitzar un mòdul i actualitzar la versió d'Odoo (per exemple, de la versió 17 a la 18)?**

Actualitzar un mòdul significa posar al dia una part concreta d'Odoo, com ara Contactes o Vendes, sense canviar la versió principal del sistema. En canvi, actualitzar la versió d'Odoo significa passar a una versió més nova de tot el programa, com de la versió 17 a la 18. Aquest segon procés és més complex perquè pot afectar la base de dades i els mòduls instal·lats.

**Quins riscos té actualitzar la versió major d'Odoo, i com es podrien mitigar?**

Els riscos principals són que alguns mòduls deixin de funcionar, que apareguin incompatibilitats o que es perdin dades durant la migració. Per evitar aquests problemes, és important fer una còpia de seguretat abans de començar i provar l'actualització en un entorn de proves. També cal comprovar que els mòduls siguin compatibles amb la nova versió i tenir preparat un pla per restaurar la còpia si alguna cosa falla.

## CONCLUSIÓ

En aquesta activitat he après a fer una còpia de seguretat abans d'actualitzar Odoo, a actualitzar un mòdul instal·lat i a instal·lar-ne un de nou. També he comprovat que les dades creades abans de l'actualització es mantenen i que el sistema continua funcionant. Finalment, he vist que actualitzar un mòdul és més senzill que actualitzar tota la versió d'Odoo, ja que aquest últim procés pot provocar més problemes de compatibilitat.