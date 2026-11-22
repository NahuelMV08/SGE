# Activitat 2.3 — Tipus d'instal·lació d'un ERP-CRM

## MÒDUL: Desenvolupament d'aplicacions multiplataforma

RA2: Implanta sistemes ERP-CRM interpretant la documentació tècnica i identificant les diferents opcions i mòduls.

## RECURSOS

 - Teoria RA2

## CONDICIONS DE TREBALL

 - Treball individual.
 - Entregar al Moodle l'enllaç del github.
 - Github:
   - Treballar en el mateix repositori de la **RA1**.
   - Treballar en la branca **ra2**.
   - En acabar l'activitat, fusionar la branca **ra2** a la branca **main** del github.    

## AVALUACIÓ

 - Activitat avaluable amb **A** (Apte) o **NA** (No Apte).
 - Condicions per a **Apte**:
   - 100% de l'activitat demanada.
   - Entregar l'activitat a la data indicada.
   - Treballar amb branca i l'ús de commits.
 - Entregar en format **.md** (markdown) amb la mateixa nomenclatura que el de l'activitat actual.

## ENUNCIAT

### 1. Comparativa teòrica

Ompliu una taula comparant els tres tipus d'instal·lació:

| Tipus | Descripció breu | Avantatges | Inconvenients | Exemple d'ús típic |
| :---- | :---- | :---- | :---- | :---- |
| Monolloc | Tot el sistema està instal·lat en un únic ordinador| Fàcil d'instal·lar i mantenir. Baix cost| Només es pot utilitzar des d'un equip| Un autònom que treballa sol amb un programa de facturació|
| Client-servidor | El sistema està en un servidor central i s'hi connecten diversos ordinador| Permet treballar a diversos usuaris i tenir les dades centralitzades| Necessita un servidor i manteniment tècnic| Una empresa on diversos treballadors utilitzen el mateix ERP|
| Al núvol | El sistema està en servidors externs i s'hi accedeix per internet| Accés des de qualsevol lloc, fàcil d'ampliar i no necessita servidor propi| Depèn d'internet i pot tenir costos de subscripció| Una empresa que utilitza Odoo Online des de diferents llocs|

### 2. Identificació de la vostra instal·lació actual

La instal·lació d'Odoo amb Docker que heu fet servir durant el curs (contenidor `odoo` + contenidor `db`, accessible des del vostre navegador):

1. A quin dels tres tipus s'assembla més? Justifiqueu-ho.

S'assembla més al model monolloc, perquè hem instal·lat Odoo i la base de dades PostgreSQL al nostre ordinador mitjançant Docker. Només hi accedim des del nostre propi equip a través del navegador.

2. Quins elements farien que fos "al núvol" de veritat (en lloc de local)?

Hauríem de tenir Odoo instal·lat en un servidor extern connectat a internet. Així podríem accedir-hi des de qualsevol lloc sense dependre del nostre ordinador.

### 3. Passar de Monolloc a Client-servidor

Suposeu que un company vostre, a la mateixa xarxa local, vol accedir també al vostre Odoo des del seu ordinador.

1. Seguiu els passos ja vistos a la teoria (RA2) per **compartir l'accés a l'Odoo a través de la xarxa local** (regles de firewall, IP i port).
2. Comproveu, des d'un altre dispositiu de la mateixa xarxa (mòbil, un altre PC), que podeu accedir-hi.

   **IMPORTANT!!** Si a la xarxa del centre els dispositius no es veuen entre ells, feu la prova connectant els dos dispositius a la xarxa de dades mòbils d’un mòbil (punt d’accés) o feu-la a casa.

3. Expliqueu per què, un cop fet això, la vostra instal·lació ha passat de comportar-se com un **monolloc** a comportar-se com un **client-servidor**.

La instal·lació ha passat de comportar-se com un monolloc a un client-servidor perquè ara altres dispositius poden accedir a Odoo a través de la xarxa local. El nostre ordinador fa de servidor, ja que té instal·lat Odoo i la base de dades, mentre que els altres dispositius actuen com a clients que s'hi connecten.

![](/SGE/imatges/WhatsApp%20Image%202026-11-22%20at%2016.51.25.jpeg)

## Com entregar-ho

La taula comparativa, les respostes de l'apartat 2, i una captura de l'accés des de l'altre dispositiu de l'apartat 3.